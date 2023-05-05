To be able to control the THRII via USB a powerful microcontroller board is needed.
There are some "must have" features for this controller board.

* USB port, that can be used in "**USB-Host Mode**". This is not the case for Arduino Uno and Arduino Mega2560 (at least not without an additional shield)
* Enough free **RAM**. We talk about RAM 
 sizes far above 32KB.
* **Fast speed**. We have to quickly handle a lot of in- and outgoing USB-Data and because I wanted to use a TFT display with real time view of parameter changes, there has to be a Hardware SPI interface.
* **SD card slot**, because sound patch data should be easily accessible and transferable from notebook or PC.
* Good **libraries for USB-Midi** with SysEx **and for the TFT** should be available.

I first used an ** Arduino Due **, but it was not really satisfying, because the USB-Host library is not working stable and fast enough. On the other hand it has got a hardware debugging feature - that helped me a lot.
But the ** Arduino Due ** uses an ARM Cortex controller, that is running out, so it will not be available any more anyway.

The game changer was finally the ** Teensy 3.6 **, mainly because of Paul Stoffregen's specialized USB-Host lib rary. It is small form factor and astonishingly fast an rich of RAM and features.
The only thing, it's creator Paul Stoffregen does not want to integrate is a hardware debug feature, which i miss very much.

At 2023 this Teensy 3.6 is not on stock.

For new designs the successor ** Teensy 4.1 ** should be used, that is even much more powerful.
The Teensy 4.0 is smaller and does not have a SD card slot.






