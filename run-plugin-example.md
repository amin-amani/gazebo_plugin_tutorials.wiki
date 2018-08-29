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

### to run surena:

1-copy surena model to .gazebo/models

2-cd ~/gazebo_plugin_tutorials

3-export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:~/gazebo_plugin_tutorials/build

4-killall gzserver;rosrun gazebo_ros  gazebo surena.world --verbose

### other worlds examples:
killall gzserver;rosrun gazebo_ros  gazebo imutest.world --verbose

killall gzserver;rosrun gazebo_ros  gazebo vactest.world --verbose

killall gzserver;rosrun gazebo_ros  gazebo ft_test.world --verbose

killall gzserver;rosrun gazebo_ros  gazebo model_push.world --verbose

 