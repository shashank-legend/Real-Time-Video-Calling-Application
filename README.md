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
