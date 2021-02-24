Add the following in a file called filename.service and move this file into /lib/systemd/system/

With the file her run the command "sudo systemctl enable filename.service" to enable the startup.sh to run at boot. Other usefull commands are "sudo systemctl start/stop/restart/etc".

```bash
[Unit]
Description=vortex startup

[Service]
User=username
Environment=DISPLAY=:0.0
ExecStart=/home/username/path_to/startup.sh

[Install]
WantedBy=multi-user.target
```