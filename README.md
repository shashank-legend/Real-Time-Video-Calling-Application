# Real-Time Video Calling Application (LAN-Based)

A comprehensive, multi-module Local Area Network (LAN) communication suite built using Python and PySide6 (Qt). This application supports real-time video conferencing, audio calling, screen sharing, file transfer, and group text chat.

## Features (5 Core Modules)

1. **Video Conferencing (Module 1 - UDP)**
   - Real-time video streaming using OpenCV.
   - Low-latency UDP transmission.
   - Scalable Forwarding Unit (SFU) architecture to broadcast to multiple users.

2. **Audio Conferencing (Module 2 - UDP)**
   - Real-time audio capture and playback using PyAudio and NumPy.
   - Server-side audio mixing (N-1 custom mix) to prevent echo.
   - Independent UDP channel for low latency.

3. **Screen Sharing (Module 3 - TCP)**
   - High-performance screen capture using `mss`.
   - Compression via Pillow (PIL) and Base64 encoding.
   - Synchronized viewing for all participants over a TCP stream.

4. **Group Text Chat & Control (Module 4 - TCP)**
   - Asynchronous command handling and user presence management.
   - Group text chat over a reliable TCP socket.
   - Centralized authentication and state tracking.

5. **File Sharing (Module 5 - TCP)**
   - Dedicated high-speed TCP file server.
   - Supports concurrent uploads and downloads.
   - Progress bar tracking and secure file handling.

## Requirements

The project uses Python 3. Ensure you have the following libraries installed:

```bash
pip install PySide6 numpy mss pillow pyaudio opencv-python
```

*Note: PyAudio requires system audio libraries. On macOS, you may need to install `portaudio` using Homebrew (`brew install portaudio`) before installing PyAudio.*

## Project Structure

- `server.py`: The backend application. Runs four independent asynchronous servers (TCP Command, TCP File, UDP Audio, UDP Video) and features a PySide6 GUI to monitor connected users and logs.
- `client.py`: The frontend application. Features a modern dark-themed single-window GUI. Manages multiple background threads for seamless concurrent execution of all media and data modules.
- `uploads/`: Directory where shared files are stored on the server.
- `proofs/`: Miscellaneous project resources or test artifacts.

## Usage

### 1. Start the Server
Run the server script on a machine that will act as the host within the LAN.

```bash
python server.py
```
- Select the appropriate LAN IP from the dropdown and click **Start Server**.

### 2. Start the Client
Run the client script on one or more machines within the same LAN.

```bash
python client.py
```
- The client connects to `172.17.99.41` by default. If your server is hosted on a different IP, ensure you update the `HOST` variable in `client.py` or use the UI if applicable.
- Login with a username and password (dummy authentication allows any unique username).

## Architecture Details

- **Protocol**: The application uses a custom binary protocol with a fixed-size header (Magic Number, Version, Type, Session ID, Payload Length) followed by JSON payloads for control/chat over TCP.
- **Async I/O**: `server.py` relies heavily on `asyncio` to manage thousands of concurrent connections effortlessly without heavy multithreading.
- **Client Threading**: `client.py` isolates resource-heavy tasks (screen capture, video playback, network I/O) into distinct `QThread` components to keep the PySide6 UI extremely responsive.

## Disclaimer
This project is designed for LAN usage. Features like raw UDP audio/video and custom TCP screen sharing do not currently incorporate DTLS/SRTP encryption or advanced NAT traversal (STUN/TURN) required for secure, production-grade Internet deployment.
