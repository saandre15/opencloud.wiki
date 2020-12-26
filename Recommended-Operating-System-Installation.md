The programs will be running on [TrueNAS CORE OS](https://www.truenas.com/truenas-core/) which is based on FreeBSD. For more information please visit the website to see the requirements of this OS.

## Why TrueNAS CORE?


## 1. Flashing to USB

**WINDOWS**

Use [Rufus](https://rufus.ie/) with default settings to flash the ISO onto a USB stick 

**MacOS/Linux/BSD**

Find USB Device
```bash
# Find attached USB drive
## MacOS
diskutil list
## Linux / BSD
lsblk 
```

Enter into shell/command prompt
```bash
# Wipes USB drive
mkfs.ext4 [DEVICE_PATH]
# Flashes ISO into USB drive
dd if="[ISO_PATH]" of="[DEVICE_PATH]" status="progress"
```

## 2. Flash ISO from USB TO USB/SSD
TrueNAS CORE should be installed on a small SSD or a high quality USB stick. 
