## Teleoperation

[![https://www.youtube.com/watch?v=wQdSEP4T9zg](https://img.youtube.com/vi/wQdSEP4T9zg/0.jpg)](https://www.youtube.com/watch?v=wQdSEP4T9zg)

### Launch Rosnodes

#### L298N

Please run `teleop_L298N.launch`．

```
roslaunch tamiya_cam_robot teleop_L298N.launch
```

#### TB6612

Please run `teleop_tb6612.launch`．

```
roslaunch tamiya_cam_robot teleop_tb6612.launch
```

When you changing a wiring from one of [previous page](https://github.com/botamochi6277/tamiya_cam_robot/wiki/Driving-DC-Motors-for-Tracks), edit the launch files, please. 

`teleop_L298N.launch` and `teleop_tb6612.launch` establish a server for a teleoperation page.

### Operation

Please access `http://[RaspberryPi's IP address]:8085/tamiya_cam_robot/teleop_twist.html`． 

Pushing buttons in the page publish `tamiya1/cmd_vel` to `wheels_listener`.