## Connecting to office computers

Connect to the NTNU network (also works over VPN) and ssh into them using vortex as username, eg 
```bash
ssh vortex@<ip address>
```
You can find the current IP addresses in the IP addresses tab in the software channels. Note that these might change in the future and the list will have to be updated manually. It is important that everyone updates the list if they notice that an address no longer works. Ideas for better ways to manage this are very welcome. Also, note that you can only ssh into a computer if it is turned on, so please do not turn off the office computers.

## Tips and tricks

* A very convenient way to develop code over VPN is to connect to the computer over VS codes ssh extension. This allows for development almost like on a local machine. 
* [Webviz](https://webviz.io/app/) can be used to visualize the simulator when working over VS codes ssh extension. 
* `ssh -X vortex@<ip address>` allows you to open images and pdfs from the remote computer with a GUI from your local computer. 