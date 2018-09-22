In ubuntu 16.04 and ros kinetic kome

1-Install ROS

use tutorial in link below

http://wiki.ros.org/kinetic/Installation/Ubuntu

2-Install catkin branch kinetik

git clone https://github.com/ros/catkin.git

sudo apt-get install cmake python-catkin-pkg python-empy python-nose python-setuptools libgtest-dev build-essential

cd catkin

mkdir build && cd build && cmake ../ && make && sudo make install

3-sudo apt-get install ros-kinetic-turtlebot*

source ~/.bashrc

roslaunch turtlebot_gazebo turtlebot_world.launch