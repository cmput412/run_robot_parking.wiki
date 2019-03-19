#Purpose and Prerequisites
## Purpose
The purpose of this system is to follow a line on the ground while performing various computer vision tasks at designated spots along the course. These tasks include object counting, colour recognition and shape detection. Additionally, there is a "parking lot" at which the robot must park within three designated spots, denoted by an AR tag, a shape and a predetermined spot. This Robot system is an extension of an earlier system at https://github.com/cmput412/Run_Robot_Run

## Prerequisites
This project was built on Ubuntu 16.04 using ROS kinetic and python3. The appropriate links are below. 

https://www.ubuntu.com/download/alternative-downloads

http://wiki.ros.org/kinetic/Installation/Ubuntu

To install python3 if you done already have it, open a terminal window and type:
```
sudo apt-get update
```

```
sudo apt-get -y update
```

We'll also need pip for some other packages:
```
sudo apt-get install -y python3-pip
```

Additionally, a number of other packages where used. To install these use:
```
sudo apt-get install ros-kinetic-turtlebot
```

```
pip install scikit-image
```

```
sudo apt-get-install ros-kinetic-smach
```

```
pip3 install numpy
```

You'll also need OpenCV for computer vision libraries. Follow the instructions at the following link:
https://www.learnopencv.com/install-opencv3-on-ubuntu/

Additionally, our system makes use of AR tag tracking which can be installed with:

```
sudo apt-get install ros-kinetic-ar-track-alvar
```

And 

Lastly, you'll need to clone and this directory. 
```
git clone https://github.com/cmput412/Run_Robot_Run.git
```

It's very useful to get familiar with smach, as this system uses it extensively. A tutorial can be found at: http://wiki.ros.org/smach/Tutorials
