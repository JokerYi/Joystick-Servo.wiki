# Joystick
The PS_2 joystick is a thumb operated device, that when we are going to use it, it offers a convenient way of getting operator input. It consists of two potentiometers and a push button switch. The two potentiometers indicate which direction the potentiometer is being pushed. The switch sends a low (or ground) when the joy stick knob is pressed. 
## The connection of Joystick
![](https://i1.wp.com/henrysbench.capnfatz.com/wp-content/uploads/2015/09/Arduino-PS2-Joystick-Pin-Outs.png?w=597)
This input device interfaces to your Arduino via five pins.   Three of which are inputs to your Arduino, while the remaining two supply voltage and ground.
The X, Y, Key pin need to connect to the analog pins in Arduino.
## The Output Orientation of Joystick
The graphic below shows the X and Y directions and also gives an indication of how the outputs will respond when the joystick is pushed in various directions. The X has 0~1023 to indicate the position of X, and the Y also has 0~1023 to indicate the position of Y. The key is the same as a normal switch. 

![](https://i2.wp.com/henrysbench.capnfatz.com/wp-content/uploads/2015/09/Arduino-PS2-Joystick-Output-Orientation.png?w=489)
[1]

# Servo
Servo motors are great devices that can turn to a specified position.

Usually, they have a servo arm that can turn 180 degrees. Using the Arduino, we can tell a servo to go to a specified position and it will go there. In our project, we use a continue servo, which means that the servo can rotate more than 180 degree and do not need to return to its original position. This kind of servo can make the vending machine push out the snack continuously. 
![](https://cdn.instructables.com/FCM/8DKT/IBXMML6A/FCM8DKTIBXMML6A.LARGE.jpg)

## The connection of Servo
Servo motors have three wires: power, ground, and signal. The power wire is typically red, and should be connected to the 5V pin on the Arduino board. The ground wire is typically black or brown and should be connected to a ground pin on the Arduino board. The signal pin is typically yellow, orange or white and should be connected to a digital pin on the Arduino board.
![](https://cdn.instructables.com/FYG/SWN3/IBXMMLB3/FYGSWN3IBXMMLB3.MEDIUM.jpg?width=614)

A servo motor has everything built in: a motor, a feedback circuit, and most important, a motor driver. It just needs one power line, one ground, and one control pin.

Following are the steps to connect a servo motor to the Arduino:
The servo motor has a female connector with three pins. The darkest or even black one is usually the ground. Connect this to the Arduino GND.
Connect the power cable that in all standards should be red to 5V on the Arduino.
Connect the remaining line on the servo connector to a digital pin on the Arduino.
[2]

# LEDS
In these parts, in order to make the users know which snacks they are choosing, we use four different colors of LEDs to show the current goods they are selecting. It is just for the symbol of four different snacks. 
![](http://i.imgur.com/DfEhp.jpg)

# Reference
[1]http://www.instructables.com/id/Arduino-Servo-Motors/

[2]http://www.instructables.com/id/Arduino-Servo-Motors/