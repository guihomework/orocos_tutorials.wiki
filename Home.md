# Overview

This repository contains material for a basic Talker / Listener tutorial for OROCOS (2.x) similarly to ROS
[WritingPublisherSubscriber](http://wiki.ros.org/ROS/Tutorials/WritingServiceClient%28c%2B%2B%29). There is even a communication between ROS and OROCOS Talkers / Listeners in the last part of this tutorial.

# What you will learn

  * Creating Components
  * Using ports and properties
  * Deploying components and periodicity changing
  * Connecting to ROS

# Tutorial 

We suppose you have the orocos_toolchain installed as well as rtt_ros_integration metapackage

## Create your Environment

### Create a workspace

If you already did the ROS totorials WritingPublisherSubscriber, skip this part as we use the same workspace

To simplify, we copy paste the commands from [there](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)

```
source /opt/ros/indigo/setup.bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
catkin_init_workspace
cd ~/catkin_ws/
catkin build
```

### Create 2 orocos packages

Similarly to ROS [CreatingPackage](http://wiki.ros.org/ROS/Tutorials/CreatingPackage), there is a way to create orocos packages for catkin

```
 orocreate-catkin-pkg <package> [type]
```

The only difference is that we cannot set the dependencies but can define which type of OROCOS object we want. Can be components, services, typekits, etc...

We need 2 components, a talker and a listener

```
cd ~/catkin_ws/src
orocreate-catkin-pkg rtt_talker component
orocreate-catkin-pkg rtt_listener component
```

## Code your components

We will create 
### Writing a publisher

```
cd ~/catkin_ws/src/rtt_talker/src
```

edit rtt_talker-component.cpp
edit rtt_talker-component.hpp

### Writing a publisher

```
cd ~/catkin_ws/src/rtt_listener/src
```

edit rtt_listener-component.cpp
edit rtt_listener-component.hpp
