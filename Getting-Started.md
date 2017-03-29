Getting Started

**Hardware**
Arduino Uno R3: This is the microcontroller that will be used to control this embedded system and will be implementing the code provided.
Sparkfun MAG3110: This is the sensor that will be used in this project to detect local magnetic fields.
Adafruit BSS138: This is the logic level converter that was used to convert 5V signals from the Arduino to 3.3V for the magnetometer.
TowerPro SG90: Three of these servo motors will control the movement of the robot.
Other Materials:
meArm Robotic Arm: This robotic arm will be used as the frame and moving structure that the servo motors will control.
Magnet: A magnet will be attached to the robotic arm to create a local magnetic field.

**Hardware Assembly**
To set up this project, one needs to understand that the Sparkfun MAG3110 magnetometer only takes 1.95V to 3.6V signals, while the Arduino sends 5V signals. The Arduino can power a 3.3V device, however, it would need a resistor or another means to convert the signals so the magnetometer should be connected directly to the 3.3V from the Arduino and the GND should be connected to the common GND. The Adafruit BSS138 logic level converter is used to quickly and smoothly convert signals to protect the sensor. The SCL (Serial Clock) and SDL (Serial Data) pins will have their signals converted from 3.3V to 5V and vice versa using the logic level converter. The SCL and SDA pins enable the magnetometer to communicate with the Arduino via I¬2C communication. These should be connected to the corresponding pins from the Arduino, SDA to A4 (A1 to B1) and SCL to A5 (A2 to B2). The 5V should connect to the HV (High Voltage) pin while the 3.3V should be connected to the LV (Low Voltage) pin. This will enable the logic level converter to transfer signals between these two voltage levels. Two GND pins should also be connected to the logic level converter. Each TowerPro SG90 servo motor has 3 wires coming out of it. The darkest wire is the GND wire and should be connected to the common GND line. The red wire should connect to the 5V power line. The yellow wire should connect to an I/O pin on the Arduino so that it can control the movement of the servo motor.

![](<a href="http://imgur.com/IBMzZCS"><img src="http://i.imgur.com/IBMzZCS.jpg" title="source: imgur.com" /></a>)