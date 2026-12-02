## Miguel Angel González Muñoz

**Embedded systems engineer: firmware, electronics and on-device AI.**

Automation Engineer (CUJAE). I take connected devices from idea to a working, documented product:
C/C++ firmware, KiCad boards ready for assembled manufacturing, enclosures, and TinyML models that run
on the microcontroller. Every project here is measured on real hardware, tested in CI and documented
so another engineer can pick it up.

### Featured projects

- **[Stillpoint](https://github.com/techmiguel/stillpoint)** · Privacy-first 60 GHz radar ceiling sensor: counts people, tracks posture and reports falls without a camera. 4-layer Ø60 mm board, Matter over Thread, int8 CNN on the device, C firmware checked frame by frame against a Python reference.  
  <sub>EFR32MG26 · BGT60TR13C · KiCad · FreeCAD · TinyML</sub>
- **[kicad-verify](https://github.com/techmiguel/kicad-verify)** · Verification gate for KiCad projects: ERC/DRC, schematic–PCB parity, circuit checks and Gerber/BOM/CPL consistency, each requirement traced to its source. Tested on ten real boards.  
  <sub>Python · KiCad 10 · CI</sub>
- **[LoadPilot](https://github.com/techmiguel/LoadPilot)** · Load manager for hybrid solar inverters: reads the inverter over read-only Modbus, estimates battery SOC and switches Wi-Fi relays by rules to ride through grid outages. Piloted at home and now sold to a client: a Bluesun SPI-10K-UP installation that keeps four freezers running through outages.  
  <sub>ESP8266/ESP32 · C++ · Modbus RTU · host unit tests</sub>
- **[NEO](https://github.com/techmiguel/neo-robot)** · Open-source ESP32-S3 voice assistant: 15 KB int8 wake-word model on the chip, Whisper, local LLM and streaming TTS, with every latency figure measured on the board.  
  <sub>ESP32-S3 · TFLite Micro · ESP-NN · Python</sub>
- **[SmartRele](https://github.com/techmiguel/smartRele)** · Open-hardware Wi-Fi relay module for 110–120 VAC and 10 A loads, ready for fully assembled manufacturing at JLCPCB with zero DRC/ERC errors.  
  <sub>ESP-12F · KiCad · mains design</sub>
- **[Gesture recognition](https://github.com/techmiguel/gesture-recognition)** · End-to-end embedded AI: IMU data capture, training and on-device inference, 98.5 % accuracy on held-out data.  
  <sub>ESP32-S3 · MPU6050 · TFLite Micro</sub>

Earlier work: [SIAC](https://github.com/techmiguel/siac-environmental-monitoring-system), environmental monitoring
with MQTT (undergraduate thesis, published 2022) · [XPort alarm](https://github.com/techmiguel/xport-alarm-system),
8-zone alarm on a C8051F320 with Ethernet.

### What I work with

- **Firmware:** C and C++ on ESP32, ESP8266, EFR32 and 8051 microcontrollers; FreeRTOS, PlatformIO, Arduino
- **Connectivity:** Wi-Fi, ESP-NOW, Matter over Thread, MQTT, Modbus RTU, Ethernet, Telegram bots, OTA updates
- **Hardware:** KiCad schematics and multi-layer boards for JLCPCB assembly, mains and battery-powered designs, FreeCAD enclosures
- **On-device AI:** TinyML training, int8 quantization and deployment with TensorFlow Lite Micro and ESP-NN
- **Engineering practice:** unit tests on the host, CI on every change, architecture decision records, measured results

<p>
  <img src="https://cdn.simpleicons.org/c/A8B9CC" height="28" alt="C" title="C">&nbsp;
  <img src="https://cdn.simpleicons.org/cplusplus/00599C" height="28" alt="C++" title="C++">&nbsp;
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

Languages: Spanish (native) · English (professional working proficiency).
