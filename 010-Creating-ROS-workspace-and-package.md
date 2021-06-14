create workspace
```
mkdir -p ~/surena5/src
cd surena5
catkin_make
```
creating python publisher 
```
cd ~/surena5/src
catkin_create_pkg python_publisher std_msgs rospy roscpp
```
in python_publisher folder create scripts/publisher.py 
change  /home/amin/surena5/src/CMakeLists.txt file like this:
```
#############
## Install ##
#############

# all install targets should use catkin DESTINATION variables
# See http://ros.org/doc/api/catkin/html/adv_user_guide/variables.html

## Mark executable scripts (Python etc.) for installation
## in contrast to setup.py, you can choose the destination
 catkin_install_python(PROGRAMS
   scripts/publisher.py
   DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
  )
```
make project
```
#user@user: ~/surena5$ rosrun python_publisher publisher.py
```
run and test publisher like this
```
rosrun python_publisher publisher.py 
```

