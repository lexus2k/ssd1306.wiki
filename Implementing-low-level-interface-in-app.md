# HOW to add new interface to ssd1306 library

These actions can be required if OLED display controller, you use, supports some non-standard interface.

## Implementing low level interface in app

If you need to add support for new interface to the library, just implement
interface specific functions and assign them to function pointers, defined in intf/ssd1306_interface.h header file:

```cpp
#include "intf/ssd1306_interface.h"

void interfaceInit(void)
{
    // do what you need to do to initialize interface HW here
}

void transmissionStart(void)
{
    // Prepare your interface for transmission
}

void transmissionEnd(void)
{
    // Complete transmission here
}

void interfaceSendByte(uint8_t data)
{
    // send byte over interface here
}

void interfaceSendBytes(const uint8_t *buffer, uint16_t len)
{
    // send len bytes over interface here
}

void interfaceClose(void)
{
    // Close your interface communication. Usually this line is required for Linux only
}

void transmissionCommandStart(void)
{
    // Usually this functions calls ssd1306_startTransmission() and
    // then switches interface to command mode. For i2c, it is sending 0x00.
}

void transmissionDataStart(void)
{
    // Usually this functions calls ssd1306_startTransmission() and
    // then switches interface to data mode. For i2c, it is sending 0x40.
}

void setup()
{
    ssd1306_intf.start = &transmissionStart;
    ssd1306_intf.stop  = &transmissionEnd;
    ssd1306_intf.send  = &interfaceSendByte;
    ssd1306_intf.close = &interfaceClose;
    ssd1306_intf.send_buffer = &interfaceSendBytes;
    ...
    # init your interface here
    interfaceInit();
    # init your display here
    ssd1306_128x64_init();
}
```
Refer to SPI, I2C interfaces init function to understand required implementation.
