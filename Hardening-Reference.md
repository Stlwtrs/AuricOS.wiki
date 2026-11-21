# Hardening Reference

What each AuricOS security setting does and why it's there. File paths are on an installed system.

## Kernel Settings

From `/etc/sysctl.d/99-auricos-hardening.conf`. Check any value with `sysctl <name>`.

### Information leaks

| Setting | Value | What it does |
|---|:--:|---|
| `kernel.kptr_restrict` | 2 | Hides kernel memory addresses (for example in `/proc/kallsyms`) from everyone. Exploits often need these addresses to defeat KASLR, the kernel's address randomization |
| `kernel.dmesg_restrict` | 1 | Only administrators can read the kernel log, which can also leak addresses and hardware details |

### Process isolation

| Setting | Value | What it does |
|---|:--:|---|
| `kernel.yama.ptrace_scope` | 1 | A process can only debug (ptrace) its own child processes. Stops a compromised program from reading the memory of your other programs, such as a browser or password manager |
| `kernel.perf_event_paranoid` | 3 | Restricts performance monitoring, a past source of kernel vulnerabilities. Value 3 fully blocks unprivileged use on kernels with that patch; on others it behaves like 2 |
| `fs.suid_dumpable` | 0 | Setuid programs never write core dumps, which could contain secrets read with elevated privileges |

### BPF

| Setting | Value | What it does |
|---|:--:|---|
| `kernel.unprivileged_bpf_disabled` | 1 | Only administrators can load BPF programs. Bugs in the BPF verifier have repeatedly led to privilege escalation |
| `net.core.bpf_jit_harden` | 2 | Hardens the BPF just-in-time compiler for all users against JIT-spraying attacks |

### Filesystem

| Setting | Value | What it does |
|---|:--:|---|
| `fs.protected_fifos` | 2 | Blocks opening another user's FIFO in world-writable sticky directories like `/tmp` |
| `fs.protected_regular` | 2 | The same protection for regular files, stopping attacks where a file is pre-created in `/tmp` to hijack a program's output |

### Attack surface

| Setting | Value | What it does |
|---|:--:|---|
| `kernel.sysrq` | 0 | Disables the "magic SysRq" key combinations, which give anyone at the keyboard low-level control |
| `dev.tty.ldisc_autoload` | 0 | Stops unprivileged users from loading TTY line-discipline modules, the route used by several past kernel exploits |

### Network

| Setting | Value | What it does |
|---|:--:|---|
| `net.ipv4/6.conf.*.accept_redirects` | 0 | Ignores ICMP redirects, which an attacker on your network can use to reroute your traffic through them |
| `net.ipv4.conf.*.send_redirects` | 0 | A desktop is not a router, so it never sends redirects |
| `net.ipv4.conf.*.accept_source_route` | 0 | Rejects packets that dictate their own route |
| `net.ipv4.conf.*.rp_filter` | 1 | Drops packets with source addresses that couldn't arrive on that interface (spoofing protection) |
| `net.ipv4.conf.*.log_martians` | 1 | Logs packets with impossible source addresses. AuricOS also fixes ufw's own config, which otherwise turns this off |
| `net.ipv4.tcp_syncookies` | 1 | Keeps TCP working during a SYN flood |
| `net.ipv4.icmp_echo_ignore_broadcasts` | 1 | Ignores broadcast pings, preventing use in amplification attacks |

## Blocked Kernel Modules

From `/etc/modprobe.d/auricos-blacklist.conf`. Each is set to `install <module> /bin/false`, so it can never load.

| Module | Why it's blocked |
|---|---|
| `dccp`, `sctp`, `rds`, `tipc` | Rarely used network protocols with a history of kernel vulnerabilities. Desktops don't need them |
| `firewire-core`, `firewire-ohci`, `firewire-sbp2` | FireWire allows direct memory access from attached devices |
| `algif_aead` | The interface abused by Copy Fail (CVE-2026-31431). The kernel is patched; blocking it is defense in depth |

## Firewall

ufw is enabled with **deny incoming, allow outgoing**. Nothing on the network can connect to your machine unless you add a rule.

## Mandatory Access Control

AppArmor is enabled through the kernel command line (`lsm=...,apparmor,...`), which the installer adds to GRUB. Profiles confine supported programs to the files and capabilities they need. Check with `sudo aa-status`.

## Accounts and Passwords

| Control | Setting | Why |
|---|---|---|
| Root account | Locked (`passwd -l root`) | No root password to guess or steal; administration goes through `sudo` and the `wheel` group |
| Password hashing | yescrypt, cost factor 7 | About 4 times the default work per guess, slowing offline cracking |
| Password quality | `pam_pwquality`: minimum 8, dictionary and username checks, max 3 repeats | Rejects weak passwords when you change your password |
| Default permissions | `umask 027` | New files aren't readable by other users |
| Login banner | `/etc/issue` | Authorized-use warning |
| Core dumps | Disabled | Crash dumps can contain passwords and keys |

## Auditing

**auditd** logs changes to sensitive files. Search events by key with `sudo ausearch -k <key> -i`:

| Key | Watches |
|---|---|
| `identity` | `/etc/passwd`, `group`, `shadow`, `gshadow` |
| `sudoers` | `/etc/sudoers`, `/etc/sudoers.d/` |
| `pam` | `/etc/pam.d/`, `/etc/security/` |
| `sshd` | `/etc/ssh/sshd_config` |
| `hardening` | `/etc/sysctl.d/`, `/etc/modprobe.d/` |
| `firewall`, `apparmor`, `systemd` | ufw, AppArmor and systemd unit configuration |
| `sudo_exec` | Every use of `sudo` |
| `modules` | Kernel modules being loaded or removed |

**AIDE** keeps a fingerprint of system files and checks them on a schedule. See [First Steps](First-Steps).

## Toolchain

Compilers (`gcc`, `cc`, `as`, `ld`, `clang`) can only be run by the `wheel` group. A compromised normal account can't build exploit code on the machine. A pacman hook re-applies this after every compiler update.