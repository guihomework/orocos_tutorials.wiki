# Overview

This repository contains material for a basic Talker / Listener tutorial for OROCOS (2.x) similarly to ROS
[WritingPublisherSubscriber](http://wiki.ros.org/ROS/Tutorials/WritingServiceClient%28c%2B%2B%29). There is even a communication between ROS and OROCOS Talkers / Listeners in the last part of this tutorial.

# What you will learn

  * Creating Components
  * Using ports and properties
  * Deploying components and periodicity changing
  * Connecting to ROS

# Quick OROCOS Intro

## What is OROCOS ?

A C++ framework for component-based robot control

  * Features that we use
    * Multi-platform (Linux, Windows, Mac)
    * Extension to robotics framework : ROS / Rock / Yarp
    * Run-time and realtime configurable
    * Integrated state-machine (FSM or rFSM)
  * Part of the tools that we use
    * RTT : RealTime Toolkit : realtime environment running components
    * OCL : Orocos Component Library : setting up applications
 
## Developing with OROCOS

  * Component
    * All components run in a single process in single computer mode
    * Multi-process mode uses interprocess dataflow (MQueue)
    * 1 component = 1 thread allocated for the execution engine
    * Local and remote (seen by peers) ports
  * Scripting
    * OPS (Orocos Program Script): RT functional prog. calls method/sends command
    * OSD (Orocos State-machine Description)
    * Lua
  * Deployment
    * Components are imported, loaded, configured, connected, started
    * Services loaded and installed, Peers added
    * Unloading only if not running
    * Protection on bad connecting request (input to input)

## OROCOS scheme
  PUT A PICTURE HERE

## Components inherit TaskContext

  * Task State (Init / Stopped / PreOperational / Running)
  * Task Code
    * configureHook
    * startHook
    * updateHook
    * stopHook
    * cleanupHook
  * Activity : periodic or even-based
  * Properties
  * Ports / Event Ports : Basic types (int, float, string) or TypeKit based

more details http://www.orocos.org/stable/documentation/rtt/v2.x/doc-xml/orocos-components-manual.html

## Services and Operations

  * Services
    * Provide functionality to a component
    * Can be added afterwards to the component at configuration time
    * Composed of one or more Operations
  * Operations
    * Define the function
    * Can run in Caller (client) or in Target (Own) thread
    * Called (blocking) similar to rosservice or Sent (non-blocking) similar but simpler than _actionlib_

more details http://www.orocos.org/stable/documentation/rtt/v2.x/doc-xml/orocos-components-manual.html

## Deployment  (with LUA)
Lua scripting language is used
  * The Deployer is the top level component
  * Only the Deployer can deploy other components
  * All its components are its peers
  * A component can also have peers
  * Common commands
    * require : loads services
    * import : import components (like including a class) and typekits (like including a type)
    * loadComponent : instantiate a component
    * setActivity : set the periodicity of a component
    * getPeer : access a component instance
    * provides : access loaded services

more info http://www.orocos.org/wiki/orocos/toolchain/luacookbook

## Cheat Sheet
  http://www.orocos.org/stable/documentation/rtt/v2.x/doc-xml/orocos_cheat_sheet.pdf


# Tutorial 

## Objective

A Talker/Listener scheme will help discover different aspects
  * Creating Components
  * Using ports and properties
  * Deploying components and periodicity changing
  * Connecting to ROS

## Pre-requisite

We suppose you have the orocos_toolchain installed as well as rtt_ros_integration metapackage

## Environment setup

### Create a workspace

If you already did the ROS tutorials WritingPublisherSubscriber http://wiki.ros.org/ROS/Tutorials/WritingServiceClient%28c%2B%2B%29 , skip this part as we use the same workspace

To simplify, we copy paste the commands from [there](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)

```bash
source /opt/ros/indigo/setup.bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
catkin_init_workspace
cd ~/catkin_ws/
catkin build
```

### Create 2 orocos packages

Similarly to ROS [CreatingPackage](http://wiki.ros.org/ROS/Tutorials/CreatingPackage), there is a way to create orocos packages for catkin

```bash
 orocreate-catkin-pkg <package> [type]
```

The only difference is that we cannot set the dependencies but can define which type of OROCOS object we want. Can be components, services, typekits, etc...

We need 2 components, a talker and a listener

```bash
cd ~/catkin_ws/src
orocreate-catkin-pkg rtt_talker component
orocreate-catkin-pkg rtt_listener component
```

## Code your components

### Writing a publisher

```bash
cd ~/catkin_ws/src/rtt_talker/src
```

#### edit rtt_talker-component.cpp

  * At the top add includes permitting to declare ports
```c++
#include <rtt/Port.hpp>
#include <std_msgs/String.h>
```

  * In the class add a port declaration and some internal storage places

```c++
protected :
  RTT::OutputPort <std_msgs::String> output_port;
  int init_count;
private :
  int count;
  std_msgs::String msg;
  std::stringstream sstream;
```

#### edit rtt_talker-component.hpp

  * In the Constructor() instantiate a property and a port
```c++
init_count = 0;
this->addProperty("init_count", init_count);
ports()->addPort("Out", output_port);
```

  * In the configureHook() initialize the counter
```c++
count = init_count;
```

  * Add the publishing to the updateHook()
```c++
// DONT INITIALIZE MEM at RUNTIME std_msgs::String msg ;
// DONT INITIALIZE MEM at RUNTIME std::stringstream sstream ;
std::cout << "Rtt_talker talking !" << std::endl;
sstream << "hello world" << count;
msg.data = sstream.str();
output_port.write(msg);
sstream.str(std::string());
sstream.clear();
++count;
```



### Writing a publisher

```bash
cd ~/catkin_ws/src/rtt_listener/src
```
#### edit rtt_listener-component.cpp
  * At the top add includes permitting to declare ports
```c++
#include <rtt/Port.hpp>
#include <std_msgs/String.h>
```

  * In the class add a port declaration and some internal storage places

```c++
protected:
  RTT::InputPort <std_msgs::String> input_port;
private :
  std_msgs::String msg;
```

#### edit rtt_listener-component.hpp

  * Instantiate a port in the *Constructor()*
```c++
ports()->addPort("In", input_port);
```

  * Read and print the incoming message in the *updateHook()*
```c++
// DONT INITIALIZE MEM at RUNTIME std_msgs::String msg;
std::cout << "Rtt_listener listening !" << std::endl;
if (input_port.read(msg) == RTT::NewData)
{
  std::cout << "I heard : [" << msg.data << "]" << std::endl;
}
```

### Writing a Deployer

#### Edit deploy.lua at the root/src of your workspace

  * Access the deployer and import all the required components
```lua
require "rttlib"
require "rttros"
tc = rtt.getTC()
d = tc:getPeer("Deployer")
-- ROS integration
d:import("rtt_rosnode")
d:import("rtt_roscomm")
--d:import("rtt_std_msgs")
d:import("rtt_talker")
d:import("rtt_listener")
```

  * Instantiate a Listener, set its activity to be 0 (non-periodic), and configure it
```lua
--listener
lstname ="LST"
d:loadComponent(lstname, "Rtt_listener")
d:setActivity(lstname, 0.0, 10, rtt.globals.ORO_SCHED_RT)
lst = d:getPeer(lstname)
lst:configure()
```

  * Instantiate a Talker, set its activity to 10 Hz
```lua
--talker
tlkname = "TLK"
d:loadComponent(tlkname, "Rtt_talker")
d:setActivity(tlkname, 0.1 , 10, rtt.globals.ORO_SCHED_RT)
tlk = d:getPeer(tlkname)
--myprop = tlk:getProperty("init_count")
--myprop:set(200)
tlk:configure()
```

  * Connect the components together (and prepare connection to ROS for next steps), and start them
```lua
-- connection
d:connect("TLK.Out", "LST.In", rtt.Variable("ConnPolicy"))
-- connect to ros
--local ros = rtt.provides("ros")
--d:stream("TLK.Out", ros:topic("/chatter"))
--d:stream("LST.In", ros:topic("/chatter")))
lst:start()
tlk:start()
```

### Deploy OROCOS only

```bash
catkin build
(in another terminal) source ~/catkin_ws/devel/setup.bash
roscore
(in another terminal) source ~/catkin_ws/devel/setup.bash
cd ~/catkin_ws/src
rttlua -i deploy.lua
```
What do you notice ?
<a id="spoiler1" href="#spoiler1" title="The Listener does not print messages, nothing wakes it up">Hover this text to find out</a>

### Deploy OROCOS only (Polling)

Change the periodicity of the listener to make it poll every second on the input
```lua
d:setActivity(lstname, 1, 10, rtt.globals.ORO_SCHED_RT)
```
Is it working ? What happens ?
<a id="spoiler2" href="#spoiler2" title="The Listener now wakes up every second and prints the current message, but loses messages due to slower polling than publishing">Hover this text to find out</a>


### Deploy OROCOS only (Event-based)

Change the periodicity of the listener back to 0
```lua
d:setActivity(lstname, 1, 0, rtt.globals.ORO_SCHED_RT)
```

Make the Port Event-based in the listener

```c++
ports()->addEventPort("In", input_port);
```
Recompile and Redeploy
```bash
catkin build
rttlua -i deploy.lua
```
Is it working ?
<a id="spoiler3" href="#spoiler3" title="The Listener now wakes up when a messages arrives on the port, no message is lost">Hover this text to find out</a>

### Change properties

Comment out 
```lua
myprop=tlk:getProperty("init_count")
myprop:set(200)
```
Did you notice the change ?

<a id="spoiler4" href="#spoiler4" title="The message start at 200 now">Hover this text to find out</a>

### Deploy OROCOS chatting + ROS listening

Comment out ROS Out stream connection and the typekit
```lua
d:import("rtt_std_msgs")
d:stream("TLK.Out",ros:topic("/chatter"))
```

Start the ROS listener first then Lua deployer
```bash
rosrun beginner_tutorials listener
rttlua -i deploy.lua
```

What do you notice ?
<a id="spoiler5" href="#spoiler5" title="The message starts at 203 or so, some messages are lost due to the stream creation">Hover this text to find out</a>

### Deploy OROCOS listening + ROS chatting

Comment ROS Out stream connection and talker and comment out ROS In stream connection, also stop the OROCOS talker
```lua
--d:stream("TLK.Out",ros:topic("/chatter"))
d:stream("LST.In",ros:topic("/chatter"))
--tlk:start()
```

Start the Lua deployer first then ROS talker
```bash
rttlua -i deploy.lua
rosrun beginner_tutorials talker
```

What do you notice ?
<a id="spoiler6" href="#spoiler6" title="The message starts at 3 or so, some messages are lost due to the stream creation">Hover this text to find out</a>