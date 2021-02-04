# Vortex AUV Installation

## Prerequisites

* Ubuntu 18
* ROS melodic for ubuntu (Follow the official [installation guide](http://wiki.ros.org/melodic/Installation/Ubuntu))


## Step 1: Install the necessary dependencies to interface with drivers, Gazebo etc.

Quick command for installing all dependencies:  
```
sudo apt install protobuf-compiler ros-melodic-rosbridge-server ros-melodic-message-to-tf ros-melodic-geographic-msgs ros-melodic-move-base ros-melodic-move-base-msgs 
```

Explainations for the dependencies: 

1. Install the protobuf library, which is used as interface to Gazebo.:
	```bash
	 sudo apt-get install protobuf-compiler

2. Install rosbridge-server to interface with sensor and actuator drivers on the physical Manta.
	```bash
	 sudo apt-get install ros-melodic-rosbridge-server
  
3. Install tf. tf is a package that lets the user keep track of multiple coordinate frames over time:
	```bash
	 sudo apt-get install ros-melodic-message-to-tf

4. Install tf. tf is a package that lets the user keep track of multiple coordinate frames over time:
	```bash
	 sudo apt-get install ros-melodic-geographic-msgs

5. Install move-base-msgs. This is necessary to perform some actions:
	```bash
	 sudo apt-get install ros-melodic-move-base
	 sudo apt-get install ros-melodic-move-base-msgs 


## Step 2: Create a ROS workspace

1. creating a catkin workspace:
	```bash
	mkdir -p ~/manta_ws/src
	cd ~/manta_ws
	catkin_init_workspace
	```

2. building the workspace created:
	```bash
	cd ~/manta_ws/
	catkin build
	```

	Note: if you get the error message "catkin: command not found", run the following command:  

	```bash
	sudo apt-get install python-catkin-tools
	```
	
3. source the current workspace:
	```bash
	echo "source manta_ws/devel/setup.bash" >> ~/.bashrc
	```
	
4. close the current terminal.


## Step 3: Download and build Vortex AUV and vortex_msgs

1. Enter the folder where you want to clone the repostory:
	```bash
	 cd manta_ws/src
	```

2. Clone the repository: 
	```bash
	  git clone https://github.com/vortexntnu/Vortex-AUV.git
	  git clone https://github.com/vortexntnu/vortex_msgs.git
	```

3. Compile the code by running "catkin build" inside the workspace:
	```bash
	 cd ~/manta_ws/
	 catkin build vortex_msgs
	 catkin build
