# FAQ

**Is AuricOS ready for daily use?**
It's a v1.0 beta. The installer and hardened system work and are tested in virtual machines on both BIOS and UEFI, but physical-hardware testing is still in progress. Try it in a VM first.

**Is AuricOS more secure than Qubes OS or Tails?**
No, and it doesn't claim to be. Those projects are built for high-risk users and have years of expert review. AuricOS is a hardened everyday desktop: it closes common holes by default and documents every decision. See the threat model on [Security Hardening](Security-Hardening).

**Why Arch with a CachyOS kernel?**
Arch provides current packages and a simple, well-documented base. CachyOS's BORE scheduler kernel keeps the desktop responsive under load. Repository priority is set so only the kernel comes from CachyOS; everything else comes from Arch.

**Does AuricOS work with Secure Boot?**
Not yet. The bootloader and kernel aren't signed, so Secure Boot must be turned off. UEFI itself is supported and tested.

**Why XFCE?**
It's lightweight, stable and fully customizable. More desktop environments are planned.

**Why is the root account locked?**
A locked root account can't have its password guessed or stolen. You administer the system with `sudo`, which logs each use (auditd tracks it too).

**Why isn't SSH enabled?**
Every listening service is attack surface. Enable SSH only if you need it, and add a firewall rule for it.

**Why are offensive tools like Metasploit offered?**
AuricOS is built by and for people learning security, which includes practicing in CTFs and labs. They're optional: the installer's *Optional software* page selects them by default, and you can untick them. Use these tools only on systems you own or have permission to test.

**I skipped the optional tools, or installed offline. How do I add them later?**
```bash
sudo pacman -Syu metasploit wireshark-qt hashcat john hydra sqlmap gobuster impacket python-pwntools gdb smbclient torbrowser-launcher
```

**Does USBSnitch block malicious USB devices?**
No. It detects and alerts. Blocking is the job of USBGuard, which USBSnitch is designed to work alongside.

**Can I trust the AuricOS packages?**
They're built in clean chroots from tagged releases, source checksums are verified, and the PGP-signed sources (like AIDE) are checked against the upstream signing key. Everything is open source, so you can rebuild and compare.

**Was AI used to build AuricOS?**
Yes. Claude (Anthropic's AI assistant) helped draft much of the configuration. Every change was built, tested on fresh installs and verified, and the README says so openly.

**How can I support the project?**
Bug reports and testing on real hardware help the most. Donation options are in the [README](https://github.com/Stlwtrs/AuricOS#supporting-auricos).