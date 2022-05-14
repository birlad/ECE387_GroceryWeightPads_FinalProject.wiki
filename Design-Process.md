# Design Overview 

### Schematic Diagram: 
![](https://github.com/birlad/ECE387_GroceryWeightPads_FinalProject/blob/main/3a69bc00a619c61485322c3e29e6b4b2346a9f3b.webp)

The weight scale is constructed with 4 x 50kg load cells, one in each corner of the board. Each load cell has 3 wires - black, white, and red. The black and white wires are soldered together to connect each corner of the board. The red wires are connected to the HX711 amplifier to send changes in resistance to the Arduino to determine weight. E+ and E- load cells are used for standard VCC and Ground. The A- and A+ are for determining resistance fluctuation in the circuit. The orientation of these cells are not important as long as the two E wires and A wires are diagonal from each other. If resulting numbers are in the negatives, simply switch the pins of A+ and A- to invert the results.

*** 
![image](https://user-images.githubusercontent.com/64754419/168380549-b18ab087-5659-4f32-9a60-3a06d35d9686.png)

Each load cell has two strain gauges inside which are resistors that change resistance as they are bent. When a load is applied to the cell, it stretches out the strain gauges and changes the resistance, in turn fluctuating the voltage measured by the HX711 chip. The chip then amplifies that measurement and sends it to the Arduino so that it can be processed for accurate weight determination. Each load cell can hold up to 50kg each, so a 4 x 50kg load cell configuration (full-bridge) can handle up to 200kg. According to the specs of these load cells, their accuracy is +=0.05% from the maximum rated value. At 50kg, that would be an error of +-25g.

### Our design:
![image](https://user-images.githubusercontent.com/64754419/168374848-733a4356-6a02-41d3-bd1c-6717f62e2b8b.png)

Getting the weight scale to send measurements to the Arduino became a large issue for us at the start of the project. As a team this was our first experience with soldering, so connecting the pin rows to the HX711 chip proved to be rather difficult for us. After our first attempt at soldering, our scale was not outputting any numbers to the serial monitor. We were stuck for a while troubleshooting our board and checking each connection to ensure it was wired properly and that all pins were correctly assigned. We decided to try connecting each pin of the HX711 to an LED to ensure voltage was going through the chip. It was noticed from this test that the LED would only turn on when holding the two pin rows together on the HX711. This told us that the soldering on the chip was not secure enough. One of the pin rows had a slight wiggle to them, causing the signal to be lost when they were not held in place. We went to Brad Snyder for soldering advice and he was able to help us clean up our previous attempt. Once the chip was re-soldered, the serial monitor started displaying numbers. 
***
![image](https://user-images.githubusercontent.com/64754419/168404505-98839d60-7447-4146-aa80-29ea5d115e04.png)

We got numbers to finally display on the serial monitor. Our next problem was that the numbers on the serial monitor were jumping all over the place and not recognizing any weight changes on the board. Sonny Grooms helped provide the idea of connecting a pull-down resistor to the data output wire on the HX711 chip. Once we did this, and added a 0.01 uF decoupling capacitor, we were able to get much more consistent numbers on the serial monitor.

Still, something was missing. We realized that we needed a steady, level surface for the load cells to be mounted upon. Isaac Budde helped provide us with a polycarbonate sheet. This, combined with the soldering help, the pull-down resistor, and the decoupling capacitor gave us really consistent results, as seen in the video demo on the [[Home]] page.

# Implementing HM-10 Bluetooth Module
Once we finally got the load cell working, the next task was to implement the bluetooth module and send all the information that was currently displying to the serial monitor to the phone. ArduinoBlue is a very user-friendly library. The interface on the app lets you add buttons with ease, and methods in the library makes reading commands from the phone quick. The ArduinoBlue phone object connects to the bluetooth module and has helper methods for reading button presses and text inputs.

The example library we were using used the serial monitor to tare and calibrate the weight scale. We emulated these functions on the bluetooth app to reduce our dependency on another device and make our project completely functional using only a smartphone. This is also visible in the video demo on the [[Home]] page.
