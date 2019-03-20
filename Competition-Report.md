# Purpose and Prerequisites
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

And to install the mapping tool run

```
sudo apt-get install ros-kinetic-gmapping
```


Lastly, you'll need to clone and this directory into a catkin workspace.
```
git clone https://github.com/cmput412/run_robot_parking
```

It's very useful to get familiar with smach, as this system uses it extensively. A tutorial can be found at: http://wiki.ros.org/smach/Tutorials

# Execution
## Mapping
Before you run the system, it's important to create a map of the where the robot will be operating. Detailed steps can be found in chapters 9 and 10 of Programming Robots with ROS. PDF at: http://marte.aslab.upm.es/redmine/files/dmsf/p_drone-testbed/170324115730_268_Quigley_-_Programming_Robots_with_ROS.pdf

## Nodes
First connect your computer to your turtlebot base. Two cameras are needed for this system: one depth-capable camera (similar to a kinect sensor) and a regular RGB usb camera. The the nodes to bring up in order are:

```
roscore
```
```
roslaunch turtlebot_bringup minimal.launch
```
```
roslaunch turtlebot_bringup 3dsensor.launch
```
then cd into the launch directory of this package
```
roslaunch usb.launch
```
```
roslaunch marker_track.launch
```
```
roslaunch acml_demo.launch
```

Finally, cd into the /src directory and execute
```
chmod u+x run_robot_parking_sm.py
./run_robot_parking_sm.py
```
## Course
The robot will now run, provided it's on an appropriate course. The robot is current programmed to run the following:

![Capture](https://user-images.githubusercontent.com/35321012/54699883-7d3c6b80-4af7-11e9-9f91-276e61b1e12d.PNG)


### Location 1
Here the robot will do a blob analysis to deter the number of pillars it sees and then give a number of beeps to indicate how many pillars there are.

### Location 2
Image of location 2:

![shape](https://user-images.githubusercontent.com/35321012/53614670-efc0c800-3b97-11e9-9c14-46391cd100b8.PNG)

The robot will once again count the number of objects it sees (in this case shapes) and give a corresponding number of beeps. However, it will also look for the green shape and remember which specific shape it is (circle, triangle, etc.) for later.

### Location 3 

There are three different sub-locations at location 3. Each has a red shape printed on a card, for example:

![shape2](https://user-images.githubusercontent.com/35321012/53614815-6b227980-3b98-11e9-8a09-4f95448e18bb.PNG)

If the shape matches the previous green shape, a beep is sounded. If not, the robot will continue it's search

### Location 4

Location 4 contains 8 different parking spots. This robot system will park at three of them: one denoted by an AR tag, one denoted by the shape seen in location 2 and one predetermined prior to run. The robot does a linear search for these three spots, and when they are found, a light signal is given: green for AR tag, orange for shape and red for the unmarked (predetermined spot). Once all three have been found, the robot exits and continues the course.

Example of AR tags:
![artags](https://user-images.githubusercontent.com/35321012/54700284-5468a600-4af8-11e9-82c2-c6a274554bf8.png)

More detail on the inner workings of our system below.

#Code and Concepts


