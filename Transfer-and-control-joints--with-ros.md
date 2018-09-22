if you see the error bellow, you have to install the following dependencies

ERROR: cannot launch node of type [controller_manager/spawner]: controller_manager
ROS path [0]=/opt/ros/kinetic/share/ros
ROS path [1]=/home/milad/software/Rostools/robot_project/src
ROS path [2]=/opt/ros/kinetic/share

### dependencies:

ros-kinetic-diff-drive-controller

ros-kinetic-forward-command-controller

ros-kinetic-joint-state-controller

ros-kinetic-position-controllers

ros-kinetic-effort-controllers

or simply just install:

sudo apt-get install ros-kinetic-urdf-sim-tutorial 

### 1. Create yaml file:

if we need to pass arguments to ros controller we have to create yaml file and set some parameters.create config 

directory near urdf folder and create .yaml file inside of it.

Joint Trajectory Action Controller for moving a set of joints along a joint space trajectory.

Joint Spline Trajectory Controller for moving a set of joints along a joint space trajectory (deprecated, use the Joint Trajectory Action Controller instead).

### Controller Types:

* Joint Effort Controller for commanding an effort (force or torque) to a single joint.

* Joint Velocity Controller for commanding velocities to a single joint.

* Joint Position Controller for commanding positions to a single joint.

* JT Cartesian Controller for commanding poses (cartesian positions) to the end effector, with redundancy control.

* Cartesian Wrench Controller for commanding wrenches (cartesian forces and torques) to a chain of joints.

* Cartesian Twist Controller for commanding twists (cartesian velocities) to a chain of joints.

* Cartesian Pose Controller for commanding poses (cartesian positions) to a chain of joints. 


if you have multiple files you can use JointGroupPositionController



```
type: "position_controllers/JointGroupPositionController"
joints:
 - gripper_extension
 - left_gripper_joint
 - right_gripper_joint
```

if you have just one joint you can use this model:
```
type: "position_controllers/JointPositionController"
joint: J3
pid: {p: 100.0, i: 0.01, d: 1.0}
```
### 2.create luanch file

```
<launch>
  <arg name="model" default="$(find aarobo)/urdf/mybot.xacro"/>
  <arg name="rvizconfig" default="$(find urdf_tutorial)/rviz/urdf.rviz" />

  <include file="$(find aarobo)/launch/gazebo.launch">
    <arg name="model" value="$(arg model)" />
  </include>

  <node name="rviz" pkg="rviz" type="rviz" args="-d $(arg rvizconfig)" />

  <rosparam command="load"
            file="$(find aarobo)/config/joints.yaml"
            ns="r2d2_joint_state_controller" />
  <rosparam command="load"
            file="$(find aarobo)/config/head.yaml"
            ns="r2d2_head_controller" />

  <node name="r2d2_controller_spawner" pkg="controller_manager" type="spawner"
    args="r2d2_joint_state_controller
          r2d2_head_controller
          --shutdown-timeout 3"/>
</launch>

```
### 3.add transmition and actuator to urd model

in to the .xacro file or main model file add transmition and  actuator

```
   <!-- This block connects the head_swivel joint to an actuator (motor), which informs both
  simulation and visualization of the robot -->
  <transmission name="aahead">
    <type>transmission_interface/SimpleTransmission</type>
    <actuator name="motor">
      <mechanicalReduction>1</mechanicalReduction>
    </actuator>
    <joint name="J3">
      <hardwareInterface>PositionJointInterface</hardwareInterface>
    </joint>
  </transmission>
```

content tree 
package
* /config -> controller.yaml
* /urdf   -> robot.xacro
* /launch -> robot.launch
* /meshes -> all mesh files files
to change pid values you can use rqt like following example:
rosrun rqt_reconfigure rqt_reconfigure

