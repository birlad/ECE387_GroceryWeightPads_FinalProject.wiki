# Group Members
Colin Sellers, Saad Halail, Qin Huai, Dhruv Birla

# Overview
We are looking to build configurable mats for groceries. The mats will have weight sensors attached under them. Users can place the mats on cabinet shelves or in refrigerators, after which they will place their groceries on the mats. The mat will be connected to a wireless OLED screen, which will be on at all times, to display the different weights of each item that is placed on the mat and a sound chip to alert the user if a product is running low. In the future, we will want to build an app where users can configure the weight level for each sensor individually to get alerts when the weight gets below the configured weight level.

Our backup plan is to use a Wi-Fi chip to connect to a smartphone if the wireless OLED screen does not work. Other changes may be made to the final project design as needed.

# Components
The Arduino Uno R3 (ATmega328P microcontroller) will be utilized to build this project, along with the following components:
* HX711 Load Cells and Amplifiers
* SSD1306 OLED Screen
* HM-11 Bluetooth Chip
* Buzzer

Other components may be added as needed.

# Applications
This project is intended to help users figure out what groceries they are running low on by displaying all the information in just one place, on one screen. The end goal would be to build an app that the weight sensors can communicate with so that users can access their grocery information anywhere and can use the app as a virtual grocery list by being able to check the weight levels in their homes for all of their groceries.

One other application of this project is that it can also be utilized to help users follow a specific recipe and cook food by weighing out specific amounts of each food and implementing a voice module that would give the user feedback to slow down and stop when pouring out each ingredient.

# Allocation of Work
The work will be divided (roughly) in the following way:
* Colin Sellers - Interfacing HX711 with Arduino
* Saad Halail - Writing program code
* Qin Huai - Hardware and wiring everything up
* Dhruv Birla - Researching libraries to use, debugging, hardware

# Timeline
![image](https://user-images.githubusercontent.com/69487256/159194604-4b568394-8e50-4361-a03a-365db4228795.png)
