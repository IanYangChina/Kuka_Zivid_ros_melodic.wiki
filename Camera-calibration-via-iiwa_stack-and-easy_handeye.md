## Page under construction...

### Instruction to use iiwa_stack and easy_handeye to calibrate a Zivid camera.

#### 1. Hardware (Network) connection

1.1 Zivid camera should connect to the server via USB. Attach an Aruco marker on the Kuka robot's end-effector link.

1.2 Power up Kuka Sunrise, camera.

1.3 Connect the Kuka Sunrise Cabinet with the server via network wire.

1.4 Setup the manual ip address on the Ubuntu GUI as follow:

- IP: 160.69.69.100
- Mask: 255.255.255.0
- Gateway: 160.69.69.0 

1.5 Restart the network connection of the server, you should see a notification saying "network connection established".

1.6 On a new terminal (or your .bashrc file):

- `export ROS_IP=160.69.69.100`
- `export ROS_MASTER_URI=http://$ROS_IP:11311`

1.7 Te test the connection with Sunrise, open a new terminal on Ubuntu and run `roscore`. Then, set the Sunrise Smartpad
to automatic mode and run the `ROSSmartServo` application. You should see the application successfully running.

*1.8 The static ip address may need to be changed according to the setup of your own Sunrise Cabinet.

*1.9 To return to internet, reconnect the previous net wire, set system to automatic ip and restart network.

#### 2. Software dependencies
- [Moveit!](http://docs.ros.org/en/kinetic/api/moveit_tutorials/html/doc/getting_started/getting_started.html#install-ros-and-catkin)
- [Iiwa_stack](https://github.com/IFL-CAMP/iiwa_stack)
- [Eesy_handeye](https://github.com/IFL-CAMP/easy_handeye)
- [Aruco_ros](https://github.com/pal-robotics/aruco_ros): `sudo apt-get install ros-kinetic-aruco-ros`

#### 3. Use easy_handeye