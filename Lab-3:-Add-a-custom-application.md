<u>Objectives</u>
* Write a recipe for a custom application
* Integrate this application into the build

<u>Write the common recipe</u>

Common part of the recipe for nInvaders -

```
SUMMARY = "nInvaders is a Space Invaders clone based on ncurses for ASCII output."
DESCRIPTION = "nInvaders is a space invaders game written for the ncurses terminal control library. It uses ASCII art to draw everything, \
               and it can be played just about anywhere (ex. over dialup)."
HOMEPAGE = "http://ninvaders.sourceforge.net/"
SECTION = "console/games"

DEPENDS = "ncurses (= 5.2)"
```

<u>Write the version specific recipe</u>
```
require ninvaders.inc

FILESEXTRAPATHS_prepend := "${THISDIR}/files:"

SRC_URI = "https://sourceforge.net/projects/ninvaders/files/ninvaders/0.1.1/ninvaders-0.1.1.tar.gz \
            file://joystick-support.patch \
          "

SRC_URI[sha256sum] = "bfbc5c378704d9cf5e7fed288dac88859149bee5ed0850175759d310b61fd30b"

LICENSE = "GPLv2"
LIC_FILES_CHKSUM = "file://gpl.txt;md5=393a5ca445f6965873eca0259a17f833"

EXTRA_OEMAKE = "'CC=${CC}' 'CFLAGS=${CFLAGS}'"

do_compile(){
    oe_runmake
}

do_install() {
    install -d ${D}${bindir}
    install -m 0755 nInvaders ${D}${bindir}
}

IMAGE_INSTALL_append = " ${PN}-dbg"
```

<u>Update the rootfs and test</u>
```
➜ source poky/oe-init-build-env
➜ bitbake ninvaders
➜ bitbake core-image-minimal
➜ sudo tar xpf tmp/deploy/images/beaglebone/ core-image-minimal-beaglebone.tar.xz -C /nfs
➜ find /nfs -iname ninvaders
# Boot with the updated rootfs
➜ ssh root@192.168.1.100
➜ cd /usr/bin
➜ nInvaders
```