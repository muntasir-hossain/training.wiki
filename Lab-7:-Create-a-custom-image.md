<u>Objectives</u> 

* Write a full customized image recipe
* Choose the exact packages you want on your board

<u>Add a basic image recipe and select its capabilities and packages</u>
```
➜ cd yocto-labs
➜ mkdir -p meta-bootlinlabs/recipes-core/images
➜ touch meta-bootlinlabs/recipes-core/images/bootlinlabs-image-minimal.bb
```
```
# Add contents of the basic image recipe

SUMMARY = "A small image just capable of allowing a device to boot."

IMAGE_INSTALL = "packagegroup-core-boot ${CORE_IMAGE_EXTRA_INSTALL} ninvaders"

IMAGE_LINGUAS = " " 

LICENSE = "MIT"

inherit core-image

IMAGE_ROOTFS_SIZE ?= "8192"
IMAGE_ROOTFS_EXTRA_SPACE_append = "${@bb.utils.contains("DISTRO_FEATURES", "systemd", " + 4096", "" ,d)}"
```
```
# Build and verify the newly created image
➜ source poky/oe-init-build-env
➜ bitbake bootlinlabs-image-minimal
➜ sudo tar xpf tmp/deploy/images/bootlinlabs/bootlinlabs-image-minimal-bootlinlabs.tar.xz -C /nfs
➜ ssh root@192.168.1.100
```
        
<u>Add a custom package group</u>
```
# Create custom package group for game related recipes and add ninvaders to this group
# Add this group to the previously created image replacing direct inclusion of ninvaders
SUMMARY = "Games"
PR = "r0"

inherit packagegroup

RDEPENDS_${PN} = "ninvaders"
```

<u>Differentiate the production recipe from the debug one</u>
```
# Create a debug package group
SUMMARY = "Debugging tools"

PACKAGE_ARCH = "${TUNE_PKGARCH}"

inherit packagegroup

PR = "r0"

MTRACE = ""
MTRACE_libc-glibc = "libc-mtrace"

STRACE = "strace"
STRACE_riscv32 = ""

RDEPENDS_${PN} = "\
    gdb \
    gdbserver \
    ${MTRACE} \
    ${STRACE} \
    "  
```
```
# Create a debug version of the previous image 
require bootlinlabs-image-minimal.bb
  
DESCRIPTION = "A minimal image capable of booting and having debug facility."

IMAGE_FEATURES += "dbg-pkgs"

IMAGE_INSTALL += "packagegroup-bootlinlabs-debug"

```