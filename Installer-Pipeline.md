# Installer Pipeline

AuricOS uses [Calamares](https://calamares.io/) 3.4 with a custom module sequence. Configuration lives in `airootfs/etc/calamares/` in the repository.

## Sequence

```text
show:  welcome → locale → keyboard → partition → users → summary

exec:  partition → mount → unpackfs → shellprocess@kernel → shellprocess@cleanup
       → machineid → fstab → locale → keyboard → localecfg → users
       → shellprocess@lockroot → networkcfg → hwclock → initcpiocfg → initcpio
       → grubcfg → bootloader → umount

show:  finished
```

## What Each Custom Stage Does

### `unpackfs`
Copies the live system's compressed root filesystem (`airootfs.sfs`) to the target disk.

### `shellprocess@kernel` (outside the target)
archiso keeps the kernel outside the compressed filesystem, so this stage copies it from the ISO into the new system's `/boot`.

### `shellprocess@cleanup` (inside the target)
Turns a copy of the live system into a clean, hardened installed system:

- **Removes live-only parts:** archiso's initramfs override, root autologin, the live account form, the `pacman-init` keyring mount, mirror-selection and accessibility services, and archiso's permissive SSH settings
- **Removes build artifacts:** the local package repository and its `pacman.conf` entry, so installed systems update only from public mirrors
- **Removes the installer** and swaps in a panel layout without the "Install AuricOS" launcher
- **Initializes a fresh pacman keyring**
- **Applies hardening:** enables ufw, AppArmor, auditd, sysstat, CopyFix and USBSnitch; installs the login banner; sets umask and password hashing; enables `pam_pwquality`; restricts compilers; fixes ufw's `log_martians` override; locks down `sshd_config`; excludes AIDE's own database from checks
- **Fixes a package database quirk** left by the build host's newer pacman

### `shellprocess@lockroot` (after `users`)
Locks the root account and sets the new user's shell to zsh. It runs **after** the `users` module because that module would otherwise set a root password again. Finding that ordering problem is described in the README's lessons learned.

## Module Configuration

| File | Purpose |
|---|---|
| `settings.conf` | The sequence above, plus custom `shellprocess` instances |
| `users.conf` | No root password, minimum 8-character passwords, `wheel` as the sudo group, `auricos` as the default hostname |
| `grubcfg.conf` | Adds the AppArmor `lsm=` kernel parameter |
| `initcpio.conf` | Builds an initramfs for every installed kernel |
| `bootloader.conf` | GRUB for BIOS and UEFI, with `AuricOS` as the EFI entry name |
| `unpackfs.conf` | Location of the live root filesystem |

## Branding

`branding/auricos/` holds the sidebar colours, logo, and `show.qml`, the slideshow shown during installation.

## Why Files Are Staged, Not Shipped

Some files, such as `/etc/issue`, belong to Arch packages. Shipping them directly in the ISO would conflict with those packages. AuricOS stages its versions under `/usr/share/auricos/` and the cleanup stage copies them into place, working with the package manager instead of against it.