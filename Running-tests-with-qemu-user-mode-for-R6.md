### 1. Build qemu user mode for mipsel or mips64el target.
Use `i6400-mips64r6-PRIP4` branch from https://github.com/prplfoundation/qemu/tree/i6400-mips64r6-PRIP4

    git clone git@github.com:prplfoundation/qemu.git
    git checkout -b i6400-mips64r6-PRIP4 origin/i6400-mips64r6-PRIP4
    ./configure --target-list=mips64el-linux-user
    make


Note: you probably need to install the following libraries to be able to compile QEMU on a Ubuntu system:

    zlib1g-dev libglib2.0-dev dh-autoreconf


To make sure QEMU supports your CPU type:

    qemu-mips64el -cpu help


it should list all the supported CPU type such as:

    MIPS '4Kc'
    MIPS '4Km'
    MIPS '4KEcR1'
    MIPS '4KEmR1'
    MIPS '4KEc'
    MIPS '4KEm'
    MIPS '24Kc'
    MIPS '24Kf'
    MIPS '34Kf'
    MIPS '74Kf'
    MIPS 'M14K'
    MIPS 'M14Kc'
    MIPS 'P5600'
    MIPS 'mips32r6-generic'
    MIPS 'R4000'
    MIPS 'VR5432'
    MIPS '5Kc'
    MIPS '5Kf'
    MIPS '20Kc'
    MIPS 'MIPS64R2-generic'
    MIPS '5KEc'
    MIPS '5KEf'
    MIPS 'I6400'
    MIPS 'Loongson-2E'
    MIPS 'Loongson-2F'
    MIPS 'mips64dspr2'


### 2. Put the newly built qemu-mips64el in PATH.
### 3. Cross-compile v8 for target with toolchain which has support for revision 6.


  You can use Codescape 4.9.2 `mips-img` compiler available for x86_64: http://codescape-mips-sdk.imgtec.com/components/toolchain/2015.01-7/Codescape.GNU.Tools.Package.2015.01-7.for.MIPS.IMG.Linux.CentOS-5.x86_64.tar.gz

When unarchived it has the top-level name `install-mips-img-linux-gnu`, you might wish to rename that to something more memorable.

(other variations here: http://codescape-mips-sdk.imgtec.com/components/toolchain/2015.01-7/)

  Set env. variables:

    export TCPATH=/path/to/install-mips-img-linux-gnu
    export PREFIX=${TCPATH}/bin/mips-img-linux-gnu-

    export CC=${PREFIX}gcc
    export CXX=${PREFIX}g++
    export AR=${PREFIX}ar
    export RANLIB=${PREFIX}ranlib
    export LINK=$CXX

    # extras for convenience.
    export OBJD=${PREFIX}objdump
    export GDB=${PREFIX}gdb

    # Special env flags for mips64 toolchain ldso and ld-library-path
    export LDSO_PATH=${TCPATH}/sysroot/mips64r6/64/el/usr/lib/ld-2.20.so
    export LD_R_PATH=${TCPATH}/sysroot/mips64r6/64/el/usr/lib:${TCPATH}/mips-img-linux-gnu/lib/mips64r6/64/el

  Get v8 source following these instructions, you must use `depot_tools`, and the `fetch` command

    http://dev.chromium.org/developers/how-tos/install-depot-tools
    https://code.google.com/p/v8-wiki/wiki/UsingGit
  
  Consider checking out a released branch (for stability):

    git checkout -b 4.3 branch-heads/4.3
    gclient sync

  Build the v8:

    Note: The first line below is needed because automatic target arch detection may not work as toolchain may not return correct target string. 

      export GYPFLAGS="-Dtarget_arch=mips64el -Dmips_arch_variant=r6"
      make mips64el.release -j8
    
### 4. Run the tools/run-tests.py script with appropriate command prefix flag:
  Command prefix flag is:

      qemu-mips64el -R  2147483648  -cpu I6400

  Note: -R flag is used to specify virtual address space size which is 2GB in given example.
 
For example to run cctest, or mjsunit in release mode use following commands:

    tools/run-tests.py --arch=mips64el --mode=release  --timeout=480 --verbose --time --no-presubmit --report cctest -j8 --command-prefix="qemu-mips64el -R 2147483648 -cpu I6400 "  | tee cctest.log
    tools/run-tests.py --arch=mips64el --mode=release  --timeout=480 --verbose --time --no-presubmit --report mjsunit -j8 --command-prefix="qemu-mips64el -R 2147483648 -cpu I6400 "  | tee mjsunit.log