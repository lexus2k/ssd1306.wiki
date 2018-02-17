# HOW to run emulator mode

The library supports SSD1306/SSD1331 OLED emulation mode, so you can check your code prior to running it on real hardware.
At present only Linux OS is supported, but you're welcome to add Windows OS support.
Please remember: since emulation runs on HOST OS, the code will be compiled with host gcc/g++ compiler.

## Emulator core

There is a library located at `ssd1306/tools/sdl_core`, which implements OLED display emulation. The library code is easy, and you can add support you need directly to this library.

## Preparing environment

Emulator needs SDL2 library installed:
> sudo apt-get install libsdl2-dev

## Compiling example and running emulation

There is helper script in `ssd1306/tools` directory: ./build_and_run.sh
The following command will run example:
> cd ssd1306/tools<br>
> ./build_and_run.sh -p linux -e -f ssd1306_demo

If you use old shell, then the script may not work correctly (due to the issue with parsing arguments), then you can compile and run using make command options:
> cd ssd1306/examples<br>
> make -f Makefile.linux SDL_EMULATION=y PROJECT=ssd1306_demo flash

flash target for Linux platform makes system to run compiled binary.