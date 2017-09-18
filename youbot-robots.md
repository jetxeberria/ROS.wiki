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

### Assignment to potential field. [Source](https://github.com/hyongju/ROS-assignment-2-potential-field)

Clone git repository in the work directory:

```
cd ~/catkin_ws/src
git clone https://github.com/hyongju/ROS-assignment-2-potential-field.git
```

Comment lines 11 and 113 from ~/catkin_ws/src/ROS-assignment-2-potential-field/CMakeLists.txt

```
vim ROS-assignment-2-potential-field/CMakeLists.txt

Comment:
Line 11: #find package(fcl REQUIRED)
Line 113: #    INCLUDE_DIRS include
```

In the actual folder (~/catkin_ws) make the catkin environment again to load the ROS-assignment-2-potential-field package in the workspace and load the new made environment:

```
catkin_make
source devel/setup.bash
```
Change test_youbot.launch file to correctly locate your simple_world.urdf file

```
vim src/ROS-assignment-2-potential-field/launch/test_youbot.launch
Line 26: <param name="world_description" command="$(find xacro)/xacro.py $(find sample2)/launch/simple_world.urdf" />
```

## 3.1.2.1 Execute

**launch** robot world

```
roslaunch sample2 test_youbot.launch
```

**interact** with the robot. In another terminal type:
```
~/catkin_ws/devel/lib/sample2/sample2_node
```
This is an interactive program that asks you for the robot's goal position. The initial position is (0,0)
To move the robot throw the path set the goals position, set position (5, 5) to see the robot avoid the biggest obstacle.

```
Type:
5 5
```
Type the numbers separated by white-space and press enter at ends.

The terrain is:

![Figure 1-1](https://sites.google.com/site/rosassignmentii/_/rsrc/1456163326656/home/Untitled.png "Figure 1-1")

With constrains:

| obstacle name | color | pose (x, y, yaw) | width(x)*depth(y)*height(z) |
| --- | --- | --- | --- |
| obs_1 | red | (2.5, 2.5, 0) | 1 * 1 * 1|
| obs_2 | green | (5, 1, 0) | 0.75 * 0.75 * 0.75 |
| obs_3 | blue | (3, 5, 0) | 0.5 * 0.5 * 0.5 |
| obs_4 | purple | (0, 3, 0) | 0.25 * 0.25 * 0.25 |
| wall_1, wall_2, wall_3, wall_4 | gray | four corner points (x, y): (-1, 6), (6, 6), (6, -1), (-1, -1) |  |


