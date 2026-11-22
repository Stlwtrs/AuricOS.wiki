# Bundled Tools

AuricOS ships three original security tools, installed as Arch packages built from their own repositories, alongside established defensive and offensive tooling.

## AuricOS Tools

### CopyFix

**Detects page-cache tampering of executables**, the footprint of the Copy Fail kernel exploit (CVE-2026-31431). It compares each setuid program's cached contents with its on-disk contents, byte for byte.

```bash
sudo copyfix               # check every setuid/setgid binary
sudo copyfix --processes   # also list processes running deleted or in-memory executables
```

On AuricOS, `copyfix.timer` runs a check every hour; read the results with `journalctl -u copyfix`. Source and documentation: [Stlwtrs/CopyFix](https://github.com/Stlwtrs/CopyFix).

### hextcp

**Decodes the kernel's socket tables in pure Bash**, for systems where `netstat`, `ss` and `lsof` aren't available.

```bash
hextcp                     # listening and connected TCP sockets, IPv4 and IPv6
sudo hextcp -a -p          # every state, with the owning process (like netstat -tanp)
hextcp -U                  # UDP
hextcp -j | jq .           # JSON output
```

Source and documentation: [Stlwtrs/hextcp](https://github.com/Stlwtrs/hextcp).

### USBSnitch

**Real-time USB alerts with BadUSB detection.** Each time a USB device is connected, USBSnitch shows a notification with what the device really is, based on the interfaces it declares, and flags risky combinations such as a "flash drive" that is secretly a keyboard.

```bash
usb-snitch --list                 # audit connected devices
sudo usb-snitch --test-notification
journalctl -u usb-snitch -f       # follow alerts
```

The `usb-snitch` service runs from first boot. Without USBGuard it alerts only; with USBGuard it also reports whether each device was allowed or blocked. Source and documentation: [Stlwtrs/USBSnitch](https://github.com/Stlwtrs/USBSnitch).

## Defensive Tools

| Tool | Purpose | Try |
|---|---|---|
| **Lynis** | Security audit with a hardening score | `sudo lynis audit system --quick` |
| **arch-audit** | Lists installed packages with known security advisories | `arch-audit` |
| <a name="aide"></a>**AIDE** | File integrity monitoring | `sudo aide --check` |
| **auditd** | Kernel audit logging | `sudo ausearch -k sudoers -i` |
| **AppArmor** | Mandatory access control | `sudo aa-status` |
| **ufw** | Firewall | `sudo ufw status verbose` |
| **rkhunter** | Rootkit scanner | `sudo rkhunter --check` |

## Offensive and Analysis Tools

For CTFs, labs and authorized testing only. Tools marked *optional* come from the installer's **Optional software** page (selected by default) and are downloaded during installation; the rest are always installed.

| Category | Tools |
|---|---|
| Recon and network | Nmap, tcpdump, Wireshark *(optional)* |
| Exploitation | Metasploit Framework, sqlmap, Impacket *(optional)* |
| Passwords | John the Ripper, Hashcat, Hydra *(optional)* |
| Web | Gobuster *(optional)* |
| Exploit development | GDB, pwntools *(optional)* |
| File shares | smbclient *(optional)* |

If you skipped them or installed offline, add them later:

```bash
sudo pacman -Syu metasploit wireshark-qt hashcat john hydra sqlmap gobuster impacket python-pwntools gdb smbclient torbrowser-launcher
```

## Privacy

| Browser | Notes |
|---|---|
| **Mullvad Browser** | Tor Browser's anti-fingerprinting without the Tor network; pair it with a VPN |
| **Tor Browser** | Routes traffic through Tor. *Optional:* chosen on the installer's Software page; the launcher downloads and verifies Tor Browser the first time you open it |
| **LibreWolf** | Privacy-focused Firefox fork for everyday browsing |