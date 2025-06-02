<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/img/Sensor.jpeg" alt="jumpers" width="400"/>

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

## Changing Sensor ID

The ID of the GRiSP board defined as the binary number formed by the board jumpers. On the following image, the ID of the GRiSP is 2 (01000). The maximum number of sensor is thus be 32 (if considering 0)

<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/img/jumpers.jpg" alt="jumpers" width="400"/>

## Sensor's limitations

Due to the caracteristics of the Pmod Maxsonar, the position determination using only the sonars is really unprecise. The sonar can't measure range closer than 15.24cm and has a precision of around 5cm between 15.24cm and 50.8cm. All these information are taken from this [Maxsonar datasheet](https://maxbotix.com/pages/lv-maxsonar-ez-datasheet)

| [:arrow_backward: Previous Page](https://github.com/Nicodaube/Grisp_robot/wiki/Sensor-Construction)  | [:house:](https://github.com/Nicodaube/Grisp_robot/wiki/Home) | [:arrow_forward: Next Page](https://github.com/Nicodaube/Grisp_robot/wiki/Sensor-usage)
| --- | --- | ---

