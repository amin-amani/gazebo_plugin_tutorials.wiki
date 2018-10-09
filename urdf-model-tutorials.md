## URDF Structure

any object you in your model has a origin.the origin position specify in design time when you create a model in cad 

softwar.for example imagin we want to create two link connected with a joint.

with origin tag you can specify any object location.  

predefined box tag frame is in the midle of cube.

when you put box in the model as base link for example , box center goes to main origin.

colision tag also is relative to frame and its not related to visual tag in link.

in the initial state main fram is equal to main origin.when we make another link and crate joint , we specify joint 

position by setting the joint origin value.attention in this step set joint origin  relative to parent frame.   


***

```
<robot name="mybot_description">

 <link>
 </link>
  
 <joint>  
 </joint>

 <link>
 </link>

</robot>
```

***

## Joints:

![joint ](https://github.com/amin-amani/gazebo_plugin_tutorials/blob/master/doc/joint.png)
The joint element has two attributes:

name (required)

Specifies a unique name of the joint 

type (required)

Specifies the type of joint, where type can be one of the following:

revolute - a hinge joint that rotates along the axis and has a limited range specified by the upper and lower limits.

continuous - a continuous hinge joint that rotates around the axis and has no upper and lower limits

prismatic - a sliding joint that slides along the axis, and has a limited range specified by the upper and lower 

limits.

fixed - This is not really a joint because it cannot move. All degrees of freedom are locked. This type of joint does 

not require the axis, calibration, dynamics, limits or safety_controller.

floating - This joint allows motion for all 6 degrees of freedom.

planar - This joint allows motion in a plane perpendicular to the axis. 

```
 <joint name="J3" type="prismatic">
    <parent link="L2"/>
    <child link="L3"/>
    <limit effort="1000.0" lower="-0.38" upper="0" velocity="0.5"/>
    <origin rpy="0 1.57 0" xyz="0.015 -0.015 0"/>
  </joint>
```

## Collisions:

you can define collisions inside visual

```
<collision>
	<geometry>
	<box size="1 0.1 0.2"/>
	</geometry>
	<origin xyz="0 0 0.5" rpy="0 0 0"/>
</collision>
```
## Friction:

you can add friction to a link 
```
<gazebo reference="Link_name">
        <mu1>3</mu1>
        <mu2>3</mu2>
        <kp>2000000.0</kp>
</gazebo>
```
##  Rules:
* you can define one link for each model if you want more you have to define a joint.
