# Installing the Kinect Camera

In order to use the Microsoft Kinect with the Pioneer robots, you must install a few packages on your laptop. Please follow these steps to install them:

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

Now, in order for you to run the node that publishes the images coming from the Kinect, you must first run this command on a terminal, after connecting the USB to your computer and the Kinect to the power outlet or the robots.
```
dmesg
```