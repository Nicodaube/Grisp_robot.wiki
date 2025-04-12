## Formatting SD card for GRiSP

Finding the location of the SD card :
```bash
lsblk
```

Unmounting the card : 
```bash
sudo umount /dev/${SD_LOCATION}
```

Formatting the card : 
```bash
sudo mkfs.vfat -n GRISP /dev/${SD_LOCATION}
```

## Connecting in Serial to the GRISP board

Adding new rule to add `/dev/ttyGRISP`
```bash
sudo cat << EOF | sudo tee /etc/udev/rules.d/grisp.rules
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6010", ENV{ID_USB_INTERFACE_NUM}=="00", MODE="777", SYMLINK+="ttyGRISP_DBG"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6010", ENV{ID_USB_INTERFACE_NUM}=="01", MODE="777", SYMLINK+="ttyGRISP"
EOF
```

Restart to get the new rule : 
```bash
sudo udevadm control --reload-rules && sudo service udev restart && sudo udevadm trigger
```

Install picocom : 
```bash
sudo apt-get install picocom
```

Connect to the GRiSP : 
```bash
picocom /dev/ttyGRISP --baud 115200 --echo
```

## Port error

If, when working on the udp server in python, you get an error that the port is already in use, do the following :

Find the process : 
```bash
sudo lsof -i :5000
```

kill the process
```bash
sudo kill -9 ${PID}
```

## Resetting the dependency repositories

GRiSP caches the version of the repositories it has to fetch as dependencies. If you have to make changes to dependencies (e.g Hera), you need to upgrade the library using : 
```bash
rebar3 upgrade ${LIB_NAME}
``` 

## Updating code

When developing a GRiSP app, you may find it tedious of always having to use `rebar3 grisp deploy` everytime you change one line in your code. To prevent this, you can use a script such as the one we created in `sensor`. Here is the script : 
```bash
#!/bin/bash
rebar3 compile
sudo rm -rf /media/${USERNAME}/GRISP/${APPNAME}/lib/${APPNAME}-0.1.0/src/*

cp ./_build/default/lib/sensor/src/* /media/${USERNAME}/GRISP/${APPNAME}/lib/${APPNAME}-0.1.0/src/
cp ./_build/default/lib/sensor/ebin/* /media/${USERNAME}/GRISP/${APPNAME}/lib/${APPNAME}-0.1.0/ebin
```

Using this script allows you to update only your app code, without having to recreate all the librairies inside the SD card.

