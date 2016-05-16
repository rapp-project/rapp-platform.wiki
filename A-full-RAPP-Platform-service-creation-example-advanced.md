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
In this section we will cover how to create a basic ROS RAPP Platform service.

### Create the service srv file
When creating a ROS service, the first thing to decide is what the service will accept as input, and what it will return as output. These must be declared in a special file, called the service's srv file. RAPP Platform conveniently places all ROS service srv files, as well as ROS service message files in the 

    rapp-platform/rapp_platform_ros_communications/ package

Let us assume that the service we should to create takes as input two integer number, adds them together and returns the result. It also takes as input a string containing the username of a user and it returns a string containing the ontology alias of the user, by making a call to the appropriate ROS RAPP Platform service.

We will navigate to the 

    rapp-platform/rapp_platform_ros_communications/srv folder

and create a new dir there named ExampleServices. In this directory then we will create a file named
    
    tutorialExampleServiceSrv.srv

Now open this file, and put the following code within, that will declare the inputs and outputs of the service:
    
    Header header    
    int32 a
    int32 b
    string username
    ---       
    string userOntologyAlias
    int32 additionResult


Great, now save the file and lets move on to declaring it in the package. 

Open the 

    rapp-platform/rapp_platform_ros_communications/CMakeLists.txt

file and add the following line within the add_service_files() block, 

    ExampleServices/tutorialExampleServiceSrv.srv

This line will declare the srv file we created and stage it to be compiled.

Now we need to recompile the package. Please navigate to the root RAPP Platform directory, 

    /rapp-platform 

and invoke the command

    catkin_make --pkg rapp_platform_ros_communications

this will recompile only the specific package. In case you encounter problems, please delete the folders build and devel within the 

    /rapp_platform directory

and 

    run catkin_make

this will recompile the whole project.

### Create a new ROS node and launch the ROS service
In order to create a new ROS node, navigate within the rapp-platform and execute the command

    catkin_create_pkg rapp_example_service std_msgs rospy rapp_platform_ros_communications

This command creates a new package named rapp_example_service and adds the its dependencies upon the std_msgs, rospy and rapp_platform_ros_communications packages. You can now navigate within the newly created 

    rapp-platform/rapp_example_service

folder and create a folder named cfg. Within it create a file named 

    rapp_example_service_params.yaml

Open the file and type the following within:

    rapp_example_service_topic: /rapp/rapp_example_service/add_two_integers

Within this file, any parameter can be declared. What we declared was the name of the service. Now please navigate back into the 

    rapp-platform/rapp_example_service

folder, and create a folder named launch. Within it create a file named 

    rapp_example_service.launch.

Open the file and type the following within:

    <launch>
      <node name="rapp_example_service_node" pkg="rapp_example_service" type="rapp_example_service_main.py" output="screen" />
      <rosparam file="$(find rapp_example_service)/cfg/rapp_example_service_params.yaml" 
    command="load" />
    </launch>
    
This file declares the launcher of the service. As we want the service to launch automatically when we launch the RAPP Platform services, we need to declare it in the RAPP Platform launcher file, located at 

    rapp-platform/rapp_platform_launchers/launch/rapp_platform_launch.launch

Open the file and add the following line between
<launch> and </launch>

    <include file="$(find rapp_example_service)/launch/rapp_example_service.launch" />
    
Now, navigate into the 

    rapp-platform/rapp_example_service/src

folder where we will create our source code files according to the coding standards of the RAPP project.
The first file we will create is named 

    rapp_example_service_main.py

where only the main function will be declared. The code follows below.

    #!/usr/bin/env python

    import rospy
    from rapp_example_service import ExampleService
     
    if __name__ == "__main__":
        rospy.init_node('ExampleService')
        ExampleServicesNode = ExampleService()
        rospy.spin()
  
We have declared the main function of the ROS node and launched the ROS node with the rospy.spin() command.
Now we will create the file

    rapp_example_service.py

The code follows below.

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
            self.serv_topic = rospy.get_param("rapp_example_service_topic")
            if(not self.serv_topic):
              rospy.logerror("rapp_example_service_topic")
            self.serv=rospy.Service(self.serv_topic, tutorialExampleServiceSrv, self.tutorialExampleServiceDataHandler)
    
        def tutorialExampleServiceDataHandler(self,req):
            res = tutorialExampleServiceSrvResponse()
            it = AddTwoIntegers()
            res=it.addTwoIntegersFunction(req)
            return res   

In this file, we initially declare python dependencies, one of them is the AddTwoIntegers class which we will define in a new file next. As you can see, we have imported the srv message files that we declared in the rapp_platform_ros_communications package. We also imported the name of the service from the .yaml file located in the cfg folder by the rospy.get_param() command. The return message of the service is handled by the DataHandler function we created, named tutorialExampleServiceDataHandler.

The last file we need to create is the 

    add_two_integers.py file

 The code follows below.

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

In this file, initially we define the imports again and following we define the AddTwoIntegers class and within it a simple function named addTwoIntegersFunction that accepts the service requirements as input and returns the service response. We initially construct the response named res, and we assign to the addition value the addition of the parameters a and b. The function getUserOntologyAlias defined, is tasked with calling an existing RAPP Platform service, the 'rapp_knowrob_wrapper_create_ontology_alias'. This service will create an ontology alias for a user in case it does not already exist, or simply return the existing one if it already exists. The argument to call the service is the user's username. In this way, by calling this existing RAPP Platform service, we obtain the userOntologyAlias of a user given his username, and we assign it to the appropriate service response variable.

In order to test that our ROS service works, we navigate back to our workspace, the 

    rapp-platform-catkin-ws/

folder and we invoke the 

    catkin_make 

command. Next, we will launch our service using the RAPP Platform launcher which launches all the RAPP Platform services, along with the new one we created as we added it to the launch list above. Invoke the following command:

    roslaunch rapp_platform_launchers rapp_platform_launch.launch

With the RAPP Platform launched, use a different terminal and type

    rosservice call /rapp/rapp_example_service/add_two_integers

and immediately press tab twice in order to auto complete the service requirements. Please assign values on the parameters a and b and in the username put 'rapp' and hit enter. Voila! You can see the result in the additionResult parameter and you can see the username of the user rapp in the userOntologyAlias parameter. In case you use a different username which does not exist, the field will return blank, ''.

### Create a ROS test for the ROS service


##  Section 2: Create the HOP web service

##  Section 3: Update the RAPP Platform API