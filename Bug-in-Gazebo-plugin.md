Note that after resetting the world to its initial condition in Gazebo, the sensor data will be eliminated so use the following code to reset the world in terminal window:

~~~
rosservice call /gazebo/reset_worldSendGazebo()
~~~