## How to create new font for the library

The ssd1306 library supported only fixed-size fonts. You can easily add new fonts to your application, using (GLCD Font Creator)[https://www.mikroe.com/glcd-font-creator] application.

1. Download and install (GLCD Font Creator)[https://www.mikroe.com/glcd-font-creator]
2. Download and install Python 2.7
3. Generate the want you need in GLCD Font Creator application.
4. Export created font by pressing "Export to GLCD" button to some file glcdfont.c
![Export font](img/glcd_export.png)
5. Run python script glcd_to_ssd1306.py
> glcd_to_ssd1306.py glcdfont.c > ssd1306font.c

6. Copy generated font code to your application and use the font:
```cpp
    ssd1306_setFixedFont(YOUR_FONT_NAME);
    ssd1306_printFixed (0,  8, "Hello", STYLE_NORMAL);
```
