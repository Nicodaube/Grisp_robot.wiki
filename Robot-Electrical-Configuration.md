In order to build the auto balanced robot, you will need to construct its electrical system. Be sure to follow all these steps to avoid mishap or overheating.

:bell: Test all the electrical system before setting it up on the robot.

## Step 1 : PCB setup

The custom PCB does not come with the electricity inputs (on J3) and the male pins. You will then need to put pins on all J1, J2, J4, J5 using a small soldering Iron.

<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/img/PCB.png" alt="PCB" width="400"/>

Once its done, add the stepper drivers to the board. Don't forget to but the radiators on, it can get pretty hot.

## Step 2 : Buck converters setup

First, take the two buck converters and plug them to an electrical source (12V, 1.2A is enough). You should see the counter light up. Then, using a small screwdriver, turn the potentiometer to decrease the output voltage. Set one of the converters to 5V and one to 10V.

## Step 3 : Modifying existing cables.

You will need to invert two cables on the motors cables. Invert the blue and the green ones. 

:bell: Advice : It can of course be done on either end of the cable, but can be easier to do on the black connector. Using a small flat screwdriver, gently pull up the small plastic latch. While doing that, pull the cable out. You can then reinsert it easily. When you hear the second click, you're done.

<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/img/motor_cables.png" alt="PCB" width="300"/>

You will also need to modify the USB cables you bought. Use tin soldering to extend the cable, just keeping the micro-USB part.

## Step 3 : Wiring it all

Now, you may start to build your cables following the schematic hereafter. Beware of the length of your cables, or you will have a hard time building your robot.

| [:arrow_backward: Previous Page](https://github.com/Nicodaube/balancing_robot/wiki/Robot-Material-requirements) | [:house:](https://github.com/Nicodaube/Grisp_robot/wiki/Home) | [:arrow_forward: Next Page](https://github.com/Nicodaube/balancing_robot/wiki/Robot-Construction)
| --- | --- | ---