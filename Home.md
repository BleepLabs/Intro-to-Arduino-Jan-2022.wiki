**Using GitHub**     
All class info, code, and instructions will be posted in this GitHub repository.     
The main "[Bleep Wiki](https://github.com/BleepLabs/Bleep-wiki/wiki)" contains lots of miscellaneous info on coding, synthesis, LEDs, and more. 
The code examples for the class can be accessed by clicking `<> Code` in the top left.  
Zoom recordings will be sent to you via email as this page is public.  
    
High tech code sharing system: [Paste is the Place](https://docs.google.com/document/d/1oBrYN54ojTY1UlSxNmihalkF6s6r3IirpRY0Y-UbBBY/edit)    
You can also use [Pastebin](https://pastebin.com/) or [gist](https://gist.github.com/) and send me a link but you'll need to make an account.
  

Teensy 3.2 pins:  
![](https://raw.githubusercontent.com/BleepLabs/Intro-to-Arduino-Jan-2022/main/Documents/teensy32pins.png)    
  
   
   
**Tentative class schedule:**    
    
### Class 1:    
[Arduino Reference](https://www.arduino.cc/reference/en/)  
[Commented code from Class 1](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Intro-to-Arduino-Jan-2022/tree/main/Class_1)  
  
Homework: Download and install the Arduino IDE using [this guide](https://github.com/BleepLabs/Intro-to-Arduino-Jan-2022/wiki/Arduino-software-first-steps).  Don't worry if you have issues, we'll go over it at the beginning of next class.  
    
   
**Class 2:**    
[Notes](https://github.com/BleepLabs/Intro-to-Arduino-Jan-2022/raw/main/Documents/Class%202%20notes%20-%20First%20breadboard%20circuits.pdf)  
[Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Intro-to-Arduino-Jan-2022/tree/main/Class_2)   
[Other examples](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/dadageek--light-and-sound--examples) Set USB type to midi in tools menu. 
  
**Class 3:**    
[Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Intro-to-Arduino-Jan-2022/tree/main/Class_3)   
Code prompts

Add a third pot to simply change the hue saturation and brightness of a line or bitmap or the whole screen.  
This might clear up what were were talking about regarding the colors being less apparent at lower brightness.   
Since the pixel setting need 0-1.0 and the pot returns 1024 try something like   
`Hue1 = analogRead(A0)/1023.0` where hue1 is a float.   
  
Use the two pots to change the color of one side of the screen, as in the top 4 rows, and one pot controls the other side  
When the button is pressed flip between a horizontal and vertical split  
What about diagonal?   
You could use bitmaps or a few ifs.   
  
Expand on the firework code  
Make the explosion dots only appear in a 5x5 box around the last position of the dot in mode 1  
Add another mode where the fireworks continue but as a different color  
   
Draw a random shape when a button is pressed   
Use LFOs or randoms to decide the positions of lines or shapes    
   
Make an animation using a thee dimensional array stating with "Class_3-Promp_example_1_3d_array" in the code download.     
Use one pot to control what frame is being shown and one to change colors   
   

**Class 4:**     
[Breadboard setup](https://github.com/BleepLabs/Intro-to-Arduino-Jan-2022/raw/main/Documents/Class%204%20breadboard%20setup.pdf)  
[Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Intro-to-Arduino-Jan-2022/tree/main/Class_4)   
At the end of class we'll do a little bit of audio so have some headphones with a 1/8" jack or an amp ready.  
  
  
**Class 5:**       
[Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Intro-to-Arduino-Jan-2022/tree/main/Class_5)   
[Synth 101](https://github.com/BleepLabs/Bleep-wiki/wiki/General-Synthesis-Basics)  
     
Prompts:  
- Sequence the drum sounds using an array and timing if.  
- Use touch contacts tor trigger drums and changer their frequency or pitchMod
- Incorporate LEDs using the same mechanism that triggers the sound or [peak](https://www.pjrc.com/teensy/gui/?info=AudioAnalyzePeak)  
- Play a sequence of notes on a waveform using the chromatic array. 

  
  
**Class 6:**    
[Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Intro-to-Arduino-Jan-2022/tree/main/Class_6)    
"Etch-A-Beat"   
[Bits and bytes](https://github.com/BleepLabs/Bleep-wiki/wiki/Memory-types,-variable-types,-and-analog-bit-depth)   
More on audio   
 
  
**Class 7:**    
[Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Intro-to-Arduino-Jan-2022/tree/main/Class_7)    
Accelerometer input  
[Info on digital communication](https://github.com/BleepLabs/Arduino-Light-And-Sound/wiki/SPI,-i2c,-and-other-serial-communication-methods)  
Putting it all together  
  

