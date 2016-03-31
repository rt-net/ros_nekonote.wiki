Please follow these steps to install ROS tools for NEKONOTE.

1. Installing ROS  
  Please follow [ROS Indigo installation instructions](http://wiki.ros.org/indigo/Installation).

2. Setting up ROS Environment  
  Please follow [the ROS tutorial](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment).

3. Setting up NEKONOTE  
  The firmware of NEKONTE which this package supported is version 1.1 or later. Please update the firmware if your NEKONOTE's firmware version is under 1.1.

3. Installing ROS tools for NEKONOTE  
  If your catkin workspace is `~/catkin_ws`,
  ```sh
  $ cd ~/catkin_ws/src/
  $ git clone https://github.com/rt-net/ros_nekonote.git
  $ cd ..
  $ sudo apt-get update  # if you need
  $ rosdep install --from-paths src --ignore-src --rosdistro indigo -r -y
  $ catkin_make  # or any build commands available in ROS, e.g. catkin build
  $ source devel/setup.bash
  ```
