What follows is the original `CompileStep` file from the EVB source code.

`board-support/linux-3.12.10-ti2013.12.0` is now the [fatcatlab-evb-kernel](https://github.com/ev3dev/fatcatlab-evb-kernel) repository and `nfs` is now [this](https://github.com/ev3dev/fatcatlab-evb-lms2012) repository.

```text
Step 1: Download and install ti-sdk-am335x-evm-07.00.00.00 from www.ti.com

Step 2: Move the whole folder "board-support/linux-3.12.10-ti2013.12.01" to replace the original one

Step 3: Copy the "nfs" folder





Before compile, run this command(should be changed to the real install directory):

export PATH="/home/***user_name_here***/ti-sdk-am335x-evm-07.00.00.00/linux-devkit/sysroots/i686-arago-linux/usr/bin:$PATH"




U-Boot:

make CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm distclean

rm -rf am335x_evm

make CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm O=am335x_evm am335x_evm




Kernel:	

make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- distclean

make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- omap2plus_defconfig

make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig
(Enable the OTG support, Inventra Highspeed Dual Role Controller, USB Gadget Support)

make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- zImage

make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- am335x-boneblack.dtb

make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- modules




LEGO Modules:

Go to each directory and compile them respectively.
```