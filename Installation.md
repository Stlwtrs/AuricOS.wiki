# Installation

AuricOS installs from a live ISO using a graphical installer. Pre-built ISOs aren't published yet, so first [build the ISO](Building-from-Source).

## Requirements

| | Minimum | Recommended |
|---|---|---|
| CPU | 64-bit x86 | 64-bit x86, 4 cores |
| RAM | 4 GB | 8 GB |
| Disk | 20 GB | 40 GB or more |
| Firmware | BIOS or UEFI | BIOS or UEFI (both tested in virtual machines) |
| Secure Boot | Must be turned off | Must be turned off |

> **Secure Boot:** AuricOS's bootloader and kernel aren't signed yet, so computers with Secure Boot turned on will refuse to start it. Turn Secure Boot off in your firmware settings before booting the USB drive. Secure Boot support is on the [Roadmap](Roadmap).

> **Warning:** choosing **Erase disk** in the installer deletes everything on the selected drive. Back up anything you need, and check the drive's size and name before continuing.

## Option 1: Virtual Machine (recommended first)

The safest way to try AuricOS is QEMU/KVM, the setup it is tested on.

```bash
# Create a blank 20 GB virtual disk
qemu-img create -f qcow2 auric.qcow2 20G

# Boot the ISO with the disk attached
qemu-system-x86_64 -m 8192 -smp 4 -enable-kvm -cpu host -vga virtio \
  -boot d -cdrom auricos.iso \
  -drive file=auric.qcow2,format=qcow2
```

After installing, shut down and boot the installed system **without** the ISO:

```bash
qemu-system-x86_64 -m 8192 -smp 4 -enable-kvm -cpu host -vga virtio \
  -drive file=auric.qcow2,format=qcow2
```

### Testing in UEFI mode

The commands above boot the VM in BIOS mode. To test UEFI, install the `edk2-ovmf` package, give the VM its own copy of the firmware settings file, and add the firmware to both commands:

```bash
cp /usr/share/edk2/x64/OVMF_VARS.4m.fd auric-vars.fd

qemu-system-x86_64 -m 8192 -smp 4 -enable-kvm -cpu host -vga virtio -machine q35 \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/edk2/x64/OVMF_CODE.4m.fd \
  -drive if=pflash,format=raw,file=auric-vars.fd \
  -boot d -cdrom auricos.iso \
  -drive file=auric.qcow2,format=qcow2
```

Keep using the same `auric-vars.fd` after installing: it holds the boot entry the installer creates. Inside the VM, `cat /sys/firmware/efi/fw_platform_size` prints `64` when booted in UEFI mode.

## Option 2: Real Hardware

1. Write the ISO to a USB drive (this erases the drive):
   ```bash
   sudo dd if=auricos.iso of=/dev/sdX bs=4M status=progress oflag=sync
   ```
   Replace `/dev/sdX` with your USB drive. Check it with `lsblk` first: writing to the wrong device destroys its data.
2. Turn off Secure Boot in your firmware settings (see the note above).
3. Boot from the USB drive using your firmware's boot menu (often F12, F8 or Esc at power-on).

Physical hardware testing is still in progress. Please [report](https://github.com/Stlwtrs/AuricOS/issues) what works and what doesn't.

## The Live Session

The ISO boots straight into a live desktop as the user `auric`. Nothing you do in the live session is saved, and the live user is removed during installation.

Launch **Install AuricOS** from the top panel to start the installer.

## Installer Walkthrough

| Page | What to do |
|---|---|
| **Welcome** | Choose your language |
| **Location** | Choose your region and time zone |
| **Keyboard** | Choose your layout. Pick plain *English (US)* unless you need another; "international" layouts make `'` and `"` dead keys |
| **Software** | Optional penetration-testing tools and Tor Browser, selected by default. They're downloaded during installation, so they need an internet connection; offline, they're skipped and the install still completes |
| **Partitions** | *Erase disk* is simplest. On UEFI systems it also creates a small FAT32 boot partition at `/boot/efi`. Advanced users can partition manually |
| **Users** | Your name, username, hostname (default `auricos`) and password. Passwords must be at least 8 characters |
| **Summary** | Review everything, then click **Install** |

During installation, a slideshow plays while the installer copies the system, installs the bootloader, and applies the [hardening and cleanup steps](Installer-Pipeline).

When it finishes, restart and remove the installation media.

## Next

Continue with [First Steps](First-Steps).