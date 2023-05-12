# Contents
* [Introduction](#introduction)
* [Data Collection](#data-collection)
* [Grid Layout](#grid-layout)
* [Sensor Selection](#sensor-selection)
    * [How Does the Ultrasonic Sensor Work](#how-it-works)
* [Sources](#sources)

<a name="introduction"/>  
   
# Introduction

This page will review how the data for this project was captured.    

Data capture is an extremely important part of the project. In fact, it is _the_ most important part, because, without good data, we cannot expect good results.     

This section of the Wiki will detail the data collection process.

<a name="data-collection"/>    
  
# Data Collection
It is a reasonable thing to say that care, time and thought must be given to the data collection process. The process has three main stages under the headings `System`, `Objects` and `Format`. Each heading will have a number of sub-questions, which will need to be answered before data collection can start.

<p align="center">
<img src = "https://user-images.githubusercontent.com/11619696/228675953-40aad9dc-d36a-4d30-aca0-fa065762a6a3.png">
</p>

## System    
We can see from the figure above that the `System` section has a number of questions which are trying to determine the best method which can be employed to collect the data. There is no real question that this will be a microcontroller of some description used with a sensor.

### Microcontroller    
As any electronics engineer or hobbyist will tell you, there is a wide range of microcontrollers on the market today, but when looking for a microcontroller to use in a TinyML application, we need to make sure that it is a 32-bit platform. TinyML applications are written in C++, and this has been very well tested on the Arm Cortex-M Series architecture and has been ported to other applications, such as the ESP32 [4].

A list of microcontrollers which can be used for a TinyML project are given below:
- [Arduino Nano 33 BLE Sense](https://store-usa.arduino.cc/products/arduino-nano-33-ble-sense-with-headers)
- [Adafruit TensorFlow Lite for Microcontrollers Kit](https://www.adafruit.com/product/4317)
- [Adafruit EdgeBadge](https://www.adafruit.com/product/4400)
- [SparkFun Edge](https://www.sparkfun.com/products/15170)
- [Sony Spresense](https://developer.sony.com/develop/spresense/)
- [Espressif ESP32-DevKitC](https://www.espressif.com/en/products/hardware/esp32-devkitc/overview)
- [Espressif ESP-EYE](https://www.espressif.com/en/products/hardware/esp-eye/overview)       
- [Synopsys DesignWare ARC EM Software Development Platform](https://www.synopsys.com/dw/ipdir.php?ds=arc-em-software-development-platform)      
- [STM32F746 Discovery kit](https://www.st.com/en/evaluation-tools/32f746gdiscovery.html)      

This is not an exhaustive list and also does not cover the potential applications which could be covered by FPGAs. 

We will not go into an extensive discussion here on microcontrollers, as this is covered [here](https://github.com/ofithcheallaigh/masters_project/wiki/Discussion-on-Hardware-and-Software#hardware)


<a name="sensor-selection"/>
As the project got underway, a crucial point was reached when a decision had to be made on what sensor would be used for the data capture. An initial assessment was done on different sensors which could fit the scope of the project, keeping in mind considerations such as size, cost, accuracy sensor interface, range and voltage.

With these things in mind, the following list of options was compiled:
- Garmin LIDAR-Lite Optical Distance Sensor (V3)
- Ultrasonic Distance Sensor
- Garmin LIDAR-Lite Optical Distance Sensor (V4)
- IR Distance Sensor
- Large Ultrasonic (Sonar) with horn and UART Output
- Adafruit MLX90640 IR Thermal Camera - 55 degree      

The table below will detail some of the features of each:
| Sensor Name | Measuring Distance | Height | Width | Depth | Accuracy | Voltage | Interface | cost |
|-------------|--------------------|--------|-------|------ |----------|---------|-----------|------|
| Garmin LIDAR-Lite Optical Distance Sensor - V3 | 40 m | 40 mm | 48 mm | 20 mm | ±2.5 cm at > 1m | - | I2C or PWN | $130 | 
| Ultrasonic Distance Sensor | 2 cm to 450 cm | - | - | - | - | 3 - 5.5 V | - | $4 |
| Garmin LIDAR-Lite Optical Distance Sensor (V4) | 5 cm - 10 m | 52.2 mm | 21.2 mm | 24.0 mm | ± 1 cm to 2 m <br> ± 2 cm to 4 m <br> ± 5 cm to 10 m | 4.75-5.25VDC | I2C or ANT | $60 |
| IR Distance Sensor | 1 m | 18.6 mm | 44.3 mm | 13.5 mm | - | - | - | $15 |
| Large Ultrasonic (Sonar) with horn and UART Output | 28 cm - 600 cm | - | - | - | 1 cm ± 0.5% | 3.3 - 5 V | UART | $29 |
| Adafruit MLX90640 IR Thermal Camera - 55 degree | - | 25.7 mm | 17.7 mm | 16.0 mm | - 3.3 V | I2C | $75 |

The main characteristics detailed above were scored in a weighted-scoring system, where the characteristics were weighted with numbers 1 to 7, where 1 was the least important characteristic, and 7 is the most important characteristic. After that, each characteristic was given a score of 1 if the characteristic for a particular feature was good, a score of 0 if it wasn't important, and -1 if it was bad. As an example, a score of -1 would be assigned to the cost of a very expensive sensor. 

The full table can scores can be seen below:

<p align="center">
<img src = "https://github.com/ofithcheallaigh/masters_project/assets/11619696/8d4b9ae2-c2ab-4995-b967-93fca00c4b7e" >
</p>

We can see from this table that the ultrasonic distance sensor and the large ultrasonic sensor both scored the same. The decision then came down to availability. Having a number of ultrasonic distance sensors available means that that sensor was picked. 


### Ultrasonic Sensor
This section of the wiki will go into the operation of the ultrasonic sensor, which was 

<a name="how-it-works"/>

#### How Does the Ultrasonic Sensor Work?
The ultrasonic sensor's operating principle is quite simple. It works by emitting a sound wave (at 40 kHz) and then waits for that wave to be reflected back, calculating the distance the wave travelled based on the time it took to receive that return signal `[1]`. The set-up is shown in the diagram below:

<p align="center">
  <img src="https://user-images.githubusercontent.com/11619696/221373557-c256b903-30b5-468c-b932-0637306434b3.png" />
</p>

Typically, an ultrasonic sensor will have the transmitter and receiver built into one unit. These sections can be seen in the image below, where the transmitter is marked with a `T` in the bottom left corner, and the receiver is marked with an `R` in the bottom right corner `[2]`. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/11619696/221378715-90fa7320-b858-44f8-a86d-979a1e8d9b22.png" />
</p>

The distance is determined using the following equation:    

$$ D = (C * T)/2 $$

Where `D` is the distance, `C` is the speed of sound in air (taken as 343m/s at room temperature) and `T` is the time.

The ultrasonic sensor used in this project was the HC-SR04 `[3]`. The main features of the HC-SR04 include which are important for this project:
- Range of 2 cm to 400 cm 
- Measuring angle of 15&deg;

The sensor requires certain inputs which are provided by a microcontroller, which for this project, during the data collection phase is the Arduino Uno.   

<a name="grid-layout"/>    

### Grid Layout
Below is the grid layout used for data capture:

<p align="center">
<img src="https://user-images.githubusercontent.com/11619696/218680821-7f5c8a0a-bb47-47bc-ae30-e29c09be653c.png">
</p>

This is a 3 ft by 3 ft grid, where each grid is 1 ft by 1 ft. 

The data was collected using an Arduino Uno and two HC-SR04 ultrasonic sensors, pictures below:

<p align="center">
<img src = "https://user-images.githubusercontent.com/11619696/219598705-0c50ad55-56f3-4651-aa2e-22f323be8bb5.png" width="600" height="450">
</p>

## Objects and location
As has been stated, the data will be collected from a hallway, which can be seen below:
<p align="center">
<img src="https://github.com/ofithcheallaigh/masters_project/assets/11619696/fd2c6dc6-96b4-4435-943f-a30dff6075f5" width="50%" height="50%">
</p>

This hallway has a door which can be closed for data collection. The image below shows the large bin, which was used for data collection, in the hallway:

<p align="center">
<img src="https://github.com/ofithcheallaigh/masters_project/assets/11619696/b36a1cb5-9df7-46dd-8250-07001adfbce5" width="50%" height="50%">
</p>

## Format
The data collection system outputs the data to a serial port. This can be monitored using an application called Tera Term, shown below:
<p align="center">
<img src = "https://github.com/ofithcheallaigh/masters_project/assets/11619696/a7eccf0f-31f3-4158-a0e6-a8b982242fab">
</p>


<a name="sources"/>

# Sources
[1] https://www.arrow.com/en/research-and-events/articles/ultrasonic-sensors-how-they-work-and-how-to-use-them-with-arduino   
[2] https://randomnerdtutorials.com/complete-guide-for-ultrasonic-sensor-hc-sr04/     
[3] https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf       
[4] TensorFlow, "TensorFlow Lite for Microcontrollers," TensorFlow Org, 22 7 2022. [Online]. Available: https://www.tensorflow.org/lite/microcontrollers. [Accessed 2023 1 24].      