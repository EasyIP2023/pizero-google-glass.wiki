![Universe](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/universe.jpg)

So do to budget I wasn't able to buy a few things that I needed. So I had to install the wifi + bluetooth dongle and display drivers in a different way. After research I found that before you flash an image on your sd card/usb you can actually manipulate that image before you flash it. However I ran into issues as the image itself only allowed a certain amount of memory. To counter that I had to allocate 2 more Gigs (Over kill 1G is fine) on it before I started installing the drivers.

## First Thing's First

### Install QEMU

**Arch**
```
sudo pacman -S sdl qemu qemu-arch-extra
```
**Ubuntu**
```
sudo apt-get install qemu qemu-system-arm
```
### Clone the Kernel
```
git clone https://github.com/dhruvvyas90/qemu-rpi-kernel.git
mkdir raspi-install
mv qemu-rpi-kernel/ raspi-install/
cd raspi-install
```
**Download latest version of rasbian and mv it to rpi.img and that into folder raspi-install**
```
mv 2016-11-25-raspbian-jessie.img rpi.img
```
### Resize Image
After unzipping and moving increase the size of the disk image. 
```
$ fdisk -lu rpi.img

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

The first partition is boot (kernel and binary blobs), the second is the filesystem. So we want to add space to the disk image, then expand that second partition.

Add space to the image (this example adds 2G):

```dd if=/dev/zero bs=1M count=2048 >> rpi.img```

Make a couple of loopback devices for the whole image and its partitions:

```losetup -f -P --show rpi.img```

This should set up /dev/loop0 as the whole image and /dev/loop0p2 as the partition we're expanding

Now /dev/loop0 is the whole partition, /dev/loop0p2 is what we want to expand. In parted, remove the second partition, resize it to be the full size of /dev/loop0:

```
$ sudo parted /dev/loop0
[sudo] password for vince: 
GNU Parted 3.2
Using /dev/loop0
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) print                                                            
Model: Loopback device (loopback)
Disk /dev/loop0: 6519MB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
Disk Flags: 

Number  Start   End     Size    Type     File system  Flags
 1      4194kB  70.3MB  66.1MB  primary  fat16        lba
 2      70.3MB  4372MB  4301MB  primary  ext4

(parted) rm 2                                                             
(parted) mkpart primary 70.3 6519
(parted) print                                                            
Model: Loopback device (loopback)
Disk /dev/loop0: 6519MB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
Disk Flags: 

Number  Start   End     Size    Type     File system  Flags
 1      4194kB  70.3MB  66.1MB  primary  fat16        lba
 2      70.3MB  6519MB  6449MB  primary               lba
```

Now, check and resize the new partition:

```
$ e2fsck -f /dev/loop0p2 
e2fsck 1.43.3 (04-Sep-2016)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
/dev/loop0p2: 134289/262944 files (0.1% non-contiguous), 960258/1050112 blocks

$ resize2fs /dev/loop0p2
resize2fs 1.43.3 (04-Sep-2016)
Resizing the filesystem on /dev/loop0p2 to 1574400 (4k) blocks.
The filesystem on /dev/loop0p2 is now 1574400 (4k) blocks long.
```

Check that it worked, it should be 2 GB larger!

```
$ parted /dev/loop0
WARNING: You are not superuser.  Watch out for permissions.
GNU Parted 3.2
Using /dev/loop0
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) print                                                            
Model: Loopback device (loopback)
Disk /dev/loop0: 6519MB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
Disk Flags: 

Number  Start   End     Size    Type     File system  Flags
 1      4194kB  70.3MB  66.1MB  primary  fat16        lba
 2      70.3MB  6519MB  6449MB  primary  ext4

(parted) quit    
```

Finally, you can clean up the loopback devices: 

```$ losetup -d /dev/loop0```

### Mounting the Image
**steps:**

1. ```fdisk -l rpi.img``` should get an output that looks similiar to this:
```
Disk rpi.img: 6.1 GiB, 6518996992 bytes, 12732416 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x617fac42

Device     Boot  Start      End  Sectors Size Id Type
rpi.img1          8192   137215   129024  63M  c W95 FAT32 (LBA)
rpi.img2        137216 12732415 12595200   6G 83 Linux
```

The filesystem rpi.img2 starts at sector 137216, which equals 512 * 137216 = 70254592 bytes. Use this as the offset, ie. ```mount -v -o offset=70254592 -t ext4 rpi.img /path/to/mount``` which in our case is raspi.

1. ```cd /path/to/mnt```
2. ```sudo vim etc/ld.so.preload```
3. ```Comment out the one line in it```, save and exit
4. ```sudo vim etc/fstab```
5. Comment out entries containing ```/dev/mmcblk```, save and exit
6. Due to it being faster download the drivers for the usb dongle now
```
sudo git clone https://github.com/lwfinger/rtl8723bu.git
sudo wget http://www.edimax.us/download/drivers/EW-7611ULB/EW-7611ULB_Bluetooth_driver.zip
sudo unzip EW-7611ULB_Bluetooth_driver.zip
sudo mv EEW-7611ULB_Bluetooth_driver/ rtl8723bu/ home/pi/
sudo rm EW-7611ULB_Bluetooth_driver.zip
```
**Only Do steps 7 and 8 After Driver Install**

7. ```sudo losetup -d /dev/loop0```
8. ```sudo umount --force /path/to/mount/```


### Emulate It
Use this line of code to emulate the Rasbian image
```qemu-system-arm -kernel ./qemu-rpi-kernel/kernel-qemu-4.4.12-jessie -cpu arm1176 -m 256 -M versatilepb -no-reboot -serial stdio -append "root=/dev/sda2 panic=1 rootfstype=ext4 rw" -hda rpi.img```

Recomend puting this line in a script called config and ```chmod +x config``` to turn it into an excutable
Folder should look something similar to this

**At this point the folder you are in should look a little like this**
![folder](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/folder.png)

### Driver Install
1.**Install WIFI**
```
sudo apt-get update
sudo apt-get upgrade
sudo reboot

#After Rebooting the rpi.img everything should be up to date
sudo apt-get install raspberrypi-kernel-headers
cd rtl8723bu
make
sudo make install
```

2.**Install Bluetooth**
```
cd EW-7611ULB_Bluetooth_driver/
cd Linux_BT_USB_v3.1_20150526_8723BU_BTCOEX_20150119-5844_Edimax/
sudo make install -s

sudo poweroff
```

3.**Install Display Drivers**

Currently being developed :), still need to learn more about making loadable kernel modules.

### Flashing Image

**Mac/Linux**

```sudo dd bs=4M if=rpi.img of=/dev/sdX```

**Windows**

Just download win32diskimager

### Audio

After puting the .img on the usb/micro drive plug it into your computer and add this line ```dtoverlay=pwm-2chan,pin=18,func=2,pin2=13,func2=4``` to the ```/boot/config.txt```. This will allow you to have audio on your device.

# Source List
https://wiki.debian.org/RaspberryPi/qemu-user-static

https://github.com/dhruvvyas90/qemu-rpi-kernel/wiki/Emulating-Jessie-image-with-4.x.xx-kernel/0068f0c21d942b0f331e18014ff8e22c20cada5c

https://edimax.freshdesk.com/support/solutions/articles/14000047172-how-to-install-ew-7611ulb-adapter-on-raspberry-pi

https://git.kernel.org/cgit/linux/kernel/git/gregkh/staging.git/tree/drivers/staging/fbtft/fb_st7735r.c?h=staging-testing

https://github.com/notro/fbtft/wiki/How-it-works

https://raspberrypi.stackexchange.com/questions/38009/cannot-emulate-raspberry-pi-using-qemu-kernel-panic

http://lxr.free-electrons.com/ident?i=register_framebuffer
