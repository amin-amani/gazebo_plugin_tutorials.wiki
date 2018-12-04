First of all  write xml tag on the top of file.select a name for your robot in this case we name it "qwheel". attention you should use robot name in as gazebo plugin robot namespace.for each joint add transmission tag.at the end of urdf file add gazebo tag with appropriate gazebo plugin.here we are using libgazebo_ros_control.so as control plugin.
```
<?xml version="1.0"?>
<robot  name="qwheel">
```
go to auto generated urdf file and add these line 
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