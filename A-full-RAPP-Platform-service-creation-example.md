In this example, a very detailed guide will be presented that will cover the basics of creating an example RAPP Platform service. By the end of the tutorial you should be able to call the service itself and obtain meaningful results. What you will learn:


* How to create a ROS service in the RAPP Platform that can either stand alone or even depend to other RAPP Platform services.
* How to write functional tests for the ROS service and how to execute them.
* How to create a HOP service for the ROS service that you created. The HOP service will be exposed on the network and will allow you to call the service over an http web request.
* How to write a final integration test that tests the whole procedure and how to call it

##  Section 1: Creating a ROS RAPP Platform example service
In this section we will cover how to create a basic ROS RAPP Platform service.

### Creating the service's srv file
When creating a ROS service, the first thing to decide is what the service will accept as input, and what it will return as output. These must be declared in a special file, called the service's srv file.