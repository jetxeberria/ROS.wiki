[Index](https://github.com/jetxeberria/ROS/wiki/index)
[Home](https://github.com/jetxeberria/ROS/wiki/Home)
_____

# 3.2 Mybot - Generic Robot. [Source](http://moorerobots.com/blog/post/6)

## 3.2.1 Simulated model. [Source](http://moorerobots.com/blog/post/1) [GitHub](https://github.com/richardw05/mybot_ws)

Goal: Create a URDF model in the Gazebo simulator that is accessible by ROS.

### 1. Download the directory structure with several files already included in the desired folder.
```
cd /path/to/project/folder
git clone -b base https://github.com/richardw05/mybot_ws.git
```
The downloaded files are:

![mybot_workspace](https://github.com/jetxeberria/ROS/blob/master/mybot_ws.png)

These files represent a catkin workspace already initialized

### 2. Start catkin workspace
Build the work space
```
cd /path/to/project/folder/mybot_ws
catkin_make
```
Then devel and build folders have been created.

### 3. Load new environment
Load the new environment variables, stored in the recently created *devel* folder.
```
source /path/to/project/folder/mybot_ws/devel/setup.bash
```

### 4. Add new environment by default
Including in the ~/.bashrc file
```
echo source /path/to/project/folder/mybot_ws/devel/setup.bash
```



