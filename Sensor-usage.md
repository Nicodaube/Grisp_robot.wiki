# Sensor Startup

To get to this step you will **need** to have a copy of the [Laptop Controller](https://github.com/Nicodaube/Grisp_robot/wiki/Computer-controller-requirements) running on the same network. As the Controller's IP is harcoded for now, you may have to change it in the _Laptop_Controller/Server.py_ file (see line 8). 

:exclamation: For this project, we used an Iphone as personal hotspot, giving IP addresses of type **172.x.x.x**, if you use a different configuration, you may have to modify some configuration files. :exclamation: 

During startup, Hera will try to pair with the network you have configured. It takes up a bit of time to be done, especially if there are several sensors trying to connect at once. The sensors use the [subscription module of Hera](https://github.com/Nicodaube/hera) to get a notification of succesful connection.
* :yellow_circle: GRiSP LEDs flash yellow : The sensor is configuring, it tries to connect to the set WiFi.
* :red_circle: GRiSP LEDs flash red : Error in the pairing process. In that case, the sensor will retry to connect. If it stays that way, it may indicate a problem with your network (if using a mobile hotspot, try to relaunch it).
* :white_circle: GRiSP LEDs flash white : The GRiSP successfully connected to WiFI. It now waits for a ping from the controller.
* :green_circle: GRiSP LEDs flash green : The GRiSP successfully paired to the controller. It now waits for the controller to start the system.

Once a sensor managed to connect to the network, it will automatically send a _Hello_ message to the python server. The server will reply with a _Ack_ message. If the message is somehow lost and no acknowledgment arrives at the sensor, a new _hello_ will be sent every 5 seconds. 

# Measurement Startup

Once your sensor(s) is/are connected, you will need to place them in a room in the controller's UI. This information will be used by the controller to compute it's real position and angle in the total building's "grid". If you need information on how to set up sensors in a room, see the [controller tutorial](https://github.com/Nicodaube/Grisp_robot/wiki/Controller-Tutorial). If you made a mistake creating your configuration, no worries ! You can simply exit the controller. This will send a message to all sensors to reset their data and go back to the controller discovery phase.

:exclamation: all nonplaced sensors will be ignored :exclamation: 

Once completely setup, you can press start. This will broadcast : 
* All sensors Ids, positions (on the x, y and z axis), angles, room placement, IPs and Ports.
* The robot initial position (x and y axis), angle, room of origin, IP and Port
All the sensors should receive all configuration messages. If not, the sensors will form a gossip network.

:exclamation: Both the python server and the sensors use a UDP typed communication, which means that **communication is unreliable** :exclamation: 

When a sonar receives all the other sonar positions, it will be able to start working (based on the data it computes, and the ones it gets). At this point, both LEDS will turn :green_circle: green.

# Data used to determine the robot position

## Absolute data

To compute the robot position, a series of absolute data are used : 

* **The sensors position** : Computed at configuration time by the Controller, it allows the whole system to be based on the same referential (grid). Each sensor knows its own position on this grid and the position of all other sensors.

* **The data gathered by the different sonars** : Each sensor is equipped with a [Pmod MaxSonar] (https://cdn.shopify.com/s/files/1/0550/8091/0899/files/I2CXL-MAXSONAR-EZ_DATASHEET-PD11848.pdf?v=1699290657) that gives measurements in inches between 6 and 255 inches (25.24 and 650 cm). We decided to make the conversion to cm directly (*2.54) so us developers could make sense of the data computed by the sonar. This data is then transformed using a simple pythagorian formula to get the ground distance between the wall and the robot. This data is propagated through the network as a gossip (each receiver transmits the data to all its known devices).

Since multiple sonars working in the same environment at the same time can create interference, the measurement follows a specific protocol. The sensor first tries to find an other sensor in its room. If there is one, it will send a _measure_ message to that sensor, preventing it to make a measurement at the same time. When receiving a _measure_ message, a sensor waits a random amount of time before trying to make a new measure. If there is no sensor in its room, it just makes the measurement.

<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/img/Pmod_sonar.png" alt="Pmod_sonar" width="300"/>

* **The angle between the sensor and the robot** : Knowing the distance between each sensors (through position) and between the sensors and the robot (sonar), we can use the [Law of cosines](https://www.bibmath.net/dico/index.php?action=affiche&quoi=./a/alkashi.html) to get the actual angle between each sensor and the robot.

<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/img/CosineLaw2.png" alt="Pmod_sonar" width="300"/>

$$
\begin{align}
d_{R2}^2 &= d_{R1}^2 + d_{12}^2 - 2 \cdot d_{R1} \cdot d_{12} \cdot \cos(\alpha) \\
2 \cdot d_{R1} \cdot d_{12} \cdot \cos(\alpha) &= d_{R1}^2 + d_{12}^2 - d_{R2}^2 \\
\alpha &= \arccos\left( \frac{d_{R1}^2 + d_{12}^2 - d_{R2}^2}{2 \cdot d_{R1} \cdot d_{12}} \right)
\end{align}
$$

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

| [:arrow_backward: Previous Page](https://github.com/Nicodaube/Grisp_robot/wiki/Role-and-Configuration-of-sensors)  | [:house:](https://github.com/Nicodaube/Grisp_robot/wiki/Home) | :heavy_equals_sign: )
| --- | --- | ---