[Unit]
Description=eq_robot startup

[Service]
User=argos
Environment=DISPLAY=:0.0
ExecStart=/home/argos/catkin_ws/src/eq_robot_ros/scripts/startup.sh

[Install]
WantedBy=multi-user.target