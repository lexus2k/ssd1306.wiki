# HOW to run emulator mode

[tocstart]: # (toc start)

  * [Emulator core](#emulator-core)
  * [Preparing environment for Linux](#preparing-environment-for-linux)
  * [Preparing environment for Windows](#preparing-environment-for-windows)
  * [Compiling example and running emulation in Linux](#compiling-example-and-running-emulation-in-linux)
  * [Compiling example and running emulation in Windows](#compiling-example-and-running-emulation-in-windows)
  * [How to run lode runner demo on PC](#how-to-run-lode-runner-demo-on-pc)

[tocend]: # (toc end)

The library supports OLED/LCD emulation mode, so you can check your code prior to running it on real hardware.
At present only Linux OS and MinGW32 are supported, but you're welcome to add true Windows OS support.
Please remember: since emulation runs on HOST OS, the code will be compiled with host gcc/g++ compiler.

![Arkanoid](img/arkanoid_intro.png)

## Emulator core

There is a library located at `ssd1306/tools/sdl_core`, which implements OLED display emulation. The library code is easy, and you can add support you need directly to this library.

## Preparing environment for Linux

Emulator needs SDL2 library installed:
> sudo apt-get install libsdl2-dev

## Compiling example and running emulation in Linux

There is helper script in `ssd1306/tools` directory: ./build_and_run.sh
The following command will run example:
> cd ssd1306/tools<br>
> ./build_and_run.sh -p linux -e -f demos/ssd1306_demo<br>
> ./build_and_run.sh -p linux -e -f games/arkanoid

If you use old shell, then the script may not work correctly (due to the issue with parsing arguments), then you can compile and run using make command options:
> cd ssd1306/examples<br>
> make -f Makefile.linux SDL_EMULATION=y PROJECT=ssd1306_demo flash

flash target for Linux platform makes system to run compiled binary.

## Preparing environment for Windows

Currently only MINGW32 is supported.
  * First, Install MinGW32 (https://sourceforge.net/projects/mingw/files/Installer/). Next, emulator needs SDL2 library installed
  * install SDL2 for MinGW32 per [Instructions](http://lazyfoo.net/tutorials/SDL/01_hello_SDL/windows/mingw/index.php). Remember, you need to install SDL2!

## Compiling example and running emulation in Windows

For MinGW32 use the script below:
> cd ssd1306\tools<br>
> build_and_run.bat "demos/ssd1306_demo"<br>
> build_and_run.bat "games/arkanoid"

## How to run lode runner demo on PC

Linux:
> cd ssd1306\tools<br>
> ./build_and_run.sh -p linux -e -f games/lode_runner<br>

Windows:
> cd ssd1306\tools<br>
> build_and_run.bat "games/lode_runner"<br>
