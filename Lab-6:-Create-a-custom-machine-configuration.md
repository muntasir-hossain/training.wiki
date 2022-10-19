<u>Objectives</u>
* Create a custom machine configuration
* Understand how the target architecture is dynamically chosen

<u>Create a custom machine</u>
```
➜ cd yocto-labs
➜ mkdir -p meta-bootlinlabs/conf/machine
➜ touch meta-bootlinlabs/conf/machine/bootlinlabs.conf
```

<u>Populate the machine configuration</u>
```
require conf/machine/include/ti-soc.inc

DEFAULTTUNE = "armv7athf-neon"
require conf/machine/include/tune-cortexa8.inc

# Increase this everytime you change something in the kernel
MACHINE_KERNEL_PR = "r0"

# Default providers, may need to override for specific machines
PREFERRED_PROVIDER_virtual/kernel ?= "linux-ti-staging"
PREFERRED_PROVIDER_virtual/bootloader = "u-boot-ti-staging"
PREFERRED_PROVIDER_u-boot = "u-boot-ti-staging"

KERNEL_IMAGETYPE = "zImage"

KERNEL_DEVICETREE = "am335x-boneblack.dtb"

UBOOT_ARCH = "arm"
UBOOT_MACHINE = "am335x_evm_config"

UBOOT_ENTRYPOINT = "0x80008000"
UBOOT_LOADADDRESS = "0x80008000"

SPL_BINARY = "MLO"
UBOOT_SUFFIX = "img"

# Use the expected value of the ubifs filesystem's volume name in the kernel
# and u-boot.
UBI_VOLNAME = "rootfs"

MACHINE_FEATURES = "apm usbgadget usbhost vfat ext2 alsa ethernet"

IMAGE_FSTYPES += "tar.xz wic.xz"
WKS_FILE ?= "sdimage-2part.wks"
IMAGE_BOOT_FILES ?= "${SPL_BINARY} u-boot.${UBOOT_SUFFIX}"
do_image_wic[depends] += "virtual/bootloader:do_deploy"

SERIAL_CONSOLES = "115200;ttyS0"
```

<u>Build an image with the new machine</u>
```
# Replace the previous machine configuration in $BUILDDIR/conf/local.conf file by MACHINE ?= "bootlinlabs"
# and start a new build
➜ source poky/oe-init-build-env
➜ bitbake core-image-minimal
```

<u>Update the rootfs and boot</u>
```
➜ sudo tar xpf $BUILDDIR/tmp/deploy/images/beaglebone/ core-image-minimal-beaglebone.tar.xz -C /nfs
➜ ssh root@192.168.1.100
```
