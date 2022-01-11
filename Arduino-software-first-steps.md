### Here’s how to get everything up and running so you can upload code to your Teensy:

1. Download and install the[ Arduino IDE](https://www.arduino.cc/en/Main/Software) (not the web editor) and[ teensyduino](https://www.pjrc.com/teensy/td_download.html). 
Don’t use the win 10 app store version, just download the installer.  
For OSX use "[OS software](https://www.pjrc.com/teensy/td_153/Teensyduino_MacOS_Catalina.zip)" and allow it to access your documents folder as described [here](https://www.pjrc.com/teensy/td_download.html#mac_documents_folder).  
1. Install the Arduino IDE first, then Teensyduino.
1. On windows you'll open "Arduino", on OSX it's "Teensyduino". Open the correct one for your system.
1. Plug your Teensy into your computer with the supplied USB cable. The orange light should blink. 
1. In Arduino go to the tools menu. Under Board select “Teensy 3.2” Under port select whichever one says “Teensy 3.2” under “Teensy ports”. The port number on yours will be different and will change based on the USB port you're using. It will show also up differently on different systems.   
  
1. [Download the code from the first class](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Intro-to-Arduino-Jan-2022/tree/main/Class_1) and unzip it. 
1. Open the first code, "class_1-1_digital_read_and_write.ino", in Arduino (or Tensyduino whichever you are using).  
1. Go to sketch > Upload. The Arduino IDE will do some work then the Teensyduino window will pop up. It should automatically upload the code. If Arduino or the Teensyduino window says this didn’t happen, press the small white button on the Teensy.   
Once uploaded it will blink differently than it did before. 
  
![Teensyduino window](https://github.com/BleepLabs/Dadageek-August20/blob/master/images/teensyduino%20window.jpg?raw=true)   
The Teensyduino window   
  
9. To change how fast it's blinking, just change what `period` is equal to in the declaration section and upload the code again.   