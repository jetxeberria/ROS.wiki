[Index](https://github.com/jetxeberria/ROS/wiki/index)   
[Home](https://github.com/jetxeberria/ROS/wiki/Home)
___

# Include Catkin Package. [Source](http://wiki.ros.org/ROS/Tutorials/CreatingPackage)

Configure a package to be interpreted by ROS

The recommended method of working with catkin packages is using a [catkin workspace](https://github.com/jetxeberria/ROS/wiki/setup-catkin-workspace)

## Go to the catkin workspace

Lets say its named 'catkin_ws' and it is sourced ***(Created, made and sourced don't mean initialized!)***

```
cd /path/to/catkin_ws/src/
```
## Use the catkin_create_pkg script

Use the catkin_create_pkg script to create a new package called 'beginner_tutorials' which depends on std_msgs, roscpp, and rospy: 
```
catkin_create_pkg beginner_tutorials std_msgs rospy roscpp
```

## Update the catkin_workspace
Make again the workspace to include the package
```
cd /path/to/catkin_ws/
catkin_make
```
Source again the workspace to update the environment
```
source /path/to/catkin_ws/devel/setup.bash
```

## Check the environment
Now the environment variable *ROS_PACKAGE_PATH* shows another path in addition to the default
```
echo $ROS_PACKAGE_PATH
> /home/jetxeberria/Documents/Studies/Informatica/ROS/catkin_ws/src:/opt/ros/kinetic/share
```
So, if the package is well constructed, it will be found by *rospack*
```
rospack find beginner_tutorials
> /home/jetxeberria/Documents/Studies/Informatica/ROS/catkin_ws/src/beginner_tutorials
```
And see its dependencies
```
rospack depends1 beginner_tutorials
```




