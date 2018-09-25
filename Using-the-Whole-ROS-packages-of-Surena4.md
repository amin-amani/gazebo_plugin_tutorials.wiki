for running whole ROS packages you need to install the following tools for imu nodes:

1-------
    Install the MTi USB Serial Driver

    $ git clone https://github.com/xsens/xsens_mt.git
    $ cd ~/xsens_mt
    $ make
    $ sudo modprobe usbserial
    $ sudo insmod ./xsens_mt.ko

    Install gps_common or gps_umd as available based on the ROS distributable

    $ sudo apt-get install ros-kinetic-gps-umd

    or

    $ sudo apt-get install ros-kinetic-gps-common


2------

sudo apt-get install libqt5serialport5-dev

