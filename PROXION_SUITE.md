# Proxion: The Manual 🏛️

Welcome to the **Proxion Suite**. You have successfully deployed a world-class, private alternative to the centralized cloud. This document serves as the operator's manual for your 90+ application ecosystem.

## 🏗️ Core Architecture: The Proxion Principle
Proxion is built on a fundamental decoupling of **Computation** and **State**:

1.  **Computation (The Engine)**: All applications are containerized via Docker. This makes them isolated, easy to update, and platform-independent.
2.  **State (The Memory)**: All persistent data, configurations, databases, and logs are stored on the **Proxion Drive (P:)**.
3.  **The Keyring (The Identity)**: Your security is handled by a local **Resource Server** using **Capability Tokens** (Phase 5 compliant).

> [!IMPORTANT]
> **Drive P:** is the single source of truth. If you move this drive to another machine running the Proxion Keyring, your entire 85-app digital existence will wake up exactly where you left it.

---

## 🚀 Management & Operations

### 1. The Proxion Command Center (CLI)
The `proxion` CLI is your primary interface for suite orchestration:

*   `proxion suite status`: Checks if **Drive P:** is online and counts running containers.
*   `proxion suite ls`: Lists all 85+ available integrations.
*   `proxion suite up all`: Mounts **Drive P:** and starts your entire digital ecosystem.
*   `proxion suite up [app]`: Starts a specific app (e.g., `proxion suite up steam-headless`).
*   `proxion suite down all`: Stops all containers.

### 2. The Proxion Dash (Unified Gateway)
Your **Homarr-powered Dashboard** (active at port 3003) is your visual control room. It is auto-synchronized with your app registry.

*   **Categorization**: Apps are grouped by **Gaming**, **Media**, **Social**, **Productivity**, **Home**, **Security**, and **System**.
*   **Status Monitoring**: Integrated widgets for **DashDot** and **Netdata** give you real-time vitals.
*   **One-Click Access**: Every app is configured with its correct port and path on **Drive P:**.

---

## 🎮 Entertainment & Gaming
The **Gaming Pack** allows you to host and stream your own games:
*   **Steam-Headless**: Remote gaming and streaming.
*   **RomM & EmulatorJS**: Management and browser-based play for retro collections.
*   **Pterodactyl**: A professional panel for hosting game servers (Minecraft, Valheim, etc.).

---

## 🛡️ Security & Privacy

### 1. The Authelia SSO Wall
Your suite is protected by **Authelia** (port 9091). You can enforce **2FA (YubiKey/TOTP)** across all 85+ apps.

### 2. Physical Key Handshaking
To link a new device (Phone/Extension), use the **Handshake QR** on the Dashboard. This uses the **Proxion Protocol** to securely grant a device-specific **Capability Token**.

---

## 💾 Redundancy & Recovery (The Sentinel Plan)

### 1. Real-Time Mirroring
We use **Syncthing** to mirror **Drive P:** to other devices over your secure **WireGuard tunnel**. 

### 2. Encrypted Snapshots
**Kopia** (port 51515) handles deduplicated, encrypted backups of your entire drive. We recommend setting up an automated snapshot every 24 hours.

### 3. Total Recovery
In the event of hardware failure: restore `P:/` data and run `proxion suite up all`.

---

## 🛠️ The Global Registry (85+ Apps)
Your suite now covers:
*   **Gaming**: Steam-Headless, RomM, EmulatorJS, Pterodactyl.
*   **Home**: Home Assistant, Homebox.
*   **Social**: Mastodon, Matrix/Synapse, Lemmy, Pixelfed, Mattermost, Monica PRM.
*   **Media**: Jellyfin, Plex, Sonarr, Radarr, Lidarr, Bazarr, Readarr, Tdarr, Kavita, Audiobookshelf.
*   **Productivity**: Vikunja, Stirling-PDF, Mealie, SilverBullet, IT-Tools, CyberChef.
*   **Finance**: Firefly III, Actual Budget, Ghostfolio, Wallos.
*   **Security**: Authelia, Vaultwarden, PiAlert, Kopia.

**Welcome to the future of digital existence. Professional. Portable. Private.**
