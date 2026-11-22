# Troubleshooting

Problems found during AuricOS development and testing, with their fixes. If yours isn't here, [open an issue](https://github.com/Stlwtrs/AuricOS/issues).

## Installation

**The virtual machine shows a black screen or is very slow.**
Use KVM acceleration and the virtio display: `-enable-kvm -cpu host -vga virtio`. Without `-enable-kvm`, QEMU emulates the CPU in software.

**Typing `'` or `"` does nothing, or produces accented letters.**
An "international" keyboard layout is selected, where those keys are dead keys for accents. Type the key followed by Space to get the character, or switch to plain English (US): `sudo localectl set-x11-keymap us`.

**The USB drive won't boot, or the computer says the image is not signed.**
Secure Boot is probably on. Turn it off in your firmware settings; AuricOS doesn't support Secure Boot yet.

**After installing on a UEFI computer, it boots to a firmware screen instead of AuricOS.**
Some firmware loses or ignores boot entries. AuricOS installs a fallback copy of its bootloader, so choosing the drive itself (not an "AuricOS" entry) from the firmware's boot menu should work. If it doesn't, please [open an issue](https://github.com/Stlwtrs/AuricOS/issues) with your computer's model.

**The installer won't accept my password.**
Passwords must be at least 8 characters. Empty passwords are rejected on purpose.

**The installer slideshow area is blank.**
The slideshow file failed to load. On a development build, check `/root/.cache/calamares/session.log` in the live session for QML errors.

## After Installation

**`pacman -S` fails with "database file does not exist".**
A fresh install has no package lists yet. Run `sudo pacman -Syu` first.

**pacman prints `unknown key '%INSTALLED_DB%'` warnings.**
These came from a pacman version mismatch in early builds and are fixed in the installer. On an older install, clear them with:
```bash
sudo sed -i '/^%INSTALLED_DB%$/,/^$/d' /var/lib/pacman/local/*/desc
```

**`aide --check` reports differences right after installing.**
The baseline doesn't exist yet or is out of date. Create it as described in [First Steps](First-Steps), and recreate it after large updates.

**`su` asks for a root password that I never set.**
The root account is locked by design. Use `sudo` from your own account instead.

**A program can't be compiled, "Permission denied" on `gcc`.**
Compilers are restricted to the `wheel` group. Your installer-created account is in `wheel`; if this happens on another account, add it with `sudo usermod -aG wheel <user>` and log in again.

**I need to accept incoming connections (for example SSH).**
The firewall blocks incoming connections by default. Allow just the port you need: `sudo ufw allow 22/tcp`.

## Bundled Tools

**USBSnitch doesn't show notifications.**
1. Check the service: `systemctl status usb-snitch`. It should be `active (running)`.
2. Send a test: `sudo usb-snitch --test-notification`.
3. Watch the log while plugging in a device: `journalctl -u usb-snitch -f`. If devices appear in the log but no notification shows, your desktop's notification service may be missing.

**`status=203/EXEC` when starting a service.**
systemd couldn't run the program: it's missing, not executable, or doesn't start with a valid `#!` line. `journalctl -u <service>` names the exact cause.

**CopyFix reports files as `unsupported` in the live session.**
Expected. The live ISO runs from `squashfs`/`overlay`, which have no separate disk copy to compare against. On an installed system, files are checked normally.

**hextcp `-p` shows no process names.**
Run it with `sudo`. Without root, only your own processes can be mapped to sockets.