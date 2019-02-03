# Performance tests

[tocstart]: # (toc start)

  * [SPI Performance tests Atmega328p ssd1306 128x64](#performance-spi-tests-ssd1306-128x64-spi-as-for-16-apr-2018)
  * [I2C Performance tests Atmega328p ssd1306 128x64](#performance-i2c-tests-ssd1306-128x64-i2c-as-for-16-apr-2018)
  * [SPI Performance tests Raspberry ssd1351 128x128](#performance-spi-tests-raspberry-ssd1351-128x64)

[tocend]: # (toc end)

## Performance SPI tests (ssd1306 128x64 spi) as for 16 APR 2018

LCD: ssd1306 128x64 monochrome<br>
MCU: Atmega328p
Buffer: 128x64 monochrome

| **Test** | **ssd1306 direct API** | **ssd1306 gfx canvas (buffered)** | **ssd1306 nano engine (buffered)** | **Adafruit_SSD1306 (buffered)** | **U8G2 (buffered)** |
| :-------- |:---:|:---:|:---------|:----|:----|
| clear buffer/screen |  2492us  |  390us   | 393us | _**388us**_ | 391us |
| **send buffer**  |  N/A  |  2769us  | _**2053us**_ | 2693us | 3543us |
| rect 32x32   |  305us   |  663us   | 163us | _**100us**_ | 171us |
| 6x8 Hello, world! | _**328us**_ | 723us | 674us | 6448us | 5651us |
| 6x8 Hello, world! 2x size | _**2490us**_ | 2873us | N/A | 6449us | N/A |

*Note:* For all buffered (canvas) operations `send buffer` time should be added to get the result on LCD

## Performance I2C tests (ssd1306 128x64 i2c) as for 16 APR 2018

LCD: ssd1306 128x64 monochrome<br>
MCU: Atmega328p
Buffer: 128x64 monochrome

| **Test** | **ssd1306 direct API** | **ssd1306 gfx canvas (buffered)** | **ssd1306 nano engine (buffered)** | **Adafruit_SSD1306 (buffered)** | **U8G2 (buffered)** |
| :-------- |:---:|:---:|:---------|:----|:----|
| clear buffer/screen      | 37868us |  390us   | 393us   | _**388us**_   | 391us  |
| **send buffer**   |  N/A  | 38101us  | _**37788us**_ | 39581us | 42196s |
| rect 32x32        |  4065us  |  663us   | 163us   | _**100us**_    | 171us  |
| 6x8 Hello, world! | 3279us   | 704us    | _**672us**_   | 6449us  | 5651us |
| 6x8 Hello, world! 2x size | 14447us | _**2997us**_ | N/A | 6450us | N/A |

*Note:* For all buffered (canvas) operations `send buffer` time should be added to get the result on LCD

## Performance SPI tests Raspberry ssd1351 128x64

LCD: ssd1351 128x128 16-bit color<br>
CPU: BCM (Raspberry Pi 2+)
Buffer: 128x128 monochrome for GFX canvas
Buffer: 128x128 16-bit color for nano engine

| **Test** | **ssd1351 direct API** | **ssd1351 gfx canvas (buffered mono)** | **ssd1351 nano engine (buffered color)** | **Adafruit_SSD1351 (buffered)** | **U8G2 (buffered)** |
| :-------- |:---:|:---:|:---------|:----|:----|
| clear buffer/screen |  78148us  |  1us   | _**32us**_ | not tested | not tested |
| **send buffer**  |  N/A  |  83617us  | _**71918us**_ | not tested | not tested |
| rect 32x32   |  12339us   |  3us   | _**3us**_ | not tested | not tested |
| 6x8 Hello, world! | 3532us | 15us | _**38us**_ | not tested | not tested |
| 6x8 Hello, world! 2x size | 13971us | _**41us**_ | N/A | not tested | N/A |
