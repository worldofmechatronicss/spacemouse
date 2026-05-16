# 🚀 Arduino Pro Micro Space Mouse

A DIY open-source Space Mouse built using an Arduino Pro Micro and dual analog joysticks.
This project provides smooth 3D navigation for CAD and design software like Blender, Fusion 360, SolidWorks, and more.

---

## ✨ Features

* Smooth 3D navigation
* USB HID support
* Compact and low-cost design
* Plug & Play
* Fully customizable controls
* Open-source hardware & software

---

## 🛠 Hardware

* Arduino Pro Micro (ATmega32U4)
* 2x Analog Joystick Modules
* Push Buttons (optional)
* Jumper Wires
* 3D Printed Case (optional)

---

## 💻 Supported Software

* Blender
* Fusion 360
* SolidWorks
* FreeCAD
* Cura
* Other 3D applications

---

## 🔌 Wiring

| Joystick | Arduino Pro Micro |
| -------- | ----------------- |
| VRX      | A0                |
| VRY      | A1                |
| SW       | D2                |
| VCC      | 5V                |
| GND      | GND               |

(Second joystick can be connected to A2/A3.)

---

## 📦 Installation

1. Clone the repository:

```bash
git clone https://github.com/yourusername/arduino-space-mouse.git
```

2. Open the `.ino` file in Arduino IDE

3. Select:

* Board: **Arduino Pro Micro**
* Processor: **ATmega32U4**

4. Upload the code

---

## 🎮 How It Works

The joysticks send movement data to the Arduino Pro Micro, which acts as a USB HID device and controls camera/object movement inside supported 3D software.

---

## 📸 Preview

Add project photos or GIFs here.

---

## 🚧 Future Improvements

* Wireless version
* OLED display
* Adjustable sensitivity
* RGB lighting
* Battery powered mode

---

## 📜 License

This project is open-source and free for personal and educational use.
