Step by step instructions what we need to compile rx5808-pro-diversity project with oled screen

Make folder src(make it where you want, for example we made it in D:\rx5808 diversity) than make folder libraries in it..So it will look like this( D:\rx5808 diversity\src\libraries ).

You need to download .zip archives
https://github.com/sheaivey/rx5808-pro-diversity
https://github.com/adafruit/Adafruit-GFX-Library
https://github.com/adafruit/Adafruit_SSD1306
*If you have SH1106 oled screen download 
https://github.com/badzz/Adafruit_SH1106 (this is needed only for  SH1106 so i marked relevant stuf to this with *xx*)

Unzip Adafruit-GFX-Library-master, Adafruit_SSD1306-master, *Adafruit_SH1106-master* into libraries and rx5808-pro-diversity-master into src.. So you will have
D:\rx5808 diversity\src\libraries\Adafruit_SSD1306-master
D:\rx5808 diversity\src\libraries\Adafruit-GFX-Library-master
* D:\rx5808 diversity\src\libraries\Adafruit_SH1106-master *
D:\rx5808 diversity\src\rx5808-pro-diversity-master




Before we Compile/Verify we need to adjust size of OLED screen in file Adafruit_SSD1306.h, file is located in D:\rx5808 diversity\src\libraries\Adafruit_SSD1306-master. Open file Adafruit_SSD1306.h in text editor like notepad (i like to use notepad++).
Find those lines:
//   #define SSD1306_128_64
   #define SSD1306_128_32
//   #define SSD1306_96_16

Than comment #define SSD1306_128_32 and uncomment #define SSD1306_128_64 line so it will look like this
   #define SSD1306_128_64
//   #define SSD1306_128_32
//   #define SSD1306_96_16

*In case we have SH1106 oled screen we need to define that in settings.h file which is located in D:\rx5808 diversity\src\rx5808-pro-diversity-master open file in text editor(notepad, notepad++ or later in arduino ide before we hit verify look for tab settings.h) look for line //#define SH1106 and uncoment it so it will look like this #define SH1106 *


Download and install arduino ide software..
https://www.arduino.cc/

Now in arduino ide
File->Preferences(change Sketchbook location to src folder(D:\rx5808 diversity\src) and check the box "compilation" in "Show verbose output during" )->ok
Now in arduino ide 
File->sketchbook and select RX5808-pro-diversity 
Click Verify button( or Sketch -> Verify/Compile)  it should verify/compile without errors(at the end we might get "Low memory available, stability problems may occur." but it is ok anyway..