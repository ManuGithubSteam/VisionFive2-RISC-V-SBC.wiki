see: https://github.com/eswincomputing/eswin_6600u

install the software (see software) then:

 wget https://snapshot.debian.org/archive/debian-ports/20210219T015619Z/pool-riscv64/main/g/gcc-10/gcc-10_10.2.1-6_riscv64.deb

 wget https://snapshot.debian.org/archive/debian-ports/20210219T015619Z/pool-riscv64/main/g/gcc-10/gcc-10-base_10.2.1-6_riscv64.deb

 wget https://snapshot.debian.org/archive/debian-ports/20210219T015619Z/pool-riscv64/main/g/gcc-10/cpp-10_10.2.1-6_riscv64.deb

 wget https://snapshot.debian.org/archive/debian-ports/20210219T015619Z/pool-riscv64/main/g/gcc-10/libgcc-10-dev_10.2.1-6_riscv64.deb



dpkg -i gcc-10_10.3.0-15_riscv64.deb gcc-10-base_10.3.0-15_riscv64.deb cpp-10_10.3.0-15_riscv64.deb libgcc-10-dev_10.3.0-15_riscv64.deb

git clone https://github.com/eswincomputing/eswin_6600u

cd eswin_6600u

mkdir -p /usr/src/linux-headers-5.15.0-starfive/arch/riscv/kernel/vdso

cp /usr/src/linux-headers-5.15.0-starfive/arch/riscv/Makefile  /usr/src/linux-headers-5.15.0-starfive/arch/riscv/kernel/vdso

make product=6600u

sudo insmod wlan_ecr6600.ko dl_fw=1 fw_name="firmware/ECR6600U_transport.bin"