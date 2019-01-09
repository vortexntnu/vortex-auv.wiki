# Overview
This is a quick guide to launching Manta. The procedure might change in the future, but we will try to keep this guide up-to-date.

## Connecting to the ODROID
1. **Plug in the Ethernet-cable**

Make sure that the Ethernet connection uses the "Shared to other computers" method.

2. **Find the IP-address of the ODROID**. 

The main computer of Manta is the ODROID. The IP of the ODROID can vary depending on configuration. As of writing this wiki-page the IP-address is 10.42.0.174. If this is not correct anymore you can find it by using the command

`$ nmap 10.42.0.1/24`

10.42.0.1/24 is the subnet of all IP-addresses from 10.42.0.1 to 10.42.0.255. This command might yield several results. If you cannot tell which is the ODROID you simply have to try to use all of them.

3. **SSH into the ODROID**

Given that the IP of the ODROID is 10.42.0.174, enter the following command to log into the ODROID

`$ ssh vortex@10.42.0.174`

If the ODROID for some reason does not use the standard port for SSH, which is 22, you have to add an extra option to the command. Given that the port number is 2222, enter the following command

`$ ssh vortex@10.42.0.174 -p 2222`

## Launching
_This step might be unnecessary depending on if the control system is configured to automatically launch on startup_

1. **Start the control system**

Enter the following command to launch the control-system

`$ roslaunch vortex manta.launch`

2. **Plug in the joystick**

Simply plug in the XBOX-controller

3. **Launch the joystick interface**

`$ roslaunch joystick_interface joystick_interface.launch`

4. **Arm the thrusters**

**VERY IMPORTANT: The thrusters will start spinning as soon as they are armed. Make sure no one are touching them when you arm the thrusters.**

To arm the thrusters, you have to publish "arm" to the /mcu-arm topic. To disarm it, publish anything else than "arm".

Arm:

`$ rostopic pub /mcu_arm std_msgs/String "data: 'arm'"`

Disarm:

`$ rostopic pub /mcu_arm std_msgs/String "data: 'ben'"`