This information is obsolete, Chromium ICU now supports internalization on big endian targets. It is now possible to build v8 with i18n support without additional steps.

For internationalization support, v8 uses a third party project, ICU (http://site.icu-project.org/). Within v8 it is located in third_party/icu directory. It is imported from chromium source tree (https://chromium.googlesource.com/chromium/deps/icu), which has several changes and patches applied, and also contains pre-built data/package files, icudtl.dat and icudtl_dat.S. These files are little-endian and currently v8 can be built with internationalization support only for LE targets. To build v8 with intl support for big-endian targets, we need to have BE icu data files, icudtb.dat and icutdb_dat.S. These can be downloaded on this page, built on a BE board/machine or BE system mode qemu, or generated on a LE machine.

### Pre-built binaries:

Pre-built BE icu data files are available here:

icudtb.dat, to be placed in third_party/icu/source/data/in directory: https://www.dropbox.com/s/lcgt9k0mwmzup3d/icudtb.dat?dl=0

icudtb_dat.S, to be placed in third_party/icu/linux directory: https://www.dropbox.com/s/xk6cz5sui17ad7d/icudtb_dat.S?dl=0

These are generated on a BE board from chromium sources, revision 0d572d6. This is made current in v8 on Mar 21, 2016, https://crrev.com/741ec0110776cebb4b99b36025389c5a4990c69c. 

### To build missing BE data files in BE environment:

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

### To build missing BE data files in LE environment:

First we need to build ICU from the sources for the LE target. The steps are similar to those on BE environment.

**1. Create build directory for icu and run configure script and make.**

This can be placed anywhere but to keep things simple we will create it inside icu directory.

    export CHROME_ICU_TREE_TOP=/path/to/v8/third_party/icu
    cd $CHROME_ICU_TREE_TOP
    mkdir build
    cd build
    ${CHROME_ICU_TREE_TOP}/source/runConfigureICU Linux --disable-layout
    make

make should fail when pkgdata looks for css3transform.res. This is a known bug.
(see http://bugs.icu-project.org/trac/ticket/10570).

**2. Work-around the error and build icu.**

    cd data
    make
    sed -i 's/css3transform.res/root.res/' out/tmp/icudata.lst
    make

**3. Generate BE data using icupkg tool.**

Previous steps generated LE ICU data files, icudt??l.dat and icudt??l_dat.S, where ?? is version number. Now we will use icupkg tool to generate icudt??b.dat, BE data file. 

    for file in out/tmp/icudt[5-9][0-9]l.dat; do ../bin/icupkg -tb "$file" "${file/l/b}"; done

**4. Generate BE .S file using the provided python script, [gen_datS.py](https://www.dropbox.com/s/mrl42w7q8207k9i/gen_datS.py?dl=0).**

First save the script to the build directory using the link above or create the file and paste the contents given below. Then use the script to generate icudt??b_dat.S file. 

    for file in out/tmp/icudt[5-9][0-9]b.dat; do ../gen_datS.py "$file" "${file/.dat/_dat.S}"; done

gen_datS.py
```
#!/usr/bin/env python

import binascii
import sys

if len(sys.argv)<3:
	print "Provide input and output file names as arguments to use the script!"
else:
	input_file = sys.argv[1];
	output_file = sys.argv[2];

	input = open(input_file, 'rb').read()

	output = open(output_file, 'w')

	output.write(".globl icudt54_dat\n")
	output.write("\t.section .note.GNU-stack,\"\",%progbits\n")
	output.write("\t.section .rodata\n")
	output.write("\t.balign 16\n")
	output.write("#ifdef U_HIDE_DATA_SYMBOL\n")
	output.write("\t.hidden icudt54_dat\n")
	output.write("#endif\n")
	output.write("\t.type icudt54_dat,%object\n")
	output.write("icudt54_dat:\n")

	split = [binascii.hexlify(input[i:i+4]).upper().lstrip('0') for i in range(0, len(input), 4)]

	for i in range(len(split)):
		if (len(split[i])==0):
			split[i]='0'
		elif (len(split[i])==1):
			if not any((c in '123456789') for c in split[i]):
				split[i]='0x0'+split[i]
		elif (len(split[i])%2==1):
			split[i]='0x0'+split[i]
		else:
			split[i]='0x'+split[i]

	for i in range(len(split)):
		if (i%32==0):
			output.write("\n.long ")
		else:
			output.write(",")
		output.write(split[i])

	output.write("\n")
	output.close()
```

**5. Copy generated BE data files to appropriate locations.**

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
