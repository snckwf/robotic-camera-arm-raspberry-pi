# 3D printed robotic camera arm with Raspberry Pi 4 and Claude AI

[![3D printed bench robotic arm with camera](images/cover.png)](https://www.emgi.it/en/2026/10/19/bench-robotic-arm-camera-raspberry-pi-claude-ai/)

A **five-axis arm** that moves a Raspberry Pi camera over the workbench. It is controlled from a **web page** or by **Claude AI** through an MCP server, which can frame the bench, take photos and record videos. The electronics and the software are the same for both versions of the arm.

## 📖 Read the full articles on eMGi.it

- **[Bench robotic arm v.1](https://www.emgi.it/en/2026/10/19/bench-robotic-arm-camera-raspberry-pi-claude-ai/)**: parts list, costs, wiring, software, calibration, LCD display option
- **[Cobot-style arm v.2](https://www.emgi.it/en/2026/12/24/cobot-style-robotic-arm-camera-raspberry-pi-v2/)**: cylindrical joints and all the cables inside
- **[Joystick controller](https://www.emgi.it/en/2026/10/23/joystick-controller-robotic-arm-arduino-nano/)**: optional console with Arduino Nano

## 📦 Download

| Zip | Content |
|---|---|
| **[robotic-camera-arm-electronics.zip](https://github.com/snckwf/robotic-camera-arm-raspberry-pi/raw/main/robotic-camera-arm-electronics.zip)** (0.3 MB) | Raspberry Pi software for the arm and the LCD display, wiring diagrams |
| **[cobot-arm-v2-electronics.zip](https://github.com/snckwf/robotic-camera-arm-raspberry-pi/raw/main/cobot-arm-v2-electronics.zip)** (0.2 MB) | Raspberry Pi software for the v.2 arm, wiring diagram |
| **[robotic-arm-joystick-controller-electronics.zip](https://github.com/snckwf/robotic-camera-arm-raspberry-pi/raw/main/robotic-arm-joystick-controller-electronics.zip)** (0.1 MB) | Arduino Nano sketch, Raspberry Pi program, wiring diagram |

The 3D parts, the assembly guides and the complete projects are in the articles.

**Hardware:** Raspberry Pi 4, Camera Module 3 or 8 MP camera, 2 MG996R 180° servos, 2 MG90S servos, 28BYJ-48 stepper with ULN2003, PCA9685, KY-024 Hall sensor, 24-LED WS2812B ring, 5 V 5 A power supply.

⚠️ There is 230 V in the electronics box: always unplug before opening. If you are not familiar with mains wiring, ask an electrician.

[![Cobot-style robotic arm v.2](images/cover-v2.png)](https://www.emgi.it/en/2026/12/24/cobot-style-robotic-arm-camera-raspberry-pi-v2/)

[![Joystick controller for the robotic arm](images/cover-controller.png)](https://www.emgi.it/en/2026/10/23/joystick-controller-robotic-arm-arduino-nano/)

## Credits

[CamUI](https://github.com/monkeymademe/CamUI) by James Mitchell (MIT, the zips include a modified file with its license) · [go2rtc](https://github.com/AlexxIT/go2rtc) by AlexxIT

## License

Code: [MIT](LICENSE) · guides, diagrams and images: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Raspberry Pi, Arduino and Claude are trademarks of their owners; this is an independent project.

**Massimiliano Sandrin** · [eMGi.it](https://www.emgi.it/en/)
