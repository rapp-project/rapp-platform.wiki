In this example, a very detailed guide will be presented that will cover the basics of creating an example RAPP Platform service. By the end of the tutorial you should be able to call the service itself and obtain meaningful results. What you will learn:


* How to create a ROS service in the RAPP Platform that can either stand alone or even depend to other RAPP Platform services.
* How to write functional tests for the ROS service and how to execute them.
* How to create a HOP service for the ROS service that you created. The HOP service will be exposed on the network and will allow you to call the service over an http web request.
* How to write a final integration test that tests the whole procedure and how to call it

##  Section 1: Creating a ROS RAPP Platform example service
In this section we will cover how to create a basic ROS RAPP Platform service.

### Creating the service's srv file
When creating a ROS service, the first thing to decide is what the service will accept as input, and what it will return as output. These must be declared in a special file, called the service's srv file. RAPP Platform conveniently places all ROS service srv files, as well as ROS service message files in the rapp-platform/rapp_platform_ros_communications/ package. Let us assume that the service we should to create takes as input two integer number, adds them together and returns the result. To make it even spicier we will add to that to also take as input a username, so it can return some user specific information by calling another ROS service and finally also return a unix timestamp of the time the service was called.

We will navigate to the rapp-platform/rapp_platform_ros_communications/srv folder, and create a new dir there named ExampleServices. In this directory then we will create a file named tutorialExampleServiceSrv.srv. Now open this file, and put the following code within, that will declare the inputs and outputs of the service:

    # Contains info about time and reference
    Header header
    # General string for simple queries
    string instance_name
    string[] attribute_names
    string[] attribute_values
    ---
    # The results of the query
    string[] trace
    string[] confirmation
    bool success 
    string error

