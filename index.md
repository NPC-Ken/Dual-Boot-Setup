# Dual Boot Setup: Windows 10 and Linux Mint

This page documents the dual boot setup I completed using a 2013-era desktop.

## System Overview
System Manufacturer: ASUSTeK COMPUTER INC.  
Model: M11BB (Desktop)  
CPU: AMD A10-6700 APU with Radeon HD Graphics, 3.70GHz (2 cores / 4 threads)  
RAM: 16 GB DDR3  
BIOS Mode: UEFI  
Secure Boot: Disabled  
TPM: Not usable  
OSes: Dual boot - Windows 10 Home and Linux Mint 21.3  

## Dual Boot Overview
This is a basic setup of a dual boot system using GRUB to manage Windows 10 and Linux Mint. The process included shrinking the Windows partition, installing Linux Mint, and fixing bootloader issues.

## Setup Process

1. Shrunk Windows partition using Disk Management and left unallocated space for Mint  
2. Created a bootable USB using Rufus  
3. Booted into Linux Mint Live USB  
4. Selected "Something else" during installation to manually partition:
   - root: 40 GB
   - swap: 8 GB
   - home: remaining space  
5. Installed GRUB to EFI partition  

## Issues and Fixes

### GRUB Missing After Reinstalling Windows
- Booted into Live USB
- Used chroot to reinstall GRUB:
```
sudo mount /dev/sdXn /mnt
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
sudo chroot /mnt
grub-install /dev/sdX
update-grub
exit
sudo umount /mnt
```

### Windows Fast Startup Caused Boot Issues
- Disabled fast startup in Windows power settings

### USB Boot Drive Not Detected
- Reformatted and used a different USB port

## Current Status
System works properly. GRUB menu loads both Windows and Linux Mint. All major issues have been resolved.

## Notes
This was done on older hardware and Linux Mint outperformed Windows 10 in daily use.

## Author
Ken Stewart  
GitHub: [https://github.com/NPC-Ken](https://github.com/NPC-Ken)  
LinkedIn: [https://www.linkedin.com/in/ken-stewart-b753ba130](https://www.linkedin.com/in/ken-stewart-b753ba130)
