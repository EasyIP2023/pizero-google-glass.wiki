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

###Configure
**steps:**
```
mkidr raspi #this will be the mounting directory
```
https://github.com/dhruvvyas90/qemu-rpi-kernel/wiki/Emulating-Jessie-image-with-4.x.xx-kernel/0068f0c21d942b0f331e18014ff8e22c20cada5c
Here's the original version.
