## Setting DHCP Server

## Setting PXE Menu

```bash
# Archipel Boot PXE
LABEL Archipel Boot PXE
MENU  Archipel Boot PXE
LINUX memdisk
KERNEL vmlinuz-2.6.32-220.4.2.el6.x86_64
APPEND append initrd=initramfs-2.6.32-220.4.2.el6.x86_64.img vmlinuz0 root=live:CDLABEL=archipel-node-image rootfstype=auto ro liveimg nomodeset check rootflags=ro crashkernel=512-2G:64M,2G-:128M elevator=deadline install quiet rd_NO_LVM stateless=1 rhgb rd_NO_LUKS rd_NO_MD rd_NO_DM BOOTIF=eth0 ip=dhcp hostname=node1 ARCHIPEL_MOUNT_ADDRESS=//192.168.0.100/stateless ARCHIPEL_MOUNT_OPTIONS=user=root,password=root 


LABEL local
        MENU LABEL Boot Disco Local
        LOCALBOOT 0


```

Boot options per host



## Fix DHCP Leases

## TFT Server

* initr
* Vmlinuz

( FAQ in construction... )