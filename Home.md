
***
The Powerlounge's Halloween Skull project

##Elements
The project is based on simple elements: 

* Arduino Uno
* Servo which moves the arms back and forth
* 2 LEDs for the blinking eyes
* 2016 novelty: Audio Shield PKA02
* Ultrasound sensor for proximity detection.
* maybe: a SIM card and SMS receiving system to trigger on command...
* maybe: servo2 for the mouth...

The main idea: a tombstone has the proximity detector, and a not far is a skull mounted on a bar which reacts to people coming...
There's a (homemade) cable between the tombstone and the skull.

##Connectivity

The original version had the main board and On/Off switch in the tomb, the cable was used to extend the LEDs (eyes) and Servo (arms).
With all the additional functions, the current plan is to re-think the main board location and extend only the tomb (the detector).

DB9 cabling

Arduino Board | Box PCB | DB9 Cable | Ping 
------------- | ------- | --------- | ----
+5V | O12 | 9 | +5V  
GND | O13 | 4 | GND
2 | O14 | 7 | PING
3 |  O11 | 3 | ECHO
 
Box PCB Cabling

Arduino Board | Box PCB
------------- | -------
+5V | K15 
GND | K10

3-pin (servo1 - Arms)

Arduino Board | Box PCB | Servo
------------- | ------- | -----
 14 (A0) | N1 | Yellow (CMD)
.. | M1 | Red (VCC)
.. | L1 | Brown (GND)

3-pin (servo2 - Mouth)

Arduino Board | Box PCB | Servo
------------- | ------- | -----
15 (A1) | N5 | Yellow (CMD)
.. | M5 | Red (VCC)
.. | L5 | Brown (GND)

4-pin (head LEDs)

Arduino Board | Box PCB | Eyes
------------- | ------- | ----
4 | F2 | Left Eye
5 | F3 | Right Eye
.. | F4 | GND
.. | F5 | GND