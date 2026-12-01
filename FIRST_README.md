# 🦖 Physical Retro Arcade Dino Game: Edge Computing Meets Self-Hosted Cloud AI

**Author:** Kaviya Selvaraj ([@Kaviya16140](https://github.com/Kaviya16140))  
**Teammates:** Claude (Anthropic, via Claude Code) · Antigravity  
**Course:** PSAM 5600 B: Small Devices & LLM (Fall 2026)  
**Institution:** Parsons School of Design / The New School  
**Repository:** [github.com/Kaviya16140/DinoGame-public](https://github.com/Kaviya16140/DinoGame-public)  

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Hardware-Raspberry%20Pi%203B%2B-C51A4A?logo=raspberry-pi&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Cloud-Oracle%20Always--Free%20ARM64-F80000?logo=oracle&logoColor=white)
![Ollama](https://img.shields.io/badge/AI%20Brain-Qwen%203.5%204B%20(Ollama)-black)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📖 Table of Contents
1. [Project Overview](#-project-overview)
2. [Live Gameplay & Hardware Showcase](#-live-gameplay--hardware-showcase)
3. [The Engineering Journey & Concept Evolution](#-the-engineering-journey--concept-evolution)
4. [System Architecture](#-system-architecture)
5. [Hardware Bill of Materials & Pinout](#-hardware-bill-of-materials--pinout)
6. [Game Mechanics & Physics Engine](#-game-mechanics--physics-engine)
7. [Cloud AI Brain & Zero-Exposure Security](#-cloud-ai-brain--zero-exposure-security)
8. [Technical Challenges & Debugging Journey](#-technical-challenges--debugging-journey)
9. [Tools & Technologies Used](#-tools--technologies-used)
10. [How to Run & Reproduce](#-how-to-run--reproduce)
11. [Future Roadmap](#-future-roadmap)

---

## 🎯 Project Overview

This project transforms the iconic Google Chrome offline "No Internet" Dino runner into a standalone tabletop physical retro arcade machine. 

Low-power edge devices (like the Raspberry Pi 3B+) excel at physical computing and real-time hardware interrupts, but lack the compute power to run modern Large Language Models locally without severe thermal throttling and 60-second response delays. To overcome this fundamental constraint, this project implements a **distributed Edge-to-Cloud architecture**:
* **The Physical Body (Raspberry Pi 3B+):** Directly drives hardware pins, reads breadboard button interrupts with sub-5ms latency, runs the 60 FPS physics loop, and renders sprites on the monochrome OLED glass.
* **The Cloud Brain (Oracle Cloud Infrastructure):** Hosts a private, self-hosted 4-billion parameter language model (**Qwen 3.5 4B**) connected over an encrypted, zero-exposure SSH tunnel to deliver dynamic, context-aware game-over commentary and roasts.

---

## 🎥 Live Gameplay & Hardware Showcase

### 1. Live Gameplay Action (Autoplaying Demo)
![Live Gameplay Demo](gameplay_demo.gif)
> *Dino leaping over cacti, ducking under flying Pterodactyls, and progressively shifting into high-speed overdrive.*  
> 📹 **[Click here to watch or download the full HD Gameplay Video (MP4)](dino_gameplay.mp4)**

### 2. From Unboxing to Assembly
| 1. Sourced Components & Unboxing | 2. Assembled Physical Circuit |
| :---: | :---: |
| ![Components Unboxing](parts_unboxing.jpg) | ![Assembled Circuit](hardware_setup.jpg) |
| *Raspberry Pi 3B+, breadboard, jump wires, and I2C display.* | *Circuit wired with SH1106 OLED and arcade push button.* |

---

## 🗺️ The Engineering Journey & Concept Evolution

* **Phase 1: Conceptualization & Exploration**
  * Explored narrative themes (Ramayana monster sprites: Shurpanakha vs. Lakshmanan, fangs, animated previews).
  * Decided that the classic Chrome Dino provided the purest arcade experience for physical button input.

* **Phase 2: Cloud Infrastructure & AI Deployment**
  * Provisioned an Oracle Cloud Always-Free ARM64 VM (24GB RAM, 4 OCPUs).
  * Installed Ollama, configured systemd daemon tuning, and pulled Qwen 3.5 4B.
  * Deployed Open WebUI with Docker Compose for model inspection.
  * Validated standard Python client (`client.py`) talking to the API across an encrypted SSH tunnel.

* **Phase 3: Edge Hardware Bring-Up**
  * Flashed Raspberry Pi OS 64-bit (Debian Bookworm) with headless Wi-Fi and SSH.
  * Overcame mDNS discovery issues by scanning local ARP subnet tables.
  * Enabled I2C subsystem (`0x3C`) and diagnosed controller chip mismatch (SSD1306 vs. SH1106).
  * Wired breadboard tactile button with hardware pull-up on GPIO 17.

* **Phase 4: Game Engine Development**
  * Built custom 1-bit rendering engine in Python using Pillow and `luma.oled`.
  * Programmed sprite animations (running legs, sliding duck, flapping pterodactyl wings).
  * Implemented smart 1-button multiplexing (quick tap to jump, hold to duck, mid-air dive).
  * Re-engineered speed physics from static crawling to an aggressive progressive overdrive curve.

* **Phase 5: Cloud Persistence & Versioning**
  * Backed up all code, media, and configs across the Pi, Mac, and Oracle Cloud VM.

---

## 🏗️ System Architecture

* **Physical Edge (Desk):** Tactile Jump Button (GPIO 17) ➔ Raspberry Pi 3B+ (60 FPS Game Loop) ➔ 0.96" SH1106 OLED Display (128x64).
* **Secure Bridge:** Encrypted SSH Reverse Tunnel on Port 11434 with zero open public firewall ports.
* **Cloud Brain (Oracle Cloud):** Tuned Ollama Daemon serving Qwen 3.5 4B (3.4 GB weights) with 24GB allocated memory.

---

## 🕹️ Hardware Bill of Materials & Pinout

### Components
* **Single Board Computer:** Raspberry Pi 3 Model B+ (Broadcom BCM2837B0, Quad-core Cortex-A53 @ 1.4GHz, 1GB LPDDR2 SDRAM)
* **Display:** 0.96-inch Monochrome I2C OLED Display (128×64 pixels, SH1106 controller)
* **Input Device:** 12mm Tactile Arcade Push Button
* **Prototyping:** Half-size solderless breadboard, CanaKit 2.5A power supply, jumper wires
* **Storage:** SanDisk Ultra 32GB MicroSD Card (Raspberry Pi OS 64-bit Bookworm)

### GPIO Pinout Table

| Component | Pin Label | Pi Header Pin | BCM / GPIO | Function |
| :--- | :--- | :--- | :--- | :--- |
| **OLED Display** | VCC | Pin 1 | 3V3 | 3.3V DC Power Supply |
| **OLED Display** | GND | Pin 6 | GND | Ground Reference |
| **OLED Display** | SDA | Pin 3 | GPIO 2 | I2C Data Line (with onboard pull-up) |
| **OLED Display** | SCL | Pin 5 | GPIO 3 | I2C Clock Line (with onboard pull-up) |
| **Tactile Button** | Terminal 1 | Pin 9 | GND | Ground Reference |
| **Tactile Button** | Terminal 2 | Pin 11 | GPIO 17 | Active-Low Input (Internal Pull-Up) |

---

## 🎮 Game Mechanics & Physics Engine

### 1. Smart 1-Button Multiplexing
* **Quick Tap (< 0.25s):** Instant jump over ground cacti and low obstacles.
* **Hold Down (>= 0.25s):** Dino crouches flat into a slide so high-flying Pterodactyls pass safely overhead.
* **Mid-Air Dive:** Holding the button while airborne adds downward acceleration for fast emergency recovery.
* **Game Over Retry:** A single tap immediately resets the game state.

### 2. Overdrive Progressive Speed Engine
The obstacle scroll speed increases dynamically as the player's score climbs:

`Speed = min(15.0, 7.5 + (Score / 40.0))`

* **Score 0:** `7.5 px/frame` (Energetic arcade start)
* **Score 40:** `8.5 px/frame` (Noticeable gear shift)
* **Score 80:** `9.5 px/frame` (Fast sprint)
* **Score 160:** `11.5 px/frame` (Blur speed)
* **Score 300+:** `15.0 px/frame` (Hyper overdrive cap)

### 3. Obstacle Randomization
* **Score 0–50:** Ground cacti obstacles of varying dimensions.
* **Score 50+:** Flying Pterodactyl birds spawn at head-height with animated 2-frame flapping wings (45% spawn probability).

---

## ☁️ Cloud AI Brain & Zero-Exposure Security

### Virtual Machine Configuration
* **Provider:** Oracle Cloud Infrastructure (OCI) Always-Free Tier
* **Instance Shape:** `VM.Standard.A1.Flex` (Ampere Altra ARM64, 4 OCPUs, 24 GB RAM)
* **Operating System:** Ubuntu 24.04 LTS
* **Inference Server:** Ollama serving `qwen3.5:4b` (3.4 GB weights)

### Systemd Service Hardening
Tuned via `/etc/systemd/system/ollama.service.d/override.conf`:
* `OLLAMA_HOST=127.0.0.1:11434`
* `OLLAMA_NUM_PARALLEL=1`
* `OLLAMA_MAX_LOADED_MODELS=1`
* `OLLAMA_KEEP_ALIVE=30m`
* `OLLAMA_CONTEXT_LENGTH=8192`

### Zero-Exposure Security Architecture
* No open firewall ports to 0.0.0.0/0.
* The AI API is bound exclusively to `127.0.0.1:11434`.
* All communication from edge devices runs across authenticated, encrypted SSH reverse tunnels:
  `ssh -N -L 11434:127.0.0.1:11434 mynode`

---

## 🛠️ Technical Challenges & Debugging Journey

### 1. The "Ghost Chip" OLED Driver Mismatch
* **Problem:** The OLED display was labeled `SSD1306` on Amazon. When initialized with `luma.oled.device.ssd1306`, the display remained completely pitch-black despite `0x3c` appearing on the I2C bus scan.
* **Solution:** Developed a dual-driver diagnostic script (`test_all.py`). When switching to `luma.oled.device.sh1106`, the display immediately lit up.

### 2. The 1-Button Jump vs. Duck Dilemma
* **Problem:** An initial hold threshold of `0.15s` was shorter than an average human finger tap (~`0.20s`). As a result, every normal tap was registered as a "long press", causing the Dino to only duck and never jump over cacti.
* **Solution:** Calibrated the threshold to `0.25s`. Taps released under 250ms fire an immediate leap; holding past 250ms drops the Dino into a crouch.

### 3. The mDNS Headless Pi Discovery Drop
* **Problem:** On initial boot, `dinopi.local` failed to resolve over local Wi-Fi, timing out SSH connections.
* **Solution:** Inspected local network routing tables via `arp -a`, matched the Raspberry Pi Foundation OUI hardware MAC prefix (`b8:27:eb`), and connected directly via static LAN IP (`192.168.1.33`).

### 4. Pace Progression Inaudibility
* **Problem:** The original acceleration formula divided score by `170.0`. Surviving 50 points only boosted speed by `0.29 px/frame`—invisible to the human eye.
* **Solution:** Rebuilt the physics curve to start at `7.5 px/frame` with an aggressive `score / 40.0` ramp and snappy `1.35` gravity compensation.

---

## 🧰 Tools & Technologies Used

| Category | Tool / Technology | Purpose |
| :--- | :--- | :--- |
| **Physical Computing** | Raspberry Pi 3 Model B+ | Hardware host & GPIO interface |
| **Display Protocol** | I2C (`i2c-tools`, `smbus2`) | 2-wire serial bus communication |
| **Display Driver** | `luma.oled` (SH1106) | Direct buffer rendering to OLED glass |
| **Graphics Engine** | Python Pillow (`PIL`) | 1-bit monochrome pixel drawing |
| **Input Library** | `gpiozero` | Event-driven button edge detection |
| **Media Processing** | `ffmpeg` & `sips` | Video compression & animated GIF generation |
| **Cloud Hosting** | Oracle Cloud Infrastructure | Always-Free 24/7 cloud compute |
| **AI Inference** | Ollama (`qwen3.5:4b`) | Local ARM64 CPU neural inference |
| **Admin UI** | Open WebUI & Docker Compose | Model prompt testing & monitoring |
| **Networking** | OpenSSH, SSH Tunneling (`-L`) | End-to-end encrypted zero-exposure bridge |
| **Version Control** | Git, GitHub | Code versioning & documentation |

---

## 🚀 How to Run & Reproduce

### 1. Hardware Connections
Wire the OLED display and tactile button according to the [Pinout Table](#-hardware-bill-of-materials--pinout).

### 2. Configure I2C on the Raspberry Pi
```bash
sudo raspi-config nonint do_i2c 0
sudo apt-get update && sudo apt-get install -y i2c-tools python3-pip python3-pil
sudo i2cdetect -y 1
```

### 3. Install Python Dependencies
```bash
pip3 install luma.oled gpiozero --break-system-packages
```

### 4. Launch the Game
```bash
python3 dino_game.py
```

---

## 🔮 Future Roadmap
* [ ] **Cloud AI Roast Integration:** Connect the `GAMEOVER` state to trigger an asynchronous HTTP request over the SSH tunnel to Qwen 3.5 4B to display live, funny AI roasts on the OLED screen.
* [ ] **Auto-Start Systemd Service:** Create `/etc/systemd/system/dino.service` so the arcade game boots immediately when the Pi is plugged into power without requiring SSH.
* [ ] **Physical Arcade Enclosure:** 3D print a miniature retro tabletop arcade cabinet housing the Raspberry Pi, screen bezel, and a 24mm arcade button.

---

## 📄 License
This project is open-source under the [MIT License](LICENSE).
