In this example, a basic guide will be presented that will cover the basics of creating an example RAPP Platform service. We assume that you have successfully installed the RAPP Platform and run the tests, if not please see our installation guide located at

https://github.com/rapp-project/rapp-platform/wiki/How-can-I-set-up-the-RAPP-Platform-in-my-PC%3F

It is addressed to the novice user and as such, experienced users may find it too detailed or need to skip over some sections. This tutorial assumes some basic ROS knowledge. Users not familiar with ROS are advised to first complete relevant ROS tutorials that can be found at

http://wiki.ros.org/ROS/Tutorials

By the end of the tutorial you should be able to call the service itself and obtain meaningful results. What you will learn:


* How to create a ROS service in the RAPP Platform and how to incorporate its launcher in the RAPP Platform launchers in order for the service to start along with the other services of the RAPP Platform
* How to call another ROS service within your service
* How to create a ROS test for your service
* How to create a HOP service for the ROS service that you created. The HOP service will be exposed on the network and will allow you to call the service over an http web request.


##  Section 1: Creating a ROS RAPP Platform example service
In this section we will cover how to create a basic ROS RAPP Platform service. Let us assume that the service we should to create takes as input two integer number, adds them together and returns the result. It also takes as input a string containing the username of a user and it returns a string containing the ontology alias of the user, by making a call to the appropriate ROS RAPP Platform service.

### Create a ROS Node
In order to create a new ROS node, navigate within the rapp-platform directory and create a new package:

    cd ~/rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/
    catkin_create_pkg rapp_example_service std_msgs rospy rapp_platform_ros_communications

This command creates a new package named rapp_example_service and adds the its dependencies upon the std_msgs, rospy and rapp_platform_ros_communications packages. You can now navigate within the newly created package, and create a directory named cfg:

    cd ~/rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/rapp_example_service/
    mkdir cfg
    cd cfg
    touch rapp_example_service_params.yaml
    echo 'rapp_example_service_topic: /rapp/rapp_example_service/add_two_integers' >> rapp_example_service_params.yaml


We declared was the name of the service within the .yaml file. Now we will navigate back into the rapp_example_service package and create the launch dir.

    cd ~/rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/rapp_example_service
    mkdir launch
    cd launch
    touch rapp_example_service.launch

The content of ```rapp_example_service.launch``` follows:

    <launch>
      <node name="rapp_example_service_node" pkg="rapp_example_service" type="rapp_example_service_main.py" output="screen" />
      <rosparam file="$(find rapp_example_service)/cfg/rapp_example_service_params.yaml" 
    command="load" />
    </launch>
 
This file declares the launcher of the service.

Now, we will create the source code files according to the coding standards of the RAPP project.

    cd ~/rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/rapp_example_service/src
    touch rapp_example_service_main.py

The content of ```rapp_example_service_main.py``` follows

    #!/usr/bin/env python

    import rospy
    from rapp_example_service import ExampleService
     
    if __name__ == "__main__":
        rospy.init_node('ExampleService')
        ExampleServicesNode = ExampleService()
        rospy.spin()
  
We have declared the main function of the ROS node and launched the ROS node with the rospy.spin() command.
Now we will create the ```rapp_example_service.py``` below:


    cd ~/rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/rapp_example_service/src
    touch rapp_example_service.py

The content of ```rapp_example_service.py``` follows:

    #!/usr/bin/env python
        
    import rospy
    from add_two_integers import AddTwoIntegers
    from rapp_platform_ros_communications.srv import (
        tutorialExampleServiceSrv,
        tutorialExampleServiceSrvRequest,
        tutorialExampleServiceSrvResponse
    )
    
    class ExampleService:
    
    def __init__(self): 
        self.serv_topic = rospy.get_param('rapp_knowrob_wrapper_create_ontology_alias')
        if(not self.serv_topic):
          rospy.logerror("rapp_knowrob_wrapper_create_ontology_alias param not found")
        rospy.wait_for_service(self.serv_topic)
      
        self.serv_topic = rospy.get_param("rapp_example_service_topic")
        if(not self.serv_topic):
          rospy.logerror("rapp_example_service_topic")
        self.serv=rospy.Service(self.serv_topic, tutorialExampleServiceSrv, self.tutorialExampleServiceDataHandler)

    def tutorialExampleServiceDataHandler(self,req):
        res = tutorialExampleServiceSrvResponse()
        it = AddTwoIntegers()
        res=it.addTwoIntegersFunction(req)
        return res   

In this file, we initially declare python dependencies, one of them is the AddTwoIntegers class which we will define in a new file next. As you can see, we have imported an srv message files that needs to be created and declared in the rapp_platform_ros_communications package. We will cover this shortly. We also imported the name of the service from the .yaml file located in the cfg folder by the rospy.get_param() command. The return message of the service is handled by the DataHandler function we created, named tutorialExampleServiceDataHandler.

The last file we need to create is the ```add_two_integers.py```.

    cd ~/rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/rapp_example_service/src
    touch add_two_integers.py

The content of ```add_two_integers.py``` follows:

    #!/usr/bin/env python
    
    import rospy
    from rapp_platform_ros_communications.srv import (
        tutorialExampleServiceSrv,
        tutorialExampleServiceSrvRequest,
        tutorialExampleServiceSrvResponse,
        createOntologyAliasSrv,
        createOntologyAliasSrvRequest,
        createOntologyAliasSrvResponse
    )
    
    class AddTwoIntegers:
    
        def addTwoIntegersFunction(self,req):
            res = tutorialExampleServiceSrvResponse()
            res.additionResult=req.a+req.b
            res.userOntologyAlias=self.getUserOntologyAlias(req.username)
            return res

        def getUserOntologyAlias(self,username):
            serv_topic = rospy.get_param('rapp_knowrob_wrapper_create_ontology_alias')      
            knowrob_service = rospy.ServiceProxy(serv_topic, createOntologyAliasSrv)
            createOntologyAliasReq = createOntologyAliasSrvRequest()
            createOntologyAliasReq.username=username
            createOntologyAliasResponse = knowrob_service(createOntologyAliasReq)
            return createOntologyAliasResponse.ontology_alias

In this file, initially we define the imports again and following we define the AddTwoIntegers class and within it a simple function named addTwoIntegersFunction that accepts the service requirements as input and returns the service response. We initially construct the response named res, and we assign to the addition value the addition of the parameters a and b. The function getUserOntologyAlias defined, is tasked with calling an existing RAPP Platform service, the ```rapp_knowrob_wrapper_create_ontology_alias```. This service will create an ontology alias for a user in case it does not already exist, or simply return the existing one if it already exists. The argument to call the service is the user's username. In this way, by calling this existing RAPP Platform service, we obtain the userOntologyAlias of a user given his username, and we assign it to the appropriate service response variable.


### Create the service srv file
The srv file defines what the service will accept as input and what it will return as output. These must be declared in a special file, called the service's srv file. RAPP Platform conveniently places all ROS service srv files, as well as ROS service message files in the

    /rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/rapp_platform_ros_communications/

package. Let us assume that the service we should to create takes as input two integer number, adds them together and returns the result. First we need to create the .srv file declaring the inputs and outputs of the service as shown:

    cd /rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/rapp_platform_ros_communications/srv
    mkdir ExampleServices
    cd ExampleServices
    touch tutorialExampleServiceSrv.srv

The content of ```tutorialExampleServiceSrv.srv``` follows:
    
    Header header    
    int32 a
    int32 b
    string username
    ---       
    string userOntologyAlias
    int32 additionResult


Toe declare the .srv file in the package, open the ```/rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/rapp_platform_ros_communications/rapp_platform_ros_communications/CMakeLists.txt``` file and add the following line within the ```add_service_files()``` block,

    ExampleServices/tutorialExampleServiceSrv.srv

The whole file now should look like this:

    cmake_minimum_required(VERSION 2.8.3)
    project(rapp_platform_ros_communications)
    set(ROS_BUILD_TYPE Release)
    
    find_package(catkin REQUIRED COMPONENTS
      message_generation
      message_runtime
      std_msgs
      geometry_msgs
      nav_msgs
    )
    
    ################################################
    ## Declare ROS messages, services and actions ##
    ################################################
    
    ## Generate messages in the 'msg' folder
    add_message_files(
      FILES
      StringArrayMsg.msg
      CognitiveExercisePerformanceRecordsMsg.msg
      MailMsg.msg
      NewsStoryMsg.msg
      WeatherForecastMsg.msg
      ArrayCognitiveExercisePerformanceRecordsMsg.msg
      CognitiveExercisesMsg.msg
    )
    
    ## Generate services in the 'srv' folder
    add_service_files(
      FILES
    
      /ExampleServices/tutorialExampleServiceSrv.srv
      
      /CognitiveExercise/testSelectorSrv.srv
      /CognitiveExercise/recordUserCognitiveTestPerformanceSrv.srv
      /CognitiveExercise/cognitiveTestCreatorSrv.srv
      /CognitiveExercise/userScoresForAllCategoriesSrv.srv
      /CognitiveExercise/userScoreHistoryForAllCategoriesSrv.srv
      /CognitiveExercise/returnTestsOfTypeSubtypeDifficultySrv.srv
    
      /HumanDetection/HumanDetectionRosSrv.srv
    
      /CaffeWrapper/imageClassificationSrv.srv
      /CaffeWrapper/ontologyClassBridgeSrv.srv
      /CaffeWrapper/registerImageToOntologySrv.srv
    
      /DbWrapper/checkIfUserExistsSrv.srv
      /DbWrapper/getUserOntologyAliasSrv.srv
      /DbWrapper/getUserLanguageSrv.srv
      /DbWrapper/registerUserOntologyAliasSrv.srv
      /DbWrapper/getUserPasswordSrv.srv
      /DbWrapper/getUsernameAssociatedWithApplicationTokenSrv.srv
      /DbWrapper/createNewPlatformUserSrv.srv
      /DbWrapper/createNewApplicationTokenSrv.srv
      /DbWrapper/checkActiveApplicationTokenSrv.srv
      /DbWrapper/checkActiveRobotSessionSrv.srv
      /DbWrapper/addStoreTokenToDeviceSrv.srv
      /DbWrapper/validateUserRoleSrv.srv
      /DbWrapper/validateExistingPlatformDeviceTokenSrv.srv
      /DbWrapper/removePlatformUserSrv.srv
      /DbWrapper/createNewCloudAgentServiceSrv.srv
      /DbWrapper/createNewCloudAgentSrv.srv
      /DbWrapper/getCloudAgentServiceTypeAndHostPortSrv.srv
    
      /OntologyWrapper/createInstanceSrv.srv
      /OntologyWrapper/ontologySubSuperClassesOfSrv.srv
      /OntologyWrapper/ontologyIsSubSuperClassOfSrv.srv
      /OntologyWrapper/ontologyLoadDumpSrv.srv
      /OntologyWrapper/ontologyInstancesOfSrv.srv
      /OntologyWrapper/assertRetractAttributeSrv.srv
      /OntologyWrapper/returnUserInstancesOfClassSrv.srv
      /OntologyWrapper/createOntologyAliasSrv.srv
      /OntologyWrapper/userPerformanceCognitveTestsSrv.srv
      /OntologyWrapper/createCognitiveExerciseTestSrv.srv
      /OntologyWrapper/cognitiveTestsOfTypeSrv.srv
      /OntologyWrapper/recordUserPerformanceCognitiveTestsSrv.srv
      /OntologyWrapper/clearUserPerformanceCognitveTestsSrv.srv
      /OntologyWrapper/registerImageObjectToOntologySrv.srv
      /OntologyWrapper/retractUserOntologyAliasSrv.srv
    
      /FaceDetection/FaceDetectionRosSrv.srv
    
      /NewsExplorer/NewsExplorerSrv.srv
      /Geolocator/GeolocatorSrv.srv
    
      /WeatherReporter/WeatherReporterCurrentSrv.srv
      /WeatherReporter/WeatherReporterForecastSrv.srv
    
      /QrDetection/QrDetectionRosSrv.srv
    
      /Email/SendEmailSrv.srv
      /Email/ReceiveEmailSrv.srv
    
      /SpeechDetectionGoogleWrapper/SpeechToTextSrv.srv
    
      /SpeechDetectionSphinx4Wrapper/SpeechRecognitionSphinx4Srv.srv
      /SpeechDetectionSphinx4Wrapper/SpeechRecognitionSphinx4ConfigureSrv.srv
      /SpeechDetectionSphinx4Wrapper/SpeechRecognitionSphinx4TotalSrv.srv
    
      /AudioProcessing/AudioProcessingDenoiseSrv.srv
      /AudioProcessing/AudioProcessingSetNoiseProfileSrv.srv
      /AudioProcessing/AudioProcessingDetectSilenceSrv.srv
      /AudioProcessing/AudioProcessingTransformAudioSrv.srv
    
      /TextToSpeechEspeak/TextToSpeechSrv.srv
    
      /HazardDetection/LightCheckRosSrv.srv
      /HazardDetection/DoorCheckRosSrv.srv
    
      /PathPlanning/PathPlanningRosSrv.srv
      /Costmap2d/Costmap2dRosSrv.srv
      /PathPlanning/MapServer/MapServerGetMapRosSrv.srv
      /PathPlanning/MapServer/MapServerUploadMapRosSrv.srv
    
      /ApplicationAuthentication/UserTokenAuthenticationSrv.srv
      /ApplicationAuthentication/UserLoginSrv.srv
      /ApplicationAuthentication/AddNewUserFromStoreSrv.srv
      /ApplicationAuthentication/AddNewUserFromPlatformSrv.srv
    )
    
    ## Generate added messages and services with any dependencies listed here
    generate_messages(
      DEPENDENCIES
      std_msgs  # Or other packages containing msgs
      geometry_msgs
      nav_msgs
    )
    
    ###################################
    ## catkin specific configuration ##
    ###################################
    ## The catkin_package macro generates cmake config files for your package
    ## Declare things to be passed to dependent projects
    ## INCLUDE_DIRS: uncomment this if you package contains header files
    ## LIBRARIES: libraries you create in this project that dependent projects also need
    ## CATKIN_DEPENDS: catkin_packages dependent projects also need
    ## DEPENDS: system dependencies of this project that dependent projects also need
    catkin_package(
    #  INCLUDE_DIRS include
    #  LIBRARIES rapp_platform_ros_communications
    #  CATKIN_DEPENDS other_catkin_pkg
      CATKIN_DEPENDS
        message_generation
        message_runtime
        std_msgs
        geometry_msgs
    )

This line will declare the srv file we created and stage it to be compiled.

Now we need to recompile the package. We will navigate to the root RAPP Platform catkin workspace directory and compile the code as shown below:

    cd ~/rapp_platform/rapp-platform-catkin-ws/
    catkin_make --pkg rapp_platform_ros_communications

this will recompile only the specific package. Sometimes it is preferable to recompile the whole project, in that case please delete the folders build and devel and compile the whole project, as shown below:

    cd ~/rapp_platform/rapp-platform-catkin-ws/
    rm -rf ./build ./devel
    catkin_make


### Launch and manually test the service
In order to test that our ROS service works:

    cd ~/rapp_platform/rapp-platform-catkin-ws/
    roslaunch rapp_example_service rapp_example_service.launch

With our service launched, use a different terminal and type:

    rosservice call /rapp/rapp_example_service/add_two_integers

and immediately press tab twice in order to auto complete the service requirements. Please assign values on the parameters a and b and in the username put 'rapp' and hit enter. Voila! You can see the result in the additionResult parameter and you can see the username of the user rapp in the userOntologyAlias parameter. In case you use a different username which does not exist, the field will return blank, ''.

### Create a ROS test for the service
Now we will create a ROS test that will perform a test to ensure our service is working correctly.
The first thing to do is edit the ```CMakeLists.txt``` of the rapp_example_service package, to incorporate the testing dependencies. The file located at, 
```/home/thanos/rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/rapp_example_service/CMakeLists.txt```
must now contain the following content"

cmake_minimum_required(VERSION 2.8.3)
project(rapp_example_service)

## Find catkin macros and libraries
## if COMPONENTS list like find_package(catkin REQUIRED COMPONENTS xyz)
## is used, also find other catkin packages
find_package(catkin REQUIRED COMPONENTS
  rapp_platform_ros_communications
  rospy
  std_msgs
  rostest
)

## System dependencies are found with CMake's conventions
# find_package(Boost REQUIRED COMPONENTS system)


## Uncomment this if the package has a setup.py. This macro ensures
## modules and global scripts declared therein get installed
## See http://ros.org/doc/api/catkin/html/user_guide/setup_dot_py.html
# catkin_python_setup()

################################################
## Declare ROS messages, services and actions ##
################################################

## To declare and build messages, services or actions from within this
## package, follow these steps:
## * Let MSG_DEP_SET be the set of packages whose message types you use in
##   your messages/services/actions (e.g. std_msgs, actionlib_msgs, ...).
## * In the file package.xml:
##   * add a build_depend tag for "message_generation"
##   * add a build_depend and a run_depend tag for each package in MSG_DEP_SET
##   * If MSG_DEP_SET isn't empty the following dependency has been pulled in
##     but can be declared for certainty nonetheless:
##     * add a run_depend tag for "message_runtime"
## * In this file (CMakeLists.txt):
##   * add "message_generation" and every package in MSG_DEP_SET to
##     find_package(catkin REQUIRED COMPONENTS ...)
##   * add "message_runtime" and every package in MSG_DEP_SET to
##     catkin_package(CATKIN_DEPENDS ...)
##   * uncomment the add_*_files sections below as needed
##     and list every .msg/.srv/.action file to be processed
##   * uncomment the generate_messages entry below
##   * add every package in MSG_DEP_SET to generate_messages(DEPENDENCIES ...)

## Generate messages in the 'msg' folder
# add_message_files(
#   FILES
#   Message1.msg
#   Message2.msg
# )

## Generate services in the 'srv' folder
# add_service_files(
#   FILES
#   Service1.srv
#   Service2.srv
# )

## Generate actions in the 'action' folder
# add_action_files(
#   FILES
#   Action1.action
#   Action2.action
# )

## Generate added messages and services with any dependencies listed here
# generate_messages(
#   DEPENDENCIES
#   std_msgs
# )

################################################
## Declare ROS dynamic reconfigure parameters ##
################################################

## To declare and build dynamic reconfigure parameters within this
## package, follow these steps:
## * In the file package.xml:
##   * add a build_depend and a run_depend tag for "dynamic_reconfigure"
## * In this file (CMakeLists.txt):
##   * add "dynamic_reconfigure" to
##     find_package(catkin REQUIRED COMPONENTS ...)
##   * uncomment the "generate_dynamic_reconfigure_options" section below
##     and list every .cfg file to be processed

## Generate dynamic reconfigure parameters in the 'cfg' folder
# generate_dynamic_reconfigure_options(
#   cfg/DynReconf1.cfg
#   cfg/DynReconf2.cfg
# )

###################################
## catkin specific configuration ##
###################################
## The catkin_package macro generates cmake config files for your package
## Declare things to be passed to dependent projects
## INCLUDE_DIRS: uncomment this if you package contains header files
## LIBRARIES: libraries you create in this project that dependent projects also need
## CATKIN_DEPENDS: catkin_packages dependent projects also need
## DEPENDS: system dependencies of this project that dependent projects also need
catkin_package(
  CATKIN_DEPENDS
    rospy
    std_msgs
    rostest
    rapp_platform_ros_communications
  INCLUDE_DIRS
)

###########
## Build ##
###########

## Specify additional locations of header files
## Your package locations should be listed before other locations
# include_directories(include)
include_directories(
  ${catkin_INCLUDE_DIRS}
)

## Declare a C++ library
# add_library(rapp_example_service
#   src/${PROJECT_NAME}/rapp_example_service.cpp
# )

## Add cmake target dependencies of the library
## as an example, code may need to be generated before libraries
## either from message generation or dynamic reconfigure
# add_dependencies(rapp_example_service ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})

## Declare a C++ executable
# add_executable(rapp_example_service_node src/rapp_example_service_node.cpp)

## Add cmake target dependencies of the executable
## same as for the library above
# add_dependencies(rapp_example_service_node ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})

## Specify libraries to link a library or executable target against
# target_link_libraries(rapp_example_service_node
#   ${catkin_LIBRARIES}
# )

#############
## Install ##
#############

# all install targets should use catkin DESTINATION variables
# See http://ros.org/doc/api/catkin/html/adv_user_guide/variables.html

## Mark executable scripts (Python etc.) for installation
## in contrast to setup.py, you can choose the destination
# install(PROGRAMS
#   scripts/my_python_script
#   DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
# )

## Mark executables and/or libraries for installation
# install(TARGETS rapp_example_service rapp_example_service_node
#   ARCHIVE DESTINATION ${CATKIN_PACKAGE_LIB_DESTINATION}
#   LIBRARY DESTINATION ${CATKIN_PACKAGE_LIB_DESTINATION}
#   RUNTIME DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
# )

## Mark cpp header files for installation
# install(DIRECTORY include/${PROJECT_NAME}/
#   DESTINATION ${CATKIN_PACKAGE_INCLUDE_DESTINATION}
#   FILES_MATCHING PATTERN "*.h"
#   PATTERN ".svn" EXCLUDE
# )

## Mark other files for installation (e.g. launch and bag files, etc.)
# install(FILES
#   # myfile1
#   # myfile2
#   DESTINATION ${CATKIN_PACKAGE_SHARE_DESTINATION}
# )

###########
## Build ##
###########
if (CATKIN_ENABLE_TESTING)
  #catkin_add_nosetests(tests/cognitive_exercise_system_services_functional_tests.py)
  add_rostest(tests/example_service_tests.launch)
endif()

As you can see we have added rostest in the dependencies and enabled testing. Similarly, the file located at
```/home/thanos/rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/rapp_example_service/package.xml```
must be updated in order to contain the following:

<?xml version="1.0"?>
<package>
  <name>rapp_example_service</name>
  <version>0.0.0</version>
  <description>The rapp_example_service package</description>

  <!-- One maintainer tag required, multiple allowed, one person per tag --> 
  <!-- Example:  -->
  <!-- <maintainer email="jane.doe@example.com">Jane Doe</maintainer> -->
  <maintainer email="thanos@todo.todo">thanos</maintainer>


  <!-- One license tag required, multiple allowed, one license per tag -->
  <!-- Commonly used license strings: -->
  <!--   BSD, MIT, Boost Software License, GPLv2, GPLv3, LGPLv2.1, LGPLv3 -->
  <license>TODO</license>


  <!-- Url tags are optional, but mutiple are allowed, one per tag -->
  <!-- Optional attribute type can be: website, bugtracker, or repository -->
  <!-- Example: -->
  <!-- <url type="website">http://wiki.ros.org/rapp_example_service</url> -->


  <!-- Author tags are optional, mutiple are allowed, one per tag -->
  <!-- Authors do not have to be maintianers, but could be -->
  <!-- Example: -->
  <!-- <author email="jane.doe@example.com">Jane Doe</author> -->


  <!-- The *_depend tags are used to specify dependencies -->
  <!-- Dependencies can be catkin packages or system dependencies -->
  <!-- Examples: -->
  <!-- Use build_depend for packages you need at compile time: -->
  <!--   <build_depend>message_generation</build_depend> -->
  <!-- Use buildtool_depend for build tool packages: -->
  <!--   <buildtool_depend>catkin</buildtool_depend> -->
  <!-- Use run_depend for packages you need at runtime: -->
  <!--   <run_depend>message_runtime</run_depend> -->
  <!-- Use test_depend for packages you need only for testing: -->
  <!--   <test_depend>gtest</test_depend> -->
  <buildtool_depend>catkin</buildtool_depend>
  <build_depend>rapp_platform_ros_communications</build_depend>
  <build_depend>rospy</build_depend>
  <build_depend>std_msgs</build_depend>
  <run_depend>rapp_platform_ros_communications</run_depend>
  <run_depend>rospy</run_depend>
  <run_depend>std_msgs</run_depend>
  <run_depend>rostest</run_depend>
  <build_depend>rostest</build_depend>


  <!-- The export tag contains other, unspecified, tags -->
  <export>
    <!-- Other tools can request additional information be placed here -->

  </export>
</package>

We have added the rostest run and build dependencies. Now we can proceed to creating the test source files. Navigate into the package folder and create the necessary files:

    cd /rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/rapp_example_service
    mkdir tests
    touch example_service_tests.launch
    touch example_service_tests.py

The content of the ```example_service_tests.launch``` file is:

<launch> 
      <include file="$(find rapp_mysql_wrapper)/launch/mysql_wrapper.launch" />
      <include file="$(find rapp_knowrob_wrapper)/launch/knowrob_wrapper.launch" />
      <include file="$(find rapp_example_service)/launch/rapp_example_service.launch" />
      <test time-limit="100" test-name="rapp_example_service_tests" pkg="rapp_example_service" type="example_service_tests.py"/> 
     </launch> 
     
The launch file declares the other ROS node dependencies and the source file of tests to run.
The content of the ```example_service_tests.py``` file is:

    #!/usr/bin/env python
    
    #Copyright 2015 RAPP
    
    #Licensed under the Apache License, Version 2.0 (the "License");
    #you may not use this file except in compliance with the License.
    #You may obtain a copy of the License at
    
        #http://www.apache.org/licenses/LICENSE-2.0
    
    #Unless required by applicable law or agreed to in writing, software
    #distributed under the License is distributed on an "AS IS" BASIS,
    #WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    #See the License for the specific language governing permissions and
    #limitations under the License.
    
    
    PKG='rapp_example_service'
    
    import sys
    import unittest
    import rospy
    import roslib
    
    from rapp_platform_ros_communications.srv import (
        tutorialExampleServiceSrv,
        tutorialExampleServiceSrvRequest,
        tutorialExampleServiceSrvResponse,
      )
    
    
    class ExampleServiceTests(unittest.TestCase):
    
        def test_example_service_basic(self):
            ros_service = rospy.get_param(\
                    "rapp_example_service_topic")
            rospy.wait_for_service(ros_service)
            
            test_service = rospy.ServiceProxy(\
                    ros_service, tutorialExampleServiceSrv)
    
            req = tutorialExampleServiceSrvRequest()
            req.a=10
            req.b=25       
            req.username="rapp"
            response = test_service(req)
            self.assertEqual(response.userOntologyAlias, "Person_DpphmPqg") 
            self.assertEqual(response.additionResult, 35)        
            
    ## The main function. Initializes the Cognitive Exercise System functional tests
    if __name__ == '__main__':
        import rosunit
        rosunit.unitrun(PKG, 'ExampleServiceTests', ExampleServiceTests)

We have created a python unit test, where the input is checked against the expected output in order to validate the results and consequently that the service is working correctly. The last thing to do now is to perform the test. Please first recompile the project:

    cd /rapp_platform/rapp-platform-catkin-ws/
    rm -rf ./build ./devel
    catkin_make

And now, in order to launch the test run the command:

    cd /rapp_platform/rapp-platform-catkin-ws/
    catkin_make run_tests_rapp_example_service

The result should be that 1 test executed successfully.    

##  Section 2: Create the HOP web service

##  Section 3: Update the RAPP Platform API