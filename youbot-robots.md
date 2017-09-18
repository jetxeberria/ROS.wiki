[Index](https://github.com/jetxeberria/ROS/wiki/index)    
[Home](https://github.com/jetxeberria/ROS/wiki/home)
___

# 3.1 Youbot Robots

## 3.1.1 Youbot Installation

For **indigo**:
### Youbot Driver & Ros Interface

```
sudo apt-get install ros-indigo-youbot-driver-ros-interface
sudo apt-get install libcap2-bin
sudo setcap cap_net_raw+ep /opt/ros/indigo/lib/youbot_driver_ros_interface/youbot_driver_ros_interface
sudo ldconfig /opt/ros/indigo/lib
```
### Robot controllers

```
sudo apt-get install ros-indigo-gazebo-ros-control ros-indigo-effort-controllers ros-indigo-joint-state-controller ros-indigo-joint-trajectory-controller
```
### Youbot simulator
```
sudo apt-get install ros-indigo-simulators ros-indigo-youbot-simulation
```

### Check installation

Run default file

```
roslaunch youbot_gazebo_robot youbot.launch
```


## 3.1.2 Examples

[3.1.2 Assignment to potential field](https://github.com/hyongju/ROS-assignment-2-potential-field)