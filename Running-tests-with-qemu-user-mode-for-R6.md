### 1. Build qemu user mode for mipsel or mips64el target.
Use `mips64r6-PRIP1` branch from https://github.com/prplfoundation/qemu/tree/mips64r6-PRIP1

    git clone git@github.com:prplfoundation/qemu.git
    git checkout -b mips64r6-PRIP1 origin/mips64r6-PRIP1
    ./configure --target-list=mips64el-linux-user
    make
### 2. Put the newly built qemu-mips64el in PATH.
### 3. Cross-compile v8 for target with toolchain which has support for revision 6.

  You can use Codescape 4.9.2 `mips-img` compiler available here: http://codescape-mips-sdk.imgtec.com/components/toolchain/2015.01-5/
  Set env. variables:

     CCPATH=/path/to/install-mips-img-linux-gnu/bin
     export CC=$CCPATH/mips-img-linux-gnu-gcc
     export CXX=$CCPATH/mips-img-linux-gnu-g++
     export AR=$CCPATH/mips-img-linux-gnu-ar
     export RANLIB=$CCPATH/mips-img-linux-gnu-ranlib
     export LINK=$CXX
     export GDB=$CCPATH/mips-img-linux-gnu-gdb

    export LDSO_PATH=/path/to/install-mips-img-linux-gnu/sysroot/mips64r6/64/el/usr/lib/ld-linux-mipsn8.so.1
    export LD_R_PATH=/path/to/install-mips-img-linux-gnu/sysroot/mips64r6/64/el/usr/lib:/path/to/install-mips-img-linux-gnu/mips-img-linux-gnu/lib/mips64r6/64/el/

  Build the v8:

    Note: The first line below is needed because automatic target arch detection may not work as toolchain may not return correct target string. 

      export GYPFLAGS="-Dtarget_arch=mips64el -Dmips_arch_variant=r6"
      make dependencies
      make mips64el.release -j8
    
### 4. Run the tools/run-tests.py script with appropriate command prefix flag:
  Command prefix flag is:

      qemu-mips64el -R  2147483648  -cpu MIPS64R6-generic

  Note: -R flag is used to specify virtual address space size which is 2GB in given example.
 
For example to run cctest, or mjsunit in release mode use following commands:

    tools/run-tests.py --arch=mips64el --mode=release  --timeout=480 --verbose --time --no-presubmit --report cctest -j8 --command-prefix="qemu-mips64el -R 2147483648 -cpu MIPS64R6-generic "  | tee cctest.log
    tools/run-tests.py --arch=mips64el --mode=release  --timeout=480 --verbose --time --no-presubmit --report mjsunit -j8 --command-prefix="qemu-mips64el -R 2147483648 -cpu MIPS64R6-generic "  | tee mjsunit.log
