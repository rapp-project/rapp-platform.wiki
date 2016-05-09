In the current tutorial we will showcase the way to create a more complex application which utilizes external (out of RAPP) packages. This application will be create as a ROS node, in order to take advantage of other ROS packages.

In this application we will track an object using the NAO front camera and the [OpenTLD](https://github.com/pandora-auth-ros-pkg/open_tld) algorithm, as well as [its wrapper](https://github.com/pandora-auth-ros-pkg/pandora_tld) used in the [PANDORA robotics team](http://pandora.ee.auth.gr/).

Thus for this tutorial we will need:
- A real NAO robot
- the NaoQi Python libraries
- the rapp-robots-api GitHub repository
- the OpenTLD GitHub repository
- the PANDORA OpenTLD wrapper
- ROS Indigo installed

##Preparation

####Setup the NaoQi Python libraries

Check [here](https://github.com/rapp-project/rapp-platform/wiki/Create-a-remote-robotic-application-for-NAO-in-Python-(novice)#naoqi-python-libraries-setup) for details.

###Setup the RAPP Robots Python API

Check [here](https://github.com/rapp-project/rapp-platform/wiki/Create-a-remote-robotic-application-for-NAO-in-Python-(novice)#rapp-robots-api-libraries-setup) for details.

####Install ROS Indigo

The installation procedure can be found [here](http://wiki.ros.org/indigo/Installation/Ubuntu) for the Ubuntu 14.04 distribution.

####Setup OpenTLD and PANDORA TLD ROS packages

Initially, a ```catkin_repository``` must be created and the ROS packages cloned in it:

```bash
# Create the proper folders
mkdir -p ~/rapp_nao/rapps && cd ~/rapp_nao/rapps
mkdir -p rapp_catkin_ws/src && cd rapp_catkin_ws/src
# Initialize the Catkin workspace
catkin_init_workspace
# Clone the OpenTLD and PANDORA TLD packages
git clone https://github.com/pandora-auth-ros-pkg/pandora_tld.git
git clone https://github.com/pandora-auth-ros-pkg/open_tld.git
# Build the packages
cd ~/rapp_nao/rapps/rapp_catkin_ws && catkin_make -j1
# Export the proper environmental variables
echo 'source ~/rapp_nao/rapps/rapp_catkin_ws/devel/setup.bash --extend' >> ~/.bashrc
source ~/.bashrc
```

##Creating the application

Initially a ROS package must be created that will facilitate the code. The package will have ```rospy``` as dependency and will be named ```tld_tracker_nao```:

```bash
cd ~/rapp_nao/rapps/rapp_catkin_ws/src
catkin_create_pkg tld_tracker_nao rospy geometry_msgs sensor_msgs std_msgs
mkdir -p tld_tracker_nao/scripts
touch tld_tracker_nao/scripts/tracker.py
chmod +x tld_tracker_nao/scripts/tracker.py
```

The contents of ```tracker.py``` follow:

```python
#!/usr/bin/env python

# Import the RAPP Robot API
from rapp_robot_api import RappRobot
```