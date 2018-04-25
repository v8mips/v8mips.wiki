## Introduction

This page describes building V8 for MIPS. 

MIPS V8 runs on Linux and Android targets, and is most commonly cross-compiled on Linux x86 hosts. It may also be built natively on MIPS Linux.

Developers commonly build _and_ run on x86 hosts, using the built-in MIPS instruction-set simulator, so that tests can be run quickly. The is described in [[Simulator build]].

For all builds you must first [[Get-the-code]].

This page describes how to build build V8 for mips32 and mips64 (little-endian) target processors from an x86_64 build host using gcc. The same instructions also apply to big-endian, but beforehand you need to configure your system if you wish to compile V8 for big-endian mips with snapshot enabled.

+ For big-endian builds please refer to [[Building v8 for BE with QEMU]].
+ For simulator builds please refer to [[Simulator build]].

## Cross-compiling using CLANG and built-in Debian filesystem

The simplest way to crosscompile is to use builtin CLANG as a compiler and builtin Debian root file system. Both come together as part of V8 build tree, so no additional tools are needed for compilation. Downside to this is that CLANG that is part of V8 is not always stable and the binary which you get with compilation should be used on corresponding version of Debian.

CLANG supports all flavors of MIPS (little endian/big endian, mipsR1, mipsR2, mipsR6 etc.). V8 contains Debian Sid sysroot images for MIPS32ELR2 and MIPS64ELR2. To configure

For Mips32R2

`gn gen out.gn/mipsel_clang --args='is_debug=false target_cpu="mipsel" v8_target_cpu="mipsel" mips_arch_variant="r2" is_clang=true target_os="linux" use_debug_fission=false'`

For Mips64R2

`gn gen out.gn/mips64el_clang --args='is_debug=true target_cpu="mips64el" v8_target_cpu="mips64el" mips_arch_variant="r2" is_clang=true target_os="linux" use_debug_fission=false'`

To compile V8

`ninja -C out.gn/mipsel_clang -j8` or `ninja -C out.gn/mips64el_clang -j8`. 

Switch `-j8` specifies number of parallel processes for ninja to run, in this case 8. if you have more than one processor, this switch greatly reduces compilation time.

## Cross-compiling using GCC and built-in Debian filesystem

Cross compiling using GCC goes through the similar procedure as compiling using CLANG as in previous step. The only difference is that you need to have GCC toolchain installed and and path exported in PATH environment variable. 

If you are using newer version of Ubuntu or Debian, these toolchains are available in their repositories. The toolchains for mips have following prefixed: mips-linux-gnu for mips32be, mipsel-linux-gnu for mips32le, mips64-linux-gnuabi64 for mips64be and mips64el-linux for mips64le. You can install them using apt.

In principle it should be possible to cross compile V8 using any mips GCC toolchain. If the toolchain has a different prefix than above, you can create symbolic links for all the binaries in the toolchain so the tools in the toolchain have correct prefixes. For example, create a symbolic link from mipsel-linux-gnu-g++ to mips-img-linux-g++. Do this for other tools in the toolchain.

When crosscompiling using GCC, set `is_clang=false` in GN configuration line. This will force the compilation system to use GCC. When cross compiling, following issues can appear:
* The toolchain can give off warnings. V8 build system is configured to treat warnings as errors. To disable this behavior, specify `treat_warnings_as_errors=false` in GN configuration line
* The libraries in the toolchain might be older and not support C++14. To fallback to C++11, specify `use_cxx11=true` in GN configuration line

## Cross-compiling for using Mips.com GCC toolchain

### Set-up the toolchain

Official toolchains are those that can be downloaded from mips.com. To download, visit here: https://codescape.mips.com/components/toolchain/2017.10-07/index.html

These toolchain come in two flavors: MTI for releases R2-R5 and IMG for release R6. These toolchains contain both the compiler and all the libraries that are needed to run V8.

Download the toolchain for your architecture and unpack it. You will need to use Linux toolchain, not bare metal toolchains. The tools in the toolchain have different prefixes from those that V8 expects, so you will need to create symbolic links. Execute following list of command in the directory containing tools of the toolchain:

For IMG toolchain

```
ln -s  mips-img-linux-gnu-gcc mipsel-linux-gnu-gcc
ln -s  mips-img-linux-gnu-g++ mipsel-linux-gnu-g++
ln -s  mips-img-linux-gnu-ar mipsel-linux-gnu-ar
ln -s  mips-img-linux-gnu-readelf mipsel-linux-gnu-readelf
ln -s  mips-img-linux-gnu-nm mipsel-linux-gnu-nm
ln -s  mips-img-linux-gnu-ld mipsel-linux-gnu-ld

ln -s  mips-img-linux-gnu-gcc mips-linux-gnu-gcc
ln -s  mips-img-linux-gnu-g++ mips-linux-gnu-g++
ln -s  mips-img-linux-gnu-ar mips-linux-gnu-ar
ln -s  mips-img-linux-gnu-readelf mips-linux-gnu-readelf
ln -s  mips-img-linux-gnu-nm mips-linux-gnu-nm
ln -s  mips-img-linux-gnu-ld mips-linux-gnu-ld

ln -s  mips-img-linux-gnu-gcc mips64el-linux-gnuabi64-gcc
ln -s  mips-img-linux-gnu-g++ mips64el-linux-gnuabi64-g++
ln -s  mips-img-linux-gnu-ar mips64el-linux-gnuabi64-ar
ln -s  mips-img-linux-gnu-readelf mips64el-linux-gnuabi64-readelf
ln -s  mips-img-linux-gnu-nm mips64el-linux-gnuabi64-nm
ln -s  mips-img-linux-gnu-ld mips64el-linux-gnuabi64-ld

ln -s  mips-img-linux-gnu-gcc mips64-linux-gnuabi64-gcc
ln -s  mips-img-linux-gnu-g++ mips64-linux-gnuabi64-g++
ln -s  mips-img-linux-gnu-ar mips64-linux-gnuabi64-ar
ln -s  mips-img-linux-gnu-readelf mips64-linux-gnuabi64-readelf
ln -s  mips-img-linux-gnu-nm mips64-linux-gnuabi64-nm
ln -s  mips-img-linux-gnu-ld mips64-linux-gnuabi64-ld
```

For MTI toolchain:


```ln -s  mips-mti-linux-gnu-gcc mipsel-linux-gnu-gcc
ln -s  mips-mti-linux-gnu-g++ mipsel-linux-gnu-g++
ln -s  mips-mti-linux-gnu-ar mipsel-linux-gnu-ar
ln -s  mips-mti-linux-gnu-readelf mipsel-linux-gnu-readelf
ln -s  mips-mti-linux-gnu-nm mipsel-linux-gnu-nm
ln -s  mips-mti-linux-gnu-ld mipsel-linux-gnu-ld

ln -s  mips-mti-linux-gnu-gcc mips-linux-gnu-gcc
ln -s  mips-mti-linux-gnu-g++ mips-linux-gnu-g++
ln -s  mips-mti-linux-gnu-ar mips-linux-gnu-ar
ln -s  mips-mti-linux-gnu-readelf mips-linux-gnu-readelf
ln -s  mips-mti-linux-gnu-nm mips-linux-gnu-nm
ln -s  mips-mti-linux-gnu-ld mips-linux-gnu-ld

ln -s  mips-mti-linux-gnu-gcc mips64el-linux-gnuabi64-gcc
ln -s  mips-mti-linux-gnu-g++ mips64el-linux-gnuabi64-g++
ln -s  mips-mti-linux-gnu-ar mips64el-linux-gnuabi64-ar
ln -s  mips-mti-linux-gnu-readelf mips64el-linux-gnuabi64-readelf
ln -s  mips-mti-linux-gnu-nm mips64el-linux-gnuabi64-nm
ln -s  mips-mti-linux-gnu-ld mips64el-linux-gnuabi64-ld

ln -s  mips-mti-linux-gnu-gcc mips64-linux-gnuabi64-gcc
ln -s  mips-mti-linux-gnu-g++ mips64-linux-gnuabi64-g++
ln -s  mips-mti-linux-gnu-ar mips64-linux-gnuabi64-ar
ln -s  mips-mti-linux-gnu-readelf mips64-linux-gnuabi64-readelf
ln -s  mips-mti-linux-gnu-nm mips64-linux-gnuabi64-nm
ln -s  mips-mti-linux-gnu-ld mips64-linux-gnuabi64-ld
```

### Compile using Mips.com toolchain

After you've setup the toolchain, you need to configure
Here are the list of GN configuration options that must be set:

* `is_debug=true` or `is_debug=false`
* `target_cpu=` can be `"mips"`, `"mipsel"`, `"mips64el"` or `"mips64"`
* `mips_arch_variant=` can be `"r1"`, `"r2¨` or `"r6"`
* `is_clang=false` use GCC, not CLANG
* `target_os="linux"`
* `use_sysroot=false`, we want to use libraries from the toolchain

Here is the list of optional GN configuration flags that may be used
* `use_cxx11=true`, if you are using an older version of libraries that do not support C++14, you will get some random linking errors. You can force C++11 compliant compilation using this flag
* `treat_warnings_as_errors=false`, some toolchains can give off different warnings. Normally warnings are treated as errors and the compilation will stop. This will disable this kind of behavior
* `v8_use_snapshot=false`, disable snapshots. Normally snapshots means faster V8. Unfortunately you cannot compile for BE with enabled snapshots, in order to enable snapshots on BE you need to follow instructions [[Building v8 for BE with QEMU]].

### Putting it all together

In order to compile, first you need available your toolchain in your path:

`export PATH=$PATH:/home/ivica/tools/codescape-2016.05-3-mips-img-linux-gnu/2016.05-03/bin`

Next you need to configure V8 for the desired target options. Here are some examples of configuration lines used to configure different versions of V8 for MIPS:

`gn gen out.gn/mipselr6_gcc --args='is_debug=true target_cpu="mips64el"  mips_arch_variant="r6" is_clang=false target_os="linux" use_sysroot=false treat_warnings_as_errors=false'`

`gn gen out.gn/mipsr6_gcc --args='is_debug=true target_cpu="mips" v8_target_cpu="mips" mips_arch_variant="r6" is_clang=false target_os="linux" use_sysroot=false treat_warnings_as_errors=false use_cxx11=true'`

And lastly, you need to start to compilation

`ninja -C /path/to/gn/configuration -j8`


## Cross-compiling for a mips32 target

To cross-compile, you must have an appropriate toolchain. We suggest using gcc 4.9, specifically, Codescape SDK 2015.01-7:

    wget http://codescape-mips-sdk.imgtec.com/components/toolchain/2015.01-7/Codescape.GNU.Tools.Package.2015.01-7.for.MIPS.MTI.Linux.CentOS-5.x86_64.tar.gz
    tar xf Codescape.GNU.Tools.Package.2015.01-7.for.MIPS.MTI.Linux.CentOS-5.x86_64.tar.gz

This will be expanded to the directory `mips-mti-linux-gnu/015.01-7`,

Note that the MIPS-MTI toolchains support mips revision 5<sup>[1](#fn1)</sup>  and below. V8 defaults to revision 2 (e.g., mips32r2 or mips64r2)<sup>[2](#fn2)</sup>. (For r6 support refer to [Arch Variants](#Architecture Variants))


Set up the variables `CC`, `CXX`, `AR`, `RANLIB`, and `LINK` to use MIPS target toolchain. 

In addition, MIPS builds have two new variables: `LD_R_PATH` and `LDSO_PATH`, which require some explanation:

We use relatively new version of GCC (4.9, 5.1, etc.), and often run on target boards with older versions of Debian Linux installed. This leads to glibc and libstdc++ version mismatch between the v8 build and the target board OS. Furthermore, it is common to have a generic mips32 userland rootfs installed, even on mips64 hardware. 

Our solution is to fully specify the paths to the libraries, and to the dynamic loader that will be used. These paths _must exist_ on the target board at this location (they do _not_ have to be on the build system at this path.) We find it is often easy to NFS mount the toolchains on the target board, but it is fine to copy the necessary libs & binaries over to the target board at any path<sup>[3](#fn3)</sup> .

Here is environment setup you can source to your shell for mips32r2 and the above toolchain:

    export TCPATH=/path/to/mips-mti-linux-gnu/2015.01-7
    export PREFIX=${TCPATH}/bin/mips-mti-linux-gnu-
    export CC=${PREFIX}gcc
    export CXX=${PREFIX}g++
    export AR=${PREFIX}ar
    export RANLIB=${PREFIX}ranlib
    export LINK=$CXX
    # extras for convenience.
    export OBJD=${PREFIX}objdump
    export GDB=${PREFIX}gdb
    export RDE=${PREFIX}readelf
    # Special env flags for mips32 toolchain ldso and ld-library-path
    export LDSO_PATH=${TCPATH}/sysroot/el/usr/lib/ld-2.20.so
    export LD_R_PATH=${TCPATH}/sysroot/el/usr/lib:${TCPATH}/mips-mti-linux-gnu/lib/el

You must *not* set the variable for `LD` as this confuses GYP for linking (as above, we are calling the linker via g++).

To cross compile for a MIPS target, use command, in v8 root directory:

    `make mipsel.release -jN`

where _N_ is the number of parallel jobs. 
 
The build system will cross-compile based on exported `CC`, `CXX`, etc., variables. If you these are not set, and you are building on a ia32 or x64 linux machine, you will get a simulator build as described in [[Simulator build]].

The build output is in the dir `./out/mipsel.release/`, you will find the executable `d8` javascript shell there, the `cctest` executable, and several others.

Note that the external files for the startup image are there too: `snapshot_blob.bin` and `natives_blob.bin`. Please refer to [[Simulator build]](#Snapshots)

Note that `mipsel.optdebug` and `mipsel.debug` are also useful build targets.


## Cross-compiling for a mips64 target

The same toolchain may be used as in the mips32 case above.

The only needed change in environment are to point to the mips64 sysroot and other library paths:

    export LDSO_PATH=${TCPATH}/sysroot/mips64r2/64/el/usr/lib/ld-2.20.so
    export LD_R_PATH=${TCPATH}/sysroot/mips64r2/64/el/usr/lib:${TCPATH}/mips-mti-linux-gnu/lib/mips64r2/64/el

Then compile with this command:

    `make mips64el.release -jN`

The build output is in the dir `./out/mips64el.release/` dir. 


## Architecture variants

By default, MIPS V8 builds for mips32r2 targets. However, v8 also supports `mips32r1`<sup>[2](#fn2)</sup>  and the new `r6` architecture for both `mips32r6` and `mips64r6`.
To build with r6 you do need an updated toolchain, the MIPS-IMG toolchain:

    wget http://codescape-mips-sdk.imgtec.com/components/toolchain/2015.01-7/Codescape.GNU.Tools.Package.2015.01-7.for.MIPS.IMG.Linux.CentOS-5.x86_64.tar.gz
    tar xf Codescape.GNU.Tools.Package.2015.01-7.for.MIPS.IMG.Linux.CentOS-5.x86_64.tar.gz

This will be expanded to the directory `mips-img-linux-gnu/2015.01-7`

Then update your vars, for mips32r6:

    export TCPATH=path/to/mips-img-linux-gnu/2015.01-7
    export PREFIX=${TCPATH}/bin/mips-img-linux-gnu-
    export CC=${PREFIX}gcc
    export CXX=${PREFIX}g++
    export AR=${PREFIX}ar
    export RANLIB=${PREFIX}ranlib
    export LINK=$CXX
    # extras for convenience.
    export OBJD=${PREFIX}objdump
    export GDB=${PREFIX}gdb
    export RDE=${PREFIX}readelf
    # Special env flags for mips32r6 toolchain ldso and ld-library-path
    export LDSO_PATH=${TCPATH}/sysroot/el/usr/lib/ld-2.20.so
    export LD_R_PATH=${TCPATH}/sysroot/el/usr/lib:${TCPATH}/mips-img-linux-gnu/lib/el

or for mips64r6 modify the last two:

    export LDSO_PATH=${TCPATH}/sysroot/mips64r6/64/el/usr/lib/ld-2.20.so
    export LD_R_PATH=${TCPATH}/sysroot/mips64r6/64/el/usr/lib:${TCPATH}/mips-img-linux-gnu/lib/mips64r6/64/el

Before running the 'make' command export:

    export GYPFLAGS=-Dmips_arch_variant=r6

Then do either:

    `make mipsel.release -jN` or `make mips64el.release -jN`


## Building without snapshot

The snapshot feature is used by default. To build v8 without snapshot pass parameter "snapshot=off" in make command. For example:

    `make mipsel.release snapshot=off -jN`

More detail in [Simulator build](#Snapshots).


## Softfloat support (was deprecated with version 3.17).

V8 now requires a hardware floating point unit (FPU) in the CPU. If your hardware does not have one, then you must have FP emulation in your kernel. (All modern MIPS kernels have this support). Note that this will make each FP instruction trap to the kernel, and will therefore make FP intensive code quite slow. This will significantly slow some of the Octane benchmarks, for example. But lots of JS code uses little or no FP, and so many benchmarks and a lot of real-world JS code is unaffected by this.


### GYP

GYP is an abstract build system originally created to generate native IDE project files (Visual Studio, Xcode) for building Chromium. It translates its own configuration build files to files of known build systems, such as make, etc. Running gyp is analogous to the ./configure step seen in most other software.

We have build options, such as architecture variants that are controlled with GYP flags. These have defaults, but you will need to set GYPFLAGS before building for certain options. (Some are described above.)

GYP is one of the internal dependencies of V8, and is automatically checked out when you follow the steps in [[Get the code]], there is nothing extra that you need to install.

Also note that Google is developing a new build system for Chromium called GN. These two build systems coexist for now, but it is expected that GYP may be deprecated someday.


### TODOs

+ Add the patch for fully static builds - or better yet, upstream it!

------

<a name="fn1">1</a>: For V8, the important MIPS arch revisions are r1, r2, r6. Revisions r3, r4 (skipped), and r5 did not provide features in the general purpose part of the CPU that are useful for V8, so we do not support those revisions. However, mips r5 adds support for a SIMD unit, called MSA. I suspect that when SIMD support is fully added to V8, there will be MIPS support for r5 in addition to the others.

<a name="fn2">2</a>:  v8 also supports mips32r1, to support Broadcom devices. You can compile with GYPFLAGS="-Dmips_arch_variant=r1". However the Codescape toolchain linked above does not have support for mips32r1 libraries. You will have to find an appropriate toolchain.

<a name="fn3">3</a>: On a mips64 board with only a mips32 userland, I found it quite useful to put the necessary libs in /lib64 and /usr/lib64 on the particular target board, and set `LD_R_PATH` and `LDSO_PATH` appropriately.


