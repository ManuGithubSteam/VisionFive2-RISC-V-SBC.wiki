see: https://github.com/eswincomputing/eswin_6600u

install the software (see software) then:

git clone https://github.com/eswincomputing/eswin_6600u

cd eswin_6600u

mkdir -p /usr/src/linux-headers-5.15.0-starfive/arch/riscv/kernel/vdso
cp /usr/src/linux-headers-5.15.0-starfive/arch/riscv/Makefile  /usr/src/linux-headers-5.15.0-starfive/arch/riscv/kernel/vdso

make product=6600u

sudo insmod wlan_ecr6600.ko dl_fw=1 fw_name="firmware/ECR6600U_transport.bin"