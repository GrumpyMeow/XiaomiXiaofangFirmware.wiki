```
# Create user to use for ct-ng (root is not allowed)
adduser dev --disabled-password

# switch to this new user
su dev

cd

# download & extract crosstool package source
cd
wget http://crosstool-ng.org/download/crosstool-ng/crosstool-ng-1.23.0.tar.bz2
tar -xjf crosstool-ng-1.23.0.tar.bz2

# configure and make
apt install gperf bison flex texinfo help2man gawk -y
./configure --prefix=/home/dev/crosstool
make
make install

# extend PATH
export PATH="${PATH}:/home/dev/crosstool/bin"

# provision autocomplete
cp ct-ng.comp /etc/bash_completion.d/

# create & build toolchain directory
mkdir /home/dev/toolchain
cd /home/dev/toolchain
ct-ng arm-unknown-linux-uclibcgnueabi
#ct-ng menuconfig
ct-ng build

export PATH="${PATH}:/home/dev/toolchain/bin"
```