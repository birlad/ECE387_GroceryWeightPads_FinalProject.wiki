# Design Overview 

### Schematic Diagram: 
![](https://github.com/birlad/ECE387_GroceryWeightPads_FinalProject/blob/main/3a69bc00a619c61485322c3e29e6b4b2346a9f3b.webp)


The weight scale is construced with 4, 50kg load cells, one in each corner of the board. Each load cell has 3 wires. A black, white and red. The black and white wires are soldered together to connect each corner of the board. The red wires are connected to the HX711 amplifier to send changes in resistance to the arduino to determine weight. E+ and E- load cells are used for standard vcc and ground. The A- and A+ are for determining resistance fluxuation in the circuit. The orientation of these cells are not important as long as the two E wires and A wires are diagonal from each other. If resulting numbers are in the negatives, simply switch the pins of A+ and A- to invert the results.

*** 
![image](https://user-images.githubusercontent.com/64754419/168380549-b18ab087-5659-4f32-9a60-3a06d35d9686.png)

Each load cell has two strain guages inside which are resistors that change resistance as they are bent. When a load is applied to the cell, it stretches out the strain guages and changes the resistance, in turn fluxuating the voltage measured by the HX711 chip. The chip then amplifies that measurement and sends it to the arduino so that it can be processed for acurate weight determination. The load cell can hold up to 50kg each, so a four, 50kg load cells can handle up to 200kg. According to the specs of these load cells, Their accuracy is +=0.05% from the maximum rated value. At 50kg that would be an error of +-25g. 

### Our design:
![image](https://user-images.githubusercontent.com/64754419/168374848-733a4356-6a02-41d3-bd1c-6717f62e2b8b.png)

Getting the weight scale to send measurements to the arduino became a large issue for us at the start of the project. As a team this was our first experience with soldering, connecting the pin rows to the HX711 chip proved to be rather difficult for us. After our first attempt at soldering, our scale was not outputing any numbers to the serial monitor. We were stuck for a while troubleshooting our board checking each connection to ensure it was wired properly and that all pins were correctly assigned. Colin decided to try connecting each pin of the HX711 to an LED to ensure voltage was going through the chip. It was noticed from this test that the LED would only turn on when holding the two pin rows together on the HX711. This told us that the soldering on the chip was not secure enough. One of the pin rows had a slight wiggle to them causing the signal to be lost when they were not held in place. We went to Brad for soldering advice and he was able to help us clean up our previous attempt. Once the chip was re-soldered, the serial monitor started displaying numbers. 
***
![image](https://user-images.githubusercontent.com/64754419/168404505-98839d60-7447-4146-aa80-29ea5d115e04.png)

Getting numbers to finally display on the monitor was nice. The only problem was now the numbers on the serial monitor were jumping all over the place and not recognizing any weight put on the board.



(cont.)


# Implementing HM-10 Bluetooth Module
Once we finally got the load cell working, the next task was to implement the bluetooth module and send all the information that was currently displying to the serial monitor to the phone. ArduinoBlue is a very user-friendly library. The interface on the app lets you add buttons with ease, and methods in the library makes reading commands from the phone quick. The ArduinoBlue phone object connects to the bluetooth module and has helper methods for reading button presses and text inputs.
(maybe picture or two)
