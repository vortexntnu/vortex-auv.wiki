# Vortex-AUV installation

## Prerequisites

* Ubuntu 18
* ROS melodic for ubuntu (Follow the official [installation guide](http://wiki.ros.org/melodic/Installation/Ubuntu))


## Step 1: Install dependencies to interface with drivers, Gazebo, etc.

Quick command for installing all dependencies:  
```
sudo apt install protobuf-compiler ros-melodic-rosbridge-server ros-melodic-message-to-tf ros-melodic-geographic-msgs ros-melodic-move-base ros-melodic-move-base-msgs python-catkin-tools
```

Explanations for the dependencies: 

1. Install the protobuf library, which is used as interface to Gazebo:
	```bash
	 sudo apt install protobuf-compiler

2. Install rosbridge-server to interface with sensor and actuator drivers on the physical Manta.
	```bash
	 sudo apt install ros-melodic-rosbridge-server
  
3. Install tf. tf is a package that lets the user keep track of multiple coordinate frames over time:
	```bash
	 sudo apt install ros-melodic-message-to-tf

4. Install tf. tf is a package that lets the user keep track of multiple coordinate frames over time:
	```bash
	 sudo apt install ros-melodic-geographic-msgs

5. Install move-base-msgs. This is necessary to perform some actions:
	```bash
	 sudo apt install ros-melodic-move-base
	 sudo apt install ros-melodic-move-base-msgs

6. Install catkin tools, which will be used to build the project:
	```bash
	sudo apt install python-catkin-tools
	``` 

## Step 2: Create a ROS workspace

1. creating a catkin workspace:
	```bash
	mkdir -p ~/vortex_ws/src
	cd ~/vortex_ws
	catkin_init_workspace
	```

2. building the workspace created:
	```bash
	cd ~/vortex_ws/
	catkin build
	```
	
3. source the current workspace:
	```bash
	echo "source vortex_ws/devel/setup.bash" >> ~/.bashrc
	```
	
4. close the current terminal.


## Step 3: Download and build Vortex AUV and vortex_msgs

1. Enter the folder where you want to clone the repository:
	```bash
	 cd vortex_ws/src
	```

2. Clone the repository: 
	```bash
	  git clone https://github.com/vortexntnu/Vortex-AUV.git
	  git clone https://github.com/vortexntnu/vortex_msgs.git
	```

3. Compile the code by running "catkin build" inside the workspace:
	```bash
	 cd ~/vortex_ws/
	 catkin build vortex_msgs
	 catkin build

# Vortex-Simulator installation

## Prerequisites

* Ubuntu 18
* ROS melodic
* Vortex-AUV must be installed

## Installation

1. Enter the folder where you want to clone the repository:
	```bash
	cd vortex_ws/src
	```

2. Clone the repository: 
	```bash
	git clone https://github.com/vortexntnu/vortex-simulator.git
	```

3. Compile the code by running "catkin build" inside the workspace:
	```bash
	cd ~/vortex_ws/
	catkin build
	```
