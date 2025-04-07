# Sensor Startup

To get to this step you will **need** to have a copy of the [Laptop Controller](https://github.com/Nicodaube/Grisp_robot/wiki/Computer-controller-requirements) running on the same network. As the Controller's IP is harcoded for now, you may have to change it, both in the _Laptop_Controller/Server.py_ file (see line 8) and in the _sensor/sensor.erl_ file (see line 39). 

:exclamation: For this project, I used my Iphone as personal hotspot, giving IP addresses of type **172.x.x.x**, if you use a different configuration, thing may change. :exclamation: 

During startup, Hera will try to pair with the network you have configured. It takes up a bit of time to be done, especially if there are several sensors trying to connect at once, the Sensor's GRiSP has a 20 seconds timer to connect to the WiFi. During that period, the following color rules apply : 
* :yellow_circle: GRiSP LEDs flash yellow : The sensor is configuring, it tries to connect to the set WiFi.
* :red_circle: GRiSP LEDs flash red : Error in the pairing process. In that case, try to reboot the GRiSP or check your network configuration.
* :green_circle: GRiSP LEDs flash green : The GRiSP successfully connected to WiFI.

# Measurement Startup

Once your sensor(s) is/are connected, you will need to place them in a room in the controller's UI. This information will be used by the controller to compute it's real position in the total building's "grid". If you need information on how to set up sensors in a room, see the [controller tutorial](https://github.com/Nicodaube/Grisp_robot/wiki/Controller-Tutorial)

:exclamation: all nonplaced sensors will be ignored :exclamation: 

Once completely setup, you can press start. This will broadcast all sensors positions to all the sensors and will broadcast all sensors IP and Port (allowing for a gossip network to form).

:exclamation: Both the python server and the sensors use a UDP typed communication, which means that **communication is unreliable** :exclamation: 

When a sonar receives its own position, it will be able to start working (based on the data it computes, and the ones it gets). At this point, both LEDS will turn :green_circle: green.




