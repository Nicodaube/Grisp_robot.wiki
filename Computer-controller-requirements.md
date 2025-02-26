## Requirements

To use the controller, you will need to have the software deployed on your user LilyGo (check [here](https://github.com/Nicodaube/Grisp_robot/wiki/LilyGo-SetUp-and-code-Upload)). You will also need to setup a virtual environment
```bash
python3 -m venv venv
``` 

And then activate it:
```bash
. ./venv/bin/activate
```

Once in the virtual environment, we need to install the required librairies : 

```bash
pip install pygame
pip install pygame-gui
pip install numpy
pip install pyserial
```
If you note a problem where python can't find pygame-gui, a quick fix is to uninstall the pygame module, uninstall pygame-ce (installed with pygame) and reinstall only pygame-ce.

Once everything is done, you should be able to run the UI. :