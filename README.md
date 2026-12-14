<div align="center">

# 🌐 LANverse

### LAN-Based All-in-One Collaboration Suite

**Video calls · Audio conferencing · Screen sharing · Group chat · File sharing** — all on your local network. No internet or cloud account needed.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/GUI-PySide6%20(Qt)-41CD52?logo=qt&logoColor=white)
![asyncio](https://img.shields.io/badge/Server-asyncio-informational)
![Protocols](https://img.shields.io/badge/Transport-TCP%20%2B%20UDP-orange)
![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey)

</div>

---

## 📑 Contents

[Why LANverse?](#-why-lanverse) · [Modules](#-the-5-modules) · [Architecture](#️-architecture) · [Protocol](#-protocol-reference) · [Screenshots](#-screenshots) · [Getting Started](#-getting-started) · [Using the App](#-using-the-app) · [Remote Access](#-using-it-beyond-your-lan) · [Troubleshooting](#-troubleshooting) · [Roadmap](#️-roadmap)

---

## ✨ Why LANverse?

Most collaboration tools send every frame and message through servers on the internet. LANverse keeps it all **inside your LAN**: one machine runs the server and everyone else on the network connects to it. That gives you:

- ⚡ **Low latency.** Media travels over raw UDP on the local network.
- 🔒 **Data stays local.** Nothing leaves your network.
- 📴 **Works offline.** Labs, classrooms, offices and hostels with no internet access still work.
- 🧩 **One window for everything.** Video, audio, screen, chat and files in a single app.

---

## 🧱 The 5 Modules

| # | Module | Transport | Highlights |
|---|--------|-----------|------------|
| 1 | 🎥 **Video Conferencing** | UDP `:5003` | OpenCV capture, low-latency streaming, SFU-style forwarding to all participants |
| 2 | 🎙️ **Audio Conferencing** | UDP `:5002` | PyAudio + NumPy, server-side **N-1 mixing** so you never hear your own echo |
| 3 | 🖥️ **Screen Sharing** | TCP `:5000` | `mss` capture, Pillow compression, single-presenter control |
| 4 | 💬 **Group Chat & Control** | TCP `:5000` | Login, presence, user list, real-time group chat |
| 5 | 📁 **File Sharing** | TCP `:5001` | Dedicated file server, concurrent uploads/downloads, progress bars |

---

## 🏗️ Architecture

```
                         ┌──────────────────────────────────────┐
                         │          LANverse Server             │
                         │        (server.py · asyncio)         │
                         │                                      │
   ┌──────────┐          │  TCP 5000  Command / Chat / Screen   │          ┌──────────┐
   │ Client A │◄────────►│  TCP 5001  File Transfer             │◄────────►│ Client B │
   └──────────┘          │  UDP 5002  Audio Mixer (N-1)         │          └──────────┘
                         │  UDP 5003  Video Forwarder (SFU)     │
                         └──────────────────┬───────────────────┘
                                            │
                                      ┌─────▼────┐
                                      │ Client C │
                                      └──────────┘
```

- **Custom binary protocol.** Each TCP message has a fixed header `!IHHQI` (magic number, version, message type, session ID, payload length) followed by a JSON payload. UDP media packets carry an 8-byte session ID prefix.
- **Async server.** `server.py` runs four `asyncio` servers in one background thread, so many clients are handled without a thread per connection.
- **Multi-threaded client.** `client.py` runs capture, playback and network I/O in separate `QThread`s, which keeps the PySide6 UI responsive.

---

## 📡 Protocol Reference

**TCP control header** (`!IHHQI`, 20 bytes, followed by a JSON payload):

| Field | Size | Value |
|-------|------|-------|
| Magic number | 4 bytes | `0xDEADBEEF` |
| Version | 2 bytes | `0x0100` (v1.0) |
| Message type | 2 bytes | See below |
| Session ID | 8 bytes | Assigned at login |
| Payload length | 4 bytes | Length of the JSON body |

| Message types | Range |
|---------------|-------|
| Authentication | 1–3 |
| Heartbeat | 10 |
| Chat | 100–101 |
| Presence | 200 |
| Screen sharing | 300–304 |
| File sharing | 400–407 |
| Media setup and state | 500–502 |

**File channel (TCP 5001):** a 37-byte header (`U` or `D` plus the file ID), then an 8-byte file size, then the data in 64 KB chunks.

**Heartbeats:** clients send one every 10 seconds, and the server disconnects a client after 30 seconds of silence.

**Media settings**

| Stream | Format |
|--------|--------|
| Video | 640×480 JPEG (quality 30), up to about 15 FPS |
| Audio | 16-bit mono PCM at 44.1 kHz, 4096-sample chunks |
| Screen | Primary monitor at half resolution, JPEG (quality 50), up to about 15 FPS |

---

## 📸 Screenshots

| Login | Video call (3 users) |
|:---:|:---:|
| ![Login](proofs/login%20page.jpeg) | ![3 users](proofs/3%20users%20.png) |
| **Screen sharing** | **Group chat** |
| ![Screen share](proofs/screen%20sharing.png) | ![Chat](proofs/chat.png) |
| **File sharing** | **Server dashboard** |
| ![File sharing](proofs/file%20sharing.png) | ![Server](proofs/server.jpeg) |

🔊 There is an audio demo in [`proofs/audio_check.mp4`](proofs/audio_check.mp4).

---

## 🚀 Getting Started

### 1. Install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

> **macOS:** PyAudio needs PortAudio. Run `brew install portaudio` first.
> **Linux:** `sudo apt install portaudio19-dev python3-dev`

### 2. Start the server (on one machine)

```bash
python server.py
```

The server finds its LAN IP and starts all four services automatically. The dashboard shows the IP it bound to, the connected users and live logs.

To choose the IP yourself (useful on machines with Wi-Fi, Ethernet and VPN interfaces at once):

```bash
python server.py --host 192.168.1.10
# or
LANVERSE_BIND_IP=192.168.1.10 python server.py
```

### 3. Start a client (on every participant's machine)

```bash
python client.py --host 192.168.1.10
# or
LANVERSE_HOST=192.168.1.10 python client.py
```

The login screen is pre-filled with that IP. You can also type it there. Enter any unique username and a password to join.

### 4. Allow the ports through your firewall

| Port | Protocol | Purpose |
|------|----------|---------|
| 5000 | TCP | Commands, chat, screen sharing |
| 5001 | TCP | File transfer |
| 5002 | UDP | Audio |
| 5003 | UDP | Video |

---

## 🎮 Using the App

1. **Log in** with the server IP, a username nobody else is using, and any non-empty password.
2. **Turn on your mic and camera.** Both are off when you join.
3. **Chat** with everyone in the group chat panel.
4. **Share your screen.** Only one person can present at a time.
5. **Share files** with the upload button, and double-click a file in the list to download it.

> **macOS:** allow Camera, Microphone and Screen Recording for your terminal in *System Settings → Privacy & Security*, then restart the terminal.

---

## 🌍 Using It Beyond Your LAN

LANverse needs no deployment on a local network. To meet people on other networks, put every machine on the same private VPN, for example [Tailscale](https://tailscale.com):

1. Install Tailscale on the server and on every participant's machine, and join them to the same network.
2. Start the server with its Tailscale address: `python server.py --host <tailscale-ip>`
3. Start each client with that address: `python client.py --host <tailscale-ip>`

No code changes are required. Video may be less smooth than on a LAN, because large UDP frames are fragmented over a VPN. Do not expose the server ports directly to the public internet (see the disclaimer below).

---

## 🩺 Troubleshooting

| Problem | What to check |
|---------|---------------|
| Client cannot connect | The server is running, both machines are on the same network, and the IP matches the one on the server dashboard |
| Server shows `127.0.0.1` or the wrong IP | Start it with `--host <your-LAN-IP>` |
| Chat works but there is no audio or video | UDP ports 5002 and 5003 are allowed by the firewall, and your mic and camera are turned on |
| `pyaudio` fails to install | Install PortAudio first (see step 1) |
| "Cannot open webcam" | Close other apps using the camera and check the camera permission |
| Devices cannot see each other on public or campus Wi-Fi | The network may isolate clients; use a hotspot or a VPN |

---

## 📂 Project Structure

```
LANverse/
├── server.py          # asyncio server: 4 services + PySide6 monitoring dashboard
├── client.py          # PySide6 client: all 5 modules in one window
├── requirements.txt   # Python dependencies
├── proofs/            # Screenshots & demo recordings
└── uploads/           # Files shared during sessions (created at runtime, git-ignored)
```

---

## 🛠️ Tech Stack

**Language:** Python 3 · **GUI:** PySide6 (Qt 6) · **Networking:** `asyncio`, `socket`, TCP + UDP · **Media:** OpenCV, PyAudio, NumPy, mss, Pillow

---

## 🗺️ Roadmap

- [ ] Encrypted media (DTLS/SRTP) and TLS for control traffic
- [ ] Real authentication backed by a user store
- [ ] Private 1:1 chat and chat history
- [ ] Recording of meetings
- [ ] Automatic server discovery on the LAN (mDNS / UDP broadcast)

---

## ⚠️ Disclaimer

LANverse is built for **trusted local networks**. Audio/video travel as raw UDP and control traffic is unencrypted. There is no NAT traversal (STUN/TURN) either, so it is not meant for deployment over the public internet.

---

<div align="center">

Built as a Computer Networks project · Made with ❤️ by [shashank-legend](https://github.com/shashank-legend)

</div>
