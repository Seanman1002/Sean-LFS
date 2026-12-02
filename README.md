# Sean-LFS 2026.11 (x86_64)

A custom-compiled, systemd-based Linux distribution built from source following Linux From Scratch (LFS) and Beyond Linux From Scratch (BLFS), packaged into a bootable UEFI/BIOS Live ISO with an automated CLI disk installer.

## System Highlights

* **Kernel:** Custom-configured Linux `6.18.10` (`x86_64`) with native `ext4`, `vfat`, `squashfs` (`zstd`), and `amdgpu` / `virtio` hardware support.
* **Init & Service Management:** `systemd` with `udev` hardware probing and PipeWire / WirePlumber desktop audio routing.
* **Desktop Environment:** GNOME Desktop (`GDM`, `Mutter`, `Wayland`/`X11`) with Firefox, Loupe, and core desktop utilities.
* **Live Media Architecture:** Custom `initramfs` + `zstd`-compressed SquashFS root filesystem (`ISO 9660 Level 3`) built via `grub-mkrescue` and `xorriso`.
* **Automated Installer (`install-sean-lfs`):** Interactive Bash installer that automates GPT partitioning, filesystem creation, rootfs deployment, per-machine `systemd-machine-id-setup`, user provisioning, and dual UEFI/BIOS GRUB bootloader configuration.

## System Requirements

* **Architecture:** `x86_64` (UEFI or Legacy BIOS)
* **RAM:** 4 GB minimum (8 GB+ recommended)
* **Storage:** 45 GB minimum disk space (60 GB+ recommended)

## Quick Start: Booting & Installing

### 1. Booting the Live Environment
* **Bare Metal:** Copy `Sean-LFS-2026.11-x86_64.iso` onto a Ventoy USB drive (or flash directly to USB) and boot via UEFI or Legacy BIOS.
* **QEMU / KVM:**
  ```bash
  qemu-img create -f qcow2 sean-lfs.qcow2 60G
  qemu-system-x86_64 -enable-kvm -cpu host -m 4096 -smp 4 \
    -bios /usr/share/edk2/x64/OVMF.4m.fd \
    -cdrom Sean-LFS-2026.11-x86_64.iso \
    -drive file=sean-lfs.qcow2,format=qcow2,if=virtio \
    -vga virtio -boot d
  ```

### 2. Installing to Disk
Once booted into the Live GNOME desktop:
1. Open **Terminal** and switch to root (`su -`). (Password is 1002)
2. Launch the interactive installer:
   ```bash
   install-sean-lfs
   ```
3. Select the target block device (e.g., `/dev/sda`, `/dev/nvme0n1`, or `/dev/vda`), confirm with `YES`, and enter your desired hostname, username, and password.
4. Reboot after Step `[6/6]` completes and remove the installation media.

## Engineering Challenges Solved

* **ISO 9660 >4 GiB File Support:** Configured `grub-mkrescue` with `-iso-level 3` to support a 14 GB `zstd`-compressed SquashFS image without splitting or truncating files.
* **GRUB & `ext4` Feature Compatibility:** Formatted root filesystems with `-O ^orphan_file,^metadata_csum_seed` and staged the kernel on the FAT32 EFI System Partition (`/boot/efi`) so GRUB 2.12 loads the kernel reliably across diverse UEFI firmware implementations.
* **Initrd-Free Root Mounting:** Configured GRUB to pass `root=PARTUUID=...` directly to the Linux kernel, eliminating initramfs dependency on installed disks while supporting NVMe, SATA, and VirtIO block naming (`nvme0n1p2`, `sda2`, `vda2`).
* **Clean Multi-Machine Deployment:** Automated `/etc/machine-id` regeneration (`systemd-machine-id-setup`), dynamic UUID `/etc/fstab` generation, and `wheel` sudoers setup during installation.
