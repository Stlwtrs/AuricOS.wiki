<div align="center">

<img src="https://raw.githubusercontent.com/Stlwtrs/AuricOS/main/docs/logo.png" alt="AuricOS logo" width="360">

# AuricOS Wiki

**A security-hardened, Arch-based desktop distribution with a custom graphical installer.**

</div>

Welcome to the AuricOS wiki. The [README](https://github.com/Stlwtrs/AuricOS) gives the overview. This wiki explains how AuricOS works, why each security decision was made, and how to build, install and troubleshoot it.

> **Status:** v1.0 beta, in active development. The live ISO, installer and hardened installed system work and are tested in QEMU/KVM. Pre-built ISOs are not published yet, so AuricOS is currently [built from source](Building-from-Source).

## Start Here

| If you want to... | Read |
|---|---|
| Install AuricOS | [Installation](Installation) |
| Know what to do after installing | [First Steps](First-Steps) |
| Understand the security model | [Security Hardening](Security-Hardening) |
| Learn what each kernel setting does | [Hardening Reference](Hardening-Reference) |
| Use the included security tools | [Bundled Tools](Bundled-Tools) |
| Build the ISO yourself | [Building from Source](Building-from-Source) |
| See how the installer works | [Installer Pipeline](Installer-Pipeline) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Get quick answers | [FAQ](FAQ) |
| See what's next | [Roadmap](Roadmap) |

## AuricOS at a Glance

| | |
|---|---|
| **Base** | Arch Linux, rolling release |
| **Kernel** | CachyOS `linux-cachyos-bore` |
| **Desktop** | XFCE with a custom gold-and-navy theme |
| **Installer** | Calamares 3.4, branded, with automated hardening |
| **Security** | Default-deny firewall, AppArmor, auditd, AIDE, 25 kernel and network controls, locked root account |
| **Measured with** | Lynis: hardening index raised from 64 to 78 |
| **Bundled tools** | CopyFix, hextcp, USBSnitch, Lynis, arch-audit and Nmap, plus optional Metasploit, Wireshark and more |
| **Browsers** | Mullvad Browser, LibreWolf, and optionally Tor Browser |

## The Name

AuricOS is named after Auric ore from the Calamity Mod for Terraria: late-game material that is the gold standard of the mod's arsenal. That's the bar AuricOS aims for, and where its gold theme comes from.