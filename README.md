# S3-Small-128-x32-display
Connecting an I2C OLED display to an ESP32-S3 is straightforward, but because the ESP32-S3 allows you to define almost any pin as I2C, you need to be explicit in your wiring and code.

1. The Wiring
The ESP32-S3 natively uses 3.3V logic. Most OLED modules can handle a 3.3V power supply (VCC), which is safer for your board than using 5V.

I recommend using GPIO 8 and GPIO 9 for the connection. These are the default hardware I2C pins for the ESP32-S3 chip, ensuring the best performance.


OLED Pin,Connection on ESP32-S3,Note
GND,              GND,             Ground
VCC,              3.3V (or 3V3),   Power (Do not use 5V if possible)
SCK (or SCL),     GPIO 9,          I2C Clock
SDA,              GPIO8,           I2C Data


This will need "Adafruit SSD1306" and "Adafruit GFX Library"
