Official [GYP's wiki](http://code.google.com/p/gyp/w/list).

# Introduction
GYP is abstract build system, it was originally created to generate native IDE project files (Visual Studio, Xcode) for building Chromium. It translates it's own configuration build files to files of known build systems, such as make, scons, etc. Running gyp is analogous to the ./configure step seen in most other software. 

# Getting the GYP
Get GYP: 

`svn co http://gyp.googlecode.com/svn/trunk build/gyp`

(see also build/README.txt, especially for additional instructions for Windows)

# Building for simulator
On linux, first step is to run python script, located in build directory in our v8m-rb repo.

`python build/gyp_v8`

Updating projects from gyp files...

Command above will generate make files for all targets specified in gyp configuration files.

GYP configuration file for MIPS simulator is build/mipsu.gypi. To build v8 for simulator using generated make file, use command, in v8 root directory:

`make -f Makefile-mipsu`

Default mode is DEBUG, to build v8 for RELEASE mode, append '_BUILDTYPE=Release_':

`make -f Makefile-mipsu BUILDTYPE=Release`

# Cross-compiling for a MIPS target
Set up the variables `CC`, `CXX`, `AR`, `LD` and `RANLIB`, to use MIPS target toolchain.
To cross compile for a MIPS target, use command, in v8 root directory:

`make -f Makefile-mips`

Previous command implies existence of `mips.gypi` include file in build directory, on the basis of which is generated `Makefile-mips` for cross-compiling.

# TODO
Next steps:

* implement generating Makefile, functioning as a wrapper, for the gyp build. After implementation we should be able to compile with just one command line:

`make <target> -j<X>`, where <X> is the number of parallel jobs, and <target> is one of `mips`, `mips.debug`.






