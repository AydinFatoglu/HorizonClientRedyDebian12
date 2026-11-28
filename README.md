# Horizon Client-Ready Debian 12

Provisioning scripts for turning a fresh Debian 12 installation into a lightweight Openbox-based Omnissa/VMware Horizon thin client.

## What the installer configures

- LightDM with automatic sign-in
- Openbox and a minimal desktop session
- Horizon Client 2209 (8.7) dependencies and installer
- A dedicated `examuser` account
- Openbox autostart and configuration helpers

## Before running

Review `FirstInstall.sh` completely and replace every example server address, username and password with values appropriate for your environment. The script installs packages, creates a local user and changes display-manager configuration, so it should only be run on a disposable test machine first.

```bash
chmod +x FirstInstall.sh
sudo ./FirstInstall.sh
```

The referenced Horizon installer version is historical and its download URL or dependencies may no longer be available. For production use, update the package source and validate compatibility with your Horizon environment.
