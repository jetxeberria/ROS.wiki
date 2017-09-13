[Index](https://github.com/jetxeberria/ROS/wiki/index)    
[Home](https://github.com/jetxeberria/ROS/wiki/home)

___

# 1. ROS Installation

## 1.1. Prerequisites

|ROS version|Ubuntu version required|Gazebo version associated|
| --- | --- | --- | 
| Lunar | Xenial 16.04 | Gazebo 7 |
| Kinetic | Xenial 16.04 | Gazebo 7 |
| Indigo | Trusty 14.04 | Gazebo 2 |

## 1.2 Installation of ROS Kinetic

Some direct steps

### 1.2.1 Configure your Ubuntu repositories
Configure your Ubuntu repositories to allow "restricted," "universe," and "multiverse." You can follow the [Ubuntu guide](https://help.ubuntu.com/community/Repositories/Ubuntu) for instructions on doing this. 
Software repositories configuration file is /etc/apt/sources.list open it to check if the repositories are commented.

```
cd /etc/apt/
vim sources.list
```
Look for the statements deb or deb-src that ends with "restricted", "universe" and "multiverse"

```
deb http://es.archive.ubuntu.com/ubuntu/ xenial main restricted
deb-src http://es.archive.ubuntu.com/ubuntu/ xenial main restricted
deb http://es.archive.ubuntu.com/ubuntu/ xenial universe
deb-src http://es.archive.ubuntu.com/ubuntu/ xenial universe
deb http://es.archive.ubuntu.com/ubuntu/ xenial multiverse
deb-src http://es.archive.ubuntu.com/ubuntu/ xenial multiverse
```

*deb* uses the last elements as arguments so in the first two statements *deb* catches 'main' and 'restricted'

This lines must be **uncommented** to be enable those kind of repositories.

### 1.2.2 Setup your sources.list

Setup your computer to accept software from packages.ros.org.

```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```
### 1.2.3 Setup your keys
```
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
```

### 1.2.4 Installation

Make sure your Debian package index is up-to-date:
```
sudo apt-get update
```

*Desktop-Full Install: (Recommended): ROS, rqt, rviz, robot-generic libraries, 2D/3D simulators, navigation and 2D/3D perception
```
sudo apt-get install ros-kinetic-desktop-full
```
### 1.2.5 Initialize rosdep

rosdep enables you to easily install system dependencies for source you want to compile and is required to run some core components in ROS.

```
sudo rosdep init
rosdep update
```

### 1.2.6 Environment setup

Load the ROS environment variables (*/opt/ros/kinetic/setup.bash*) automatically by including the *source* function in the *.bashrc* file.
```
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 1.2.7 Dependencies for building packages
To create and manage your own workspaces and other dependencies, run:

```
sudo apt-get install python-rosinstall python-rosinstall-generator python-wstool build-essential
```
You can check the [status of individual packages](http://repositories.ros.org/status_page/ros_kinetic_default.html)

___

[Go up](https://github.com/jetxeberria/ROS/wiki/ROS-Installation)

___

Source: [ROS Kinetic Installation](http://wiki.ros.org/kinetic/Installation/Ubuntu)


