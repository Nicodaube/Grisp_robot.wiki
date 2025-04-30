## Robot Startup

The robot is controlled by the Laptop controller. However, It needs a bit of time to calibrate its Pmod Nav. During setup phase, the following LED color rules apply :
* The Left LED indicates the stability loop state:
1. :yellow_circle: Left LED flashing yellow means starting up.
2. :white_circle: Left LED flashing white means calibrating, do not touch the robot, as it is capturing the gyroscope data.
3. :green_circle: Left LED flashing green means calibration is done, you can start sending commands.
* The right LED indicates the network connection state:
1. :yellow_circle: Right LED flash yellow : The sensor is configuring, it tries to connect to the set WiFi.
2. :red_circle: Right LED flash red : Error in the pairing process. In that case, the sensor will retry to connect. If it stays that way, it may indicate a problem with your network (if using a mobile hotspot, try to relaunch it).
3. :white_circle: Right LED flash white : The GRiSP successfully connected to WiFI. It now waits for a ping from the controller.
4. :green_circle: Right LED flash green : The GRiSP successfully paired to the controller. It now waits for the controller to start the system.