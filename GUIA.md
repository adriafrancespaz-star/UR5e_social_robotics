## PREVIOUS
```bash
sudo apt update
sudo apt install ros-humble-ur
```
```bash
cd ~/UR5e_social_robotics
source /opt/ros/humble/setup.bash
colcon build
source install/setup.bash
```

## ROBO DK  
In config.py:
When client&server are runing in the same computer SERVER_IP = "127.0.0.1" else SERVER_IP = "192.168.1.3"

### Simulation & Real 
Es canvia la modalitat al .py del profe i per si de cas al nostre també. 

```bash
python motion_client.py handshake
python motion_client.py give5
python motion_client.py saludo
```


## ROS2
### Pt1
```bash
cd ~/Desktop/UR5e_social_robotics/Documentation/Files/Send_motion
python3 send_social_motion.py
```
When asked for the filename, enter:
```bash
custom_motion.yaml
```

### Pt2 
T1
```bash
ros2 launch social_robot_behaviors social_behavior.launch.py
```


T2
```bash
ros2 topic pub --once /social_behavior std_msgs/msg/String \
  "{data: 'handshake'}"
ros2 topic pub --once /social_behavior std_msgs/msg/String \
  "{data: 'give5'}"
ros2 topic pub --once /social_behavior std_msgs/msg/String \
  "{data: 'custom_motion'}"
```


