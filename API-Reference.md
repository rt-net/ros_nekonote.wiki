# ROS API Reference
------

## Robot Mode

NEKONOTE has three control modes: Free Mode, Position Control Mode, and Torque Control Mode. You can get current mode by subscribing to a topic:  
`/robot/mode` ([nekonote_msgs/Mode][nekonote_msgs-Mode])

### Free Mode
Only gravity compensation is active in this mode. You can move NEKONOTE by your hand.
### Position Control Mode
NEKONOTE's joint angles are fixed to target joint angles in this mode. Target angles are automatically set to current joint angles when the mode is changed to Position Control Mode from other Modes. You can change target angles via ROS topic or Joint Trajectory Action. The methods of changing target angles are described in [Joints](#Joints) section.
### Torque Control Mode
_**Warning:** Advanced Control Mode._  
**USE WITH EXTREME CAUTION: ROBOT CONTROL CAN BE EXPLOSIVE IN THIS MODE**  
NEKONOTE's joint torques are fixed to target joint torques in this mode. You can change target torques via ROS topic. The method of changing target torques is described in [Joints](#Joints) section.

If you want to change mode to Position Control Mode or Torque Control Mode, just command target joint angles or torques via ROS topic or Joint Trajectory Action. NEKONOTE's mode will be automatically changed before applying targets.

If you want to change mode expressly (e.g. you want to fix joints to current angles), you can command mode by publishing to a topic:  
`/robot/mode_command` ([nekonote_msgs/Mode][nekonote_msgs-Mode])  
+ You can't change mode to Torque Control Mode via this topic.

## Motion ID

NEKONOTE issues Motion ID to each motion. 'motion' means a command of target joint angles provided by ROS topic or Joint Trajectory Action.  
You can get Motion ID of the latest motion NEKONOTE executed by subscribing to a topic:  
`/robot/last_motion_id` ([std_msgs/Int64][std_msgs-Int64])

## <a name ="Joints">Joints

NEKONOTE has 6 joints. Names of joints are following.  
Joint Names: `joint0`, `joint1`, `joint2`, `joint3`, `joint4`, `joint5`  
`joint0` is the closest joint to the base and `joint5` is the closest joint to the end effector.

You can get current joint states (position, velocity, and effort) for all joints by subscribing to a topic:  
`/robot/joint_states` ([sensor_msgs/JointState][sensor_msgs-JointState])
+ `name[i]`: Name of `i`th joint.
+ `position[i]`: position[rad] of `i`th joint.
+ `velocity[i]`: velocity[rad/s] of `i`th joint.
+ `effort[i]`: effort[Nm] applied in `i`th joint.

### Joint Control

You can command target joint angles or torques by publishing to a topic:  
`/robot/joint_command` ([nekonote_msgs/JointCommand][nekonote_msgs-JointCommand])
+ *Target joint torques are determined by adding desired joint torques in the command and gravity compensation. So you don't have to consider gravity when making the command.*
+ Constants for each mode are defined in the `JointCommand` message type.
+ Do not set `mode` to other value than POSITION_CONTROL and TORQUE_CONTROL.
+ `time` expresses time(msec) to execute command when mode is POSITION_CONTROL. If mode is TORQUE_CONTROL, this value is ignored.
+ If you publish an message to this topic, the joint angles command in that message is pushed to the motion queue in NEKONOTE. This queue is FIFO and executed in order, So that command will be executed after the previous motion finish.

### Joint Trajectory Action

Package nekonote_driver provides two types of Joint Trajectory Action. One is called 'joint_trajectory_action' in that package. Its action type is [nekonote_msgs/JointTrajectory Action][nekonote_msgs-JointTrajectoryAction]. The other is called 'follow_joint_trajectory_action'. Its action type is [control_msgs/FollowJointTrajectory Action][control_msgs-FollowJointTrajectoryAction].  
joint_trajectory_action only command trajectories to NEKONOTE requested by the client, known as a Goal request. It finishes when each trajectory starts. On the other hand, follow_joint_trajectory_action tracks trajectory execution after using joint_trajectory_action to command trajectory. It provides feedback during execution as to progress of the Goal request. 
+ joint_trajectory_action Server  
`/robot/joint_trajectory_action/cancel`  
`/robot/joint_trajectory_action/feedback`  
`/robot/joint_trajectory_action/goal`  
`/robot/joint_trajectory_action/result`  
`/robot/joint_trajectory_action/status`  
+ follow_joint_trajectory_action Server  
`/robot/follow_joint_trajectory_action/cancel`  
`/robot/follow_joint_trajectory_action/feedback`  
`/robot/follow_joint_trajectory_action/goal`  
`/robot/follow_joint_trajectory_action/result`  
`/robot/follow_joint_trajectory_action/status`  

Please see the [direct teaching example](https://github.com/rt-net/ros_nekonote/blob/indigo-devel/nekonote_examples/src/direct_teaching_ROS.cpp) or [follow_joint_trajectory_action client example](https://github.com/rt-net/ros_nekonote/blob/indigo-devel/nekonote_examples/scripts/follow_joint_trajectory_client.py) for examples of creating a client of these action servers.

### Parameters:

`/follow_joint_trajectory_action_server/goal_time` (double, default: 0.0)  
The amount of time (in seconds) that the controller is permitted to be late to the goal. If goal_time has passed and the controller still has not reached the final position within the parameters described by `/follow_joint_trajectory_action_server/<joint_name>_goal`, then the goal is aborted.  
`/follow_joint_trajectory_action_server/<joint_name>_goal` (double, default: -1.0)  
The maximum final error for `<joint_name>` for the trajectory goal to be considered successful. Negative numbers indicate that there is no constraint. Given in units of joint position (rad). If this constraint is violated, the goal is aborted.  
`/follow_joint_trajectory_action_server/<joint_name>_trajectory` (double, default: -1.0)  
The maximum error for `<joint_name>` at any point during execution for the trajectory goal to be considered successful. Negative numbers indicate that there is no constraint. Given in units of joint position (rad). If this constraint is violated, the goal is aborted.  

_Dynamic Reconfigure GUI_ is suggest for use for setting these parameters.
```sh
$ rosrun rqt_reconfigure rqt_reconfigure
```
Expand the joint trajectory controller's parameters by choosing follow_joint_trajectory_action_server from the left menu. Use the sliders/input fields to specify these parameters dynamically.

## Flush Motion

You can stop NEKONOTE's current motion and flush the motion queue in NEKONOTE by publishing to a topic:  
`/robot/flush_motion` ([std_msgs/Empty][std_msgs-Empty])



[nekonote_msgs-Mode]: https://github.com/rt-net/ros_nekonote/blob/indigo-devel/nekonote_msgs/msg/Mode.msg
[sensor_msgs-JointState]: http://docs.ros.org/api/sensor_msgs/html/msg/JointState.html
[nekonote_msgs-JointCommand]: https://github.com/rt-net/ros_nekonote/blob/indigo-devel/nekonote_msgs/msg/JointCommand.msg
[nekonote_msgs-JointTrajectoryAction]: https://github.com/rt-net/ros_nekonote/blob/indigo-devel/nekonote_msgs/action/JointTrajectory.action
[control_msgs-FollowJointTrajectoryAction]: http://docs.ros.org/api/control_msgs/html/action/FollowJointTrajectory.html
[std_msgs-Int64]: http://docs.ros.org/api/std_msgs/html/msg/Int64.html
[std_msgs-Empty]: http://docs.ros.org/api/std_msgs/html/msg/Empty.html
