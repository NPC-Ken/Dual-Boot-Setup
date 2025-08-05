# Dual Boot Setup: Windows 10 and Linux Mint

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
This is a basic setup of a dual boot system using GRUB to manage Windows 10 and Linux Mint. The process included shrinking the Windows partition, installing Linux Mint, and fixing a few bootloader issues.

## Setup Process

1. Disk Preparation
- Shrunk Windows partition using Disk Management and left unallocated space for Mint

2. Linux Mint Installation
- Created a bootable USB using Rufus
- Booted into Linux Mint Live USB
- Chose "Something else" during installation to manually partition:
  - root: 40 GB
  - swap: 8 GB
  - home: remaining space
- Installed GRUB to EFI partition

## Issues and Fixes

GRUB Missing After Reinstalling Windows
- Booted into Live USB
- Used chroot and these commands to reinstall GRUB:
  sudo mount /dev/sdXn /mnt
  sudo mount --bind /dev /mnt/dev
  sudo mount --bind /proc /mnt/proc
  sudo mount --bind /sys /mnt/sys
  sudo chroot /mnt
  grub-install /dev/sdX
  update-grub
  exit
  sudo umount /mnt

Windows Fast Startup Caused Boot Issues
- Disabled fast startup in Windows power settings

USB Boot Drive Not Detected
- Reformatted and used different USB port

## Current Status
System is working properly. GRUB menu shows both Windows and Mint. USB and bootloader issues have been resolved.

## Notes
This setup was completed on an older desktop and still worked fine. Linux Mint runs smoother than Windows 10 on this machine.

## Author
Ken Stewart  
GitHub: https://github.com/NPC-Ken  
LinkedIn: https://www.linkedin.com/in/ken-stewart-b753ba130
