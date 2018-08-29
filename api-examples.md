### apply_body_wrench

rosservice call /gazebo/apply_body_wrench "body_name: 'box::link'
reference_frame: 'box'
reference_point: {x: 0.0, y: 0.0, z: 0.0}
wrench:
  force: {x: 0, y: 0, z: 50}
  torque: {x: 0.0, y: 0.0, z: 0.0}
start_time: {secs: 0, nsecs: 0}
duration: {secs: 1, nsecs: 0}" 


### set_model_state

rosservice call /gazebo/set_model_state "model_state:   
  model_name: 'box'   
  pose:                                  
    position:
      x: 0.0                      
      y: 0.0                      
      z: 4.0
    orientation:
      x: 0.0
      y: 0.0
      z: 0.0
      w: 0.0
  twist:
    linear:
      x: 0.0
      y: 0.0
      z: 0.0
    angular:
      x: 0.0
  reference_frame: 'ground_plane'" 

### link positions:

rostopic echo /gazebo/link_state
