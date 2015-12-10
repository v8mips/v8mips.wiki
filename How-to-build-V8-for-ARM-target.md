####  How to build and run V8 on ARM board

The current latest stable version is 5.1.

This is a quick scratch about building V8 with the Linaro toolchain and run on a board.
There's place for improvements, for example, the LD_R_PATH and the LDSO_PATH could be embedded into the exes, it seems it's not implemented in the gyp files for ARM. Also, I've not tried the static build. I use the dynamic linker from Linaro's sysroot package to link and run the exes.

1. Create a directory to store the toolchain

        mkdir arm-toolchain
        cd arm-toolchain

2. Download the toolchain and the sysroot package

        wget http://releases.linaro.org/components/toolchain/binaries/latest-5.1/arm-linux-gnueabihf/gcc-linaro-5.1-2015.08-x86_64_arm-linux-gnueabihf.tar.xz
        wget http://releases.linaro.org/components/toolchain/binaries/latest-5.1/arm-linux-gnueabihf/sysroot-linaro-glibc-gcc5.1-2015.08-arm-linux-gnueabihf.tar.xz

3. Extract

        tar xvf gcc-linaro-5.1-2015.08-x86_64_arm-linux-gnueabihf.tar.xz
        tar xvf sysroot-linaro-glibc-gcc5.1-2015.08-arm-linux-gnueabihf.tar.xz

4. CCenv file

    Open an editor:

        nano arm_linaro_5.1_gnueabihf.sh

    And paste these lines:

        ARMPATH=$(pwd)
        SYSROOTPATH=$ARMPATH/sysroot-linaro-glibc-gcc5.1-2015.08-arm-linux-gnueabihf
        TCPATH=$ARMPATH/gcc-linaro-5.1-2015.08-x86_64_arm-linux-gnueabihf
        PREFIX=$TCPATH/bin/arm-linux-gnueabihf-

        export CC=${PREFIX}gcc
        export CXX=${PREFIX}g++
        export AR=${PREFIX}ar
        export RANLIB=${PREFIX}ranlib
        export LINK=$CXX

        # Unfortunately these line has no effect in the ARM build,
        # I had to specify the LD_LIBRARY_PATH manually.
        export LD_R_PATH=$SYSROOTPATH/usr/lib:$SYSROOTPATH/lib
        export LDSO_PATH=$SYSROOTPATH/lib/ld-2.21.so

5. Load the CCenv

        source arm_linaro_5.1_gnueabihf.sh

6. Apply this diff to fix build error with gcc

    Open an editor

        nano arm-gcc-fix.diff

    Paste this:

        diff --git a/build/standalone.gypi b/build/standalone.gypi
        index 301bc53..6a6cf2a 100644
        --- a/build/standalone.gypi
        +++ b/build/standalone.gypi
        @@ -413,7 +413,7 @@
             },
             'conditions':[
               ['clang==0', {
        -        'cflags+': ['-Wno-sign-compare',],
        +        'cflags+': ['-Wno-sign-compare','-Wno-array-bounds'],
               }],
               ['(clang==1 or host_clang==1) and OS!="win"', {
                 # This is here so that all files get recompiled after a clang roll and

    Apply

        git apply arm-gcc-fix.diff

7. Build V8 (dynamic executable)

        make hardfp=on arm.release -j8

8. Copy the binaries and the sysroot to your board (or use NFS).

9. Run d8

        SYSROOTPATH="<path-to-linaro-sysroot>" LD_LIBRARY_PATH="$SYSROOTPATH/sysroot-linaro-glibc-gcc5.1-2015.08-arm-linux-gnueabihf/usr/lib:$SYSROOTPATH/sysroot-linaro-glibc-gcc5.1-2015.08-arm-linux-gnueabihf/lib" $SYSROOTPATH/sysroot-linaro-glibc-gcc5.1-2015.08-arm-linux-gnueabihf/lib/ld-2.21.so out/arm.release/d8 run.js