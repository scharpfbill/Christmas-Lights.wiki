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

It is important to run heaver cord parallel to the led string. Otherwise the voltage/power (5V) will drop as more strings are added.  The parallel cable/power keeps the voltage at 5V. 

### 2) Parts list
Qnty - Description 

1, --- Adafruit Data logging Shield

1, --- Makerele Grey outdoor Electrical Box, Weatherproof, 11x7.5x5"

1, --- Arduino Mega 2560 Rev3, 

1, --- Alitove 5V 60A, 300W Power supply

7, --- Alitove WS2811 RGB LED Pixel Individually Addressable

 


### 3) The Code and Process
The code has two components. The C++ program that runs on the Arduino.  It reads the SD card and controls the individual LEDs. The second program(s), written in Matlab, generates the text file placed on the SD card. In the future the MATLAB code will be rewritten in Python. Here there are a few programs/scripts to run that will generate the text file along with the process to load and update the SD card. 

### 3.1) Flow:
* Create a LEDLocation spread sheet (File containing locations of all the LEDs.
* Run a script/program that reads the LEDlocation data, used some algrythm via a script or program that generates a table of LEDs as a function of time. 
* Run a Script that combines timeing tables into one table
* Copy the file to the SD card and place it in the Arduino

### 3.2) LED Location table:
1. Generate the LED location table: LED_loc.xlsx. The spread sheet is a record of the location of each LED. It is located in a directory: LEDlocations/LEDLoc_YYYYMMDD/. Used a type of version control by date within the folder name.  

For now I generated the table by measuring each LED, by hand, with a ruler. All units are in inches. the orgin is at the base of hte tree at the pole.  We tested the location file by running a timing-file the moves a reg-green line either up/down or side to side.  look for errors in the location.  Then updated the LEDlocation file.

The Spread Sheet has the following format:
<img width="654" alt="image" src="https://user-images.githubusercontent.com/50158819/226801545-c922f969-2524-4f9c-9839-9eccff064293.png">

### 3.3) Matlab
These matlab script was intended as a work in progress. The code that generates the data file for the SD card is in 4 parts.  
1. ChristmasTreeProject.m
 * Parent script that call the various other scripts.

2. MakeTimingTable_FName.m
 * Multiple files, each file contains algorithm for a particle pattern.
 * Reads in the location file.
 * Generate the timing file, defining which LED as a function of time.

3. MakeSDFile.m
 * Take the timing table, in a matlab format and write it as a text file.

4. MergeSDFiles_main.m
 * Calls function MergeSDFiles_2files_fade.m
 * Merge all the SD files into one, fading between each pattern.  

### 3.4) Python
under construction

### 3.4) Arduino

   W. Scharpf, 16July 2022. 
   This script reads data from an SD card then tells which LED to light.  At teach time step all LEDs are defined.
   Used here are the WWS2811 LEDs. They come in groups of 50, here are call LED strings
   
   There are three versions of this program:
   1) Echos the data from the file on the SD drive to the Serial Port. Runs only once, in the setup section.
   2) Doesn't echo data to the Serial port. Runs only once, in the setup section.
   3) Loops, Runs in the loop section.

Some notes:
 - Required to use a Arduino with larger sram or ram. The ARDUINO UNO memory is too small.  It can't run both the SD card and LED Libraries.
 - For some reason, There is about 500 character max per read call. I had to buffer per string.  
 - The SD card format:
    - Each line defines the LED intensity.
    - Each line defines an individual string (1 to 7) 
    - ASCII Character [0 to 5] are the line number.  Not used in the Arduino script
    - ASCII Character [6 to 7] are the string number.  Used by this script
    - ASCII Character [8] should be a colon, ':'.  
    - ASCII Character[9 to 458]
      - LED1-R LED1-G LED1-B LED2-R LED2-G LED2-B ... LED458-R LED458-G LED458-B 
      - For each LED, the intensity is a 0 to 255 uint8, in %3i format
      - For each LED, there are three uint8 for Red, Green and Blue
    - ASCII Character [459 to 462] "|" and CR LF


### 4) Patterns
Below is described the different patterns of lights
(under construction)

MovingRing                  
Spin                        
On1attime
CandyCain                   
On1attime5times             
Updown       
Xflow                       
Rotate                      
Yflow                       
ZflowFast                   
Bubbles                    

### 5) Videos
https://drive.google.com/file/d/10SDHHNf3692HQeR4Inw5E0dojnHXRFFh/view?usp=sharing
