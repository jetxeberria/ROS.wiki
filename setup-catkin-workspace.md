[Index](https://github.com/jetxeberria/ROS/wiki/index)   
[Home](https://github.com/jetxeberria/ROS/wiki/Home)
___

# Setup Catkin workspace. [Source](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment#Create_a_ROS_Workspace)
Prepare a workspace for ROS in which ROS packages will be created and built using catkin build system. A catkin workspace is a folder where you modify, build, and install catkin packages. 

Create one catkin workspace for each project

## Create a new workspace 

In path ${HOME}

```
cd ~
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make
```

## Load new environment
Overlay this workspace on top of your environment.
```
source ~/catkin_ws/devel/setup.bash
```
This sets the catkin environment variables: CATKIN_SHELL and _CATKIN_SETUP_DIR

## Add new environment by default
To work within this workspace continuously include the source command in the .bashrc file.

```
echo "source /home/jetxeberria/catkin_ws/devel/setup.bash" >> ~/.bashrc
```

***Catkin workspace is still not initialized!!***
___
[Go up](https://github.com/jetxeberria/ROS/setup-catkin-workspace)