<u>Objectives</u>
* Customize the package selection
* Configure the build system
* Use the rootfs over NFS

<u>Ethernet communication and NFS on the board</u>
```
➜ setenv bootargs 'console=ttyS0,115200 root=/dev/nfs rw >
 nfsroot=192.168.1.1:/nfs,nfsvers=3,tcp >
 ip=192.168.1.100:::::usb0 g_ether.dev_addr=f8:dc:7a:00:00:02 >
 g_ether.host_addr=f8:dc:7a:00:00:01'
➜ setenv bootcmd 'mmc dev 0; devnum=${mmcdev}; setenv devtype mmc; >
 mmc rescan; run loadimage; run findfdt; run mmcloados'
➜ saveenv
```

<u>Ethernet communication on the workstation</u>
```
➜ nmcli con add type ethernet ifname enxf8dc7a000001 ip4 192.168.1.1/24
```

<u>NFS server on the workstation</u>
```
➜ sudo apt install nfs-kernel-server
➜ sudo mkdir -m 777 /nfs
# Add the following line to the /etc/exports file -
/nfs *(rw,sync,no_root_squash,subtree_check) 
➜ sudo exportfs -r
```

<u>Add a package to the rootfs</u>
``` 
# Append 'dropbear' to the IMAGE_INSTALL variable in $BUILDDIR/conf/local.conf file 
IMAGE_INSTALL_append = "dropbear"
➜ bitbake core-image-minimal
```

<u>Boot with the updated rootfs</u>
```
➜ sudo tar xpf $BUILDDIR/tmp/deploy/images/beaglebone/ core-image-minimal-beaglebone.tar.xz -C /nfs
➜ ssh root@192.168.1.100
```