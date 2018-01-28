# HOW to add new interface to ssd1306 library

## Adding new interface

If you need to add support for new interface to the library, just implement
interface specific functions and assign them to function pointers:

```cpp
#include "intf/ssd1306_interface.h"

void setup()
{
    ssd1306_startTransmission = &myStartTransmissionFunc;
    ssd1306_endTransmission   = &myEndTransmissionFunc;
    ssd1306_sendByte          = &mySendByteToInterfaceFunc;
    ssd1306_commandStart      = &myStartCommandModeTransmissionFunc;
    ssd1306_dataStart         = &myStartDataModeTransmissionFunc;
    ...
    # init your interface here
    myInterfaceInit();
    ssd1306_128x64_init();
}
```
Refer to SPI, I2C interfaces init function to understand required implementation.
