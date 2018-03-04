# FAQ

[tocstart]: # (toc start)

  * [How to reduce code size](#how-to-reduce-code-size)

[tocend]: # (toc end)

## How to reduce code size

**_The main rule here is "the less different functions you use from ssd1306 library, the less flash space it requires"._**

For atmega328p ssd1331 display initialization code needs 392 bytes, but you also need to initialize SPI interface to communicate with display module. Arduino SPI library for atmega328p eats another 892 bytes. Adding single `ssd1306_clearScreen()` to your program need another 88 bytes of flash (calling `ssd1306_clearScreen()` twice from the sketch needs 88 bytes for first call + 4 bytes for second call). Thus, the idea is clear: it is ok to call specific function several times from source code, but number of different used functions should be reduced. <br><br>
There is very helpful script for AVR controllers in ssd1306/tools directory: `avrparse.bat` for Windows and `avrparse.sh` for Linux, it provides detailed information on functions and data variables space consumption.