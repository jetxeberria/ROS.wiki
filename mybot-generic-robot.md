[Index](https://github.com/jetxeberria/ROS/wiki/index)  
[Home](https://github.com/jetxeberria/ROS/wiki/Home) 
* [3.2 Mybot - Generic Robot](https://github.com/jetxeberria/ROS/wiki/mybot-generic-robot#32-mybot---generic-robot-source)  
  * [3.2.1 Setup new generic simulated model](https://github.com/jetxeberria/ROS/wiki/mybot-generic-robot#321-setup-new-generic-simulated-model-source-github)  
  * [3.2.2 Run Generic Robot](https://github.com/jetxeberria/ROS/wiki/mybot-generic-robot#322-run-generic-robot) 
  * [3.2.3 Include sensors](https://github.com/jetxeberria/ROS/wiki/mybot-generic-robot#323-include-sensors-source) 
  * [3.2.4 Navigation](https://github.com/jetxeberria/ROS/wiki/mybot-generic-robot#324-navigation-source)  

_____

# 3.2 Mybot - Generic Robot. [Source](http://moorerobots.com/blog/post/6)

## 3.2.1 Setup new generic simulated model. [Source](http://moorerobots.com/blog/post/1) [GitHub](https://github.com/richardw05/mybot_ws)

Goal: Create a URDF model in the Gazebo simulator that is accessible by ROS.

### 1. Download the directory structure with several files already included in the desired folder.
```
cd /path/to/project/folder
git clone -b base https://github.com/richardw05/mybot_ws.git
```
The downloaded files are:

![mybot_workspace](https://github.com/jetxeberria/ROS/blob/master/mybot_ws.png)

These files represent a catkin workspace already initialized

### 2. Build catkin workspace
Build the work space
```
cd /path/to/project/folder/mybot_ws
catkin_make
```
Then *devel* and *build* folders have been created.

### 3. Load new environment
Load the new environment variables, stored in the recently created *devel* folder.
```
source /path/to/project/folder/mybot_ws/devel/setup.bash
```

### 4. Add new environment by default
Including in the ~/.bashrc file
```
echo "source "${PWD}"/devel/setup.bash" >> ~/.bashrc
```
It is important to have **no spaces** in the path stored in .bashrc

### 5. Check the activation
Check if the program launches

```
roslaunch mybot_gazebo mybot_world.launch
```

### 6. Check the environment parameters
There are some environment parameters that should include the work space path. Check for these parameters:
* ROS_PACKAGE_PATH
* LD_LIBRARY_PATH
* ROSLISP_PACKAGE_DIRECTORIES
* PKG_CONFIG_PATH
* CMAKE_PREFIX_PATH

```
env | grep -e ROS_PACKAGE_PATH -e LD_LIBRARY_PATH -e ROSLISP_PACKAGE_DIRECTORIES -e PKG_CONFIG_PATH -e CMAKE_PREFIX_PATH
```
**ROS_PACKAGE_PATH**=/home/jetxeberria/Documents/Studies/UNED_-\_Inteligencia_Artificial/2017-2018/03.Robotica_Perceptual_y_Autonoma/DocumentosdeRoboticaPerceptualYAutonoma/Actividades/Block_3/simulacion/prueba_richardw/mybot_ws/src:/opt/ros/kinetic/share  
**LD_LIBRARY_PATH**=*/home/jetxeberria/Documents/Studies/UNED_-\_Inteligencia_Artificial/2017-2018/03.Robotica_Perceptual_y_Autonoma/DocumentosdeRoboticaPerceptualYAutonoma/Actividades/Block_3/simulacion/prueba_richardw/mybot_ws/devel/lib*:/opt/ros/kinetic/lib  
**ROSLISP_PACKAGE_DIRECTORIES**=*/home/jetxeberria/Documents/Studies/UNED_-\_Inteligencia_Artificial/2017-2018/03.Robotica_Perceptual_y_Autonoma/DocumentosdeRoboticaPerceptualYAutonoma/Actividades/Block_3/simulacion/prueba_richardw/mybot_ws/devel/share/common-lisp*  
**PKG_CONFIG_PATH**=*/home/jetxeberria/Documents/Studies/UNED_-\_Inteligencia_Artificial/2017-2018/03.Robotica_Perceptual_y_Autonoma/DocumentosdeRoboticaPerceptualYAutonoma/Actividades/Block_3/simulacion/prueba_richardw/mybot_ws/devel/lib/pkgconfig*:/opt/ros/kinetic/lib/pkgconfig  
**CMAKE_PREFIX_PATH**=*/home/jetxeberria/Documents/Studies/UNED_-\_Inteligencia_Artificial/2017-2018/03.Robotica_Perceptual_y_Autonoma/DocumentosdeRoboticaPerceptualYAutonoma/Actividades/Block_3/simulacion/prueba_richardw/mybot_ws/devel*:/opt/ros/kinetic  

### 7. Alternative generation of file structure
Instead of download the pre-constructed workspace it can be done easily

* Create new project folder. 
* Initialize workspace {WORKSPACE}_ws
* Build catkin workspace
* Create catkin packages
* Include packages {MODEL}_control, {MODEL}_description, {MODEL}_gazebo

Lets say {WORKSPACE} = nirebot {MODEL} = nirebot

```
cd /path/to/project
mkdir -p nirebot_ws/src
cd nirebot_ws/src
catkin_init_workspace
cd ..
catkin_make
echo "source /path/to/project/nirebot_ws/devel/setup.bash" >> ~/.bashrc
```
To include the catkin packages:
```
cd src/
catkin_create_pkg mybot_control
catkin_create_pkg mybot_description
catkin_create_pkg mybot_gazebo
```
It still needs to be set launch and config files.

## 3.2.2 Run Generic Robot

### 1. Gazebo
In one terminal run Gazebo
```
roslaunch mybot_gazebo mybot_world.launch
```
### 2. RViz
In another terminal run RViz
```
roslaunch mybot_description mybot_rviz.launch
```
By default doesn't appear any robot in RViz and *Global Status: Failed* error appears in the *Displays* side panel.

* In *Fixed Frame* select *odom* option. (*map* selected by default)  
* Using the *Add* button on the bottom of the Display side panel, add the *RobotModel*  

### 3. Send controller command
Send a base controller command and ensure that the robot moves in both Gazebo and RViz
```
rostopic pub /cmd_vel geometry_msgs/Twist "linear:
  x: 0.2
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.1"
```
The robot should move in circles

## 3.2.3 Include sensors. [Source](http://moorerobots.com/blog/post/2)
To include sensors, two files must be modified to include sensors models.

* mybot.xacro - Add the sensor model
* mybot.gazebo - Add the sensor plugin

These files are located at "/catkin_workspace/path/src/mybot_description/urdf/"

An example of a source model with a laser and a camera can be implemented by cloning:

```
git clone -b base_sensors https://github.com/richardw05/mybot_ws.git
```
Building the workspace and sourcing it as following the steps of point 3.2.1 and 3.2.2

## 3.2.4 Navigation. [Source](http://moorerobots.com/blog/post/3)

Clone the repository
```
git clone -b navigation https://github.com/richardw05/mybot_ws.git
```
Building the workspace and sourcing it as following the steps of point 3.2.1 and 3.2.2
 
Execute in different terminals:

### Launch the system
In terminal 1: launch the Gazebo world
roslaunch mybot_gazebo mybot_world.launch
In terminal 2: start map building 
roslaunch mybot_navigation gmapping_demo.launch
In terminal 3: launch rviz and set the following parameters
roslaunch mybot_description mybot_rviz_gmapping.launch
In terminal 4: start teleop 
roslaunch mybot_navigation mybot_teleop.launch

### Saving the map
In terminal 5:
rosrun map_server map_saver -f ~/mybot_ws/src/mybot_navigation/maps/test_map

### Loading the map
Close all previous terminals

 In Terminal 1, launch the Gazebo world
```
roslaunch mybot_gazebo mybot_world.launch
```

In Terminal 2, start map building
```
roslaunch mybot_navigation amcl_demo.launch
```

In Terminal 3, launch rviz
```
roslaunch mybot_description mybot_rviz_amcl.launch
```

- Note: The laser plugin must be modified in:

<pre>
Line 87: sensor type="<b>gpu_ray</b>" name="head_hokuyo_sensor"
Line 115: plugin name="gazebo_ros_head_hokuyo_controller" filename="<b>libgazebo_ros_gpu_laser.so</b>"
</pre>

To
<pre>
Line 87: sensor type="<b>ray</b>" name="head_hokuyo_sensor" 
Line 115: plugin name="gazebo_ros_head_hokuyo_controller" filename="<b>libgazebo_ros_laser.so</b>"
</pre>

