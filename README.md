Nice project. You’re basically building a tiny, portable “offline internet” / intranet. Let’s do two things:

1. **Clean up + improve your content & links** (so you can reuse in a post/video description)
2. **Give you a practical step-by-step build plan**

---

## 1. Cleaned-up content (for your post / README / video description)

You can copy-paste and tweak this:

---

### Building My Own Portable Offline “Internet”

I’m putting together a portable, self-contained network that works **without the global internet**. Think of it as a tiny “internet in a box” with local services: chat, file sharing, media, docs, and even long-range radios.

**Goals**

* ❌ No internet required
* 📦 Self-contained & portable
* 🧩 Fully open source where possible
* 🔁 Reliable, with some power redundancy

---

### Hardware (pick a minimum set, then expand)

**Core (must-have)**

* **Server** – Anything from a Raspberry Pi to an old laptop / mini PC
* **Router / Access Point** – Preferably running **OpenWrt**
* **Switch** – If you need more Ethernet ports
* **Ethernet cables**
* **Power source** – mains + **UPS** or battery bank / inverter

**Mesh & radios (optional but cool)**

* **LoRa / Meshtastic radios** for long-range, low-bandwidth messaging
* **ESP32 boards** for Reticulum / sensor nodes
* **SDR (Software Defined Radio) equipment** if you want to **experiment** with private 4G/5G or other RF stuff *(always follow your local radio laws)*

**Storage**

* **NAS** or a simple external **HDD / SSD / USB flash drives**

**Nice-to-have**

* **3D printer** – to make mounts, cases, brackets, etc.

---

### Software Stack

(You don’t need *all* of these to start.)

**System & management**

* **OpenWrt** (router firmware)

  * 🌐 [https://openwrt.org/](https://openwrt.org/)
* **Portainer** (GUI for Docker container management)

  * 🐳 [https://portainer.io](https://portainer.io)

**Security & passwords**

* **KeePass** (local password manager – store all device/service logins)

  * 🔐 [https://keepass.info/download.html](https://keepass.info/download.html)

**Content & media (local “internet” apps)**

* **Kiwix** – offline Wikipedia and other content

  * 📚 [https://kiwix.org/en/applications/](https://kiwix.org/en/applications/)
* **Jellyfin** – self-hosted media server (movies, shows, music)

  * 🎬 [https://jellyfin.org/](https://jellyfin.org/)

**Networking & DNS**

* **Unbound / self-hosted DNS** – run your own DNS resolver (even if it’s just for your LAN)

  * Article for background: [https://xda-developers.com/reasons-run-dns-server-with-unbound/](https://xda-developers.com/reasons-run-dns-server-with-unbound/)

**Mesh / communications**

* **Reticulum / MeshChat** – delay-tolerant mesh networking over radios / serial / IP

  * 💬 [https://github.com/liamcottle/reticulum-meshchat](https://github.com/liamcottle/reticulum-meshchat)
* **Bitchat** – simple chat over the Reticulum network

  * 💬 [https://github.com/permissionlesstech/bitchat](https://github.com/permissionlesstech/bitchat)

**Radio / SDR (advanced / legal-aware area)**

* **SDR tools & guides** – for experimenting with RF and possibly private LTE/5G labs

  * 📡 [https://cemaxecuter.com](https://cemaxecuter.com)
  * ⚠️ Only experiment in legal frequency bands and follow your country’s regulations.

*(I’d avoid linking to “cartel” cellular infra guides publicly; stick to neutral, legal SDR/LTE lab resources.)*

---

### What I’m Doing

I’ll be:

* Building this stack step by step
* Testing it as a **portable offline network**
* Maybe doing a video series on the whole setup

This isn’t the full picture; I’ve probably forgotten some stuff.
**Comment anything else I should add.**

---

## 2. Step-by-step build guide

Use this as your actual implementation plan *and* as your video outline.

---

### Step 1 – Define your “offline internet” use cases

Decide what you *actually* want to do offline:

* Chat between devices?
* File sharing & backup?
* Watch local movies?
* Read Wikipedia / docs offline?
* Experiment with radios / mesh?

Pick 2–3 **must-have** services for v1 so you don’t get overwhelmed.

---

### Step 2 – Assemble a minimal hardware stack

For a first build, you can keep it tiny:

* 1× **Router/AP** with OpenWrt
* 1× **Server** (Pi 4 / mini PC / old laptop)
* 1× **Small switch** (optional if you need more ports)
* Some **Ethernet cables**
* Basic **UPS or big power bank + DC adapter**

You can add LoRa / SDR / NAS **later** once core works.

---

### Step 3 – Set up the router (OpenWrt)

1. Flash **OpenWrt** on a supported router.
2. Basic config:

   * Set LAN subnet, e.g. `192.168.50.0/24`
   * Enable DHCP on LAN
   * Create Wi-Fi SSID (e.g. `OffNet`) with WPA2/WPA3
3. If you want **no internet at all**:

   * Don’t connect WAN to anything
   * Or block WAN with firewall rules
4. Create static IP for your server, e.g. `192.168.50.10`.

This router is now your **offline core**.

---

### Step 4 – Prepare the server

1. Install a Linux server OS (e.g. **Ubuntu Server**).
2. Install **Docker** + **Portainer**:

   * Docker: `curl -fsSL https://get.docker.com | sh` (or use official docs)
   * Portainer: run the Portainer container and expose its web UI (usually port 9443).
3. Make sure you can open Portainer from a client on the LAN:

   * `https://192.168.50.10:9443`

Now you have a “service platform” for everything else.

---

### Step 5 – Deploy core services (your “apps”)

Using Portainer (or plain Docker), spin up:

1. **Local DNS / blocking (optional but nice)**

   * Either run **Unbound** container or use something like Pi-hole + Unbound.
   * Point your router’s DNS to this server (`192.168.50.10`).

2. **Jellyfin (media server)**

   * Map a folder with movies/TV/music from your HDD/SSD.
   * Access via `http://192.168.50.10:8096` on LAN.

3. **Kiwix (offline wiki)**

   * Run `kiwix-serve` (or a container) with downloaded ZIM files (e.g. Wikipedia).
   * Access via browser from clients.

4. **File sharing**

   * Simple: Samba/NFS shares on the server or NAS.
   * Fancy: Nextcloud in Docker (but heavier).

5. **Chat / mesh front-end**

   * Set up **Reticulum** & **MeshChat** somewhere (server and/or ESP32/radios).
   * Bitchat for simple terminal chat over Reticulum.

Lock all credentials in **KeePass** so you don’t lose logins.

---

### Step 6 – Add storage & backup

* Attach a **USB HDD/SSD** or dedicated **NAS**.
* Export:

  * A **media** share for Jellyfin
  * A **backups** share for configs, KeePass DB, etc.
* Periodically copy configs & data so you can rebuild if the server dies.

---

### Step 7 – Add radios & mesh (optional / advanced)

When core LAN works and you’re comfortable:

1. **Meshtastic / LoRa**

   * Program LoRa boards (e.g. T-Beam / T-Echo) with Meshtastic firmware.
   * Link them to phones via Bluetooth OR to your server via USB/serial.

2. **Reticulum nodes**

   * Install Reticulum on ESP32 boards / server.
   * Use radios / serial links between nodes for long-range, low-bandwidth comms.

3. **SDR / 4G/5G experiments** (be very careful here)

   * Use SDR hardware in a **lab environment**.
   * Only operate in **permitted bands** and follow your local regulations strictly.
   * Treat this as a radio-lab, not a “how to hide from surveillance” project.

---

### Step 8 – Make it portable

Once everything works on a table:

* Mount router + server + storage in a **small box / case**.
* Add:

  * Compact **UPS / LiFePO4 battery + DC outputs**
  * Short patch cables
  * Maybe a small display or status LEDs
* Print 3D **brackets / holders** for boards, antennas, fans.
* Stick a label with:

  * SSID & QR code for Wi-Fi
  * Local URLs like `http://media.local`, `http://wiki.local`, etc.

---

### Step 9 – Test real-world scenarios

Try:

* Watching movies from Jellyfin on multiple devices.
* Using chat over Reticulum/Meshtastic with no internet.
* Accessing offline Wikipedia via Kiwix.
* Running everything on battery for a few hours.
---


* Turn this into a **YouTube video script/outline**, or
* Help pick **exact hardware** (Pi vs NUC vs old laptop, router models, etc.) based on your budget.
