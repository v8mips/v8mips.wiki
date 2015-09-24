 **This approach uses qemu user mode for cross-compilation and testing v8 for big-endian target on little endian host.**  Upstream no longer supports building or testing under QEMU.  This documents setting up binfmt misc to run MIPS big endian binaries on a X86 machine under QEMU.  Using binfmt misc avoids changing the upstream process for building and testing V8.

### To use qemu for cross-compilation which includes snapshot creation on LE host:

**1. Get MIPS cross-compilation toolchain.**

Suggest using Codescape SDK 2015.01-7.

    wget http://codescape-mips-sdk.imgtec.com/components/toolchain/2015.01-7/Codescape.GNU.Tools.Package.2015.01-7.for.MIPS.MTI.Linux.CentOS-5.x86_64.tar.gz
    tar xf Codescape.GNU.Tools.Package.2015.01-7.for.MIPS.MTI.Linux.CentOS-5.x86_64.tar.gz


**2. Build qemu from source from current trunk.**

   If you have already built the qemu skip this step.

   Get the source:

     git clone -b stable-2.3 git://git.qemu-project.org/qemu.git
     cd qemu

     ./configure --target-list='mips-linux-user mips64-linux-user mips64el-linux-user mipsel-linux-user mipsn32-linux-user mipsn32el-linux-user'
     make -j8

**3. Install and setup binfmt misc to run MIPS big endian binaries:**

Install the binfmt misc package on Ubuntu 14.04 with the following command:

    sudo apt-get install binfmt-support

Write two scripts to run MIPS32 and MIPS64 big endian binaries.  Here is an example script for MIPS64.  Replace the `base` variable with your path to where you installed Codescape SDK 2015.01-7 and replace the `qemu` variable with the path to the `mips64-linux-user/qemu-mips64` previously built QEMU binary. 

    #!/bin/bash
    
    base=/path/to/Codescape/SDK/2015.01-7
    sysroot=${base}/sysroot
    qemu=/path/to/qemu/mips64-linux-user/qemu-mips64
    ldso=${sysroot}/mips64r2/64/usr/lib/ld-2.20.so
    export QEMU_LD_PREFIX=${sysroot}/usr
    export QEMU_SET_ENV=LD_LIBRARY_PATH=${base}/mips-mti-linux-gnu/lib/mips64r2/64:${sysroot}/mips64r2/64/usr/lib
    
    exec $qemu $ldso $*

The script should be able to take a MIPS64 big endian binary and all it's options and run it under QEMU.  A simple test is to cross compile "hello world" for MIPS 64 big endian.  Then, use your script to see that it correctly prints out "hello, world".  

Setup binfmt misc to run your script when the kernel detects it's trying to run a MIPS32 big endian binary or MIPS64 big endian binary.  Here is the command to setup binfmt for MIPS32 big endian using your MIPS32 big endian script:

    sudo update-binfmts --install mips32-qemu /path/to/mips32/big/endian/script/written/above --magic '\x7fELF\x01\x02\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x02\x00\x08' --mask '\xff\xff\xff\xff\xff\xff\xff\x00\xfe\xff\xff\xff\xff\xff\xff\xff\xff\xfe\xff\xff' --credentials yes --package qemu-user-static

Here is the command to set up binfmt misc for MIPS64 big endian using your MIPS64 big endian script:

    sudo update-binfmts --install mips64-qemu /path/to/mips64/big/endian/script/written/above --magic '\x7fELF\x02\x02\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x02\x00\x08' --mask '\xff\xff\xff\xff\xff\xff\xff\x00\xfe\xff\xff\xff\xff\xff\xff\xff\xff\xfe\xff\xff' --credentials yes --package qemu-user-static

**Note** the key difference between both of the above `update-binfmts` commands is the `--magic` option.  The first hex byte after `\x7fELF` is `\x01` for 32 bit and `\x02` for 64 bit.  

**4. Set up cross-compilation environment**

    export CC,CXX,AR,RANLIB,LINK variables for cross-compilation

Here is the full setup, edit line 3 for your toolchain path:

    # source this to your shell
    # Set paths to external toolchain & qemu
    export TOOLCHAIN_PATH=/path/to/Codescape/SDK/2015.01-7
    
    # Set up cross-compilation for v8
    PREFIX=$TOOLCHAIN_PATH/bin/mips-linux-gnu-
    export CC=${PREFIX}gcc
    export CXX=${PREFIX}g++
    export AR=${PREFIX}ar
    export RANLIB=${PREFIX}ranlib
    export LINK=$CXX
    
**5. Buld v8 for mips:**

      make mips.release i18nsupport=off -j8

The data resource files for big-endian target are missing for icu library from
chromium repo. They should be regenerated and upstreamed. Until then the i18n support
is disabled.

### To run v8 tests under qemu, pass --qemu flag to tools/run-test.py script.

For example:

    tools/run-tests.py --arch=mips --mode=release  --timeout=480 --verbose \
       --time --no-presubmit --no-i18n --report cctest -j8 | tee cctest.log

Running tests under qemu only works with binfmt misc setup.  The cross compiled MIPS binaries are detected by the kernel and run under QEMU using the script.