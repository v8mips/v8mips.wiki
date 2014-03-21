 **This approach uses qemu user mode for cross-compilation and testing v8 for big-endian target on little endian host.**

### To use qemu for cross-compilation which includes snapshot creation on LE host:

**1. Get MIPS cross-compilation toolchain.**

Suggest using Mentor/Code-Sourcery 4.8.1 for mips.

    wget https://sourcery.mentor.com/GNUToolchain/package12215/public/mips-linux-gnu/mips-2013.11-36-mips-linux-gnu-i686-pc-linux-gnu.tar.bz2
    tar xf mips-2013.11-36-mips-linux-gnu-i686-pc-linux-gnu.tar.bz2


**2. Build qemu from source from current trunk.**

   If you have already built the qemu skip this step.

   Get the source:

     git clone -b stable-1.6 git://git.qemu-project.org/qemu.git
     cd qemu
     git submodule update --init dtc

     ./configure
     make -j8

**3. Put the 'qemu-mips' from the mips-linux-user directory in PATH.**

It is important to use  built version from official repo, because other installed
version on host system do not have required patches for MIPS and probably will not
work.

    export PATH=`pwd`\mips-linux-user:$PATH

**4. Set path to target libaries and dynamic linker:**

    export QEMU_LD_PREFIX="path_to_cross_toolchain/mips-linux-gnu/libc/"

**5. Set up cross-compilation environment**

    export CC,CXX,AR,RANLIB,LINK variables for cross-compilation

Here is the full setup, edit lines 3 & 4 for your toolchain & qemu path:

    # source this to your shell
    # Set paths to external toolchain & qemu
    export QEMU_PATH=/home/paul/v8/qemu
    export TOOLCHAIN_PATH=/home/paul/toolchains/mips-2013.11
    
    # Set up cross-compilation for v8
    PREFIX=$TOOLCHAIN_PATH/bin/mips-linux-gnu-
    export CC=${PREFIX}gcc
    export CXX=${PREFIX}g++
    export AR=${PREFIX}ar
    export RANLIB=${PREFIX}ranlib
    export LINK=$CXX
    
    # Add qemu to the path
    export PATH=$QEMU_PATH/mips-linux-user:$PATH
    # Let qemu find C library
    export QEMU_LD_PREFIX=$TOOLCHAIN_PATH/mips-linux-gnu/libc/

**6. Buld v8 for mips:**

      make mips.release i18nsupport=off -j8

The data resource files for big-endian target are missing for icu library from
chromium repo. They should be regenerated and upstreamed. Until then the i18n support
is disabled.

### To run v8 tests under qemu, pass --qemu flag to tools/run-test.py script.

For example:

    tools/run-tests.py --arch=mips --mode=release  --timeout=480 --verbose \
       --time --no-presubmit --no-i18n --report cctest -j8 --qemu | tee cctest.log

Running tests under qemu is supported for other architectures than mips.
It is required to have appropriate qemu in path, and set up QEMU_LD_PREFIX
environment variable.