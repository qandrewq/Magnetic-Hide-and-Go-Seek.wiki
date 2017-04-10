Libraries
 
SparkFun_MAG3110_Breakout_Board_Arduino_Library:  This library assists in the operation of the magnetometer. From this, methods to initialize and take samples of data were used.
 
meArm Library: This library assists in the operation of the meArm robotic arm. This will enable the user to use Cartesian or polar coordinates. Inputs for this will correspond to millimeters.
 
![](http://bitofahack.com/timthumb/timthumb.php?zc=3&src=/images/meArm/arm_axis_cartesian.jpg)
 
Figure A: Cartesian Range
 
![](http://bitofahack.com/timthumb/timthumb.php?zc=3&src=/images/meArm/arm_axis_polar.jpg)
 
Figure B: Polar Range
 
Servo: This library will enable the use of the meArm library.
 
Code
 
First, the user must include libraries that will be used in the program.
 
<a href="http://imgur.com/3ZfZLKa"><img src="http://i.imgur.com/3ZfZLKa.png" title="source: imgur.com" /></a>
 
The pins for each of the servo motors must be set, which correlate to the I/O pins that will be sending signals to the robotic arm.
 
<a href="http://imgur.com/RzljWRt"><img src="http://i.imgur.com/RzljWRt.png" title="source: imgur.com" /></a>
 
X, Y, and Z variables must be set to control the motion of the robotic arm. Another set of these will be used for the output from the magnetometer, corresponding to the readings in each direction. Only the Z readings will be used, however, because it provides the greatest feedback of how close the arm is to it in space. A variable for the magnitude must also be declared to save readings from the magnetometer.
 
<a href="http://imgur.com/Na9khIS"><img src="http://i.imgur.com/Na9khIS.png" title="source: imgur.com" /></a>
 
The magnetometer and the robotic arm must be instantiated next, in order to gain readings and control the arm. The arm instantiation includes the designation of each servos' range.
 
<a href="http://imgur.com/rhacAtM"><img src="http://i.imgur.com/rhacAtM.png" title="source: imgur.com" /></a>
 
These values provided can be found by testing the servos while they are connected to the arm. While assembling the meArm, make sure that the servos will be able to work in the full range they are required. This range is shown in Figures C through E below. Using the write function of the servo library. The user will be able to use this function and the Serial monitor in order to change the position of the servo motor while seeing the value that corresponds.
 
![](http://bitofahack.com/images/meArm/arm_top_base_angle.jpg)
 
Figure C: Base Range
 
![](http://bitofahack.com/images/meArm/arm_side_45_90_shoulder_angle.jpg)
  
Figure D: Shoulder Range
 
![](http://bitofahack.com/timthumb/timthumb.php?zc=3&src=/images/meArm/arm_other_side_45_90_elbow_angle.jpg)
 
Figure E: Elbow Range
 
Once these values are found and the arm is instantiated. The preparation for the program is done.
Next, in the setup method, the arm, magnetometer, and Serial monitor are initialized.
 
<a href="http://imgur.com/iMbEGXM"><img src="http://i.imgur.com/iMbEGXM.png" title="source: imgur.com" /></a>
  
Pins for each servo are included here, which enable the methods from the meArm library to function.
In the loop method, the scanning will occur. First, the arm moves to the initial scanning location.
 
<a href="http://imgur.com/dcXExoJ"><img src="http://i.imgur.com/dcXExoJ.png" title="source: imgur.com" /></a>
 
After the arm moves to the location to begin scanning, a scan array must be created and a counter variable in order to register the coordinate and the corresponding magnitude. In the first scanning process, the arm will move along a single line to locate the position with the highest reading. This will show the arm where the closest location to the magnetometer is.
 
<a href="http://imgur.com/RFQqwUE"><img src="http://i.imgur.com/RFQqwUE.png" title="source: imgur.com" /></a>
 
