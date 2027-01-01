# RK Robotics Lab — Electronics and Robotics Learning

A hands-on, family-friendly learning repository for electronics, Arduino, embedded programming, mechanical design, robotics, and eventually autonomous systems, ROS, computer vision, and artificial intelligence.

The goal is to learn by building real projects, starting with a blinking LED and progressing toward programmable mobile robots. Each lesson will document concepts, components, circuit connections, source code, test procedures, observations, and exercises.

## Development environment

| Tool | Purpose |
|---|---|
| Linux Mint 22.3 (64-bit Intel MacBook Pro) | Primary development environment |
| Arduino IDE 2 | Beginner-friendly sketch development, compilation and upload |
| Arduino CLI | Command-line build and upload (later) |
| Vim / Emacs / VS Code | Source-code editing |
| C / C++ | Microcontroller programming |
| Python | Raspberry Pi, automation, robotics and computer vision (later) |
| FreeCAD | Chassis, brackets and 3D-printable mechanical designs |
| KiCad | Circuit schematics and PCB design (later) |
| Git / GitHub | Version control and documentation |

## Existing hardware inventory

Quantities are based on the purchased components; individual electrical specifications must be verified before connection.

| Component | Quantity | Application |
|---|---:|---|
| Arduino Uno R3-compatible SMD boards | 2 | Microcontroller development |
| HW-130 L293D motor shields | 3 | DC motor and servo control |
| TT geared DC motors | 8 | Robot propulsion |
| Approximately 65 mm wheels | 4 | Mobile robots |
| Motor mounting brackets | 4 pictured in kit | Mechanical mounting |
| SG90 micro servos | 4 | Sensor positioning and simple mechanisms |
| HC-SR04 ultrasonic sensors | 2 | Distance measurement |
| 830-point breadboards | 3 | Prototyping |
| 400-point breadboards | 2 | Prototyping |
| Digital multimeter | 1 | Low-voltage electrical measurements |
| Jumper wires and ribbon cable | Assorted | Interconnections |
| Acrylic sheets, approximately 127 × 178 × 2 mm | 5 | Robot chassis |
| Rocker switches | 5 | Power switching |
| Soldering equipment | 1 set | Adult-supervised assembly |

### Additional items for later labs

- LEDs, resistors (including 330 ohm), pushbuttons, suitable AA battery holders and appropriate batteries or a commercially assembled rechargeable pack.
- M3 screws, nuts, washers, standoffs, cable ties, and caster wheels for a two-wheel-drive configuration.
- Line-tracking sensors and wireless modules when needed.

Loose 18650 cells and lead-containing solder were also acquired, but are **not recommended for the children's project**. Use a suitable commercially assembled battery pack or AA batteries, and lead-free solder for adult-supervised soldering. Do not use loose 18650 cells of unverified origin/protection.

## Learning roadmap

| Phase | Topics | Practical outcome |
|---|---|---|
| 01 | Voltage, current, resistance, Ohm's law, series and parallel circuits, breadboards, multimeter | Basic circuits |
| 02 | Arduino architecture, GPIO, digital and analog input/output, PWM, Serial Monitor | Blink, traffic lights, pushbuttons |
| 03 | C/C++ variables, conditions, loops, functions, arrays, timing, state machines | Reusable embedded code |
| 04 | Sensors: ultrasonic, IR, temperature, light, calibration | Distance and environment measurement |
| 05 | DC motors, servos, stepper motors, direction, velocity and torque | Actuator experiments |
| 06 | H-bridges, motor drivers, L293D, power budgeting, motor control | Motor control bench tests |
| 07 | Mechanical design, acrylic drilling, brackets, FreeCAD, STL, 3D printing | Modular chassis |
| 08 | Differential drive, wheel geometry, steering, kinematics and feedback | Robot motion |
| 09 | Two- and four-wheel robots, obstacle avoidance, line following, maze solving, robotic arm | Complete robotics projects |
| 10 | UART, I2C, SPI, Bluetooth and Wi-Fi | Communication and remote control |
| 11 | Raspberry Pi, Linux GPIO and Python | Higher-level robotics |
| 12 | ROS 2, nodes, topics, services, transforms and simulation | Robot software architecture |
| 13 | OpenCV, computer vision, mapping, localization and AI | Autonomous robotics |

### Planned repository layout

The folders below are a roadmap and will be created as the corresponding lessons are developed.

```text
electronics-robotics-learning/
├── README.md
├── 01-electronics-fundamentals/
├── 02-arduino-fundamentals/
│   ├── 01-blink/
│   ├── 02-traffic-light/
│   └── 03-push-button/
├── 03-arduino-programming/
├── 04-sensors/
├── 05-motors-and-actuators/
├── 06-motor-controllers/
├── 07-mechanical-design/
├── 08-robotics-fundamentals/
├── 09-robotics-projects/
│   ├── 01-two-wheel-robot/
│   ├── 02-four-wheel-robot/
│   ├── 03-obstacle-avoidance/
│   ├── 04-line-follower/
│   └── 05-robotic-arm/
├── 10-wireless-communication/
├── 11-raspberry-pi/
├── 12-ros/
├── 13-ai-and-computer-vision/
└── references/
```

## First robot design

The initial candidate is a four-wheel-drive robot using the existing acrylic sheet (about 127 × 178 × 2 mm), four TT motors, an Uno and HW-130 shield. A two-wheel-drive robot with a caster is an alternative for simpler learning or building two separate robots.

```mermaid
flowchart TD
    PC["Linux Mint laptop"] -->|USB: upload and serial| UNO["Arduino Uno"]
    UNO -->|Control| Driver["HW-130 motor shield"]
    Power["Suitable separate motor supply"] --> Driver
    Driver --> M1["Left front motor"]
    Driver --> M2["Right front motor"]
    Driver --> M3["Left rear motor"]
    Driver --> M4["Right rear motor"]
    Sensor["HC-SR04 distance sensor"] --> UNO
    UNO --> Servo["SG90 sensor positioning servo"]
```

This is a functional concept, not a wiring schematic. Check current and voltage ratings, servo power needs, and the shield's power configuration before attaching motors. The HW-130 appears to be a V1-style shield; the L293D is limited in current capacity and may not suit every TT motor under load.

Use removable motor brackets with screws and washers, or suitably installed cable ties, rather than relying on hot glue. Dry-fit all motors and wheels before transferring actual bracket holes onto the acrylic; check for rubbing and flex. The 2 mm sheet is a prototype material, not a validated load-bearing design.

## Getting started: Arduino IDE on Linux Mint

### 1. Clone the repository and configure Git

```bash
mkdir -p ~/workspace/learning
cd ~/workspace/learning
git clone https://github.com/imramakrishnak/electronics-robotics-learning.git
cd electronics-robotics-learning

git config user.name "Ramakrishna Kommineni"
git config user.email "93928324+imramakrishnak@users.noreply.github.com"
```

These Git settings apply only to this local repository.

### 2. Download the Arduino IDE

Visit the official [Arduino software download page](https://www.arduino.cc/en/software) and choose Arduino IDE 2 for Linux, 64-bit AppImage (x86-64 / amd64).

Check the CPU architecture on the Linux MacBook:

```bash
uname -m
```

Expected result for the Intel MacBook: `x86_64`.

### 3. Make the AppImage executable and launch it

```bash
cd ~/Downloads
ls -1 arduino-ide*.AppImage
```

If there is a single matching AppImage:

```bash
chmod +x arduino-ide*.AppImage
./arduino-ide*.AppImage
```

If several versions exist, use the exact filename of the version you want instead of the wildcard.

If the application reports that `libfuse.so.2` is missing, Linux Mint 22.x uses the Ubuntu 24.04 package name:

```bash
sudo apt update
sudo apt install libfuse2t64
```

Then launch the AppImage again. Do not run the IDE as root.

### 4. Connect the bare Arduino Uno

For this first lab, disconnect the motor shield, motors, sensors and batteries. Connect only the Uno to the MacBook using its USB Type-B data cable.

```bash
lsusb
ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
```

The purchased Uno-compatible boards appear to use a CH340 USB-to-serial chip. They may enumerate as `/dev/ttyUSB0`, but use the actual port shown by your system. Other Uno boards may use `/dev/ttyACM0`.

### 5. Configure Linux serial-port permissions

```bash
groups
sudo usermod -aG dialout "$USER"
```

Log out and back in (or reboot), and confirm:

```bash
groups
```

Verify that `dialout` is listed. If permission errors persist, inspect the actual device with `ls -l /dev/ttyUSB0` (replace the port if needed).

### 6. Select the board and port

In Arduino IDE:

1. Open Boards Manager and install **Arduino AVR Boards** if required.
2. Select **Tools → Board → Arduino AVR Boards → Arduino Uno**.
3. Select **Tools → Port** and choose the serial port identified above.
4. Open **File → Examples → 01.Basics → Blink**, or create the equivalent sketch in the next section.

## Lab 01 — Blink the built-in LED

**Status:** Ready to perform; hardware results not yet recorded.

**Objective:** Understand program compilation, upload, digital output, timing, and the Arduino execution model.

**Components:** One Arduino Uno and one USB data cable. No external LED, resistor, motor shield, or battery is needed because the board has a built-in LED labeled L.

### Source code

Create a sketch named `Blink.ino` in the IDE. The example below is a simple implementation using the Arduino API:

```cpp
void setup()
{
    pinMode(LED_BUILTIN, OUTPUT);
}

void loop()
{
    digitalWrite(LED_BUILTIN, HIGH);
    delay(1000);

    digitalWrite(LED_BUILTIN, LOW);
    delay(1000);
}
```

### How the program works

| Statement | Meaning |
|---|---|
| `setup()` | Runs once on startup or reset |
| `loop()` | Repeats while the Arduino is running |
| `pinMode()` | Configures a pin as an input or output |
| `LED_BUILTIN` | Board-defined built-in LED pin (D13 on Uno) |
| `digitalWrite(..., HIGH)` | Turns the Uno LED on |
| `digitalWrite(..., LOW)` | Turns the LED off |
| `delay(1000)` | Waits 1000 milliseconds, or 1 second |

### Compile, upload and verify

1. Click **Verify** (checkmark) to compile.
2. Check that compilation finishes without errors.
3. Click **Upload** (right arrow) to transfer the compiled sketch.
4. Wait until the IDE reports a successful upload.
5. Observe the L LED: one second on, one second off, repeating.
6. Change both delays to `250`, upload again, and verify that blinking is faster.

The program executes on the Arduino, independently of the laptop once it has been uploaded and the board is safely powered.

### Test checklist

- [ ] Uno appears in `lsusb`.
- [ ] Serial port is detected.
- [ ] IDE board and port are correct.
- [ ] Sketch compiles.
- [ ] Upload succeeds.
- [ ] LED blinks at the expected interval.
- [ ] Changing the delay changes the blink rate.

### Learning exercises

1. Blink every 500 milliseconds.
2. Keep the LED on for 2 seconds and off for 500 milliseconds.
3. Define a constant for the delay rather than repeating a number.
4. Describe the difference between `setup()` and `loop()`.
5. Predict the LED behavior before uploading each change.

### Troubleshooting

| Symptom | What to check |
|---|---|
| No USB device | Try a different USB socket or a known data-capable cable |
| USB device but no serial port | Reconnect; inspect `sudo dmesg --follow` for driver or enumeration messages |
| Permission denied | Confirm the serial device group and membership in `dialout` |
| Board not listed | Install Arduino AVR Boards in Boards Manager |
| `avrdude` upload error | Select the correct board/port, close other serial tools, disconnect any external wiring |
| LED not blinking | Confirm upload success and observe the LED marked L, not the power LED |

## Documentation approach

Each future lesson should contain objectives, theory, component list, connection diagram, implementation, compile/upload instructions, expected results, test cases, troubleshooting and exercises. Include original photographs or drawings when useful, without publishing private information.

## Safety and disclaimer

This is an independent educational project using low-voltage electronics. Work involving drills, soldering irons, batteries and motor power wiring requires adult supervision; disconnect power before changing wiring. Do not connect motors directly to Arduino GPIO pins. Avoid unknown lithium-ion cells and lead-containing solder. Use eye protection and appropriate tools for mechanical work. Keep experiments away from mains electricity.

Information is provided for learning, as-is, without guarantees of fitness, accuracy or suitability for a particular application. Verify specifications and test safely; readers are responsible for how they use the material. No employer-specific, confidential or proprietary product information is included intentionally. Third-party names, documentation and standards remain subject to their own rights and terms.

The planned licensing approach is CC BY 4.0 for original educational documentation and MIT for original source code, to be formalized with dedicated license files. Third-party material is not relicensed. This README links to references rather than reproducing their content.

## Public references

- [Arduino IDE download](https://www.arduino.cc/en/software)
- [Install Arduino IDE](https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE)
- [Linux serial port permissions](https://support.arduino.cc/hc/en-us/articles/360016495679-Fix-port-access-on-Linux)
- [Arduino IDE getting started](https://docs.arduino.cc/learn/starting-guide/the-arduino-software-ide/)
- [Adafruit V1 motor shield power guidance (reference for similar HW-130 hardware)](https://learn.adafruit.com/adafruit-motor-shield/power-requirements)
- [CPSC guidance on loose 18650 cells](https://www.cpsc.gov/Newsroom/News-Releases/2021/CPSC-Issues-Consumer-Safety-Warning-Serious-Injury-or-Death-Can-Occur-if-Lithium-Ion-Battery-Cells-Are-Separated-from-Battery-Packs-and-Used-to-Power-Devices)
- [CDC lead exposure guidance](https://www.cdc.gov/lead-prevention/prevention/jobs-hobbies-activities.html)
- [FreeCAD](https://www.freecad.org/)
- [ROS documentation](https://docs.ros.org/)

## License and disclaimer

- [CC BY 4.0](LICENSE) — original documentation, explanatory notes and diagrams.
- [MIT License](LICENSE-CODE) — independently developed source code, scripts and examples.
- [Disclaimer and licensing scope](DISCLAIMER.md) — independent personal work; provided as-is; verify before use; third-party rights and existing licenses remain intact.

## Author

**Ramakrishna Kommineni** — [GitHub](https://github.com/imramakrishnak)

This repository is maintained as part of my independent learning and practical exploration of electronics, embedded programming, mechanical design and robotics.
