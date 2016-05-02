**Introduction**
The purpose of this project is to map the RC car controllers to a gyroscopic controller. To do this I interfaced BJTs with the RC car controller. Then I used the Arduino mega to control the BJT's base current. Next I interfaced a gyroscope with the Arduino.

**Parts**

* RC Car/Controller
* 4x NPN/PNP BJT
* Arduino Mega
* 9 volt battery
* Wires
* 4x 220ohm resistor
* 1x Diode

**Background**
Toy - The toy that I am modifying is called, Thunder Tumbler Radio Control 360 Degree Rally Car. It comes in two versions, with the only different being color and operating frequency. One operates at 27 MHZ (Red) and the other operates at 49 MHz (Black). The car is composed of two motors, two leds, eight BJT, one IC, and several surface mounted devices. It is powered by 6volts. The controller also has one IC with several surface mounted devices, power by 9v volt battery. The control mechanism on the controller is relatively simple. The left motor is control by the three metal prongs on the left and the right motor is control by the three metal prongs on the right. By making a connection between two metal prongs on the side same, a signal will be sent to turn on the motor. A connection between the top and middle prong will result in the car's motor moving forward. A connection between the bottom and middle prong will results in the car's motor moving backwards. The PCB on the car does not have an H-Bridge IC. Instead eight BJT, four NPN and four PNP, are use to control the motors.
![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/CarPCB_1.jpg)
![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/CarPCB_2.jpg)
**Car PCB pictures**

![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/ControllerPCB_1.jpg)
![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/ControllerPCB_2.jpg)
**Controller PCB pictures




**Procedure**

![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/ControllerPCB%20with%20Wires.jpg)
![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/ControllerBJTInterface.png)
![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/FullSchematic.png)

**Code Explanation**

![](https://raw.githubusercontent.com/guow3/ECE-387-Ind.Final/master/state.png)

**Results**

**References**