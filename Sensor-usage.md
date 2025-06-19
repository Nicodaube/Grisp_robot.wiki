# Sensor Startup

To get to this step you will **need** to have a copy of the [Laptop Controller](https://github.com/Nicodaube/Grisp_robot/wiki/Computer-controller-requirements) running on the same network. As the Controller's IP is harcoded for now, you may have to change it in the _Laptop_Controller/Server.py_ file (see line 8).

:exclamation: For this project, we used an Iphone as personal hotspot, giving IP addresses of type **172.x.x.x**, if you use a different configuration, you may receive a different configuration. :exclamation: 

During startup, Hera will try to pair with the network you have configured. It takes up a bit of time to be done, especially if there are several sensors trying to connect at once. The sensors use the [subscription module of Hera](https://github.com/Nicodaube/hera) to get a notification of succesful connection.
* :yellow_circle: GRiSP LEDs flash yellow : The sensor is configuring, it tries to connect to the set WiFi.
* :red_circle: GRiSP LEDs flash red : Error in the pairing process, often just an impossibility to join the network. In that case, the sensor will keep trying to connect. If the LEDs stay red for more than 8 seconds (maximum timeout time of hera_com), it may indicate a problem with your network (if using a mobile hotspot, try to relaunch it).
* :white_circle: GRiSP LEDs flash white : The GRiSP successfully connected to WiFI. It now waits for a ping from the controller.
* :green_circle: GRiSP LEDs flash green : The GRiSP successfully paired to the controller. It now waits for the controller to start the system.
* :green_circle: GRiSP LEDs lit green : The system has started and starts computing data.

Once a sensor managed to connect to the network, it will automatically send a _Hello_ message to the python server. The server will reply with a _Ack_ message. If the message is somehow lost and no acknowledgment arrives at the sensor, a new _hello_ will be sent every 5 seconds.

# System Configuration Phase

Once your sensor are connected, you will need to place them in a room in the controller's UI. This information will be used by the controller to compute it's real position and angle in the total building's "grid". If you need information on how to set up sensors in a room, see the [controller tutorial](https://github.com/Nicodaube/Grisp_robot/wiki/Controller-Tutorial). If you made a mistake creating your configuration, no worries ! You can simply exit the controller. This will send a message to all sensors to reset their data and go back to the controller discovery phase.

:exclamation: all nonplaced sensors will be ignored :exclamation: 

Once completely setup, you can press start. The controller will then broadcast : 
* All sensors Ids, positions (on the x, y and z axis), angles, room placement, IPs and Ports.
* The robot initial position (x and y axis), angle, room of origin, IP and Port
* All the rooms edges (represented by the top left corner and the bottom right corner)

:exclamation: Both the python server and the sensors use a UDP typed communication, which means that **communication is unreliable** :exclamation: 

:bell: To ensure that all devices receive all configuration messages, every message is resent by the server while all used devices haven't acknowledged all configuration messages (with a limit of 10 tries). If a message is never acknowledged. The whole system resets and you need to restart the controller.

:exclamation: The only message that does not wait for an acknowledgment is the start message, in case of a missed message, this can cause unexpected behavior :exclamation: 

# Measurement Startup

Once the start message is received, the sensor's main process will search for the other sensor in the room and spawn all the **hera_measure** processes (__Sonar_sensor__, __Target_angle__ (may dissapear)). 

# Data used to determine the robot position

## Sonar measure protocol

### Sonar hardware
Each sensor is equipped with a [Pmod MaxSonar](https://cdn.shopify.com/s/files/1/0550/8091/0899/files/I2CXL-MAXSONAR-EZ_DATASHEET-PD11848.pdf?v=1699290657) that gives measurements in inches between 6 and 255 inches (25.24 and 650 cm).

<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/img/Pmod_sonar.png" alt="Pmod_sonar" width="300"/>

### General sonar protocol

Since multiple sonars working in the same environment at the same time can create interference, the measurement follows a specific protocol. We implemented a personalized protocol based on the [time-division multiplexing protocol](https://en.wikipedia.org/wiki/Time-division_multiplexing). 

The sensors use several macros for this multiplexing. The __TIMESLOT_SIZE__ is the total length of the timeslot. The __MEASURING_SLOT__ corresponds to the size of the allowed measures slot (see next paragraph for explanation). The last relevant macro is  __TIMEOUT__, which, in the **hera_measure** behavior, corresponds to the time between two different calls to the "measure" function. 

To configure this time-division multiplexing, each __Sonar_sensor__ process sends at startup a "handshake" message to the other sensor in the room. This message contains a random number (called __Priority__) and a timestamp. When each sensor receives their handshake message, the __Priority__ of both sensors is used to determine which will compute when. The "master" sensor (naming is legacy, is has no implication) can measure in a window of length __MEASURING_SLOT__ centered around the 0 time of each timeslot. On the other hand, the "slave" sensor can measure in a window of same size centered around the middle of the timeslot.

### Measure manipulation

We decided to make the conversion from inches to cm directly (*2.54) so us developers could make sense of the data computed by the sonar. This data is then transformed using a simple pythagorian formula to get the ground distance between the wall and the robot. Of course, if the sensor is at a height lower than __ROBOT_HEIGHT__, this computation is not needed. Since the Pmod MaxSonar has quite a bit of noise and that even with time-division multiplexing, multi-path still causes interference (at least in our small test environment), the measure is then checked. There are two ways for a measure to be accepted : 

1) The measure is in a range of __MEASURE_ACCEPTABLE_RANGE__ around the last measure. This allows to filter some high noise spikes.
2) No measure has been accepted for more than __MAX_MEASURE_INTERVAL__.

If one of those condition is met, then the robot accepts the measure. To further reduce the effect of noise and multi-path interference in the measure, we also apply an [exponential smoothing](https://en.wikipedia.org/wiki/Exponential_smoothing) with an $\alpha$ factor equal to __SMOOTHING_FACTOR__. 

# Summary

Here you can find a final state machine explaining the general state change that a sensor goes through during all tests.

Legend : 
* **a**: WiFi connection completed.
* **b**: WiFi connection timed out, new try.
* **c**: WiFi connection completed.
* **d**: No ping received from server.
* **e**: Ping received, sending hello.
* **f**: No Ack received.
* **g**: Initial config finished.
* **h**: Exit received from server.
* **i**: Start and initial information received from server, The robot is in the sensors room, starting measures and position computation.
* **j**: Start and initial information received from server, The robot is not in the sensor's room, starting measures and position computation.
* **k**: Exit received from server.
* **l**: The robot exits the sensor's room.
* **m**: The robot enters the sensor's room.
* **n**: Exit received from server.

<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/img/Sensor_FSM.png" alt="jumpers" width="1200"/>

| [:arrow_backward: Previous Page](https://github.com/Nicodaube/Grisp_robot/wiki/Role-and-Configuration-of-sensors)  | [:house:](https://github.com/Nicodaube/Grisp_robot/wiki/Home) | :heavy_equals_sign:
| --- | --- | ---