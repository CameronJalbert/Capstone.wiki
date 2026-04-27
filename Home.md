# <div align="center">LAN CAM</div>

<div align="center"><em>Private. Local. Controlled.</em></div>

---

LAN CAM is a privacy-focused, self-hosted smart doorbell camera system designed to eliminate reliance on third-party cloud services. The system captures and processes video entirely within a local network while still allowing secure remote access.

The architecture combines an ESP32-CAM streaming device, a Windows-based backend server running FastAPI, and a segmented home network. Video feeds are processed using OpenCV for motion and object detection, stored locally, and exposed through a custom web dashboard. Remote access is securely handled using Tailscale, ensuring encrypted connectivity without exposing services directly to the internet.

---

**Author:** Cameron Jalbert  
**Advisor:** Professor Furkan Paligu  
**Institution:** Champlain College, 2025–2026  

---

## Project Documentation

| Page | Description |
|------|------------|
| [Topic Statement](Topic-Statement) | TBD |
| [Literature Review](Literature-Review) | TBD |
| [Methodology](Methodology) | TBD |
| [Environment Setup](Environment-Setup) | TBD |
| [Preliminary Results](Preliminary Results) | TBD |
---

## Progress Reports



| Report | Description |
|--------|------------|
| [Progress Report 1](Progress-Report-1) | FastAPI backend implementation, API routing, and system control integration |
| [Progress Report 2](Progress-Report-2) | OpenCV + YOLO detection pipeline, real-time event detection, and media generation |
| [Progress Report 3](Progress-Report-3) | SQLite database integration, event storage, and retention system design |
| [Progress Report 4](Progress-Report-4) | ESP32-CAM firmware setup, camera streaming, and hardware integration testing |
| [Progress Report 5](Progress-Report-5) | Tailscale remote access configuration, secure networking, and backend integration |

---
