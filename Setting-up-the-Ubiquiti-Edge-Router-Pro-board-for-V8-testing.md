<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#sec-1">1. Prerequisite tools</a></li>
<li><a href="#sec-2">2. Building the Linux kernel</a></li>
<li><a href="#sec-3">3. Setup a bootable USB key</a></li>
<li><a href="#sec-4">4. Boot the Edge Router Pro into Linux</a></li>
<li><a href="#sec-5">5. Install packages for V8 testing</a></li>
</ul>
</div>
</div>
# Prerequisite tools

-   Download and install the [Mentor](https://sourcery.mentor.com/GNUToolchain/subscription3130?lite=MIPS) version 2012.09-99 lite
    release of the GCC MIPS cross compiler tool chain, version 4.7.2. Here is a direct link: [mips-2012.09-99-mips-linux-gnu-i686-pc-linux-gnu.tar.bz2](https://sourcery.mentor.com/GNUToolchain/package11081/public/mips-linux-gnu/mips-2012.09-99-mips-linux-gnu-i686-pc-linux-gnu.tar.bz2)

    * This toolchain can also be used to build the MIPS executable image of v8 on the build host.

-   Download the `GPL.ER-e200` file from [Ubiquiti](http://www.ubnt.com/download#EdgeRouter:Pro).  **Note**: this
    was tested with version 1.4.1,
    `GPL.ER-e200.v1.4.1.4648311.tbz2`.

-   Download the [root file system](http://luxion.jp/dists/erlite3-rootfs-20131013a.tar.gz) from the Running Debian on
    ERLite-3 [page](http://luxion.jp/2013/10/running-debian-on-erlite-3/).

-   Copy the [kernel config file](https://github.com/paul99/v8m-rb/wiki/Edge-Router-Pro-kernel-config) into a text file

# Building the Linux kernel

In order for the kernel to be built for the Cavium Octeon
chip, it needs to be cross compiled and some patches
applied.  The cross compiling can be done using the Mentor
cross compiler tool chain.  There's a known problem
compiling the kernel with the latest lite version of the
Mentor compiler which is why we're using the 2012.09-99
version.  The main stream kernel needs to be patched with
some files from Cavium and the `saa` instruction needs to be
turned off.  Here's the process to get a working kernel:

1.  The kernel sources and Cavium files are in the
    `GPL.ER-e200` file.  Unpacking the `GPL.ER-e200` file
    creates a `source` directory with lots of source tar
    files:
    
        tar xjvf ./GPL.ER-e200.v1.4.1.4648311.tbz2

2.  The kernel source is one of the tar files in the `source`
    directory.  Unpack the `source/kernel*.tgz` file to get a
    `kernel` directory.  **Note** the one that came with the
    version 1.4.1 of the `GPL.ER-e200` tools was called
    `source/kernel_4626416-g026bd22.tgz`
    
        tar xzf source/kernel_4626416-g026bd22.tgz

3.  The Cavium files to be added to the kernel are also in
    the `source` directory.  Unpack the
    `source/cavm-executive_*.tgz` file to get an `executive`
    directory.  **Note** the one that came with version 1.4.1
    of the `GPL.ER-e200` tools was called
    `source/cavm-executive_4626416-gd158c72.tgz`.
    
        tar xzf source/cavm-executive_4626416-gd158c72.tgz

4.  The kernel source has symbolic links back to the Cavium
    files, but it assumes they were unpacked in the root
    directory (/).  The following script fixes all the links
    in the kernel source pointing to the files in the
    cavm-executive tar:
    
        find kernel -type l -lname '*/executive/*' -printf '%d %h %f\n' | while read depth dir fn
        do
            while [ $depth -gt 0 ]; do 
                ln="${ln}../"
                depth=$((depth-1))
            done
            rm ${dir}/${fn}
            ln -s ${ln}executive/$fn ${dir}/$fn
            ln=""
        done

5.  The kernel sources from Ubiquiti come with a kernel
    `.config` file.  The kernel won't build unless this is
    removed.
    
        rm kernel/.config

6.  Tell the kernel not to build with the `saa` instruction
    by editing the
    `kernel/arch/mips/include/asm/mach-cavium-octeon/cpu-feature-overrides.h`
    file.  Find the `cpu_has_saa` option and turn it off.
    Here's the patch:
    
        --- kernel/arch/mips/include/asm/mach-cavium-octeon/cpu-feature-overrides.h-orig       2013-12-06 17:18:46.000000000 -0800
        +++ kernel/arch/mips/include/asm/mach-cavium-octeon/cpu-feature-overrides.h    2014-04-09 10:49:39.013261353 -0700
        @@ -47,7 +47,7 @@
         #define cpu_has_64bits         1
         #define cpu_has_octeon_cache   1
         #ifdef CONFIG_CAVIUM_OCTEON2
        -#define cpu_has_saa            1
        +#define cpu_has_saa            0
         #define cpu_has_octeon2_isa    1
         #else
         #define cpu_has_saa            0

7.  Create a separate build directory for the kernel build
    and copy the [kernel config file](https://github.com/paul99/v8m-rb/wiki/Edge-Router-Pro-kernel-config) text file into the build
    directory as `.config`
    
        mkdir build
        cd build
        cp ../saved-kernel-config .config

8.  The commands below assume the Mentor tool chain is on
    your path.  Add it now if it isn't there.  **Note** the
    `PATH` variable needs the actual path to the `bin`
    directory where you installed the Mentor tool chain.
    
        export PATH="/path/to/Mentor/tools/bin:$PATH"

9.  Configure the kernel by runing `make menuconfig`,
    reviewing the configuration from the [.config file](https://github.com/paul99/v8m-rb/wiki/Edge-Router-Pro-kernel-config) and
    exiting out of it.
    
        make ARCH=mips CROSS_COMPILE=mips-linux-gnu- O=$PWD -C $(dirname $PWD)/kernel menuconfig

10. Build the kernel setting the jobs count, `-j6`, as appropriate for
    the machine:
    
        make ARCH=mips CROSS_COMPILE=mips-linux-gnu- O=$PWD -C $(dirname $PWD)/kernel -j6 vmlinux.64 modules

11. Install the modules somewhere for easy copying:
    
        make ARCH=mips CROSS_COMPILE=mips-linux-gnu- O=$PWD -C $(dirname $PWD)/kernel -j6 INSTALL_MOD_PATH=$(dirname $PWD)/kernel-modules modules_install

# Setup a bootable USB key

In order to boot to a usable test machine, you'll need to
setup a USB key with the kernel and a root file system.  The
USB key needs to have three partitions.  One is a vFAT
partition with the kernel that U-boot can read.  The next is
a swap partition.  And, the last is the root file system
with the OS on it.

1.  Format a USB key with enough space for the kernel, swap
    and the root file system.  Use `fdisk` to create three
    partitions:
    
    1.  Between 100M and 500M vFAT filesystem for the boot
        directory
    
    2.  A swap partition with 2G
    
    3.  At least 1G ext2 filesystem for the root directory.
        Although, I'd recommend 4G.

2.  The root file system from the Running Debian on ERLite-3
    [page](http://luxion.jp/2013/10/running-debian-on-erlite-3/) is a tar file inside the downloaded tar file.
    Unpack the root file system tar file creating the
    `erlite3-rootfs` directory.
    
        tar xzf erlite3-rootfs-20131013a.tar.gz

3.  Format the vFAT, ext2 and swap patitions.  **Note** verify
    the device names points to the USB key before running
    these commands.
    
        sudo mkdosfs /dev/sdc1
        sudo mke2fs /dev/sdc3
        sudo mkswap /dev/sdc2

4.  Mount the partitions
    
        mkdir mnt
        sudo mount /dev/sdc3 mnt
        sudo mkdir mnt/boot
        sudo mount /dev/sdc1 mnt/boot

5.  Copy the previously built kernel onto the first vFAT
    partition
    
        sudo cp build/vmlinux mnt/boot/vmlinux

6.  Copy the root file system on to the third ext2 partition
    
        sudo tar xJpf erlite3-rootfs/erlite3-rootfs.tar.xz -C mnt/.

7.  Copy the kernel modules into the `/lib/modules` directory on the
    third ext2 partition.
    
        sudo mkdir -p mnt/lib/modules
        sudo cp -a kernel-modules/lib/modules/3.4.27-UBNT mnt/lib/modules/.

8.  Setup `/etc/fstab` to setup swap and the filesystms
    
        echo '/dev/sda3 /       ext2    errors=remount-ro 0 1' | sudo tee -a mnt/etc/fstab
        echo '/dev/sda1 /boot   vfat    noauto,defaults   0 0' | sudo tee -a mnt/etc/fstab
        echo '/dev/sda2 none    swap    sw                0 0' | sudo tee -a mnt/etc/fstab

9.  Change the root password to "root" on the Edge Router Pro
    board using the `chpasswd` command to encrypt the
    password.  The `chpasswd` command takes a list of users
    and passwords separated by a colon (:) on standard input.
    If you want a different password than "root" for the root
    user, replace the second "root" with your password.
    Also, if you don't want a password, then just leave the
    `epass` variable empty.
    
        epass=$(echo root:root | chpasswd -S -c SHA512 | sed 's/^root://')
        sudo sed -i.bak -e "/^root:/s_^root:\\*:_root:${epass}:_" mnt/etc/shadow

10. Get the network started with DHCP:
    
        echo 'iface eth3 inet dhcp' | sudo tee -a mnt/etc/network/interfaces
        sudo sed -i.bak 's/^auto lo/auto lo eth3/' mnt/etc/network/interfaces

11. Unmount the USB key
    
        sudo umount mnt/boot
        sudo umount mnt

# Boot the Edge Router Pro into Linux

1.  Plug the USB key you just created into the Edge Router
    Pro and boot the kernel from U-boot.  You should be able
    to get to U-boot through the serial console port.  The
    serial console is 115200 8N1.  Tapping enter once in the
    serial console just as it starts to boot should get you
    to the U-boot prompt.  Here are the U-boot commands to
    manually boot into Linux on the USB key:
    
        usb start
        fatload usb 0:1 $loadaddr vmlinux
        bootoctlinux $loadaddr coremask=0x3 endbootargs mem=0 root=/dev/sda3 rootdelay=15 rw

2.  Optional: Make the Edge Router Pro boot off the USB by
    default.  Reboot back into U-boot.  Then, run these
    U-boot commands:
    
    First, copy the old boot command to another variable in
    case you want to boot the router as it comes from the
    factory.
    
        env set oldbootcmd $(bootcmd)
    
    These commands set and saves the boot command.
    
        env set bootcmd 'usb start; fatload usb 0:1 $loadaddr vmlinux; bootoctlinux $loadaddr coremask=0x3 endbootargs mem=0 root=/dev/sda3 rootdelay=15 rw'
        env save

# Install packages for V8 testing

After booting the Edge Router Pro board, you'll want to
install some packages for V8 testing.  Login as root to the
Edge Router Pro and run:

1.  Setup `apt-get` to allow installing packages.  Edit the
    `/etc/apt/sources.list` file and add the following lines
    to it:
    
        deb http://ftp.de.debian.org/debian wheezy main contrib non-free
        deb-src http://ftp.de.debian.org/debian wheezy main contrib non-free
        deb http://ftp.de.debian.org/debian wheezy-updates main contrib non-free
        deb http://ftp.de.debian.org/debian-security wheezy/updates main contrib non-free

2.  Update the APT database
    
        apt-get update

3.  Install `ntp` and `ntpdate` to get the time set right
    
        apt-get install -y ntp ntpdate

4.  Copy your timezone file into place to get the correct
    time zone:
    
        cp /usr/share/zoneinfo/US/Pacific /etc/localtime

5.  For remote logins install `ssh`
    
        apt-get install -y ssh

6.  For V8 testing install `build-essential`
    
        apt-get install -y build-essential