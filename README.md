## Miguel Angel González Muñoz

**Embedded systems engineer: firmware, electronics and on-device AI.**

I take connected devices from idea to a working, documented product: C/C++ firmware, KiCad boards ready for
assembled manufacturing, enclosures, and TinyML models that run on the microcontroller. Every number below is
linked to its data in the repository, and what is still an estimate is labelled as one.

**Open to full-time roles** as an embedded firmware, hardware or IoT engineer in Spain: Seville and Andalusia
preferred, remote welcome. Spanish citizen (EU work authorization, no sponsorship needed); available in
Seville or remotely from March 2027.
Contact: [LinkedIn](https://www.linkedin.com/in/techmigue).

### What I bring

- **Products that ship.** LoadPilot runs on a home solar installation and has been sold to a client.
- **Hardware through to manufacturing.** A mains relay fabricated fully assembled at JLCPCB, and a 4-layer BGA radar
  board designed with Gerber, BOM and CPL ready for assembly (not yet fabricated).
- **Machine learning on the microcontroller.** Wake-word, gesture and radar models trained, quantized and
  deployed with TensorFlow Lite Micro; the wake word's latency and power are measured on the board.
- **Verification as a habit.** Host unit tests, CI on every change, decision records, and a KiCad verification
  tool I built to catch board errors before fabrication.

### Featured projects

- **[LoadPilot](https://github.com/techmiguel/LoadPilot)** · Load manager for hybrid solar inverters: reads the inverter over read-only Modbus, estimates battery SOC without a BMS and switches relays by rules to ride through grid outages. Piloted at home; sold to a client for a Bluesun SPI-10K-UP installation with four freezers. [Release v0.4.3](https://github.com/techmiguel/LoadPilot/releases/tag/v0.4.3) ships the firmware binary; the LP-H1 board is designed in KiCad 10, ready to manufacture and checked with kicad-verify.  
  <sub>ESP8266/ESP32 · C++ · Modbus RTU · ESP-NOW · host unit tests</sub>
- **[kicad-verify](https://github.com/techmiguel/kicad-verify)** · Verification gate for KiCad projects, built to be driven by AI agents as well as from the CLI and CI: ERC/DRC, schematic–PCB parity, circuit checks and Gerber/BOM/CPL consistency, each requirement traced to its source, with an independent reviewer whose evidence is re-checked by code. On [PyPI](https://pypi.org/project/kicad-verify/): `pip install kicad-verify`.  
  <sub>Python · KiCad 10 · GitHub Actions · PyPI · AI-agent skills and hooks</sub>
- **[NEO](https://github.com/techmiguel/neo-robot)** · Open-source ESP32-S3 voice assistant: 16 KB int8 wake-word model on the chip, Whisper, local LLM and streaming TTS, with every latency figure measured on the board.  
  <sub>ESP32-S3 · TFLite Micro · ESP-NN · Python</sub>
- **[Stillpoint](https://github.com/techmiguel/stillpoint)** · Privacy-first 60 GHz radar ceiling sensor, in development, designed to count people, track posture and report falls without a camera. 4-layer Ø60 mm board, Matter over Thread, int8 CNN on the device, C firmware checked frame by frame against a Python reference.  
  <sub>EFR32MG26 · BGT60TR13C · KiCad · FreeCAD · TinyML</sub>
- **[SmartRele](https://github.com/techmiguel/smartRele)** · Open-hardware Wi-Fi relay module for 110–120 VAC and 10 A loads, ready for fully assembled manufacturing at JLCPCB with zero DRC/ERC errors.  
  <sub>ESP-12F · KiCad · mains design</sub>
- **[Gesture recognition](https://github.com/techmiguel/gesture-recognition)** · End-to-end embedded AI: IMU data capture, training and on-device inference, 98.0 % ± 0.4 % accuracy on a time-block test split with no shared samples, with the sensor in one fixed mount.  
  <sub>ESP32-S3 · MPU6050 · TFLite Micro</sub>
- **[barnowl](https://github.com/techmiguel/barnowl)** · Battery-powered environmental station in bare-metal Rust (`no_std`) on a classic ESP32: four alerts decided on the chip, a CRC-protected flash journal, and 58 host tests in CI.  
  <sub>Rust · esp-hal · Embassy · ESP32</sub>

Earlier work: [SIAC](https://github.com/techmiguel/siac-environmental-monitoring-system), environmental monitoring
with MQTT (undergraduate thesis, 2022) · [XPort alarm](https://github.com/techmiguel/xport-alarm-system),
8-zone alarm on a C8051F320 with Ethernet, commissioned by CETA S.A. through CUJAE's Microelectronics Center (CIME).

### Skills

- **Firmware:** C and C++ on ESP32, ESP8266, EFR32 and 8051 microcontrollers; bare-metal Rust (`no_std`, esp-hal, Embassy) on ESP32; FreeRTOS, PlatformIO, Arduino
- **Connectivity:** Wi-Fi, ESP-NOW, Matter over Thread, MQTT, Modbus RTU, Ethernet, Telegram bots, OTA updates
- **Hardware:** KiCad schematics and multi-layer boards for JLCPCB assembly, mains and battery-powered designs, FreeCAD enclosures
- **On-device AI:** TinyML training, int8 quantization and deployment with TensorFlow Lite Micro and ESP-NN
- **Engineering practice:** unit tests on the host, CI on every change, architecture decision records, AI-assisted development with verification gates

<p>
  <img src="https://cdn.simpleicons.org/c/A8B9CC" height="28" alt="C" title="C">&nbsp;
  <img src="https://cdn.simpleicons.org/cplusplus/00599C" height="28" alt="C++" title="C++">&nbsp;
  <img src="https://cdn.simpleicons.org/rust/CE422B" height="28" alt="Rust" title="Rust">&nbsp;
  <img src="https://cdn.simpleicons.org/python/3776AB" height="28" alt="Python" title="Python">&nbsp;
  <img src="https://cdn.simpleicons.org/espressif/E7352C" height="28" alt="Espressif" title="Espressif">&nbsp;
  <img src="https://cdn.simpleicons.org/platformio/F5822A" height="28" alt="PlatformIO" title="PlatformIO">&nbsp;
  <img src="https://cdn.simpleicons.org/kicad/314CB0" height="28" alt="KiCad" title="KiCad">&nbsp;
  <img src="https://cdn.simpleicons.org/freecad/729FCF" height="28" alt="FreeCAD" title="FreeCAD">&nbsp;
  <img src="https://cdn.simpleicons.org/tensorflow/FF6F00" height="28" alt="TensorFlow" title="TensorFlow">&nbsp;
  <img src="https://cdn.simpleicons.org/mqtt/660066" height="28" alt="MQTT" title="MQTT">&nbsp;
  <img src="https://cdn.simpleicons.org/homeassistant/18BCF2" height="28" alt="Home Assistant" title="Home Assistant">&nbsp;
  <img src="https://cdn.simpleicons.org/linux/FCC624" height="28" alt="Linux" title="Linux">&nbsp;
  <img src="https://cdn.simpleicons.org/git/F05032" height="28" alt="Git" title="Git">
</p>

### Background

- **Automation Engineer**, Universidad Tecnológica de La Habana (CUJAE), 2022. Thesis published in *Revista Cubana de Transformación Digital*.
- **University lecturer**, CUJAE, 2020–2026: Instructor (2025–2026) and trainee lecturer (2022–2025) in Analog Electronics and
  Electric Circuits I and II for Telecommunications and Electronics, Automation, and Biomedical Engineering students; student
  teaching assistant (2020–2022) in Programming, Electric Circuits, Analog Electronics and Physics III.
- **Languages:** Spanish (native), English (professional working proficiency).
