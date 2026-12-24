# Arm v.2 - cobot style

> 📖 **[Full article on www.emgi.it (in Italian)](https://www.emgi.it/2026/12/24/braccio-robotico-stile-cobot-telecamera-raspberry-pi-v2/)** · [v.1 arm](../arm/) · [back to the project](../README.md)

![Cobot-style robotic camera arm v.2](images/cover.png)

The **v.2** redesigns everything that moves, taking inspiration from industrial cobots: **cylindrical joints**, tube segments, round coloured covers and **all the cables inside**. Rotating base, electronics box, wiring and software are the same as [v.1](../arm/), so a v.1 arm can be upgraded by reusing motors and electronics.

Dimensions, weights and travels come from the 3D model; printing times and grams are slicer estimates.

## What changes from v.1

| | v.1 | v.2 |
|---|---|---|
| Joints | brackets | cylindrical, with round covers |
| Cables and camera flat | along the arm, with cable ties | all inside tubes and joints |
| Shoulder height above the turntable | 88 mm | 120 mm |
| Shoulder to elbow | 168 mm | 200 mm |
| Elbow pivot | M3 screw | 608 bearing and M8 screw |
| Load on the servos | carried by the horn too | carried by a sliding ring and a bearing |
| Shoulder springs | in the shoulder | hidden in the column, with a small door |
| Camera | IMX219, 8 MP | Camera Module 3 Wide |
| Materials | PETG | grey PETG and orange PLA+ |

Joint travels: shoulder **28° to 110°**, elbow **±112°**, tilt and rotation **±90°**.

![Side view](images/arm-side.png)

## Components of the new arm

For base and electronics see the [v.1 list](../arm/README.md). The new parts need:

| Component | Quantity | Notes |
|---|---|---|
| MG996R servo **180°** with round horn | 2 | shoulder and elbow, same as v.1 |
| MG90S servo | 2 | tilt and rotation, same as v.1 |
| Camera Module 3 Wide + 24-LED ring | 1 | on the camera plate |
| Camera flat cable, 15 pins, 1 mm pitch | 1 | **1.5 to 2 m**: it makes several turns inside the joints |
| 608 bearings | 2 | plus the two in the base |
| M8×20 hex screws + lock nuts | 2 | shoulder and elbow pivots |
| Tension springs 7×51 mm | 2 | same as v.1; a third one may be needed |
| 0.5 mm cord | 40 cm | shoulder balancing |
| M3 button-head screws (ISO 7380) | 62 | 33× 6 mm, 6× 8 mm, 13× 10 mm, 9× 16 mm, 1× 30 mm |
| M3 nuts | 4 + 1 lock nut | column bottom and spring pivot |
| PTFE grease | a thin film | on the sliding rings |
| Grey PETG | 598 g | 25 parts, about 31 h |
| Orange PLA+ | 64 g | 17 parts, about 3 h |

## Contents

| Path | Content |
|---|---|
| `stl/` | 30 STL files already oriented for printing, numbered; the quantity is in the name (`PRINT_4x`). Settings in [`stl/README.txt`](stl/README.txt) |
| `step/` | The same parts in STEP format |
| `downloads/` | Zip with all the STL files, and a single STL preview of all the parts |
| `docs/assembly_guide_EN.html` | 20-step assembly guide with 3D drawings, parts and screws (English, download it and open it in the browser) |
| `docs/assembly_guide_EN.pdf` | The same guide as PDF |
| `docs/assembly_guide_IT.html`, `docs/assembly_guide_IT.pdf` | The guide in Italian |

![Parts to print](images/parts.jpg)

## Before printing everything

1. Print `00_test_piece_608_seat` (19 minutes) with the same PETG as the drums: the bearing must go in with thumb pressure.
2. Print one ring and one disc of the tilt covers and try the bayonet snap.

## How it is made

- **Column**: an 84 mm vertical tube on the four holes of the turntable (M3×16). Inside, two springs pull a cord that runs over two rollers to the shoulder drum; a flush door at the back allows adjusting them.

  ![Springs in the column](images/column-springs.jpg)
- **Shoulder and elbow**: two fixed drums at the sides and a rotating one in the middle. On the servo side it slides on a 70 mm ring, on the other side it turns on a 608 bearing with an M8 screw, so the servo only turns the joint.

  ![Elbow joint](images/elbow-joint.jpg)
- **Wrist**: one cylinder for tilt and one, in line with the lens, for rotation.

  ![Wrist and camera](images/wrist-camera.jpg)
- **Cables**: flat cable, servo wires and LED wires run inside from the column to the camera, with a loop in every joint (flat cable radius never below 10 mm).

  ![Cable routing](images/cable-routing.jpg)

## Wiring and software

Same [wiring](../arm/README.md#wiring) and same [software](../arm/software/) as v.1. The software recognises the connected camera and, with the Camera Module 3, runs an autofocus cycle before every photo (see the CAMERA section in [`arm/software/README.txt`](../arm/software/README.txt)).

The arm has different lengths, so **redo the calibration**: joint limits (start from the travels above and stop before contact), electronics box zone in `config.json`, and all the saved positions.

⚠️ With the shoulder beyond 100° and the elbow straight or pointing down, the camera goes **below the bench top**: keep the elbow bent upwards and stay with a hand on the switch at the first power-on.

⚠️ Without springs the shoulder would need 7 to 12 kg·cm, the limit of an MG996R: do not skip the spring adjustment (last step of the guide).

Last modified: 24/12/2026

---

3D models, guide and images: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) · **Author:** Massimiliano Sandrin - **[eMGi.it](https://www.emgi.it)**
