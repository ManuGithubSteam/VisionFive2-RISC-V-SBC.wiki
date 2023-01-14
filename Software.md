Repos:

echo "deb https://snapshot.debian.org/archive/debian-ports/20220616T194833Z unstable main contrib non-free" >> /etc/apt/sources.list
vi /etc/apt/sources.list
apt update

Software to install

apt install gcc-riscv64-linux-gnu make vim htop git unzip gparted usbutils pciutils xterm tcsh tmux build-essential termit barrier cloud-guest-utils bison flex bc lm-sensors mtd-utils clang build-essential libncurses5-dev gcc libssl-dev file firmware-*