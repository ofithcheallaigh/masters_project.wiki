# Contents
* [Introduction](#introduction)
* [Data Collection](#data-collection)
* [Grid Layout](#grid-layout)
* [Ultrasonic Sensor](#ultrasonic-sensor)
    * [How Does the Ultrasonic Sensor Work](#how-it-works)
* [Sources](#sources)

<a name="introduction"/>  
   
# Introduction

This page will review how the data for this project was captured.    

Data capture is an extremely important part of the project. In fact, it is _the_ most important part, because without good data, we cannot expect good results.     

This section of the Wiki will detail the data collection process.

<a name="data-collection"/>    
  
# Data Collection
It is a reasonable thing to say that care, time and thought must be given to the data collection process. The process has three main stages, which come under the headings `System`, `Objects` and `Format`. Each heading will have a number of sub-questions, which will need to be answered before data collection can start.

<p align="center">
<img src = "https://user-images.githubusercontent.com/11619696/228675953-40aad9dc-d36a-4d30-aca0-fa065762a6a3.png">
</p>

## System    
We can see from the figure above that the `System` section has a number of questions which are trying to determine the best method which can be employed to collect the data. There is no real question that this will be a microcontroller of some description used with a sensor.

### Microcontroller    
As any electronics hobbyist or engineer will tell you, there is a wide range of microcontrollers on the market today      
https://www.tensorflow.org/lite/microcontrollers

<a name="grid-layout"/>    

# Grid Layout
Below is the grid layout used for data capture:

<p align="center">
<img src="https://user-images.githubusercontent.com/11619696/218680821-7f5c8a0a-bb47-47bc-ae30-e29c09be653c.png">
</p>

This is a 3ft by 3ft grid, where each grid is 1ft by 1ft. 

The data was collected using an Arduino Uno and two the HC-SR04 ultrasonic sensors, pictures below:

<p align="center">
<img src = "https://user-images.githubusercontent.com/11619696/219598705-0c50ad55-56f3-4651-aa2e-22f323be8bb5.png" width="600" height="450">
</p>


<a name="ultrasonic-sensor"/>

# Ultrasonic Sensor
This section of the wiki will go into the operation of the ultrasonic sensor, which was part of the kit used to gather the data for this project.

<a name="how-it-works"/>

## How Does the Ultrasonic Sensor Work?
The ultrasonic sensor's operating principle is quite simple. It works by emitting a sound wave (at 40 kHz) then waits for that wave to be reflected back, calculating the distance the wave travelled based on the time it took to receive that return signal [1]. The set up is shown in the diagram below:

<p align="center">
  <img src="https://user-images.githubusercontent.com/11619696/221373557-c256b903-30b5-468c-b932-0637306434b3.png" />
</p>

Typically, an ultrasonic sensor will have the transmitter and receiver built into the one unit. These sections can be seen in the image below, where the transmitter is marked with a `T` in the bottom left corner, and the receiver is marked with an `R` in the bottom right corner [2]. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/11619696/221378715-90fa7320-b858-44f8-a86d-979a1e8d9b22.png" />
</p>

The distance is determined using the following equation:    

$$ D = (C * T)/2 $$

Where `D` is the distance, `C` is the speed of sound in air (taken as 343m/s at room temperature) and `T` is the time.

The ultrasonic sensor used in this project was the HC-SR04 [3]. The main features of the HC-SR04 include which are important this project:
- Range of 2 cm to 400 cm 
- Measuring angle of 15&deg;

The sensor requires certain inputs which are provided my a microcontroller, which for this project, during the data collection phase is the Arduino Uno. 

<a name="sources"/>

# Sources
[1] https://www.arrow.com/en/research-and-events/articles/ultrasonic-sensors-how-they-work-and-how-to-use-them-with-arduino   
[2] https://randomnerdtutorials.com/complete-guide-for-ultrasonic-sensor-hc-sr04/     
[3] https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf