# Requirements

-   [Codescape SDK 2015.01-7 MTI Linux tool chain](http://codescape-mips-sdk.imgtec.com/components/toolchain/2015.01-7/Codescape.GNU.Tools.Package.2015.01-7.for.MIPS.MTI.Linux.CentOS-5.x86_64.tar.gz)
-   [Codescape SDK 2015.01-7 IMG Linux tool chain](http://codescape-mips-sdk.imgtec.com/components/toolchain/2015.01-7/Codescape.GNU.Tools.Package.2015.01-7.for.MIPS.IMG.Linux.CentOS-5.x86_64.tar.gz)
-   Google depot tools
    
        git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git

# Fetch v8 source code

1.  Make sure the depot tools is on your path
    
        export PATH="$PATH:/path/to/depot_tools/directory"
2.  Checkout V8 using the `fetch` command from Depot Tools
    
        fetch v8

# Steps to cross compile V8 with Clang and Debian Wheezy Sysroot

v8 comes with builtin installation of CLANG, Gold linker and debian wheezy sysroot.
These tools are enough to cross compile v8 for MIPS32R1 little-endian and MIPS32R2 little-endian without support from Codescape SDK.
Please see next chapter on how to compile for other MIPS architectures.

1. Export following variable to determine the architecture being built for:
   
   - for MIPS32R1:
        
            export ARCH_VAR=r1

   - for MIPS32R2:
        
            export ARCH_VAR=r2

2.  Export other variables to determine the location of CLANG compiler, linker etc.
        
        export ARCH=mipsel
        export CLANG_BASE=$PWD/v8/third_party/llvm-build
        export CLANG_BINDIR=$CLANG_BASE/Release+Asserts/bin
        export CLANG_ARGS="--target=$ARCH-linux-gnu"
        export CLANG=$CLANG_BINDIR/clang
        export CLANGXX=$CLANG_BINDIR/clang++
        export CC="$CLANG $CLANG_ARGS"
        export CXX="$CLANGXX $CLANG_ARGS"
        export CPP="$CLANG $CLANG_ARGS -E"
        export LINK="$CLANGXX $CLANG_ARGS"
        export CC_host="$CLANG"
        export CXX_host="$CLANGXX"
        export CPP_host="$CLANG -E"
        export LINK_host="$CLANGXX"
        export GYP_DEFINES="clang=1 target_arch=$ARCH v8_target_arch=$ARCH mips_arch_variant=$ARCH_VAR"

3.  Set the dynamic linker and rpath so that the `d8` binary can
    find the libraries and dynamic linker from the Debian wheezy
    sysroot.  **Note** that these paths need to be on both the
    MIPS board where you're running the `d8` binary.
    
    Here is how the dynamic linker and rpath are set for the
    architectures:

        export LD_R_PATH="$PWD/v8/build/linux/debian_wheezy_mips-sysroot/lib/mipsel-linux-gnu:$PWD/v8/build/linux/debian_wheezy_mips-sysroot/usr/lib/mipsel-linux-gnu"
        export LDSO_PATH="$PWD/v8/build/linux/debian_wheezy_mips-sysroot/lib/mipsel-linux-gnu/ld-2.13.so"

4. Now you should be able to build V8.  Here is how to build it
    for the different architectures.  Add `-j<num>` to the
    `make` command where `<num>` is the number of processors on
    your build machine to speed up the build.  Also, replace the
    ".release" part of the build to ".optdebug" for an optimized
    debug build or ".debug" for a straight debug build:
       
            cd v8
            make -k mips.release

# Steps to cross compile V8 with Clang

1.  Unpack the Codescape SDK 2015.01-7:
    
        tar xzf Codescape.GNU.Tools.Package.2015.01-7.for.MIPS.MTI.Linux.CentOS-5.x86_64.tar.gz
        tar xzf Codescape.GNU.Tools.Package.2015.01-7.for.MIPS.IMG.Linux.CentOS-5.x86_64.tar.gz
    
    Codescape versions 2015.06 and later are **not** compatible
    with current versions of LLVM/Clang including the one that
    comes with V8.
2.  Set the `TC_BASE` variable to the correct Codescape SDK
    path.  If you're building an R6 version of V8, then set the
    variable to:
    
        TC_BASE=$PWD/mips-img-linux-gnu
    
    If you're building an R2 version of V8, then set the
    variable to: 
    
        TC_BASE=$PWD/mips-mti-linux-gnu
    
    Although, Clang can be used to build V8 for MIPS32r1, the
    Codescape tool chain doesn't support this.

3.  Set the `ARCH` variable to the architecture you're building.
    -   MIPS32r2 big endian
        
            ARCH=mips-mti
    -   MIPS32r2 (or MIPS32r1) little endian
        
            ARCH=mipsel-mti
    -   MIPS64r2 little endian
        
            ARCH=mips64el-mti
    -   MIPS32r6 little endian
        
            ARCH=mipsel-img
    -   MIPS64r6 little endian
        
            ARCH=mips64el-img
4.  Set the environment variables to point at the clang compiler:
    
        CLANG_BASE=$PWD/v8/third_party/llvm-build
    
    **Note** that the compiler is in the
    `v8/third_party/llvm-build` that was just downloaded with
    the `fetch v8` command.  This is not a complete LLVM/Clang
    install, but it is sufficient to cross compile V8 for MIPS
    when used with the Codescape SDK.
    
        CLANG_BINDIR=$CLANG_BASE/Release+Asserts/bin
        CLANG_ARGS="--target=$ARCH-linux-gnu -stdlib=libstdc++ --gcc-toolchain=$TC_BASE"
    
    **Note** the `--target` flag needs to have the correct
    architecture and it needs to have `-img` in it when building
    for the R6 instruction set.
    
        CLANG=$CLANG_BINDIR/clang
        CLANGXX=$CLANG_BINDIR/clang++
        export CC="$CLANG $CLANG_ARGS"
        export CXX="$CLANGXX $CLANG_ARGS"
        export CPP="$CLANG $CLANG_ARGS -E"
        export LINK="$CLANGXX $CLANG_ARGS"
        export CC_host="$CLANG"
        export CXX_host="$CLANGXX"
        export CPP_host="$CLANG -E"
        export LINK_host="$CLANGXX"
5.  Set the `GYP_DEFINES` variable for the type of build.  The
    `GYP_DEFINES` variable needs to have `clang=1` in it when
    building with Clang.  When cross compiling, it also needs to
    have `target_arch` and `v8_target_arch` set to the
    architecture being built.  So, for the following
    architectures, here's how it should be set:
    -   MIPS32r2 big endian
        
            export GYP_DEFINES='clang=1 target_arch=mips v8_target_arch=mips use_sysroot=0'
    -   MIPS32r2 little endian
        
            export GYP_DEFINES='clang=1 target_arch=mipsel v8_target_arch=mipsel use_sysroot=0'
    -   MIPS32r1 little endian
        
            export GYP_DEFINES='clang=1 mips_arch_variant=r1 target_arch=mipsel v8_target_arch=mipsel use_sysroot=0'
    -   MIPS64r2 little endian
        
            export GYP_DEFINES='clang=1 target_arch=mips64el v8_target_arch=mips64el use_sysroot=0'
    -   MIPS32r6 little endian
        
            export GYP_DEFINES='clang=1 mips_arch_variant=r6 target_arch=mipsel v8_target_arch=mipsel use_sysroot=0'
    -   MIPS64r6 little endian
        
            export GYP_DEFINES='clang=1 mips_arch_variant=r6 target_arch=mips64el v8_target_arch=mips64el use_sysroot=0'
    
    When building the optimized debug version of V8, add the
    following flags to the `GYP_DEFINES` variable:
    
        export GYP_DEFINES="$GYP_DEFINES v8_enable_slow_dchecks=1 v8_optimized_debug=1"
6.  Set the dynamic linker and rpath so that the `d8` binary can
    find the libraries and dynamic linker from the Codescape
    tool chain.  **Note** that these paths need to be on both the
    MIPS board where you're running the `d8` binary.
    
    Here is how the dynamic linker and rpath are set for the
    architectures:
    
    -   MIPS32r2 big endian
        
            export LD_R_PATH="$TC_BASE/sysroot/usr/lib:$TC_BASE/mips-mti-linux-gnu/lib"
            export LDSO_PATH="$TC_BASE/sysroot/usr/lib/ld-2.20.so"
    -   MIPS32r2 little endian
        
            export LD_R_PATH="$TC_BASE/sysroot/el/usr/lib:$TC_BASE/mips-mti-linux-gnu/lib/el"
            export LDSO_PATH="$TC_BASE/sysroot/el/usr/lib/ld-2.20.so"
    -   MIPS64r2 little endian
        
            export LD_R_PATH="$TC_BASE/sysroot/mips64r2/64/el/usr/lib:$TC_BASE/mips-mti-linux-gnu/lib/mips64r2/64/el"
            export LDSO_PATH="$TC_BASE/sysroot/mips64r2/64/el/usr/lib/ld-2.20.so"
    -   MIPS32r6 little endian
        
            export LD_R_PATH="$TC_BASE/sysroot/el/usr/lib:$TC_BASE/mips-img-linux-gnu/lib/el"
            export LDSO_PATH="$TC_BASE/sysroot/el/usr/lib/ld-2.20.so"
    -   MIPS64r6 little endian
        
            export LD_R_PATH="$TC_BASE/sysroot/mips64r6/64/el/usr/lib:$TC_BASE/mips-img-linux-gnu/lib/mips64r6/64/el"
            export LDSO_PATH="$TC_BASE/sysroot/mips64r6/64/el/usr/lib/ld-2.20.so"
    
    **note** that MIPS32r1 is not supported by the Codescape tool
    chain.
    
    A simple way to make the libraries available to the MIPS
    board is to NFS export the current directory, make it on the
    MIPS board, and mount the directory on the X86 machine's
    directory on the MIPS board.
    
    On the build machine, export the current directory by
    editing the `/etc/exports` file and adding `$PWD` there with
    the correct permissions.  Then, on the MIPS board, run
    `mkdir -p $PWD` (where `$PWD` is the directory from the
    build machine) and `mount -t nfs <build_machine>:$PWD $PWD`.
7. Now you should be able to build V8.  Here is how to build it
    for the different architectures.  Add `-j<num>` to the
    `make` command where `<num>` is the number of processors on
    your build machine to speed up the build.  Also, replace the
    ".relese" part of the build to ".optdebug" for an optimized
    debug build or ".debug" for a straight debug build:
    -   MIPS32r2 big endian
        
            cd v8
            make -k mips.release
    -   MIPS32r1, MIPS32r2 and MIPS32r6 little endian
        
            cd v8
            make -k mipsel.release
    -   MIPS64r2 and MIPS64r6 little endian
        
            cd v8
            make -k mips64el.release

# Confirming the build results

If the compile ran successfully, you'll end up with a `d8`
binary in the `out/mips*.release` directory.  The directory
name should match the `make` command option in the last step
above.

## Confirm the binary is a MIPS binary

Use the `readelf` command that is part of the Codescape tool
chain to confirm that you built the correct binary.  The
following shows the output when run on a MIPS64r6 little
endian `d8` binary:

    $ $TC_BASE/bin/mips-img-linux-gnu-readelf -h out/mips64el.release/d8
    ELF Header:
      Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
      Class:                             ELF64
      Data:                              2's complement, little endian
      Version:                           1 (current)
      OS/ABI:                            UNIX - System V
      ABI Version:                       0
      Type:                              EXEC (Executable file)
      Machine:                           MIPS R3000
      Version:                           0x1
      Entry point address:               0x120187100
      Start of program headers:          64 (bytes into file)
      Start of section headers:          25982632 (bytes into file)
      Flags:                             0xa0000407, noreorder, pic, cpic, nan2008, mips64r6
      Size of this header:               64 (bytes)
      Size of program headers:           56 (bytes)
      Number of program headers:         12
      Size of section headers:           64 (bytes)
      Number of section headers:         44
      Section header string table index: 41

Look at the "Class:" line to see if it's a 32 bit or 64 bit
binary.  Look at the "Data:" line to see if it is a big or
little endian binary.  Look at the "Machine:" line to confirm
that it's a MIPS binary.  And, look at the "Flags:" line to
see if it's the R1, R2 or R6 instruction set.  MIPS32r1 will
just have "mips" here.  The R6 instruction set will have both
"mips32r6" and "mips64r6" here.

## Confirm the binary has the right rpath

Use `readelf` to confirm that you have the correct rpath set:

    $ $TC_BASE/bin/mips-img-linux-gnu-readelf -d out/mips64el.release/d8
    
    Dynamic section at offset 0x54b0 contains 35 entries:
      Tag        Type                         Name/Value
     0x0000000000000001 (NEEDED)             Shared library: [libdl.so.2]
     0x0000000000000001 (NEEDED)             Shared library: [librt.so.1]
     0x0000000000000001 (NEEDED)             Shared library: [libstdc++.so.6]
     0x0000000000000001 (NEEDED)             Shared library: [libm.so.6]
     0x0000000000000001 (NEEDED)             Shared library: [libgcc_s.so.1]
     0x0000000000000001 (NEEDED)             Shared library: [libpthread.so.0]
     0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
     0x000000000000000f (RPATH)              Library rpath: [/export/tmp/bkirby/v8-cross-compile-with-clang/document-process/mips-img-linux-gnu/sysroot/mips64r6/64/el/usr/lib:/export/tmp/bkirby/v8-cross-compile-with-clang/document-process/mips-img-linux-gnu/mips-img-linux-gnu/lib/mips64r6/64/el]
     0x000000000000000c (INIT)               0x120186f58
     0x000000000000000d (FINI)               0x120a0fdd0
     0x0000000000000019 (INIT_ARRAY)         0x1214defd0
     0x000000000000001b (INIT_ARRAYSZ)       8 (bytes)
     0x0000000000000004 (HASH)               0x120005730
     0x0000000000000005 (STRTAB)             0x1200621a8
     0x0000000000000006 (SYMTAB)             0x1200198f0
     0x000000000000000a (STRSZ)              840335 (bytes)
     0x000000000000000b (SYMENT)             24 (bytes)
     0x0000000070000016 (MIPS_RLD_MAP)       0x1214e3bf0
     0x0000000000000015 (DEBUG)              0x0
     0x0000000000000016 (TEXTREL)            0x0
     0x0000000000000003 (PLTGOT)             0x1215ac1e0
     0x0000000000000011 (REL)                0x120135658
     0x0000000000000012 (RELSZ)              15760 (bytes)
     0x0000000000000013 (RELENT)             16 (bytes)
     0x0000000070000001 (MIPS_RLD_VERSION)   1
     0x0000000070000005 (MIPS_FLAGS)         NOTPOT
     0x0000000070000006 (MIPS_BASE_ADDRESS)  0x120000000
     0x000000007000000a (MIPS_LOCAL_GOTNO)   8043
     0x0000000070000011 (MIPS_SYMTABNO)      12381
     0x0000000070000012 (MIPS_UNREFEXTNO)    41
     0x0000000070000013 (MIPS_GOTSYM)        0x2f59
     0x000000006ffffffe (VERNEED)            0x1201354f8
     0x000000006fffffff (VERNEEDNUM)         6
     0x000000006ffffff0 (VERSYM)             0x12012f438
     0x0000000000000000 (NULL)               0x0

Look at the "Library rpath:" line and confirm that the paths
match ones that have the correct libraries for your binary in
them.  Also make sure these paths exist on the MIPS board when
you run the binary. 

## Confirm the binary has the right dynamic linker

Use `readelf` to confirm that the dynamic linker has the
correct path:

    $ $TC_BASE/bin/mips-img-linux-gnu-readelf -l out/mips64el.release/d8
    
    Elf file type is EXEC (Executable file)
    Entry point 0x120187100
    There are 12 program headers, starting at offset 64
    
    Program Headers:
      Type           Offset             VirtAddr           PhysAddr
                     FileSiz            MemSiz              Flags  Align
      PHDR           0x0000000000000040 0x0000000120000040 0x0000000120000040
                     0x00000000000002a0 0x00000000000002a0  R E    8
      INTERP         0x00000000014ce750 0x00000001214ce750 0x00000001214ce750
                     0x000000000000007d 0x000000000000007d  R      1
          [Requesting program interpreter: /export/tmp/bkirby/v8-cross-compile-with-clang/document-process/mips-img-linux-gnu/sysroot/mips64r6/64/el/usr/lib/ld-2.20.so]
      ABIFLAGS       0x00000000000002e0 0x00000001200002e0 0x00000001200002e0
                     0x0000000000000018 0x0000000000000018  R      8
      REGINFO        0x00000000014ce7d0 0x00000001214ce7d0 0x00000001214ce7d0
                     0x0000000000000018 0x0000000000000018  R      4
      LOAD           0x0000000000000000 0x0000000120000000 0x0000000120000000
                     0x00000000014ce80c 0x00000000014ce80c  R E    10000
      LOAD           0x00000000014cefd0 0x00000001214defd0 0x00000001214defd0
                     0x00000000000e8b58 0x00000000000fb670  RW     10000
      DYNAMIC        0x00000000000054b0 0x00000001200054b0 0x00000001200054b0
                     0x0000000000000280 0x0000000000000280  R      8
      NOTE           0x0000000000005488 0x0000000120005488 0x0000000120005488
                     0x0000000000000024 0x0000000000000024  R      4
      NOTE           0x00000000014ce7ec 0x00000001214ce7ec 0x00000001214ce7ec
                     0x0000000000000020 0x0000000000000020  R      4
      GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000
                     0x0000000000000000 0x0000000000000000  RWE    10
      GNU_RELRO      0x00000000014cefd0 0x00000001214defd0 0x00000001214defd0
                     0x0000000000000030 0x0000000000000030  R      1
      NULL           0x0000000000000000 0x0000000000000000 0x0000000000000000
                     0x0000000000000000 0x0000000000000000         8
    
     Section to Segment mapping:
      Segment Sections...
       00
       01     .interp
       02     .MIPS.abiflags
       03     .reginfo
       04     .MIPS.abiflags .MIPS.options .note.gnu.build-id .dynamic .hash .dynsym .dynstr .gnu.version .gnu.version_r .rel.dyn .init .text .MIPS.stubs .fini .rodata .interp .reginfo .eh_frame .note.ABI-tag
       05     .init_array .ctors .dtors .jcr .data .rld_map .pdr .got .sdata .bss
       06     .dynamic
       07     .note.gnu.build-id
       08     .note.ABI-tag
       09
       10     .init_array .ctors .dtors .jcr
       11

Look at the "Requesting program interpreter:" line and verify
that this is a path to a dynamic linker that will work for
your binary.  Again this path needs to exist on the MIPS board
in order for the binary to run correctly.