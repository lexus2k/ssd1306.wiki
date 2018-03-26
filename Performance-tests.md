## Performance SPI tests (ssd1306 128x64 spi) as for 26 MAR 2018

| **Test** | **ssd1306 direct API** | **ssd1306 gfx canvas** | **ssd1306 nano engine** | **Adafruit_SSD1306** | **U8G2** |
| :-------- |:---:|:---:|:---------|:----|:----|
| clear screen |  2559us  |  3144us  | 3148us | 3070us | 3922us |
| rect 32x32   |  317us   |  3417us  | 3494us | 2750us | 3704us |
| 6x8 Hello, world! | 335us | 3473us | 3428us | 5670us | 9183us |
| 6x8 Hello, world! 2x size | 2516us | 5627us | N/A | 9128us | N/A |


## Performance I2C tests (ssd1306 128x64 i2c) as for 26 MAR 2018

| **Test** | **ssd1306 direct API** | **ssd1306 gfx canvas** | **ssd1306 nano engine** | **Adafruit_SSD1306** | **U8G2** |
| :-------- |:---:|:---:|:---------|:----|:----|
| clear screen |  -us  |  -us  | 38481us | 39970us | 42569us |
| rect 32x32   |  -us   |  -us  | 38833us | 39643us | 42356us |
| 6x8 Hello, world! | -us | -us | 38765us | 42558us | 47847us |
| 6x8 Hello, world! 2x size | -us | -us | N/A | 46020us | N/A |