# Roadmap

What's planned for AuricOS. Priorities can change; check the [CHANGELOG](https://github.com/Stlwtrs/AuricOS/blob/main/CHANGELOG.md) for what has shipped.

## Next

- [ ] **Automatic live-session login:** replace the live account form with a temporary `liveuser`, removed during installation
- [ ] **Confirm hardening round 4** (Lynis score with `algif_aead` blocked and the bundled tools)

## Soon

- [ ] **UEFI install testing** and Secure Boot investigation
- [ ] **Physical hardware testing** across laptops and desktops
- [ ] **USBGuard integration,** with a device policy generated safely on first boot so your own keyboard isn't locked out
- [ ] **Per-service sandboxing** (`systemd-analyze security`), addressing Lynis BOOT-5264
- [ ] **Signed ISO releases** with published checksums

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