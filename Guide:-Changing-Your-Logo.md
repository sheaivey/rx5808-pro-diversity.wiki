# Quick Guide
1. Make sure you can both [compile the source](https://github.com/sheaivey/rx5808-pro-diversity/wiki/Guide:-Compiling-From-Source) and [upload to your receiver](https://github.com/sheaivey/rx5808-pro-diversity/wiki/Guide:-Flashing-Your-Receiver).
2. Create a `128x64` monochrome (1-bit) bitmap of your choosing.
3. Download [LCD Assistant](http://en.radzio.dxp.pl/bitmap_converter/).
4. Load in your image.
5. Select `Horizontal` for byte orientation, leave the rest at defaults.
6. Save the output from LCD Assistant.
7. Copy and paste the array contents (only; do not modify the definition) from the generated file into `logo` in `src/rx5808-pro-diversity/state_screensaver.cpp`.
8. Compile and upload.

![LCD Assistant](https://i.imgur.com/NwwsUG5.png)