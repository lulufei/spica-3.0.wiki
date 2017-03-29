Prerequisites

Enough free space to download the sources (about 1 GB)
Working ARM cross toolchain
Getting and compiling the kernel

Clone the repository into local directory, for example by using git directly:

    git clone git://github.com/tom3q/spica-3.0.git

Clone initramfs repository:

    git clone git://github.com/tom3q/initramfs-3.0.git

Change the directory to spica-3.0:

    cd spica-3.0

Create a file named envsetup.sh containing following contents:

    #!/bin/sh
    export ARCH=arm
    export CROSS_COMPILE=your-cross-compilation-toolchain-prefix-here-
    export INITRAMFS_SOURCE_PATH=/path/to/cloned/initramfs-3.0

Set executable bit:

    chmod a+x envsetup.sh

Import envsetup.sh into your shell environment:

    . envsetup.sh

Setup initial configuration (for ICS replace gt_i5700_defconfig with gt_i5700_ics_defconfig):

    make gt_i5700_defconfig

On first compilation a dummy file is needed, to replace wlan module until it actually gets compiled:

    touch ${INITRAMFS_SOURCE_PATH}/lib/modules/bcmdhd.ko

Compile the kernel (replace 5 with your number of CPUs/cores + 1):

    make -j5

Copy resulting bcmdhd.ko module into initramfs directory:

    cp drivers/net/wireless/bcmdhd/bcmdhd.ko ${INITRAMFS_SOURCE_PATH}/lib/modules/

Rebuild the in-kernel initramfs archive (make will rebuild only parts that changed):

    make

You can find the compiled kernel image in

    arch/arm/boot/zImage

Notes

The envsetup.sh script must be imported into shell environment every time you want to work on the kernel in a new shell (e.g. new console tab or window).

Every time the kernel is recompiled, the new bcmdhd (or any other module) must be copied into initramfs and then make called to rebuild the in-kernel initramfs image.

Kernel build system is rather good in finding source/config modifications, so usually running make clean after changes is not needed.

Kernel configuration file (.config) should not be modified manually. Let proper tools (e.g. menuconfig) handle it.

If you don't understand some part of the guide (and can't find an explanation yourself), it means that you probably shouldn't be reading it (and doing the steps).

CPU/bus clocking variants

Spica can run under different clocking configurations to gain better performance, due to better bus utilization (not to confuse with CPU overclocking - CPU is not the bottleneck on Spica). Three variants are available:

    normal - CPU up to 800 MHz, DDR at 266 MHz, AHB bus at 133 MHz, APB bus at 66 MHz, synchronous
    ahb166 - CPU up to 800 MHz, DDR at 333 MHz, AHB bus at 166 MHz, APB bus at 83 MHz, asynchronous
    ahb166sync - CPU up to 667 MHz, DDR at 333 MHz, AHB bus at 166 MHz, APB bus at 83 MHz, synchronous

Synchronous configurations have additional performance gains due to less wait states to synchronize CPU to the bus - it is always synchronized. Since ahb166 and ahb166sync modes use higher frequencies for system buses, and in turn for peripheral devices, not all phones will handle them and stability problems can be observed on those that don't handle the overclocking properly. Don't report bugs when running with ahb166 and ahb166sync modes.

Clock configuration setup

Before compiling the kernel (but after setting all the environmental variables) enter menuconfig

    make menuconfig

Navigate to

    Boot options --->

Select the following option and press enter

     Default kernel command string
     Put one of the following strings in the textbox

     clock_config=ahb166

    or

     clock_config=ahb166sync

to get appropriate clocking variant or remove them to have normal variant. Also make sure that

Kernel command line type 
is set to

(Extend bootloader kernel arguments)
After that, exit menuconfig, saving changes and compile the kernel.