# Welcome to the Christmas-Lights wiki!

William Scharpf, December 2022

***


This Matt Parker youtube video inspired me to build this Christmas-Light system: 
https://www.youtube.com/watch?v=TvlpIojusBE

### 1) Description
Build an electronic box that will control a programable set of LEDs.  Each LED's color and intensity is programed via an Arduino controller.  The intensity, color and timing information is provided via a text file placed on an SD card.  The Arduino reads the text file and address each LED individually. Each line in the file addresses one time step.  Each time step is approximately 0.05 seconds.

Figure showing the overall block diagram:

<img width="526" alt="Screenshot 2023-03-19 at 6 06 10 PM" src="https://user-images.githubusercontent.com/50158819/226785821-ff99d297-7c56-40c5-a432-ea4332995e54.png">



Figure showing the electronics mounded in a weather proof box:
<img width="638" alt="Screenshot 2023-03-19 at 6 50 22 PM" src="https://user-images.githubusercontent.com/50158819/226785572-5a46eb76-7609-43a5-849d-59f82d2971bc.png">



Figure showing a more detail electrical wiring diagram: 
<img width="864" alt="Screenshot 2023-03-19 at 7 04 58 PM" src="https://user-images.githubusercontent.com/50158819/226785268-e3080951-3466-4034-8e91-8dd7a31bd126.png">

It is important to run heaver cord parallel to the led string. Otehrwise the voltage/power (5V) will drop as more strings are added.  The parallel power keeps the voltage at 5V. 

### 2) Parts list
Qnty - Description 

1, --- Adafruit Data logging Shield

1, --- Makerele Grey outdoor Electrical Box, Weatherproof, 11x7.5x5"

1, --- Arduino Mega 2560 Rev3, 

1, --- Alitove 5V 60A, 300W Power supply

7, --- Alitove WS2811 RGB LED Pixel Individually Addressable

 


### 3) The Code
The code has two components. The Arduino C++ that reads the SD card and controls the LEDs.  the second, written in Mat alb that generates the text file placed on the SD card. In the future the MATLAB code will be rewritten in Python.

### 3.1) Matlab

### 3.2) Python

### 3.2) Arduino

### 4) Videos
https://drive.google.com/file/d/10SDHHNf3692HQeR4Inw5E0dojnHXRFFh/view?usp=sharing
