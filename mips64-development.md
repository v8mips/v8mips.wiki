We are early in development of v8 for mips64. This page is just holding bits of info about development, building, and testing.

## Building for hardware.

The initial ABI changes are in (mips64 branch in this repo). This code can be built for sim or for hardware. I have done all of my testing on a Loongson 3A laptop.

The device I have has a proper 64-bit kernel, and an FPU, which runs in FR=1 mode for 64-bit code. It conforms to mips64r2. However, it has a Debian-based 32-bit user land OS, with no 64-bit libraries at all.

To get around this, I am using libraries and the dynamic loader from the toolchain. I am using a Mentor  (Sourcery CodeBench Lite 2013.11-36) 4.8.1 toolchain, which you can get from here:

    https://sourcery.mentor.com/GNUToolchain/package12215/public/mips-linux-gnu/mips-2013.11-36-mips-linux-gnu-i686-pc-linux-gnu.tar.bz2

We use environment vars like all V8 cross-compilation, however, I have added two NEW vars, which are *required*. They specify the full path (on the target) to the dynamic loader, and to the libraries. Basically these new vars would point to "/lib64/ld.so.1" and "/lib64:/usr/lib64" on a proper mips64 OS. I use the paths below from the toolchain. As shown here, these vars must point to a valid toolchain on the build system *and* on the target. I do this via the same NFS mount on both.

However, LDSO_PATH and LD_R_PATH are *not* used during compilation, they are just strings embedded within the v8 binaries. So as long as those paths exist on the target, you will be OK.

Here my my "64-env.sh" file that I source to my shell before building:

    export TCPATH=/mips/arch/overflow/codesourcery/mips-linux-gnu/lite/release/2013.11-36/Linux
    export PREFIX=${TCPATH}/bin/mips-linux-gnu-
    
    export CC=${PREFIX}gcc
    export CXX=${PREFIX}g++
    export AR=${PREFIX}ar
    export RANLIB=${PREFIX}ranlib
    export LINK=$CXX
    
    # extras for convenience.
    export OBJD=${PREFIX}objdump
    export GDB=${PREFIX}gdb
    
    # Special env flags for mips64 toolchain ldso and ld-library-path
    export LDSO_PATH=${TCPATH}/mips-linux-gnu/libc/el/lib64/ld.so.1
    export LD_R_PATH=${TCPATH}/mips-linux-gnu/libc/el/lib64:${TCPATH}/mips-linux-gnu/libc/el/usr/lib64

### Cavium board kernel issue.

The Cavium board I tried does not have FPU, and the kernel was not new enough to have the mthc1/mfhc1 patch applied to the FPU emulator. (TODO: link to the git commit of that patch). 

The patch should be back-ported to a Cavium kernel. 

### GDB

The boards I have do not have proper 64-bit library or utility support, and that means no native 64-bit gdb. 

I am using GDB server running on the target, and cross-gdb running on the build machine.

On target I have a script 'gdbs.sh' to start the binary of gdbserver that is in the toolchain libs, also using the ld.so from the toolchain libs. This has direct hard-coded paths (and this path is NFS mounted on the target). This specs port 4567 for gdb remote protocol.

    # Start up the Mentor gdbserver, via the correct dynamic linker, to debug v8 (debug version)
    /mips/arch/overflow/codesourcery/mips-linux-gnu/lite/release/2013.11-36/Linux/mips-linux-gnu/libc/el/lib64/ld.so.1 /mips/arch/overflow/codesourcery/mips-linux-gnu/lite/release/2013.11-36/Linux/mips-linux-gnu/libc/el/usr/lib64/bin/gdbserver localhost:4567 ./out/mipsel64.debug/d8 $*

Pass command line options on the 'gsbs.sh' command line

    $ ./gdbs.sh --test --nobreak-on-abort --nodead-code-elimination --nofold-constants /pl/abi-m64/test/mjsunit/mjsunit.js /pl/abi-m64/test/mjsunit/regexp-indexof.js

On the build host:  (`target` is a IP alias for your target board)

    $ $GDB ./out/mipsel64.release/d8
    (gdb) target remote target:4567

### Simulator tracing.

If you've run simulator with `--trace-sim` flag, you will see that register writes and memory reads/writes are traced also. I find this hugely useful.

The instruction count is printed in parenthesis after memory accesses. This is useful if you want to re-run with the `--stop-sim-at=<instruction_number>`, to drop into the debugger.

Also, since it takes 300,000 instructions or so just to get up to the shell, and possibly millions of more instructions to get to something interesting, I have added another option: `--start-sim-at=<instruction_number>`. This will only start tracing _after_ the specified number of instructions have executed. It avoids printing junk you don't need to see.

Also, you might take a look at the arm64 simulator, and its tracing options. The output is colorized and beautiful! I have _not_ explored all the options yet. However, my first impression is that I do not like the multiple-lines per instruction on output. I prefer our output where it is all same-line, for information density on the display. (But it sure does not look as nice :)

I believe that they have advanced tracing enable/disable instructions that you can embed in the code, and they may have other options that I'm unaware of. Certainly, those guys have done a great job! If you see a feature that would be really useful for our sim, let me know, or just implement it!


### Run tests suites faster.

Update 04-May: We don't fail many tests now, I will revert this change soon ....

We currently fail a lot of tests, and at the moment, a lot of those are pointer alignment errors. The simulator drops into the internal debugger in this case, which is nice during development, but causes the test runner to time out on these tests. It is very slow. I added a new flag which defaults true, but we can set false when running the test runner, to make these tests just fail fast and exit:

     tools/run-tests.py -j8 --arch=mipsel64 --mode=release --extra-flags="--no-sim-dbg-addr" --timeout=240 --verbose --time --no-presubmit --report mjsunit


     tools/run-tests.py -j8 --arch=mipsel64 --mode=debug --extra-flags="--no-sim-dbg-addr" --timeout=60 --verbose --time --no-presubmit --report mjsunit 2>&1 | tee 0210-mjsd.log
     tools/run-tests.py -j8 --arch=mipsel64 --mode=debug --extra-flags="--no-sim-dbg-addr" --timeout=60 --verbose --time --no-presubmit --report cctest 2>&1 | tee 0210-ccd.log

Here are just the assembler tests which we should run frequently, to ensure the simulator is working right.

     tools/run-tests.py -j8 --arch=mipsel64 --mode=debug --extra-flags="--no-sim-dbg-addr" --timeout=60 --verbose --time --no-presubmit --report cctest/test-assembler-mips