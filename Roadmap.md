# Roadmap

What's planned for AuricOS. Priorities can change; check the [CHANGELOG](https://github.com/Stlwtrs/AuricOS/blob/main/CHANGELOG.md) for what has shipped.

## Next

- [ ] **Physical hardware testing** across laptops and desktops
- [ ] **Signed ISO releases** with published checksums, for the v1.0 release

## Soon

- [ ] **Secure Boot support** (signed bootloader and kernel)
- [ ] **USBGuard integration,** with a device policy generated safely on first boot so your own keyboard isn't locked out
- [ ] **Per-service sandboxing** (`systemd-analyze security`), addressing Lynis BOOT-5264

## Later

- [ ] **Full-disk encryption** (LUKS) option in the installer
- [ ] **More desktop environments,** chosen in the installer, starting with KDE Plasma
- [ ] **Custom AppArmor profiles** for bundled applications
- [ ] **Automated ISO builds and tests** in CI
- [ ] **Publish AuricOS's tools to the AUR**

## Done

- [x] Live ISO with branded XFCE desktop
- [x] Calamares installer with automated hardening and cleanup
- [x] CachyOS BORE kernel
- [x] Hardening rounds 1 to 3 (Lynis 64 → 78)
- [x] CopyFix, hextcp and USBSnitch packaged and bundled
- [x] Hardening round 4: Copy Fail mitigation and bundled security tools
- [x] Automatic live-session login (live user removed during installation)
- [x] UEFI installation tested, including the fallback boot path