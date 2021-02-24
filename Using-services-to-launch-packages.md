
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