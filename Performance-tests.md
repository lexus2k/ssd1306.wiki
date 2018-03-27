LCD: ssd1306 128x64 monochrome<br>
MCU: Atmega328p

## Performance SPI tests (ssd1306 128x64 spi) as for 27 MAR 2018

| **Test** | **ssd1306 direct API** | **ssd1306 gfx canvas** | **ssd1306 nano engine** | **Adafruit_SSD1306** | **U8G2** |
| :-------- |:---:|:---:|:---------|:----|:----|
| clear buffer/screen |  2559us  |  390us   | 393us | _388us_ | 391us |
| **send buffer**  |  N/A  |  2769us  | 2756us | _2693us_ | 3543us |
| rect 32x32   |  317us   |  663us   | 163us | _100us_ | 171us |
| 6x8 Hello, world! | 335us | _723us_ | 764us | 6448us | 5651us |
| 6x8 Hello, world! 2x size | 2516us | _2873us_ | N/A | 6449us | N/A |

*Note:* For all buffered (canvas) operations `send buffer` time should be added to get the result on LCD

## Performance I2C tests (ssd1306 128x64 i2c) as for 27 MAR 2018

| **Test** | **ssd1306 direct API** | **ssd1306 gfx canvas** | **ssd1306 nano engine** | **Adafruit_SSD1306** | **U8G2** |
| :-------- |:---:|:---:|:---------|:----|:----|
| clear buffer/screen      | 37868us |  390us   | 393us   | _**388us**_   | 391us  |
| **send buffer**   |  N/A  | 38101us  | _38091us_ | 39581us | 42196s |
| rect 32x32        |  4065us  |  663us   | 163us   | _100us_    | 171us  |
| 6x8 Hello, world! | 3279us   | 704us    | _672us_   | 6449us  | 5651us |
| 6x8 Hello, world! 2x size | 14447us | _2997us_ | N/A | 6450us | N/A |

*Note:* For all buffered (canvas) operations `send buffer` time should be added to get the result on LCD
