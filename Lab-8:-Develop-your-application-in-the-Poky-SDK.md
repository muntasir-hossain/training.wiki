<u>Objectives</u>

* Build the Poky SDK
* Install the SDK
* Compile an application for the BeagleBone in the SDK environment

<u>Build and install the SDK</u>
```
➜ cd yocto-lab
➜ source poky/oe-init-build-env
➜ bitbake -c populate_sdk bootlinlabs-image-minimal
# Install the SDK at a suitable location (eg. $HOME/opt/) by executing the following scipt - 
➜ ./tmp/deploy/sdk/poky-glibc-x86_64-bootlinlabs-image-minimal-cortexa8hf-neon-toolchain-2.5.sh
```

<u>Download an application</u>
```
➜ cd
➜ mkdir ctris
➜ cd ctris 
➜ wget https://download.mobatek.net/sources/ctris-0.42-1-src.tar.bz2
➜ tar xf ctris-0.42-1-src.tar.bz2 
➜ tar xf ctris-0.42.tar.bz2
➜ cd ctris-0.42
```

<u>Set up the environment</u>
```
➜ source ~/opt/poky/3.1.15/environment-setup-armv7at2hf-neon-poky-linux-gnueabi
```

<u>Compile and test the application</u>
```
# Modify the Makefile, so that the environment variables exported by the SDK are not overridden
➜ make
➜ sudo cp ctris /nfs/usr/bin
# Connect the beaglebone board to the host and boot
➜ ssh root@192.168.1.100 
➜ cd /usr/bin
➜ ctris
```