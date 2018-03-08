Welcome to the lynmax wiki!
* if use L1:
* `roslaunch lynmax laser_odom_ekf.launch.xml use_teb:=false`

* if use TEB with cmd_vel_to_ackermann_drive :
* `roslaunch lynmax base_control.launch.xml use_teb:=true`
* if use L1:
* `roslaunch lynmax base_control.launch.xml use_teb:=false`
### joystick:
* xbox:
* install_command
* `sudo apt-get install ros-kinetic-teleop-twist-joy `
* `sudo apt-get install ros-kinetic-joystick-drivers `
* `roslaunch lynmax Lynmax_RaceCar_xbox_teleop.launch`
1. config file (xbox_joy_teleop.yaml) can change the max speed and angle
2. use push "Button of left stick" and move  "left stick" to control the car, release  "Button of left stick" 					  and push "RB Button" with move "left stick" to control the car to have higer speed.