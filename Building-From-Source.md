# Building from Source

AuricOS is built with [archiso](https://wiki.archlinux.org/title/Archiso). The build takes a few minutes once the packages are ready.

## Requirements

- An Arch-based host
- Packages: `archiso`, `devtools` (clean-chroot builds), `pacman-contrib` (`updpkgsums`), `git`, `qemu-desktop` (testing)
- The CachyOS repository and keyring, for the `linux-cachyos-bore` kernel

## 1. Get the source

```bash
git clone https://github.com/Stlwtrs/AuricOS.git
cd AuricOS
```

## 2. Build the custom packages

Some packages aren't in the official repositories, so they're built locally and served from a local repository at `/opt/auricos-repo`.

| Package | Source |
|---|---|
| `calamares`, `aide`, `mullvad-browser-bin`, `librewolf-bin` | The AUR |
| `copyfix`, `hextcp`, `usbsnitch` | `packages/` in this repository |

For each package:

```bash
cd <package-folder>
less PKGBUILD                 # read build scripts before running them
updpkgsums                    # fill in the source checksum
extra-x86_64-build            # build in a clean chroot
```

Clean-chroot builds link only against current official libraries, which avoids broken builds caused by your host's own packages. AuricOS's own packages also run their test suites during the build.

AUR packages with signed sources need the signer's PGP key first. Import it, check the fingerprint against the upstream project, and never use `--skippgpcheck`.

## 3. Create the local repository

```bash
sudo mkdir -p /opt/auricos-repo
sudo cp <package>-<version>-*.pkg.tar.zst /opt/auricos-repo/
sudo repo-add /opt/auricos-repo/auricos.db.tar.gz /opt/auricos-repo/*.pkg.tar.zst
```

Copy only the main packages, not `-debug` packages. The profile's build `pacman.conf` points at this repository.

## 4. Build the ISO

```bash
sudo mkarchiso -v -w work -o out .
```

The ISO is written to `out/`. To rebuild cleanly, delete `work/` first.

## 5. Test it

Always test on a **fresh** virtual disk, not just the live session:

```bash
qemu-img create -f qcow2 test.qcow2 20G
qemu-system-x86_64 -m 8192 -smp 4 -enable-kvm -cpu host -vga virtio \
  -boot d -cdrom out/<iso-name>.iso -drive file=test.qcow2,format=qcow2
```

Install, then boot the disk without the ISO and run the verification checklist in the [README](https://github.com/Stlwtrs/AuricOS#post-install-verification-checklist).

## Profile Layout

| Path | Contents |
|---|---|
| `packages.x86_64` | Every package in the ISO |
| `pacman.conf` | Repositories used during the build |
| `profiledef.sh` | ISO metadata and file permissions |
| `airootfs/` | Files copied into the live and installed system |
| `airootfs/etc/calamares/` | [Installer configuration](Installer-Pipeline) |
| `grub/`, `syslinux/`, `efiboot/` | Boot menus |
| `packages/` | PKGBUILDs for AuricOS's own tools |

## Tips

- **New executable files** need an entry in `profiledef.sh`'s `file_permissions`, or they lose their permissions in the ISO.
- **Don't ship files a package owns** (such as `/etc/skel/.zshrc`). The build fails with a file conflict. Stage the file and copy it in during installation instead.
- **Commit before every build**, so a broken change is easy to roll back.