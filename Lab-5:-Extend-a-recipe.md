<u>Objectives</u>

* Apply patches to an existing recipe
* Use a custom configuration file for an existing recipe
* Extend a recipe to fit your needs

<u>Create a basic appended recipe</u>
```
➜ cd yocto-labs
➜ mkdir -p meta-bootlinlabs/recipes-kernel/linux
➜ touch meta-bootlinlabs/recipes-kernel/linux/linux-ti-staging_5.4.bbappend
# Verify if the append was successful 
➜ source poky/oe-init-build-env
➜ bitbake-layers show-appends
```

<u> Add patches to apply in the recipe</u>
```
➜ mkdir -p ../meta-bootlinlabs/recipes-kernel/linux/files
➜ cp ../bootlin-lab-data/nunchuk/linux/* ../meta-bootlinlabs/recipes-kernel/linux/files/ 
# Add the patches to the linux-ti-staging_5.4.bbappend file and rebuild the kernel
➜ bitbake virtual/kernel
```

<u>Connect and test the Nunchuk</u>
```
# Copy the newly generated kernel and device tree images into the first SD card partition
# Boot the board and check the presence of the js0 device file
➜ minicom -b 115200 -D /dev/ttyUSB0
➜ root
➜ ls /dev/input/js0
➜ cat /dev/input/js0
```
