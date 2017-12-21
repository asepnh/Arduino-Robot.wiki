Welcome to the Arduino-Robot wiki!

I will list down all the issues that I faced during the assembly & coding of the robot here. Only by remembering mistake avoids us from making the same one.

1. ENA & ENB Jumper
Remove the ENA & ENB jumper when you want to control the motor speed using PWM. If it stays connected, it means the speed is always full.
2. +5V Output from L298N to Arduino
The +5V output from L298N to Arduino needs to be plugged in to +5V pin, not the VCC pin. If you plug in to VCC pin, the Arduino doesn't run.
3. Sequence of if else 
It is important to sequence if else so Arduino will check for something first then do something else. For example, the most left or most right IR check to go sharp left or shaft right is placed after right or left IR check and go right or left. The robot can't navigate the zig zag properly and just went pass through because the condition for right or left IR was met.
4. Motor speed
When using bluetooth to control the robot, at full speed the robot won't move forward. It can turn 1 motor at full speed, but can't turn 2 motor at full speed. But at 100 speed both motor turns. So most likely I need more voltage and this 6V that I have may not be enough. Update: I bought a 9V battery holder, hooked it up and it runs damn fast.

![](https://github.com/adventourer/Arduino-Robot/blob/master/ArduinoRobot.PNG)