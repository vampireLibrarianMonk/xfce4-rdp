# XFCE4 + XRDP + Chrome (Ubuntu) — Minimal Setup Guide

This README documents a **simple, production‑safe setup** for running a lightweight **XFCE4 desktop over XRDP** on an Ubuntu server / cloud instance (e.g. EC2), accessed securely via **SSH tunneling**, with **Snap Firefox removed**, **Google Chrome installed**, and **fonts fixed** so Streamlit and web apps render correctly.

> This guide intentionally avoids unnecessary XFCE customization or complex desktop tweaks. Most defaults are used.

---

## Target Outcome

- XFCE4 desktop available via RDP
- XRDP listening on **3389 (local only)**
- RDP accessed via **SSH tunnel (3390 → 3389)**
- Snap Firefox removed (unstable under XRDP)
- Google Chrome installed (non‑snap)
- Required fonts installed so **Streamlit icons render correctly**

---

## 1. Base System Update

```bash
sudo apt update && sudo apt -y upgrade
```

---

## 2. Install XFCE4 (Simple / Minimal)

Install the core XFCE desktop with common utilities:

```bash
sudo apt install -y xfce4 xfce4-goodies
```

> No manual XFCE configuration or desktop tuning is required.

---

## 3. Install XRDP (with Xorg backend)

```bash
sudo apt install -y xrdp xorgxrdp
```

Enable and start XRDP:

```bash
sudo systemctl enable xrdp
sudo systemctl restart xrdp
```

Verify it is listening:

```bash
sudo ss -tulpn | grep 3389
```

---


## 4. SSH Tunnel for RDP Access

From your **local machine**:

```bash
ssh -N -L 3390:localhost:3389 flaniganp@<server-ip>
```

Then connect your RDP client to:

```
localhost:3390
```

---

## 5. Remove Snap Firefox (Required)

Snap Firefox is unreliable under XRDP/XFCE.

```bash
sudo snap remove firefox
```

(Optional but recommended):
```bash
sudo apt purge -y snapd
sudo rm -rf ~/snap /var/snap /var/lib/snapd /var/cache/snapd
```

---

## 6. Install Firefox (Non‑Snap, Optional)

If Firefox is needed, install the Mozilla APT build:

```bash
sudo add-apt-repository -y ppa:mozillateam/ppa
sudo apt update
sudo apt install -y firefox
```

Pin to prevent Snap reinstallation:

```bash
sudo tee /etc/apt/preferences.d/firefox <<'EOF'
Package: firefox*
Pin: release o=LP-PPA-mozillateam
Pin-Priority: 1001
EOF
```

---

## 7. Install Google Chrome (Recommended Browser)

```bash
wget -q https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome-stable_current_amd64.deb
rm -f google-chrome-stable_current_amd64.deb
```

Launch:
```bash
google-chrome &
```

---

## 8. Install Fonts (Fixes Streamlit Icons)

Minimal Ubuntu images lack required UI fonts.

```bash
sudo apt install -y \
  fonts-noto \
  fonts-noto-color-emoji \
  fonts-roboto \
  fonts-dejavu \
  fontconfig
```

Rebuild font cache:

```bash
fc-cache -fv
```

Restart Chrome after installing fonts.

---

## 9. Create User and add to SUDO

```bash
sudo adduser USERNAME
```

Add user to sudo

```bash
sudo usermod -aG sudo USERNAME
```

---

## 10. Copy existing connecting key from default user (ubuntu) to new USERNAME

```bash
sudo mkdir -p /home/USERNAME/.ssh
sudo cp /home/ubuntu/.ssh/authorized_keys /home/USERNAME/.ssh/authorized_keys
sudo chown -R USERNAME:USERNAME /home/USERNAME/.ssh
sudo chmod 700 /home/USERNAME/.ssh
sudo chmod 600 /home/USERNAME/.ssh/authorized_keys
```

---

## 11. PuTTY + Pageant Setup (Basic, EC2 + XRDP)

This section documents the **minimal PuTTY configuration** required to connect as a new user (example: `USERNAME`) using **Pageant for key management** and an **SSH tunnel for RDP**.

This mirrors the screenshots exactly and avoids advanced options.

---

### Prerequisites

- PuTTY installed
- Pageant installed
- EC2 private key already converted to `.ppk`
- XRDP running on the instance (port 3389, localhost-only)

---

### 11.1 Start Pageant and Load Key

1. Launch **Pageant**
2. Click **Add Key**
3. Select the `.ppk` file used when the EC2 instance was created
4. Confirm the key appears in the Pageant window

> Pageant must remain running for the session.

---

### 11.2 PuTTY → Session

1. Open **PuTTY**
2. In **Session**:
   - **Host Name (or IP address)**:
     ```
     <EC2_PUBLIC_IP>
     ```
   - **Port**:
     ```
     22
     ```
   - **Connection type**: `SSH`

(Optional) Enter a name under **Saved Sessions** and click **Save**.

---

### 11.3 PuTTY → Connection → Data

1. Navigate to:
   ```
   Connection → Data
   ```
2. Set:
   ```
   Auto-login username: USERNAME
   ```

---

### 11.4 PuTTY → Connection → SSH → Auth

1. Navigate to:
   ```
   Connection → SSH → Auth
   ```
2. Ensure:
   - **Allow agent forwarding** is checked
3. Do **not** select a private key file here

> Pageant provides the key automatically.

---

### 11.5 PuTTY → Connection → SSH → Tunnels

1. Navigate to:
   ```
   Connection → SSH → Tunnels
   ```
2. Under **Add new forwarded port**:
   - **Source port**:
     ```
     3390
     ```
   - **Destination**:
     ```
     localhost:3389
     ```
3. Select:
   - `Local`
   - `Auto`
4. Click **Add**

You should see:
```
L3390  localhost:3389
```

---

### 11.6 PuTTY → Connection (Keepalives)

1. Navigate to:
   ```
   Connection
   ```
2. Set:
   ```
   Seconds between keepalives: 45
   ```

This prevents SSH disconnects during RDP use.

---

### 11.7 Save and Connect

1. Return to **Session**
2. Select the saved session name
3. Click **Save**
4. Click **Open**
5. Accept the host key prompt if shown

You should log in **without a password prompt** (key-based via Pageant).

Leave the PuTTY window open.

---

### 11.8 RDP Connection

Open your RDP client and connect to:
```
localhost:3390
```

Login with:
- **Username**: `USERNAME`
- **Password**: Linux user password (not the SSH key)

---
