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

