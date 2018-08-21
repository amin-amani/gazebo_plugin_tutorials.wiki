on master machine:

amin@amin-pc:~$ hostname -I
172.18.163.167 

amin@amin-pc:~$export ROS_IP=172.18.163.167 

amin@amin-pc:~$ roscore



on the client machine:

milad@milad-pc:~$ hostname -I
172.18.163.166

milad@milad-pc:~$ export ROS_IP=172.18.163.166 

milad@milad-pc:~$ export ROS_MASTER_URI=http://172.18.163.167:11311


now we are good to go!



 




