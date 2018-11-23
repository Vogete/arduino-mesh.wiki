## Needed hardware

- [WeMos D1 Mini](https://wiki.wemos.cc/products:d1:d1_mini) board, or any compatible ESP8266 or ESP8266EX powered Arduino board.
- [Adafruit Neopixel RGD LED strip](https://www.adafruit.com/product/1460), or any WS2812B or SK6812 based LED strip.
- At least 1 tactile button per board
- MicroUSB data cable to power and program the Arduino boards

**IMPORTANT**: The tactile buttons should be connected to the **ground** (GND) and not to the 5V pin, since the code has been changed to use the `INPUT_PULLUP` method.

## Wiring
![wiring_new](https://user-images.githubusercontent.com/16021671/48959149-e0f8c280-ef63-11e8-9603-62200ff858f4.png)