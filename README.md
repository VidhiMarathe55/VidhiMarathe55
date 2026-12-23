# Hi, I'm Vidhi Marathe 👋

M.Tech student in **Robotics and Autonomous Systems** at the **Indian Institute of Science (IISc), Bangalore**.
I like building small, low-power devices that see and hear the world and act on it: edge AI, embedded vision and robotics.

- 🎓 B.E. Computer Engineering, Rajiv Gandhi Institute of Technology (RGIT), Mumbai, 2026
- 📈 GATE Data Science & AI: AIR 253
- 🏎️ Team RGIT Racing (Formula Bharat 2024): low-voltage electronics of the electric car
- 📄 Published *MetaMarket*, a full-stack NFT trading platform (ICRACE 2026)
- 🔬 Currently working on **NaagRakshak**, an edge-AI night guard that spots snakes on the floor and sounds an alarm

## Edge AI and embedded projects: [esp32-edge-ai-projects](https://github.com/VidhiMarathe55/esp32-edge-ai-projects)

All five live in one repository. They run on the **Espressif ESP32-P4X-EYE** (ESP32-P4 + ESP32-C6, 2 MP MIPI-CSI camera, 1.54" LCD, PDM mic, microSD)
and the **M5Stack Tab5** (ESP32-P4, 5" touch screen, speaker and mics). Each project has ESP-IDF firmware plus Python tools and tests.

| Project | Problem it tackles | Board parts used | Level |
|---|---|---|---|
| [Board bring-up](https://github.com/VidhiMarathe55/esp32-edge-ai-projects/tree/main/01-board-bringup) | Check that every part of a new board works before building on it | LCD, backlight, fill light, buttons, encoder, mic, SD, battery ADC, accelerometer | Basic |
| [Study-room noise meter](https://github.com/VidhiMarathe55/esp32-edge-ai-projects/tree/main/02-noise-meter) | Noise in libraries and hostel study rooms | PDM mic, LCD, fill light, encoder, SD | Basic |
| [Acoustic sentinel](https://github.com/VidhiMarathe55/esp32-edge-ai-projects/tree/main/03-acoustic-sentinel) | Detecting distress sounds (screams, glass breaking, bangs) for safety | PDM mic, FFT on the P4, LCD, SD, Wi-Fi (C6) | Advanced |
| [Night camera trap](https://github.com/VidhiMarathe55/esp32-edge-ai-projects/tree/main/04-camera-trap) | Recording night-time wildlife on campus without disturbing it | MIPI-CSI camera, ISP, hardware JPEG, fill light, SD, Wi-Fi (C6) | Advanced |
| [Warden console](https://github.com/VidhiMarathe55/esp32-edge-ai-projects/tree/main/05-tab5-warden-console) | One screen for wardens and security to see and acknowledge alerts | 5" MIPI-DSI touch display, speaker, Wi-Fi (C6), SD | Advanced |

The camera trap and acoustic sentinel send alerts over Wi-Fi in a shared JSON format, and the Tab5 console shows them.
All five compile with ESP-IDF v5.5 and pass their PC tests; testing on the real boards is in progress.

## Tools I use

`C` · `ESP-IDF` · `FreeRTOS` · `Python` · `NumPy` · `OpenCV` · `Git`

## Reach me

Open an issue on any repo, or find me at IISc Bangalore.
