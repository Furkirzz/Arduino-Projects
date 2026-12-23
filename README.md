![Arduino Projects](docs/portfolio/cover.svg)

[![Arduino Uno build](https://github.com/Furkirzz/Arduino-Projects/actions/workflows/check.yml/badge.svg)](https://github.com/Furkirzz/Arduino-Projects/actions/workflows/check.yml)

# Arduino Projects

Four hands-on Arduino projects with original sketches and wiring diagrams. Open a folder, check the wiring and load its matching `.ino` file in Arduino IDE.

Her klasörde devre şeması, kaynak kod ve kısa bir deneme adımı var. Kabloları bağlamadan önce kartın gücünü kes.

| Project | Parts | Pins |
| --- | --- | --- |
| [Kara Şimşek](LedSweep/) | 6 LEDs, resistors | D2–D7 |
| [Joystick ile servo](JoystickServo/) | Joystick, servo | A0 → D3 |
| [Potansiyometre ile servo](PotentiometerServo/) | Potentiometer, SG90 | A0 → D3 |
| [RFID ile akıllı çöp kutusu](RfidLid/) | MFRC522, RFID card, servo | RST D9, SS D10, servo D8, SPI |

## Setup · Kurulum

Select the matching board and port in Arduino IDE. Install the libraries listed inside each folder, verify the sketch and upload it. Use the wiring diagram for that project and check the pin labels on your board.

Arduino IDE içinde kart ve port seçimini yap. Proje klasöründeki kütüphaneleri kur, kodu doğrula ve yükle.
