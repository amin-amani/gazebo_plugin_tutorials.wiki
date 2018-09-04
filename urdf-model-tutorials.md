## URDF Structure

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
Collisions:
you can define collisions inside visual

```
<collision>
	<geometry>
	<box size="1 0.1 0.2"/>
	</geometry>
	<origin xyz="0 0 0.5" rpy="0 0 0"/>
</collision>
```
##  Ruls:
* you can define one link for each model if you want more you have to define a joint.
