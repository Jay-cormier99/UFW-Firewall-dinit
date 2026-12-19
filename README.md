# UFW Firewall Setup — Artix (dinit) Playbook

> **Note:** Modular document. Independent of the main host playbook. Safe to run top-to-bottom without locking yourself out.

## Table of Contents

- [1. Install UFW and the dinit Service](#1-install-ufw-and-the-dinit-service)
- [2. Set Default Policies](#2-set-default-policies)
- [3. Allow Essential Services (CRITICAL STEP)](#3-allow-essential-services-critical-step)
- [4. Enable UFW (Now and at Boot)](#4-enable-ufw-now-and-at-boot)
- [5. Verify](#5-verify)
- [6. Optional: Install the GUI (gufw)](#6-optional-install-the-gui-gufw)
- [7. Managing Rules After the Fact](#7-managing-rules-after-the-fact)
- [8. Alternative Frontend: Desktop Launcher](#8-alternative-frontend-desktop-launcher)
- [Virtual Machine Manager / QEMU/KVM](#virtual-machine-manager-qemukvm)

## 1. Install UFW and the dinit Service

```bash
sudo pacman -S ufw ufw-dinit
```

`ufw-dinit` provides the dinit service script — without it, `dinitctl` can't manage UFW.

## 2. Set Default Policies

Deny all incoming traffic (blocks unsolicited connections):

```bash
sudo ufw default deny incoming
```

Allow all outgoing traffic (browsing, updates, etc.):

```bash
sudo ufw default allow outgoing
```

> **Why before enabling:** Rules must exist before UFW is activated, or you risk locking yourself out of services you need.

## 3. Allow Essential Services (CRITICAL STEP)

> ⚠️ **SSH Warning:** If you ever plan to connect to this laptop via SSH, you **MUST** allow it here, before enabling UFW. Once UFW is on, it blocks SSH by default — and if you're remote, you're locked out with no way back in.

Only uncomment if you need SSH into this laptop:

```bash
sudo ufw allow OpenSSH
```

Add any other services you need exposed (game servers, local web servers, etc.) in this step too, while the firewall is still permissive:

```bash
# Examples:
sudo ufw allow 8080/tcp      # local web server
sudo ufw allow 19132/udp     # Minecraft
```

## 4. Enable UFW (Now and at Boot)

Apply rules immediately:

```bash
sudo ufw enable
```

Register UFW to start at boot via dinit:

```bash
sudo dinitctl enable ufw
```

> **Why both:** `ufw enable` activates the rules in the running kernel. `dinitctl enable ufw` creates the boot-time symlink (`/etc/dinit.d/boot.d/ufw -> ../ufw`) so UFW comes up automatically on the next boot. They're independent mechanisms — you need both.

Expected output:

```text
Firewall is active and enabled on system startup
dinitctl: service already enabled.        ← or no output, both are fine
```

## 5. Verify

Two checks, both necessary:

```bash
# 1. Confirm UFW starts at boot (symlink must exist)
ls -l /etc/dinit.d/boot.d/ | grep ufw
# Expected: lrwxrwxrwx ... ufw -> ../ufw

# 2. Confirm rules are active right now
sudo ufw status verbose
# Expected: Status: active
```

Expected `ufw status verbose` output:

```text
Status: active
 Logging: on (low)
    Default: deny (incoming), allow (outgoing), disabled (routed)
    New profiles: skip
```

> ⚠️ **Do NOT use `dinitctl status ufw` as a verification step.** It will report *service not loaded* for a correctly enabled-but-not-started service, which is misleading. The two checks above are the authoritative ones — the symlink proves boot persistence, `ufw status` proves current activation.

## 6. Optional: Install the GUI (gufw)

```bash
sudo pacman -S gufw
```

`gufw` launches from the application menu without a terminal, using polkit for authentication. Cinnamon ships polkit by default, so it works out of the box.

## 7. Managing Rules After the Fact

If a service breaks (can't reach SSH, game server, web server), open the port without disabling the firewall:

```bash
# Allow a specific port
#sudo ufw allow 8080/tcp

# Allow a known service profile
#sudo ufw allow OpenSSH

# List current rules
#sudo ufw status numbered

# Delete a rule by number
#sudo ufw delete 3
```

Full reset (rare, but useful if you need to start over):

```bash
#sudo ufw reset
```

This disables UFW and clears all rules — you'll need to re-run sections 2–4 afterward.

**Verified:** Safe to run top-to-bottom. Rules apply before UFW activates, so no lockout risk. Boot persistence confirmed via symlink, not via `dinitctl status`.

To confirm it survives a reboot, the next time you restart you can run `sudo ufw status verbose` — it should already read `Status: active` without you doing anything.

Don't use `dinitctl status ufw` as a health check (per the playbook's warning) — the symlink + `ufw status` are your authoritative checks.

## 8. Alternative Frontend: Desktop Launcher

If you want the firewall in the app menu rather than a terminal, you have two options depending on your desktop environment.

### Option A — KDE Plasma (kcm_firewall)

Plasma 6 ships a firewall module that manages UFW directly. Drop a launcher into your local applications directory:

```bash
mkdir -p ~/.local/share/applications
cat > ~/.local/share/applications/firewall.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Firewall
Exec=kcmshell6 kcm_firewall
Icon=preferences-security-firewall
Categories=System;Settings;
Terminal=false
EOF
```

> ⚠️ **Requires KDE Plasma 6.** `kcmshell6` and the `firewall` KCM don't exist outside KDE. On Cinnamon/GNOME this command will fail with "command not found" — use Option B instead.

After creating the file, refresh the menu:

```bash
update-desktop-database ~/.local/share/applications
```

The first launch will prompt to trust the launcher (standard XDG behavior) — confirm it.

### Option B — Cinnamon / DE-agnostic (gufw wrapper)

Cinnamon has no equivalent built-in KCM, so wrap gufw in a launcher instead. gufw handles polkit authentication itself:

```bash
mkdir -p ~/.local/share/applications
cat > ~/.local/share/applications/firewall.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Firewall
Exec=gufw
Icon=security-firewall
Categories=System;Settings;
Terminal=false
EOF

update-desktop-database ~/.local/share/applications
```

> Note the different icon (`security-firewall` vs. `preferences-security-firewall`) — the KDE icon isn't installed on Cinnamon systems. If the launcher shows no icon, run `sudo pacman -S adwaita-icon-theme` and check with `gtk-launch firewall` from a terminal to diagnose.

### Verify either launcher

```bash
grep -l Exec ~/.local/share/applications/firewall.desktop
gtk-launch firewall    # should open the frontend
```

---

# Virtual Machine Manager / QEMU/KVM

Check the host; adjust interface names if they differ:

```bash
sudo ufw status verbose
sysctl net.ipv4.ip_forward
ip -br link
```

Expected `ip -br link` output — note your interface names, you'll need them in the next step:

```text
LO               UP  127.0.0.1/8 ::1/128
eth0             UP  192.168.1.42/24 192.168.1.1
wlp2s0           DOWN
virbr0          DOWN  192.168.122.1/24
virbr0-nic       DOWN
```

In this example, the external interface is `eth0` and the VM bridge is `virbr0`. If your interface is named differently (e.g. `enp3s0`, `wlp4s0`, `eno1`), substitute it below.

Allow VM traffic through UFW:

```bash
sudo ufw route allow in on virbr0 out on eth0
```

Allow VM DHCP and DNS requests to the host:

```bash
sudo ufw allow in on virbr0 to any port 67 proto udp
sudo ufw allow in on virbr0 to any port 53
```

Reload after changes:

```bash
sudo ufw reload
```
