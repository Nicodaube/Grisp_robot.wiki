## Robot Startup

The robot is controlled by the Laptop controller. However, It needs a bit of time to calibrate its Pmod Nav. During setup phase, the following LED color rules apply :
* The Left LED indicates the stability loop state:
1. :yellow_circle: Left LED flashing yellow means starting up.
2. :white_circle: Left LED flashing white means calibrating, do not touch the robot, as it is capturing the gyroscope data.
3. :green_circle: Left LED flashing green means calibration is done, you can start sending commands. The robot is usable, just not yet inserted in the whole system.
* The right LED indicates the network connection state:
1. :yellow_circle: Right LED flashing yellow : The sensor is configuring, it tries to connect to the set WiFi.
2. :red_circle: Right LED flashing red : Error in the pairing process. In that case, the sensor will retry to connect. If it stays that way, it may indicate a problem with your network (if using a mobile hotspot, try to relaunch it).
3. :white_circle: Right LED flashing white : The GRiSP successfully connected to WiFI. It now waits for a ping from the controller.
4. :green_circle: Right LED flashing green : The GRiSP successfully paired to the controller. It now waits for the controller to start the system.

Once the system receives the _Start_ message from the python server, both LEDs will be lit green :green_circle:.

## Robot organisation

The robot is organised into multiple Erlang subprocesses.

The stability loop is defined in _main_loop.erl_ 
Its goals are :
* The goal of this loop is to get data from the gyroscope.
* Get the command sent to the robot through the LilyGO and the I2c bus.
* Derive its angle through the Kalman Filter.
* Send commands to the three motors based on the angle and the commands received from the user.

The _balancing_robot.erl_ module defines the entry point of the robot logic and the interface of the robot to the other processes. 
* First it configures the general configuration (Add the p_mod nav, setting the default color for the LEDs, subscribing to hera)
* Then it spawns the main loop, allowing to use the robot even if not connected.
* Then, it launches the connection to the controller.
