# 🇮🇳 ESP32 Independence Tribute V2

An animated **Independence Day tribute to India** built with an **ESP32** and a **128×64 SSD1306 OLED display**. Version 2 features multiple patriotic scenes including rockets, satellites, atomic energy, moon missions, fireworks, the Ashoka Chakra, and emotional tribute messages.

---

## ✨ Features

- 🚀 Animated rocket sequences
- 🛰️ Satellite and space-themed scenes
- ⚛️ Atomic energy animation
- 🌙 Moon mission tribute
- 🎆 Fireworks effects
- ☸️ Animated Ashoka Chakra
- 🇮🇳 Patriotic messages and transitions
- ❤️ Emotional tribute ending
- ⚡ Lightweight and optimized for ESP32
- 🛠️ Easy to customize

---

## 🛠️ Hardware Required

| Component | Quantity |
|-----------|:--------:|
| ESP32 Development Board | 1 |
| SSD1306 OLED Display (128×64) | 1 |
| Breadboard | 1 |
| Jumper Wires | As Required |
| USB Cable | 1 |

---

## 🔌 Wiring

| OLED Pin | ESP32 Pin |
|----------|-----------|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO 21 |
| SCL | GPIO 22 |

### Circuit Diagram

![Circuit Diagram](circuit.webp)

---

## 💻 Software Requirements

Install the following libraries using the **Arduino IDE Library Manager**:

- Adafruit GFX
- Adafruit SSD1306

Also make sure the **ESP32 Board Package** is installed in Arduino IDE.

---

## 🚀 Getting Started

1. Download or clone this repository.
2. Open the project in **Arduino IDE**.
3. Open the main `.ino` file.
4. Install the required libraries.
5. Connect the SSD1306 OLED according to the wiring diagram.
6. Select your ESP32 board and COM Port.
7. Upload the sketch.

The tribute animation will automatically start on the OLED display.

---

## 🎬 Animation Scenes

The project includes multiple Independence Day-inspired scenes such as:

- 🚀 Rocket launches
- 🛰️ Satellite animations
- ⚛️ Atomic energy
- 🌙 Moon mission tribute
- 🎆 Fireworks
- ☸️ Ashoka Chakra
- 🇮🇳 Patriotic messages
- ❤️ Emotional ending

---

## ⚙️ Customization

You can modify the project by changing:

- Text and messages
- Animation timing
- Scene duration
- Display effects
- Shapes and graphics

---

## ⚠️ Troubleshooting

| Problem | Solution |
|---------|----------|
| OLED remains blank | Check wiring and power connections |
| Display not detected | Verify the I²C address and connections |
| Upload failed | Check the ESP32 board and COM Port |
| Compilation error | Install the required libraries |
| Animation looks incorrect | Confirm you are using a 128×64 SSD1306 OLED |

---

## 📚 Technologies Used

- ESP32
- Arduino IDE
- C++
- SSD1306 OLED Display
- I²C Communication
- Adafruit GFX
- Adafruit SSD1306

---

## ⭐ Support

If you found this project helpful, consider giving this repository a **⭐ Star**.

Your support helps **LifeTronix** create more open-source Arduino, ESP32, IoT, and Robotics projects.

---

## 📄 License

This project is licensed under the **MIT License**.

---

<p align="center">
Made with ❤️ by <strong>LifeTronix</strong>
</p>
