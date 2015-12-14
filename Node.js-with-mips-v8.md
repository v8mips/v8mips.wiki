(Note: this Wiki page is incomplete, its content will possibly be updated)

Node.js can run on MIPS platforms with a MIPS v8 Javascript Engine. Currently there isn't an official MIPS build for Node.js yet, you have to download the source code and compile it.

## Download Node.js source code from GitHub:

Download directly from their server, long term support (LTS) V4.2.1:

    wget https://nodejs.org/dist/v4.2.1/node-v4.2.1.tar.gz

Or get the latest source code:

    git clone https://github.com/nodejs/node.git
    checkout the release tag:
    cd nodejs; git checkout v4.2.1

You could always check their blog for the latest code releases:

[https://nodejs.org/en/blog/](https://nodejs.org/en/blog/)


## Building Node.js with MIPS simulator support
If you, say, want to use MIPS simulator in Node.js on x86 systems, you can build Node.js in the following way:

Firstly, build V8 for MIPS simulator mode in shared library mode by adding the following option to whatever the existing options you have:

    library=shared

This will generate libv8.so file (libv8.dylib for OS X).

Secondly, build Node.js on x86 system using v8 shared library by specifying the following configure options:

    ./configure
    --shared-v8 --shared-v8-includes=/path/to/v8/include \
    --shared-v8-libpath=/path/to/libv8/file \
    --shared-v8-libname=v8
    make
    sudo make install

## Compile natively:
To Compile Node.js on a MIPS Linux is just like compiling on other platforms.

The first step is to install dependent packages (assuming working on a delian-based system such as Ubuntu):

    sudo apt-get install build-essential openssl libssl-dev pkg-config

Configure and compile:

    ./configure
    make -j
    sudo make install

(Note: Node.js v4.x is not compiling for MIPS yet, patches pending. This Wiki page will be updated when it is working. Do not bother to try.)

## Cross compiling:
It is also possible to cross compile Node.js for MIPS on a X86 system. 