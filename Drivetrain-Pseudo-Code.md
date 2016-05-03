
Mecanum Drive


X axis: axis 5

Y axis 1: axis 1

Y axis 2: axis 0



Left1, left2, right1, right2

Left1: speed1

Left2: speed2

Right1: speed3

Right2: speed4



Robot.setspeed(speed1, speed2, speed3, speed4)



If getaxis1, speed1=speed2=robot.getjoystick(1)

If getaxis0, speed3=speed4=robot.getjoystick(0)

If getaxis5, speed1=speed3=-robot.getjoystick(5), speed2=speed4=robot.getjoystick(5)

Else speed1=speed2=speed3=speed4=0



H-Drive



Left1, Left2, Right1, Right2, Middle

Left1=left2=speed1

Right1=right2=speed2

Middle=speed3



X axis: axis5

Y axis 1: axis1

Y axis 2: axis 0



Robot.setspeed(speed1, speed2, speed3)

Speed1=robot.getjoystick(1)

Speed2=robot.getjoystick(0)

Speed3=robot.getjoystick(5)

