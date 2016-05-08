**Introduction**
The purpose of this project is to map the RC car controllers to a gyroscopic controller. To do this I interfaced BJTs with the RC car controller. Then I used the Arduino mega to control the BJT's base current. Next I interfaced a gyroscope with the Arduino. With the completion of this project I will be able to control the RC car by tilting the controller.

**Parts**

* RC Car/Controller - $12.99 http://www.cvs.com/shop/household-grocery/gifts/gifts-for-kids/blue-hat-thunder-tumbler-radio-control-rally-car-prodid-458767  
* 4x NPN/PNP BJT (Final Prototype 2x S8050 and 2x 2N3904) - 100x $2.20 http://www.amazon.com/uxcell%C2%AE-2N3904-Three-Through-Transistors/dp/B008IFYBWW/ref=sr_1_2?ie=UTF8&qid=1462684635&sr=8-2&keywords=npn  
* Arduino Mega - $10 http://www.microcenter.com/product/431995/Arduino_Mega_2560  
* 9 volt battery - 4x $8.15 http://www.amazon.com/Duracell-MN-1604-Pack-MN1604/dp/B004DE54AA/ref=sr_1_4_a_it?ie=UTF8&qid=1462684714&sr=8-4&keywords=9+volt  
* Wires - 120x $8.99 http://www.amazon.com/Yueton-Multicolored-Female-Breadboard-Jumper/dp/B013DSZE8I/ref=sr_1_1?ie=UTF8&qid=1462684739&sr=8-1&keywords=wires+arduino  
* 4x 220ohm resistor - 400x $10.88 http://www.amazon.com/E-Projects-EPC-103-Value-Resistor-Kit/dp/B00E9YQQSS/ref=sr_1_1?ie=UTF8&qid=1462684762&sr=8-1&keywords=resistors  
* 1x Diode - 100x $2.50 http://www.amazon.com/100Pcs-Diode-1N4001-IN4001-DO-41/dp/B00UPSVH36/ref=sr_1_1?ie=UTF8&qid=1462684799&sr=8-1&keywords=diode  

Total Cost - $55.71

**Background**
Toy - The toy that I am modifying is called, Thunder Tumbler Radio Control 360 Degree Rally Car. It comes in two versions, with the only difference being color and operating frequency. One operates at 27 MHZ (Red) and the other operates at 49 MHz (Black). The car is composed of two motors, two leds, eight BJT, one IC, and several surface mounted devices. It is powered by 6 volts. The controller also has one IC with several surface mounted devices, power by 9v volt battery. The control mechanism on the controller is relatively simple. The left motor is control by the three metal prongs on the left and the right motor is control by the three metal prongs on the right. By making a connection between two metal prongs on the side same will result in a control signal being sent from the controller to the car. A connection between the top and middle prong will result in the car's motor moving forward. A connection between the bottom and middle prong will results in the car's motor moving backwards. The PCB on the car does not have an H-Bridge IC. Instead eight BJT, four NPN and four PNP, are use to control the motors.
![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/CarPCB_1.jpg)
![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/CarPCB_2.jpg)

**Car PCB pictures**

![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/Pictures/ControllerPCB_1.jpg)
![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/Pictures/ControllerPCB_2.jpg)

**Controller PCB pictures**

The gyroscope used in this project is the, GY-521 MPU-6050. It features three axis gyro and acceleration sensors. This module has eight pins; SCL, SDA, XDA, XCL, ADO, INT, and two pins for power. Only four pins on this module is required for this project; VCC, GND,SCL, and SDA. VCC will only accept 3.3 volts, any higher could potentially damage the module. SCL and SDA are arduino specific. For the mega SDA is D20 and SCL is D21. 


![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/Pictures/mpu-6050.jpg)
**Gyroscope [3]**

**Procedure**

I started my project by soldering nine wires onto the controller. Six of these wires are used to control the RC car. The other three are VCC, switch VCC and GND. VCC and GND are connected to the 9 volt battery. Switch VCC is connected to the arduino's Vin. I also placed a diode between switch VCC and Vin to prevent reverse voltage polarity. Next, I began to construct the BJT controller circuit. I started by measuring the voltage and current across the metal prongs. Then, I found suitable BJTs to be used to interface with the RC controller. I used two BJTs to control each motor. The BJTs are wire together so that the emitters are common. To interface this layout with the RC control, I wire the top and bottom prongs to the collector and the middle prong to the emitter when interfacing with NPN. If the BJTs is an PNP type this wiring is just flipped around. (**NOTE** In the final prototype I manage to acquire two more NPN transistor, these replaced the PNP used in the circuit below.) The base of the transistors are connected in series with a 220 ohms resistor that is connected to the arduino's digital output. Once these parts are assemble I started looking into operation of the Gyroscope. I used the Getting Started code in I2Cdevlib [1]. This code worked right away. The only adjustments I made were converting the raw data to practical and understandable data. This was done by multiplying the raw data by the sensitivity factor, which is 1/131 [2]. Then I added a 10ms delay. The raw data multiplied by the sensitivity factor gives the me unit degrees/sec. By multiplying this again with 10ms I am able to obtain degrees in the x, y, z positions.
![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/Pictures/ControllerPCB%20with%20Wires.jpg)

**RC Controller with Soldered wires**

![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/Pictures/ControllerBJTInterface.png)

**BJT Interface schematic**

![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/Pictures/FullSchematic.png)

**Complete Schematic**

![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/Pictures/Prototype.jpg)

**Final Prototype**


**Code Explanation**
The I used for the controller can be explained with the state machine depicted below: 
![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/Pictures/state.png)
To make this state machine easier to understand, think of the background as the Cartesian plane. gx and gy are degree moved in there respective axis. Threshold is a adjustable value used for calibration purposes. There are seven state used in this state machine. Each state represents neutral or a direction the RC car can move. The corresponding directions are: forward, backward, forward-left, forward-right, backward-left, backward-right. Adding neutral there are seven possible states the RC car can be in. In the code I am interpreting these states as, which motor and clockwise or counter-clockwise. These are not the direction that the RC car will ultimately move. Each state assigned with a unique base voltage output. For example the RC car is in State 1, the base of the Q2 and Q3(Refer to Complete Schematic) will be HIGH and Q1 and Q4 will be LOW. 

**Results**

With the completion of this project I manage to create a Gyroscope Remote Controlled RC Car. The car that was the result of this project operated within my exceptions. I exceptions some errors due to realistic factors such as friction and logic. Here are some of the problems with the Gyroscope Remote Controlled RC Car:   
1. Battery drain quicker - the motors are spin at full speed when turned on, there is no medium speed input.  
2. Range decreased - Swinging the controller around placed a lot strain on the antenna, which broke off eventually. Soldering the antenna back on had an effect on the range.   
3. Transition between left and right is a bit challenging.***    
4. Hard to achieve neutral state (Hard to stop the car).***     
5. Controlling the RC car is challenging due to inverted controls(tilting controller left turns car right) and state machine algorithm.     
***Mention in Demo         
[Demo Video](https://drive.google.com/a/miamioh.edu/file/d/0B-qc2k3ZEcPuMTJ0TER2SVllU2c/view?usp=sharing)

**Conclusion**   

With the completion of this project I realize how simple it is to modify toys. Given more time, I could of added so much more. I can start by fixing the problems in the results above. The first problem is a bit clearly a battery capacity issue. However, one thing I can do on my end is to reduce the speed of the motor. I can do this by sending PWM signals. The duty cycle of the PWM can be determine by a pot. I have not tested this idea but it is something I can explore. The second problem is range, which I can fixed obtaining a better antenna or extend the current antenna on both the car and controller. The third problem I can address by calibrating the code's threshold or changing the delay between each gyroscope sample. By changing delay between each data sample I can acquire more precise measurements on the tilt of the controller. On the down side my controller will become more sensitive. I can compensate this sensitivity by change more threshold. The fourth problem I can not see an algorithmic solution that I can added to the state. However, I can add an emergency stop button, that jumps the state to neutral no matter what state the controller is currently in. The fifth problem is just something the user has to master. The only thing I can do is uninvert the controller. This can be easily done by controling the base current with the digital output pins on the uC. 

**References**

[1]http://www.i2cdevlib.com/forums/topic/4-understanding-raw-values-of-accelerometer-and-gyrometer/  
[2]http://electronics.stackexchange.com/questions/39714/how-to-read-a-gyro-accelerometer  
[3]http://playground.arduino.cc/uploads/Main/mpu-6050.jpg  