# Order materials
All materials were ordered from Amazon:
- 4-50kg load cells with HX711 Chip. 
- HM-10 Bluetooth Chip.  
- level weighing surface. 
- Arduino UNO. 
- Resistors. 


# Wiring
### Schematic Diagram: 
![](https://github.com/birlad/ECE387_GroceryWeightPads_FinalProject/blob/main/3a69bc00a619c61485322c3e29e6b4b2346a9f3b.webp)


The weight scale is construced with a load cell in each corner of the board. Each load cell has 3 wires. A black, white and red. The black and white wires are soldered together to connect each corner. The red wires are connected to the HX711 amplifier to send changes in resistance to the arduino to determine weight change. E+ and E- load cells are used for standard vcc and ground. The A- and A+ are for determining resistance in the circuit. The orientation of these cells are not important as long as the two E wires and the two A wires are diagonal from each other. If resulting numbers are in the negatives, simply switch the pins of A+ and A- to invert the results.

*** 
![image](https://user-images.githubusercontent.com/64754419/168380549-b18ab087-5659-4f32-9a60-3a06d35d9686.png)

Each load cell has two strain guages inside which are resistors that change resistance as they are bent. When a load is applied to the sensor it stretches out the strain guages and changes the resistance value which is measured by the HX711 chip. The chip then aplifies the resistance value sent to the arduino so that it can be processed and acurate weight can be determined. 

### Our design:
![image](https://user-images.githubusercontent.com/64754419/168374848-733a4356-6a02-41d3-bd1c-6717f62e2b8b.png)


# Assemble equipment

# Test 1

# Fix Error

# Test 2

# Conclusion