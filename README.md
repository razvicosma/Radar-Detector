# Radar Detector

An Arduino radar. A servo sweeps an ultrasonic sensor from side to side, and a small OLED screen draws the sweep. When something is within 40 cm, it appears as a circle and the buzzer sounds.

## Parts and pins

| Part | Pin |
|---|---|
| Ultrasonic sensor, trigger | 8 |
| Ultrasonic sensor, echo | 9 |
| Buzzer | 10 |
| Servo | 11 |
| SSD1306 OLED screen | I2C, address `0x3C` |

## Run

1. In the Arduino IDE, install **Adafruit GFX** and **Adafruit SSD1306**.
2. Open `Radar_detector.ino`, choose your board and upload.
