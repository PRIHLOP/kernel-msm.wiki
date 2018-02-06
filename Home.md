Preparation step, you have to install packages for compilation. For Ubuntu by the next command:
```
$ sudo apt-get install git-core gnupg flex bison gperf build-essential zip curl libc6-dev lib32ncurses5-dev x11proto-core-dev libx11-dev:i386 libreadline-dev:i386 libgl1-mesa-glx:i386 libgl1-mesa-dev g++-multilib  tofrodos python-markdown libxml2-utils xsltproc zlib1g-dev:i386 git libtool
```
First, you need to create dir with name "motorola_repo" for example(and enter in this direcory).

Then download prebuilts folder from Android distribution.
For example: 
```
git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9 prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/
```
Second, clone official Motorola repositories with command:
```
git clone https://github.com/MotorolaMobilityLLC/kernel-msm.git -b nougat-7.0.0-release-kinzie kernel
```
It may take several minutes, repository is big.

Then clone my prepeared repository for kinzie by next command:
```
git clone https://github.com/PRIHLOP/motorola-kernel.git -b nougat-7.0.0-release-kinzie motorola/kernel
```
When if all previous steps complited you have to create a file **make.sh** and put in it next code:
```
#!/bin/bash
my_top_dir=$PWD
mkdir -p $PWD/out/target/product/generic/obj/kernel
kernel_out_dir=$PWD/out/target/product/generic/obj/kernel
cross=$PWD/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin/aarch64-linux-android-
( perl -le 'print "# This file was automatically generated from:\n#\t" . join("\n#\t", @ARGV) . "\n"' kernel/arch/arm64/configs/msm8994-perf_defconfig && cat kernel/arch/arm64/configs/msm8994-perf_defconfig ) > $kernel_out_dir/mapphone_defconfig || ( rm -f $kernel_out_dir/mapphone_defconfig && false )

cp $kernel_out_dir/mapphone_defconfig $kernel_out_dir/.config
make -C kernel O=$kernel_out_dir ARCH=arm64 CROSS_COMPILE=$cross KBUILD_BUILD_USER=prihlop KBUILD_BUILD_HOST=buildserver defoldconfig
make -C kernel KBUILD_RELSRC=$my_top_dir/kernel O=$kernel_out_dir ARCH=arm64 CROSS_COMPILE=$cross KBUILD_BUILD_USER= KBUILD_BUILD_HOST= KCFLAGS=-mno-android
make -C kernel KBUILD_RELSRC=$my_top_dir/kernel O=$kernel_out_dir ARCH=arm64 CROSS_COMPILE=$cross KBUILD_BUILD_USER= KBUILD_BUILD_HOST= KCFLAGS=-mno-android dtbs
make -C kernel KBUILD_RELSRC=$my_top_dir/kernel O=$kernel_out_dir ARCH=arm64 CROSS_COMPILE=$cross KBUILD_BUILD_USER= KBUILD_BUILD_HOST= KCFLAGS=-mno-android modules
make -C kernel KBUILD_RELSRC=$my_top_dir/kernel O=$kernel_out_dir INSTALL_MOD_PATH=$my_top_dir/out/target/product/generic INSTALL_MOD_STRIP="--strip-debug --remove-section=.note.gnu.build-id" ARCH=arm64 CROSS_COMPILE=$cross KBUILD_BUILD_USER= KBUILD_BUILD_HOST= modules_install

#cd $PWD/out/target/product/generic/obj
#make -C kernel M=$my_top_dir/vendor/qcom/opensource/wlan/qcacld-2.0 O=$kernel_out_dir ARCH=arm64 CROSS_COMPILE=$cross KCFLAGS=-mno-android modules WLAN_ROOT=$my_top_dir/vendor/qcom/opensource/wlan/qcacld-2.0 MODNAME=wlan BOARD_PLATFORM=msm8992 CONFIG_QCA_CLD_WLAN=m WLAN_OPEN_SOURCE=1
```
Save the file and give it rights to execution by command:
```
chmod 0755 make.sh
```
Now you can try to compile kernel by executing command:
```
./make.sh
```
The process takes lot of time, you can go to drink a cup of coffe :)

After end of process you can find compiled kernel in directory **./out/target/product/generic/obj/kernel/arch/arm64/boot/**