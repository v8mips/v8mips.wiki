Official [GYP's wiki](http://code.google.com/p/gyp/w/list).

# Introduction
GYP is abstract build system, it was originally created to generate native IDE project files (Visual Studio, Xcode) for building Chromium. It translates it's own configuration build files to files of known build systems, such as make, scons, etc. Running gyp is analogous to the ./configure step seen in most other software.

Currently, there is only support for little-endian MIPS platforms. Therefore the target name used in building environment is renamed from "mips" to "mipsel" after version 3.12 of v8. 

# Getting the GYP
Get GYP build system: 

`svn co http://gyp.googlecode.com/svn/trunk build/gyp`

or (at least on linux) in the v8 root directory:

`make dependencies`

(see also build/README.txt, especially for additional instructions for Windows)

# Building for simulator
On linux, to build v8 for simulator in release mode use command in v8 root directory: 

`make mipsel.release`

Command above will generate make files for target specified in gyp configuration files and run them .

GYP configuration file for MIPS is build/mipsu.gypi. 
To build v8 for simulator with more specific build options, use command in v8 root directory as in following example:

`make mipsel.debug library=shared snapshot=off -j8`

This command will build v8 for debug mode as shared library with snapshot feature turned to off. Snapshot feature is by default enabled in gyp configuration.

Optionally, to build for a specific MIPS architecture version, supply the GYP flag mips_arch_variant such as:

    export GYPFLAGS="-Dmips_arch_variant=r6"
    make mips32.optdebug.-j40 V=1

# Cross-compiling for a MIPS target

To cross-compile, you must have an appropriate toolchain. We recommend Code Sourcery 4.4.1 or later.

* The Code Sourcery 4.3.x toolchain is known to fail, do not use it.

* We have landed a change (2012-04-05, https://github.com/paul99/v8m-rb/commit/fe2fc30b43e35a1a4fc9d6a45e78cdc6a7c8943a ) which prevents any mips toolchain prior to 4.3 from working properly, due to lack of __alignof__ operator. (in lazy-instance.h).

v8 will only build and run on little-endian mips processors. There is no support for big-endian.

Set up the variables `CC`, `CXX`, `AR`, `RANLIB`, and `LINK` to use MIPS target toolchain as in this example:

    # Source this to your shell...
    # Sets up aliases for gcc & binutils, to support cross-compilation of v8 with gyp.

    # Code Sourcery 2012.03-63 release
    PREFIX=/path/to/codesourcery/mips-linux-gnu/lite/release/2012.03-63/Linux/bin/mips-linux-gnu-

    export CC=${PREFIX}gcc
    export CXX=${PREFIX}g++
    export AR=${PREFIX}ar
    export RANLIB=${PREFIX}ranlib
    export LINK=$CXX

You must *not* set the variable for `LD` as this confuses GYP for linking (as above, we are calling the linker via g++).

To cross compile for a MIPS target, use command, in v8 root directory:

`make mipsel.release -jN`

where _N_ is the number of parallel jobs.

Build system will automatically set environment for cross compiling based on exported `CC`, `CXX`, etc., variables. If you these are not set, and you are building on a ia32 or x64 linux machine, you will get a simulator build as described above.

## Architecture variants

By default, mips v8 builds for mips32r2 targets. However, v8 also supports mips32r1 (often called just mips32) and Loongson instruction set variants. 

You will need to provide the appropriate toolchain, as the Code Sourcery Lite releases do not include multi-lib support, and therefore do not include the necessary libs for these variants.

Before running the 'make' command you may export either:

    export GYPFLAGS=-Dmips_arch_variant=mips32r1
    -or-
    export GYPFLAGS=-Dmips_arch_variant=loongson

#### TODO: add GYPFLAGS values for other build options.

## Building with snapshot

The snapshot feature is used by default when building with gyp.
To build v8 without snapshot pass parameter "snapshot=off" in build command. For example:

 `make mipsel.release snapshot=off -j<x>`

## Softfloat support (deprecated).

V8 requires a hardware floating point unit (FPU) in the CPU. Older versions of V8 supported running on a cpu without FPU, but only in a lower performance mode, without the crankshaft optimizing compiler enabled. This support was deprecated with v8 version 3.18.

If you really want to try this mode, you can get v8 version 3.17 or earlier (available on 3.17 branch from: https://github.com/v8/v8).

To compile that code in soft float mode, follow the build instructions above, but prior to running `make`, export this variable:

`export GYPFLAGS="-Dv8_can_use_fpu_instructions=false -Dv8_use_mips_abi_hardfloat=false"`

# Running tests

To run all tests from test suites included in v8 repository (cctest, mjsunit) automatically after build use command:

`make mipsel.release.check -j<x>`

Or the specific test suite can be run manually with following lines:

`tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report cctest`
`tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report mjsunit`
`tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report mozilla`
`tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report test262`
`tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report webkit`

The same commands are used for running tests on simulator and actual Hardware.
Optional parameter -j<x> can be used in lines for parallel execution of tests, where is <x> is number of parallel tasks.
Optional parameter --no-presubmit is used to skip presubmit checks of source code.

Useful example of command to run test suite and make log for later analysis is:
`tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report cctest 2>&1`
`| tee cctest.log`