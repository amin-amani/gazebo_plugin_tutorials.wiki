1-in terminal export plugin path:

export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:~/gazebo_plugin_tutorials/build

2-go to example folder

cd ~/gazebo_plugin_tutorial/

3-run gazebo  server

gzserver -u model_push.world --verbos

4-in another terminal start gazebo client

gzclient


or

rosrun gazebo_ros gazebo fttest.world --verbos

to run surena:

cd ~/gazebo_plugin_tutorials

export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:~/gazebo_plugin_tutorials/build

killall gzserver;rosrun gazebo_ros  gazebo surena.world --verbose

 

