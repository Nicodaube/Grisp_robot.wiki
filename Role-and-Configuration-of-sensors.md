## Use

The sensors are used to capture sonar data, send them to the other sensors and to the robot. They are used as IoT device to compute the position of the robot using hera's kalman filtering. To be performant, the sensors need to be used together (minimum two/room).

## Internet connection

To allow the sensor's GRiSP2 to communicate between them and with the controller, they need to be connected to the WiFi. 

### Using a WiFi hotspot

The easiest way to get the system working quickly is to use a mobile WiFi hotspot. But beware, depending between mobile OS, you may have to change the configuration of your hotspot. 

* On **Android**, the system should be working fine from the get go
* :exclamation: On **Apple Iphone**, you need to enable _Maximize Compatibility_ in the options.
<center>
    <img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/GIFS/max_compat.gif" alt="max_compat" width="200"/>
</center>

### Configuring the right WiFI provider

To enter your WiFi SSID and password, modify the file at `/GRiSP_robot/sensor/grisp/default/common/deploy/files/wpa_supplicant.conf`. Modify the `SSID` field and the `psk` field. You're all set ! :+1: 

<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/img/network_config.png" alt="network config" width="400"/>

## Sensor startup

During the sensor startup, it will try to pair with the WiFi connection and send its IP address and ID to the controller software. The ID of the GRiSP board is here defined as the binary number formed by the board jumpers. On the following image, the ID of the GRiSP is 2 (01000).

<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/img/jumpers.jpg" alt="jumpers" width="400"/>

As the address negotiation can take a bit of time, especially if there are several sensors trying to connect at once, the GRiSP has a 15 seconds timer to connect to the WiFi. During that period, the following color rules apply : 
* :yellow_circle: GRiSP LEDs flash yellow : The sensor is configuring, it tries to connect to the set WiFi.
* :green_circle: GRiSP LEDs turn green : The GRiSP succesfully connected to WiFI.
* :red_circle: GRiSP LEDs flash red : Error in the pairing process. In that case, try to reboot the GRiSP or check your network configuration.
