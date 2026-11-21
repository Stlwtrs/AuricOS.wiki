# First Steps

Do these once, right after your first login.

## 1. Update the system

A fresh install ships without package lists, so download them and apply updates:

```bash
sudo pacman -Syu
```

Always use `-Syu` together. Installing packages after only `-Sy` can leave a partly upgraded system that breaks.

## 2. Create the file integrity baseline

[AIDE](Bundled-Tools#aide) detects changes to system files by comparing them against a baseline. The baseline must be created on your finished system, because the installer changes thousands of files:

```bash
sudo aide --init
sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz
sudo systemctl enable --now aidecheck.timer
sudo aide --check
```

`--init` takes a few minutes. The final check should report no differences. Run `--init` and the `mv` again after large updates, or every update will show up as a change.

## 3. Check the security status

```bash
sudo ufw status                    # Status: active
systemctl is-active auditd apparmor usb-snitch copyfix.timer
sudo passwd -S root                # root L  (locked)
```

## 4. Run a security audit

```bash
sudo lynis audit system --quick
```

The hardening index should be around 78. See [Security Hardening](Security-Hardening) for what Lynis checks and why some suggestions are deliberately not applied.

## 5. Get to know the tools

- `sudo copyfix` checks setuid programs for in-memory tampering.
- `hextcp -p` shows open network connections and the programs behind them.
- `usb-snitch --list` audits connected USB devices. Plug one in to see a live alert.

Details are on the [Bundled Tools](Bundled-Tools) page.

## Good habits

- **Administer with `sudo`.** The root account is locked on purpose.
- **Keep the firewall on.** To allow an incoming service, add a specific rule (`sudo ufw allow 22/tcp`) rather than disabling ufw.
- **SSH is off by default.** Enable it only if you need it: `sudo systemctl enable --now sshd`.
- **Read alerts.** A USBSnitch "high risk" notification or a CopyFix "TAMPERED" result is worth investigating.