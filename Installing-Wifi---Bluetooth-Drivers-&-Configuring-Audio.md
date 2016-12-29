# Software Install

So do to budget I didn't have a micro usb to ethernet cord so I had to install the wifi + bluetooth dongle drivers differently

## First Thing's First

###Install QEMU

**Arch**
```
sudo pacman -S sdl qemu qemu-arch-extra
```
**Ubuntu**
```
sudo apt-get install qemu-system-arm
```
###Clone the Kernel
```
git clone https://github.com/dhruvvyas90/qemu-rpi-kernel.git
mkdir raspi-install
mv qemu-rpi-kernel/ raspi-install/
cd raspi-install
```
**Download latest version of rasbian and mv it to rpi.img**
```
mv 2016-11-25-raspbian-jessie.img rpi.img
```

###Configure
**steps:**

***Extra***
```
mkidr raspi #this will be the mounting directory
```

1. ```fdisk -l rpi.img``` should get an output that looks similiar to this:
```
Disk rpi.img: 4.1 GiB, 4371513344 bytes, 8538112 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x623fdbf4

Device     Boot  Start     End Sectors Size Id Type
rpi.img1          8192  137215  129024  63M  c W95 FAT32 (LBA)
rpi.img2        137216 8538111 8400896   4G 83 Linux
```
The filesystem rpi.img2 starts at sector 137216, which equals 512 * 137216 = 70254592 bytes. Use this as the offset, ie. ```mount -v -o offset=70254592 -t ext4 rpi.img /path/to/mount``` which in our case is raspi
    1. ```cd /path/to/mnt```
    2. ```sudo vim etc/ld.so.preload```
    3. ```Comment out the one line in it```, save and exit
    4. ```sudo vim etc/fstab```
    5. Comment out entries containing ```/dev/mmcblk```, save and exit
    6. Due to the fact the we can't download things from get while emulating we're going to download the files now
       * ```sudo git clone https://github.com/lwfinger/rtl8723bu.git``` 
       * ```sudo wget http://www.edimax.us/download/drivers/EW-7611ULB/EW-7611ULB_Bluetooth_driver.zip```
    7. ```sudo umount --force /path/to/mount/```
    8. ```sudo losetup -d /dev/loop0```
**Original Version**
https://github.com/dhruvvyas90/qemu-rpi-kernel/wiki/Emulating-Jessie-image-with-4.x.xx-kernel/0068f0c21d942b0f331e18014ff8e22c20cada5c
2. 
**Emulate It**
