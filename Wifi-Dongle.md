
EDIMAX 2.4 GHZ Raspi Dongle:

For this one:
https://www.amazon.de/Edimax-EW-7811Un-Wi-Fi-Nano-Adapter/dp/B08D3DBP55/?pd_rd_r=43f6e5a3-65ce-45a7-af78-5dce629bb826
Just recompile the kernel with the RT UWB* Wifi drivers directly into the kernel and install the firmware package

wget http://http.us.debian.org/debian/pool/non-free/f/firmware-nonfree/firmware-realtek_20221214-3_all.deb
dpkg -i firmware-realtek_20221214-3_all.deb


#

wget https://snapshot.debian.org/archive/debian-ports/20210219T015619Z/pool-riscv64/main/g/gcc-10/cpp-10_10.2.1-6_riscv64.deb
wget https://snapshot.debian.org/archive/debian-ports/20210219T015619Z/pool-riscv64/main/g/gcc-10/gcc-10_10.2.1-6_riscv64.deb 
wget https://snapshot.debian.org/archive/debian-ports/20210219T015619Z/pool-riscv64/main/g/gcc-10/libgcc-10-dev_10.2.1-6_riscv64.deb
wget https://snapshot.debian.org/archive/debian-ports/20210219T015619Z/pool-riscv64/main/g/gcc-10/gcc-10-base_10.2.1-6_riscv64.deb

dpkg -i libgcc-10-dev_10.2.1-6_riscv64.deb gcc-10_10.2.1-6_riscv64.deb cpp-10_10.2.1-6_riscv64.deb gcc-10-base_10.2.1-6_riscv64.deb

rm /usr/bin/gcc
ln -s /usr/bin/gcc-10 /usr/bin/gcc
ls -l /usr/bin/gcc

git clone https://github.com/starfive-tech/linux

cd linux

touch .scmversion

git checkout --track origin/JH7110_VisionFive2_devel

vi Makefile

VERSION = 5

PATCHLEVEL = 15

SUBLEVEL = 0

EXTRAVERSION = -starfive

NAME = Trick or Treat

git pull

make starfive_visionfive2_defconfig

make -j4

#
make modules

make modules_install

wget https://github.com/eswincomputing/eswin_6600u/raw/master/firmware/ECR6600U_transport.bin

cp ECR6600U_transport.bin /lib/firmware

vi /lib/firmware/wifi_ecr6600u.cfg

DRIVER_LOG_LEVEL=0x10800f

FW_LOG_LEVEL=2

FW_LOG_TYPE=0


git clone https://github.com/eswincomputing/eswin_6600u/

cd /home/user/eswin_6600u

make KERNELDIR=/<path to linux from step 1>/linux/ KBUILDDIR=/<path to linux from step 1>/linux/ product=6600u

modprobe wlan_ecr6600u_usb