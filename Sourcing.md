### Sourcing
The terminal needs to know the location of the ros installation and the current workspace. This is done by adding the locations to the bashrc file, which is run everytime a terminal window is stared. This process is called sourcing. 
 
The following command can be used to edit the bashrc file (use gedit, nano or vim as editor)

```
nano ~/.bashrc
```
 
Make sure the follwoing lines at the bottom of the file (current workspace is usually vortex_ws or catkin_ws)

```
source /opt/ros/<ros distro>/setup.bash
source ~/<current workspace>/devel/setup.bash
```
 
Remember to reopen the terminal or to rerun bashrc after changing it eg

```
source ~/.bashrc
```