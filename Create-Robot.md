First of all  write xml tag on the top of file.select a name for your robot in this case we name it "qwheel". attention you should use robot name in as gazebo plugin robot namespace.
```
<?xml version="1.0"?>
<robot  name="qwheel">
```
For each joint add transmission tag.at the end of urdf file add gazebo tag with appropriate gazebo plugin.here we are using libgazebo_ros_control.so as control plugin.Go to auto generated urdf file and add these lines: 
```
<transmission name="J1t">
   <type>transmission_interface/SimpleTransmission</type>
   <actuator name="motor1">
     <mechanicalReduction>1</mechanicalReduction>
   </actuator>
   <joint name="J1">
     <hardwareInterface>hardware_interface/EffortJointInterface</hardwareInterface>
   </joint>
 </transmission>



 <!-- Gazebo plugin for ROS Control -->
 <gazebo>
   <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
     <robotNamespace>/qwheel</robotNamespace>
   </plugin>
</gazebo>

```
Here is our gazebo.launch file
```
<launch>
<!-- these are the arguments you can pass this launch file, for example paused:=true -->
 <arg name="paused" default="true"/>
 <arg name="use_sim_time" default="true"/>
 <arg name="gui" default="true"/>
 <arg name="headless" default="false"/>
 <arg name="debug" default="false"/>
 <arg name="model" default="$(find qwheel)/urdf/qwheel.urdf"/>


<!-- We resume the logic in empty_world.launch, changing only the name of the world to be launched -->
<include file="$(find gazebo_ros)/launch/empty_world.launch">
  <arg name="debug" value="$(arg debug)" />
  <arg name="gui" value="$(arg gui)" />
  <arg name="paused" value="$(arg paused)"/>
  <arg name="use_sim_time" value="$(arg use_sim_time)"/>
  <arg name="headless" value="$(arg headless)"/>
</include>

<!--<param name="robot_description" command="$(find xacro)/xacro.py $(arg model)" />-->
<param name="robot_description" command="$(find xacro)/xacro --inorder $(arg model)" />
<!-- push robot_description to factory and spawn robot in gazebo -->
<node name="urdf_spawner" pkg="gazebo_ros" type="spawn_model"
      args="-z 0 -unpause -urdf -model robot -param robot_description" respawn="false" output="screen" />

<node pkg="robot_state_publisher" type="robot_state_publisher"  name="robot_state_publisher">
  <param name="publish_frequency" type="double" value="30.0" />
</node>




<!-- Load joint controller configurations from YAML file to parameter server -->
<rosparam file="$(find qwheel)/config/joint_names_qwheel.yaml" command="load"/>

<!-- load the controllers -->
<node name="controller_spawner" pkg="controller_manager" type="spawner" respawn="false"
      output="screen" ns="/qwheel" args="joint_state_controller
                                          joint1_position_controller
                                          joint2_position_controller
                                          joint3_position_controller
                                          joint4_position_controller"/>
</launch>
```

here is our config file joint_names_qwheel.yaml 
```
qwheel:
    # Publish all joint states -----------------------------------
    joint_state_controller:
        type: joint_state_controller/JointStateController
        publish_rate: 50

    # Position Controllers ---------------------------------------
    joint1_position_controller:
        type: effort_controllers/JointPositionController
        joint: J1
        pid: {p: 1000.0, i: 10.0, d: 100.0}
        setpoint : 0
        # Position Controllers ---------------------------------------
    joint2_position_controller:
        type: effort_controllers/JointPositionController
        joint: J2
        pid: {p: 1000.0, i: 10.0, d: 100.0}
        setpoint : 0

# Position Controllers ---------------------------------------
    joint3_position_controller:
        type: effort_controllers/JointPositionController
        joint: J3
        pid: {p: 1000.0, i: 10.0, d: 100.0}
        setpoint : 0
    # Position Controllers ---------------------------------------
    joint4_position_controller:
        type: effort_controllers/JointPositionController
        joint: J4
        pid: {p: 1000.0, i: 10.0, d: 100.0}
        setpoint : 0

```
![](https://github.com/amin-amani/gazebo_plugin_tutorials/blob/master/doc/robot%20springs.png)
in this step we can see robot jump after change 
for config frictions you need to define these tag inside urdf:
```
<gazebo reference="LLeg_Foot_Link">
        <mu1>3</mu1>
        <mu2>3</mu2>
        <kp>2000000.0</kp>
```
</gazebo>