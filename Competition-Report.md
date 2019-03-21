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

# Code and Concepts

## Overview
Click here to see the robot in action: https://www.youtube.com/watch?v=unVOzoaXyeM&feature=youtu.be

Our system is summarized by the following state diagram:
![state_machine](https://user-images.githubusercontent.com/35321012/54700447-a6113080-4af8-11e9-9155-47f4e46fd821.png)

Most of the states are fairly self explanatory (sleepstate, turn90, turn180 etc.) but a few warrant some explanation. The specific transitions between states are determined by a counter which is incremented each time a red line is encountered. Additionally, the long sequence of states (inital -> zero -> one ...) correspond to the traversal of the "parking lot" area. These correspond to he waypoint state, which will be explained later.  

## Line Follow
The most important part of the line follow state is the image callback, which computes a centroid of the white part of the image. The robot then follows this centroid with the help of a PID controller

Pseudo-code:
```
Function ImageCallBack():
    image = getHSVImage()
    redImage = image.maskOutRed()
    whiteImage = image.maskOutWhite()

    whiteMoments = computeMoments(whiteImage)
    redMoments = computeMoments(redImage)

    #If red moment[m00] (the centroid is too close)
    if redMoments[m00] is too close():
        LinearX.publishSpeed(0.3)
        self.Stop = True # now we would move to the stop state


    else if whiteMoments[m00] > 0 and self.Stop = False:
        PIDController (whiteMoment) # follow the line
```

PID Pseudocode:
```
previous_error = 0
integral = 0
loop:
  error = setpoint - measured_value
  integral = integral + error * dt
  derivative = (error - previous_error) / dt
  output = Kp * error + Ki * integral + Kd * derivative
  previous_error = error
  wait(dt)
  goto loop
```

## Scan Object
This states counts the number of objects present. The Most important part of this state is again the image call back, where the number of red and green objects is determined by first masking the relevant HSV values, then using `cv2.findContours()` to return the contours of each shape. Then we use  `measure.regionprops()` to find number of blobs

## Read Shape
This state determines what shape the robot robot is looking at. The general algorithm is to mask out the green values of the image, then use the following lines of code to find the contours:
```python
ret, thresh = cv2.threshold(mask, 127, 255, 0)
m2, cnts, hierarchy = cv2.findContours(thresh,cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
```
We then use our shape detector class to can the contours and return the shape (if any) it sees.

## Shape detector
Lastly, it's worth mentioning the helper class shape detector, we when given a contour, determines what shape it is through the openCV functions
```python
peri = cv2.arcLength(c, True)
approx = cv2.approxPolyDP(c, .04 * peri, True)
``` 

## Waypoint

The Waypoint state's responsibility is to go to the given waypoint and check for the three things that could be there (AR tag, shape or unmarked) and give the signal that one of these are found.

Pseudo code:
```
Waypoint(goal): # goal is name of goal and the coordinates
    if this is the first time function is called:
        localizeOnMap() 

    goToGoal(goal)
    if goal == predetermined:
        showGreenLight()
        return 'success' # go to the next Waypoint
   
    sleep(2) # to allow time for AR tag and Shape detector callbacks
    if shape is found:
        showRedLight()
        return 'success' # go to the next Waypoint

    else if AR_tag is found:
        showRedLight()
        return 'success' # go to the next Waypoint

    else if goal == 'exit': # last waypoint
         return 'Line' # return to line following

    else:
        return 'success' #go to next waypoint
```
The shape detector call back is exactly the same as described above. The AR tag call back is very straight forward. All it does is wait for an ar_pose_marker message, check if that message says a tag is found and if a tag is visible, flash the corresponding light. 

The last thing to note is that we use two cameras for our system. One is used exclusively for line following and is mounted such that it points down at the line. The other camera is an Asus Xtion Pro looking straight forward. This camera is the one responsible for ar tag tracking and shape detection. The mapping also needs a forward facing camera