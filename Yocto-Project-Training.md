## Yocto Project and OpenEmbedded development training

_Lab 1: First Yocto Project build_

<u>Objectives:</u>
* Set up an OpenEmbedded environment
* Configure the project and choose a target
* Build your first Poky image

<u>Download Yocto</u>
```
➜ wget https://bootlin.com/doc/training/yocto/yocto-labs.tar.xz
➜ tar xvf yocto-labs.tar.xz
➜ cd yocto-labs 
➜ git clone https://git.yoctoproject.org/git/poky
➜ cd poky
➜ git checkout -b dunfell-23.0.15 dunfell-23.0.15
➜ cd ..
➜ git clone https://git.yoctoproject.org/git/meta-ti
➜ cd meta-ti
➜ git checkout -b dunfell-labs 07.03.00.005
➜ git am ../bootlin-lab-data/0001-Simplify-linux-ti-staging-5.4-recipe.patch
➜ cd ..
➜ git clone https://git.yoctoproject.org/git/meta-arm
➜ cd meta-arm
➜ git checkout 1cf8b975e1c40bf8e8c0bf315db5d4cddcb01a7b
```

<u>Build and deploy</u>
```
➜ cd ..
➜ source poky/oe-init-build-env
➜ bitbake core-image-minimal
# Insert SD card
➜ xz -dc tmp/deploy/images/beaglebone/core-image-minimal-beaglebone.wic.xz | sudo dd of=/dev/sdb conv=fdatasync bs=4M
```

<u>Serial communication<u>
```
# Plug in USB to Serial connector to the beaglebone board
➜ sudo adduser $USER dialout
➜ minicom -b 115200 -D /dev/ttyUSB0
```

<u>Boot</u>
```
# Press and hold S2 push button and then release it once the USB cable is plugged in
➜ root
```