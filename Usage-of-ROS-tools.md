## Requirement
------
* You have completed all of the [[Getting Started|Setup-Guide]] instructions.

## Running Programs 
------
First, please check your workstation can connect to NEKONOTE using following command:
```
$ ping <NEKONOTE IP Address>  # e.g. ping 192.168.1.54
```

After checking succeeded, run the whole driver:
```sh
$ roslaunch nekonote_driver nekonote_bringup.launch
```

After the whole driver brings up, you can run sample programs (Just run one sample program at one time):
```sh
$ rosrun nekonote_examples direct_teaching_ROS  # Test direct-teaching 
$ rosrun nekonote_examples test_torque_control_ROS  # Test torque control
$ rosrun nekonote_examples follow_joint_trajectory_client.py  # Test Joint Trajectory Action
$ roslaunch nekonote_moveit_config nekonote_planning_execution.launch  # Test MoveIt! 
```
