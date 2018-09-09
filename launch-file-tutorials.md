Could not load controller 'joint1_position_controller' because controller type 'effort_controllers/JointPositionController' does not exist.

sudo apt-get install ros-kinetic-effort-controllers

robot namespace tag in xacro file must be same with lauch file "ns" tag

### rrbot_control.yaml:
```
rrbot:
  # Publish all joint states -----------------------------------
  joint_state_controller:
    type: joint_state_controller/JointStateController
    publish_rate: 50

  # Position Controllers ---------------------------------------
  joint1_position_controller:
    type: effort_controllers/JointPositionController
    joint: J2
    pid: {p: 10, i: 0.01, d: 0.1}
  joint2_position_controller:
    type: effort_controllers/JointPositionController
    joint: J3
    pid: {p: 10, i: 0.01, d: 0.1}


```

### robot.xacro:
``` 
 <!-- Gazebo plugin for ROS Control -->
  <gazebo>
    <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
      <robotNamespace>/rrbot</robotNamespace>
    </plugin>
</gazebo>
```
### robot.launch:
```
<launch>
<!-- these are the arguments you can pass this launch file, for example paused:=true -->
 <arg name="paused" default="false"/>
 <arg name="use_sim_time" default="true"/>
 <arg name="gui" default="true"/>
 <arg name="headless" default="false"/>
 <arg name="debug" default="false"/>
 <arg name="model" default="$(find robot_sim)/urdf/robot.xacro"/>


<!-- We resume the logic in empty_world.launch, changing only the name of the world to be launched -->
<include file="$(find gazebo_ros)/launch/empty_world.launch">
  <arg name="debug" value="$(arg debug)" />
  <arg name="gui" value="$(arg gui)" />
  <arg name="paused" value="$(arg paused)"/>
  <arg name="use_sim_time" value="$(arg use_sim_time)"/>
  <arg name="headless" value="$(arg headless)"/>
</include>

<param name="robot_description" command="$(find xacro)/xacro --inorder $(arg model)" />

<!-- push robot_description to factory and spawn robot in gazebo -->

<node name="urdf_spawner" pkg="gazebo_ros" type="spawn_model"
      args="-z 1.0 -unpause -urdf -model robot -param robot_description" respawn="false" output="screen" />

<node pkg="robot_state_publisher" type="robot_state_publisher"  name="robot_state_publisher">
  <param name="publish_frequency" type="double" value="30.0" />
</node>

<!-- Load joint controller configurations from YAML file to parameter server -->
<rosparam file="$(find robot_sim)/config/rrbot_control.yaml" command="load"/>

<!-- load the controllers -->
<node name="controller_spawner" pkg="controller_manager" type="spawner" respawn="false"
      output="screen" ns="/rrbot" args="joint_state_controller
                                        joint1_position_controller
                                        joint2_position_controller"/>

</launch>
```
check out this spawn process initial position:
```
<node name="urdf_spawner" pkg="gazebo_ros" type="spawn_model"
      args="-z 1.0 -unpause -urdf -model -x 0 -y 0 -z 0.1 robot -param robot_description" respawn="false" output="screen" />
```