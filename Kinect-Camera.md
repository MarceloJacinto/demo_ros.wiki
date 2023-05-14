# Installing the Kinect Camera

In order to use the Microsoft Kinect **connected to your laptop** with the Pioneer robots, you must install a few packages on your laptop. Please follow these steps to install them:

```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install git-core cmake freeglut3-dev pkg-config build-essential libxmu-dev libxi-dev libusb-1.0-0-dev
```

Install this custom library
```
cd ~/src
git clone https://github.com/OpenKinect/libfreenect.git
cd libfreenect
mkdir build
cd build
cmake -L ..
make
sudo make install
sudo ldconfig /usr/local/lib64/
```

Inside your catkin workspace, clone and compile the freenect driver package
```
cd ~/catkin_ws/src
git clone https://github.com/ros-drivers/freenect_stack.git
cd ..
catkin build
source ~/catkin_ws/devel/setup.bash
```

# Using the Kinect Camera

Now, in order for you to run the node that publishes the images coming from the Kinect, you must first run this command on a terminal, after connecting the USB to your computer and the Kinect to the power outlet or the robots.
```
dmesg
```

One of the few last lines will contain this information, more or less like this (check the device number and serial number). In this case, the USB device number is 21.
```
[11151.635280] usb 1-2.2: new full-speed USB device number 21 using xhci_hcd
```

Now, launch the camera node using this command (replace the device_id by the number you got from the dmesg command):
```
roslaunch freenect_launch freenect.launch device_id:=21 depth_processing:=false
```

**NOTE:** If for some reason you can't still see the image from the camera in your computer, then try to replace the device_id by the serial number also shown in dmesg. Also, be careful and select the serial number associated with the camera and not the microphone of the kinect.