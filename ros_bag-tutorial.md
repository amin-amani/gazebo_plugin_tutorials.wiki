# How to log data with rqt_bag
1) Do not forget to start a core service first. If you are going to log data on another system, just enter the following in the terminal window:
~~~
roscore
~~~
2) In another terminal window write the following code to open the rqt_bag:
~~~
rqt_bag
~~~
You can easily record the data by pressing the red bottom at the top of the screen.
You can also log the data by _rosbag record_. For more information visit the following link:

http://wiki.ros.org/rosbag/Tutorials/Recording%20and%20playing%20back%20data

# How to open a .bag file
You should follow the first and second step in the previous section. There is an opening icon at the top the rqt_bag screen which you can use it to open a specific .bag file. 

You can check the data record with several means. You can plot or check it out as raw numbers. Just right click on the data and select one of the options. One of the options is publishing the data. By choosing that option, you can easily extract the data you require. Use the general code below to create a .txt file:
~~~
rostopic echo -b X.bag /Ytopic -p>data.txt
~~~
X is the name of your bag. Also you should contain address if the bag is not in the home folder. You can easily find the appropriate Ytopic by Tab bottom. Also you can find the topic in the bag file. For example, we used the following code to get the IMU data:
~~~
rostopic echo -b dataIMU.bag /mti/filter/orientation -p>data.txt
~~~
Besides, you can just check the data in the terminal window by the following code:
~~~
rostopic echo -b X.bag /Ysensor -p
~~~
for example:
~~~
rostopic echo -b dataIMU.bag /mti/filter/orientation -p
~~~

# What is the data rate of data logging?
It is possible to acquire the frequency of the data publishing by the following code:
~~~
rostopic hz [topic]
~~~
for example:
~~~
rostopic hz /turtle1/pose
~~~
You can compare the data rate with the number of sensor data in the bag. They are the same. However, when we try to save huge amount of data, these data rates are not the same. We are trying to find out why.