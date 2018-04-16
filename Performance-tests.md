LCD: ssd1306 128x64 monochrome<br>
MCU: Atmega328p

## Performance SPI tests (ssd1306 128x64 spi) as for 16 APR 2018

| **Test** | **ssd1306 direct API** | **ssd1306 gfx canvas (buffered)** | **ssd1306 nano engine (buffered)** | **Adafruit_SSD1306 (buffered)** | **U8G2 (buffered)** |
| :-------- |:---:|:---:|:---------|:----|:----|
| clear buffer/screen |  2492us  |  390us   | 393us | _**388us**_ | 391us |
| **send buffer**  |  N/A  |  2769us  | _**2053us**_ | 2693us | 3543us |
| rect 32x32   |  305us   |  663us   | 163us | _**100us**_ | 171us |
| 6x8 Hello, world! | _**328us**_ | 723us | 674us | 6448us | 5651us |
| 6x8 Hello, world! 2x size | _**2490us**_ | 2873us | N/A | 6449us | N/A |

*Note:* For all buffered (canvas) operations `send buffer` time should be added to get the result on LCD

## Performance I2C tests (ssd1306 128x64 i2c) as for 16 APR 2018

| **Test** | **ssd1306 direct API** | **ssd1306 gfx canvas (buffered)** | **ssd1306 nano engine (buffered)** | **Adafruit_SSD1306 (buffered)** | **U8G2 (buffered)** |
| :-------- |:---:|:---:|:---------|:----|:----|
| clear buffer/screen      | 37868us |  390us   | 393us   | _**388us**_   | 391us  |
| **send buffer**   |  N/A  | 38101us  | _**37788us**_ | 39581us | 42196s |
| rect 32x32        |  4065us  |  663us   | 163us   | _**100us**_    | 171us  |
| 6x8 Hello, world! | 3279us   | 704us    | _**672us**_   | 6449us  | 5651us |
| 6x8 Hello, world! 2x size | 14447us | _**2997us**_ | N/A | 6450us | N/A |

*Note:* For all buffered (canvas) operations `send buffer` time should be added to get the result on LCD
