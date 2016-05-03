to do......


In this example, a very detailed guide will be presented that will cover the basics of creating an example RAPP Platform service. It is addressed to the novice user and as such, experienced users may find it too detailed or need to skip over some sections. By the end of the tutorial you should be able to call the service itself and obtain meaningful results. What you will learn:


* How to create a ROS service in the RAPP Platform that can either stand alone or even depend on other RAPP Platform services (meaning it will directly call other ROS services).
* How to write functional tests for the ROS service and how to execute them.
* How to create a HOP service for the ROS service that you created. The HOP service will be exposed on the network and will allow you to call the service over an http web request.
* How to write a final integration test that tests the whole procedure and how to call it

##  Section 1: Creating a ROS RAPP Platform example service
In this section we will cover how to create a basic ROS RAPP Platform service.

### Creating the service's srv file
When creating a ROS service, the first thing to decide is what the service will accept as input, and what it will return as output. These must be declared in a special file, called the service's srv file. RAPP Platform conveniently places all ROS service srv files, as well as ROS service message files in the rapp-platform/rapp_platform_ros_communications/ package. Let us assume that the service we should to create takes as input two integer number, adds them together and returns the result. To make it even spicier we will add to that to also take as input a username, so it can return some user specific information by calling another ROS service (more on that later) and finally also return a unix timestamp of the time the service was called.

We will navigate to the rapp-platform/rapp_platform_ros_communications/srv folder, and create a new dir there named ExampleServices. In this directory then we will create a file named tutorialExampleServiceSrv.srv. Now open this file, and put the following code within, that will declare the inputs and outputs of the service:

    # Contains info about time and reference
    Header header
    # General string for simple queries
    string username
    int32 a
    int32 b
    ---
    # The results of the query
    string userOntologyAlias
    int32 additionResult
    int32 timestamp
    bool success 
    string error

The success and error variables are used to identify whether the application executed successfully and if any error was encountered. Great, now save the file and lets move on to declaring it in the package. 

Open the rapp-platform/rapp_platform_ros_communications/CMakeLists.txt file and add the following line within the add_service_files() block, ExampleServices/tutorialExampleServiceSrv.srv. This line will declare the srv file we created and stage it to be compiled.

Now we need to recompile the package. Please navigate to the root RAPP Platform directory, /rapp-platform and invoke the command catkin_make --pkg rapp_platform_ros_communications, this will recompile only the specific package. In case you encounter problems, please delete the folders build and devel within the /rapp_platform directory and run catkin_make, this will recompile the whole project.

##  Section 2: Creating a new ROS node and launching the ROS service
Now we need to create a new ROS node. To do so, please navigate within the rapp-platform/ folder and create a new folder named rapp_example_service. Navigate within that folder and create the 
declare main, declare callbacks, etcetc

create launcher file, add to rapp platform launchers


Code of the service follows.

    #!/usr/bin/env python
    #Copyright 2015 RAPP
    

    import rospy
    import time

    from rapp_platform_ros_communications.srv import (
      tutorialExampleServiceSrv,
      tutorialExampleServiceSrvRequest,
      tutorialExampleServiceSrvResponse
    )

    class ExampleService:

        def exampleServiceFunction(self,req):
            try:
                res = tutorialExampleServiceSrvResponse()    
                res.additionResult=req.a+req.b
                res.timestamp=int(time.time())
                res.userOntologyAlias=self.getUserOntologyAlias(req.username)                 
                res.success=True
            except IOError:
                print "Error: can\'t find login file or read data"
                res.success=False
                res.trace.append("Error: can\'t find login file or read data")
            return res


        def getUserOntologyAlias(self, username):
            serv_topic = rospy.get_param('rapp_knowrob_wrapper_create_ontology_alias')      
            knowrob_service = rospy.ServiceProxy(serv_topic, createOntologyAliasSrv)
            createOntologyAliasReq = createOntologyAliasSrvRequest()
            createOntologyAliasReq.username=username
            createOntologyAliasResponse = knowrob_service(createOntologyAliasReq)
            if(createOntologyAliasResponse.success!=True):
                return "None"      
            return createOntologyAliasResponse.ontology_alias


continue






