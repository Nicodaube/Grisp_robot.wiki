## Controlling the robot :robot: 

On the top in the middle of the screen, you will see a green dot. This green dot corresponds to the actions currently being sent to the robot. The controls are as follows.

* **z, q, s, d** : control the robot movement.
* **Enter** : Move the robot up and down.
* **Spacebar** : Emergency stop :exclamation: the robot can fall. :exclamation: 
* **Tab** : Switch between the Kalman filter and the complementary filter.
* **k** : Pass directly to the Kalman filter.
* **c** : Pass directly to the complementary filter.

<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/GIFS/move_ctrl.gif" alt="Adding Room" width="400"/>

## Adding new rooms :robot: 

The controller allows to create a system of rooms. To create a room, simply click on the plus sign on screen. Fill the form in the pop-up and click on create to create your first room.

<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/GIFS/add_room.gif" alt="Adding Room" width="600"/>

Then, you can add some more by clicking on the plus signs on each edge of the rooms. You can also add sensors, to indicate on which wall you installed the sensors. This will compute the absolute position of the sensor and propagate it through all the sensors. 
:exclamation: Try to do this step once the whole room setup is done.

<img src="https://github.com/Nicodaube/Grisp_robot/blob/main/Wiki_images/GIFS/add_sens.gif" alt="Adding sens" width="600"/>

## Setting predefined trajectories :robot: 

It may be useful to create predefined trajectories for the robot for testing. The controller thus contains a simple way of creating such trajectories. Create a .txt file in the `/Laptop_controller/trajectories`. The syntax is as follows : 
* *stand* : The robot tries to stand up or to lay down
* *front* : makes the robot move forward
* *back* : makes the robot go backward
* *left* : makes the robot turn left
* *right* : makes the robot turn right

In addition to the action, you must set a duration to the action by adding " : " + a value to your line. As example `front : 5.2` makes the robot go forward for 5.2 seconds.

:exclamation: Attention, due to communication and computation times, the predefined trajectories may oscillate around the desired trajectories :exclamation: 

To load the defined trajectory, run the code with `python3 Controller.py $NAME_OF_THE_TRAJECTORY`


## Saving a configuration

The Controllers allows you to save different room configuration. To save a config, click on the **save** button. A pop-up will open. Just fill in the save name and click submit. To load a config, click on load and select the file you want to load.
## Zooming

The Controller includes a way to zoom in and out on the previsualized building. To modify the zoom, just click on the icons in the lower right corner. :exclamation: At the moment, only works with one room.

