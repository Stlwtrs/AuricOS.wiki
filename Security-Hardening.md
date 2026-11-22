# Security Hardening

AuricOS is hardened by default: every control below is applied automatically by the installer. Each round of changes was measured with [Lynis](https://cisofy.com/lynis/) on a fresh installation.

## Threat Model

**AuricOS is designed to defend against:**

- Remote attackers reaching network services
- Malicious or compromised programs running as your user, trying to escalate to root or spy on other processes
- Malicious USB devices (BadUSB keystroke injectors, rogue network adapters)
- Tampering with system files and setuid programs
- Credential theft from memory dumps and weak passwords

**Out of scope:** an attacker who already has root, firmware or hardware implants, and well-resourced targeted attacks. AuricOS is a hardened desktop, not a high-assurance system like Qubes OS or Tails.

## Layers

| Layer | Controls |
|---|---|
| **Network** | ufw default-deny firewall, spoofing and redirect protection, unused protocols blocked, SSH disabled |
| **Kernel** | AppArmor, 25 hardened sysctl settings, core dumps off, risky modules blocked |
| **Accounts** | Locked root, strong password hashing, password-quality rules, restrictive default permissions |
| **Auditing** | auditd watching sensitive files, AIDE integrity checks, Lynis, arch-audit |
| **Monitoring** | CopyFix (page-cache tampering), USBSnitch (USB devices), hextcp (connections) |
| **Toolchain** | Compilers restricted to administrators |

Each setting is explained in the [Hardening Reference](Hardening-Reference).

## Measured Results

| Round | Changes | Lynis index |
|---|---|:--:|
| Baseline | Stock installation | **64** |
| 1 | Firewall, AppArmor, auditd, kernel and network sysctl, core dumps off | **72** |
| 2 | Login banner, umask, password hashing and quality, protocol blacklist, compiler restriction, sysstat | **75** |
| 3 | auditd ruleset, AIDE, ufw sysctl fix, SSH config permissions | **78** |
| 4 | `algif_aead` blocked (Copy Fail defense in depth), bundled CopyFix, USBSnitch and hextcp, AIDE database exclusion | **78** |

Round 4 didn't change the score because Lynis has no tests for these controls; they're verified with their own checks instead.

What each round changed and how it was verified is recorded in the repository's [`docs/hardening/`](https://github.com/Stlwtrs/AuricOS/tree/main/docs/hardening) folder.

## Why Not 100?

Lynis is a general-purpose scanner, and many of its checks suit servers rather than desktops. Every remaining suggestion was reviewed, and each was either accepted for a stated reason, identified as a false positive, or added to the roadmap:

| Suggestion | Decision | Reason |
|---|---|---|
| Separate `/home` and `/var` partitions | Accepted | Server-oriented; fixed partition sizes cause real problems on a desktop |
| Disable USB storage | Accepted | Breaks flash drives. USBSnitch alerts on USB devices instead |
| Password expiry | Accepted | NIST SP 800-63B advises against forced rotation |
| Remote logging host | Accepted | No log infrastructure on a personal desktop |
| Configuration management tools | Accepted | Meant for fleets of machines |
| DNS domain name | Accepted | Only meaningful on managed networks |
| Process accounting | Accepted | Not in official repos; auditd already covers command auditing for sensitive actions |
| `kernel.modules_disabled=1` | Accepted | Blocks all module loading, which breaks USB and Wi-Fi hot-plugging |
| Package audit tool | False positive | `arch-audit` is installed; Lynis doesn't detect it on Arch |
| Expired certificate | False positive | An unused, obsolete keyserver certificate shipped by `gnupg` |
| Harden systemd services | Roadmap | Per-service sandboxing is planned |

## A Deliberate Trade-off

A common hardening tip is to disable unprivileged user namespaces. AuricOS deliberately leaves them **enabled**, because Mullvad Browser, Tor Browser and LibreWolf use them for their sandboxes. Turning them off would weaken the browsers, the most attacked software on a desktop.

## Verify It Yourself

```bash
sudo ufw status verbose
sudo aa-status | head -3
sudo auditctl -l | wc -l
sysctl kernel.kptr_restrict
modprobe -n -v algif_aead
sudo lynis audit system --quick
```