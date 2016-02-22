For internationalization support, v8 uses a third party project, ICU (http://site.icu-project.org/). Within v8 it is located in third_party/icu directory. It is imported from chromium source tree (https://chromium.googlesource.com/chromium/deps/icu), which has several changes and patches applied, and also contains pre-built data/package files, icudtl.dat and icudtl_dat.S. These files are little-endian and currently v8 can be built with internationalization support only for LE targets. To build v8 with intl support for big-endian targets, we need to have BE icu data files, icudtb.dat and icutdb_dat.S. These can be downloaded on this page, or built on a BE board/machine or BE system mode qemu. 

### Pre-built binaries:

Pre-built BE icu data files are available here:

icudtb.dat, to be placed in third_party/icu/source/data/in directory: https://www.dropbox.com/s/lcgt9k0mwmzup3d/icudtb.dat?dl=0

icudtb_dat.S, to be placed in third_party/icu/linux directory: https://www.dropbox.com/s/xk6cz5sui17ad7d/icudtb_dat.S?dl=0

These are generated from chromium sources, revision e466f6a. This is made current in v8 on Feb 21, 2016, https://crrev.com/ba1521299dd112ad51065c50b3d6ce92bc1c4a78. 

### To build missing BE data files:

We need a big-endian board or BE system mode qemu emulation. We can mount v8 from our machine we will later use to build v8, or just get the sources from https://chromium.googlesource.com/chromium/deps/icu. Clang or GNU C++ compiler and make version at least 3.80 are required. 

**1. SSH to your mips BE board and mount v8.**

**2. Create build directory for icu and run configure script and make.**

This can be placed anywhere but to keep things simple we will create it inside icu directory.

    export CHROME_ICU_TREE_TOP=/path/to/v8/third_party/icu
    cd $CHROME_ICU_TREE_TOP
    mkdir build
    cd build
    ${CHROME_ICU_TREE_TOP}/source/runConfigureICU Linux --disable-layout
    make

make should fail when pkgdata looks for css3transform.res. This is a known bug.
(see http://bugs.icu-project.org/trac/ticket/10570).

**3. Work-around the error and build icu.**

    cd data
    make
    sed -i 's/css3transform.res/root.res/' out/tmp/icudata.lst
    make

**4. Copy generated BE data files to appropriate locations.**

    cp out/tmp/icudt[5-9][0-9]b.dat "${CHROME_ICU_TREE_TOP}/source/data/in/icudtb.dat"
    cp out/tmp/icudt[5-9][0-9]b_dat.S "${CHROME_ICU_TREE_TOP}/linux/icudtb_dat.S"

### To build v8 for BE with internationalization support:

Now we have BE data files but we need to make modifications so the compiler can find these files. We will modify icu.gyp file located in third_party/icu directory using this patch:

    diff --git a/icu.gyp b/icu.gyp
    index ee206fe..356d3aa 100644
    --- a/icu.gyp
    +++ b/icu.gyp
    @@ -40,7 +40,7 @@
           ['(OS=="linux" or OS=="freebsd" or OS=="openbsd" or OS=="solaris" \
              or OS=="netbsd" or OS=="mac" or OS=="android" or OS=="qnx") and \
             (target_arch=="arm" or target_arch=="ia32" or \
    -         target_arch=="mipsel")', {
    +         target_arch=="mipsel" or target_arch=="mips")', {
             'target_conditions': [
               ['_toolset=="host"', {
                 'cflags': [ '-m32' ],
    @@ -55,7 +55,7 @@
           ['(OS=="linux" or OS=="freebsd" or OS=="openbsd" or OS=="solaris" \
              or OS=="netbsd" or OS=="mac" or OS=="android" or OS=="qnx") and \
             (target_arch=="arm64" or target_arch=="x64" or \
    -         target_arch=="mipsel64")', {
    +         target_arch=="mips64el" or target_arch=="mips64")', {
             'target_conditions': [
               ['_toolset=="host"', {
                 'cflags': [ '-m64' ],
    @@ -112,6 +112,7 @@
                  # modulo removal of the .private_extern and .const directives and
                  # with no leading underscore on the icudt52_dat symbol.
                  'android/icudtl_dat.S',
    +             'linux/icudtb_dat.S',
                  'linux/icudtl_dat.S',
                  'mac/icudtl_dat.S',
               ],
    @@ -161,7 +162,7 @@
                 [ 'OS == "win" or OS == "mac" or OS == "ios" or '
                   '(OS == "android" and (_toolset != "host" or host_os != "linux")) or '
                   '(OS == "qnx" and (_toolset == "host" and host_os != "linux"))', {
    -              'sources!': ['linux/icudtl_dat.S'],
    +              'sources!': ['linux/icudtl_dat.S', 'linux/icudtb_dat.S'],
                 }],
                 [ 'OS != "android" or _toolset == "host"', {
                   'sources!': ['android/icudtl_dat.S'],
    @@ -171,6 +172,12 @@
                   '_toolset != "host" or host_os != "mac")', {
                   'sources!': ['mac/icudtl_dat.S'],
                 }],
    +            [ 'target_arch=="mips" or target_arch=="mips64"', {
    +              'sources!': ['android/icudtl_dat.S', 'linux/icudtl_dat.S', 'mac/icudtl_dat.S'],
    +            }],
    +            [ 'target_arch!="mips" and target_arch!="mips64"', {
    +              'sources!': ['linux/icudtb_dat.S'],
    +            }],
               ], # target_conditions
             },
             {

It is now possible to build v8 with internationalization support for mips big-endian by omitting i18nsupport=off from the make command.
