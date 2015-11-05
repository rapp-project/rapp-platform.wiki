RAPP Testing Tools
-----------------------------

The RAPP Testing Tools have been developed in consideration of providing to **RAPP developers**, a system integration suite.
While developing independent RIC modules, Web Services, Platform Agents, Robot Agents, the rapp_testing_tools package provides a way to test the integration behavior of those, in a system-wide scope.

## General Information - Architecture

The RAPP Platform is composed of five major components with different levels of inter-connectivity;

- The RAPP Store.
- The RAPP Improvement Center (RIC).
- The Centralized DataBase.
- The Offline Learning Processes.
- The RAPP Execution Processes.
- The Platform Web Services.

[[images/rapp-platform-standalone.jpeg]]

The RAPP Improvement Center includes a number of general services that can be invoked from the client-side platform. Those are exposed to the web, each one through it’s relevant HOP Web Service. HOP Web Services acts as the interface layer between the client-side platform and the independent modules and/or services located under the RAPP Improvement Center.

The RAPP API has been developed in a way to provide high-level functionalities regarding calls to the RAPP Platform. Developers can use the RAPP API in order to invoke calls to the modules located under the RAPP Improvement Center.

The aforementioned communication workflow, from the client-side platform to RAPP Services can be severed into the following independent interface layers:

- Client-side Platform -> HOP Server.
- HOP Server -> HOP Web Services.
- HOP Web Services -> Rosbridge WebSocket Server.
- Rosbridge WebSocket Server -> RAPP Services (ROS Services).

A response to the client, from a RAPP Services, then follows the exact opposite workflow:

- RAPP Service -> Rosbridge WebSocket Server.
- Rosbridge WebSocket Server -> HOP Web Services.
- HOP Web Services -> HOP Server.
- HOP Server -> Response to client.

[[images/srv-rosnodes.png]]

In order to test the functionality of the aforementioned independent layers and furthermore the integration of the different layers, the **RAPP testing framework/suite** has been developed. The RAPP testing framework is written in Python and it integrates the RAPP API in order to perform calls to the RAPP Services.

A test, written using the RAPP testing framework, is composed of (atleast) the following ingredients:

- The source code that describes the test (Python).
- (**Optional**) Data files used as a part of the test, if any are used. Data files can be, for example, image data files that will be transmitted to the RAPP Platform  in order to perform image processing algorithms on those.

The implementation of a test defines two stages;

- The test execution. 
- The validation of the returned results. 

The developer of the test is responsible to define this set of valid results.

The RAPP Testing framework uses the developed **test-engine** in order to load and execute a formed test.

[[images/rapp-testing-tools-dia.png]]

By using the RAPP testing framework, several tests have been developed in order to report on functionality of the aforementioned RAPP modules and/or interface layers.
At least one test, for each module located under the RAPP Improvement Center, has been developed.
By executing specific, developed, test scripts, we can test the integration between the independent components, which constitute the RAPP system. Those are developed in a way to also test the functionality of the interface layers between a client-side process and the RAPP Services.


## Executing developed tests

The **rapp_run_test.py** script in used to execute developed tests. Some useful arguments can be passed at execution time:

- -i $test_name: Define test to run (use python test file full name).
- -n $num_executions: Define the number of executions of given tests,
- -t $ Run the test threaded which means that multible invocations can be done. simultaneous.

Currently, a sever of integration tests have been developed. Those are located under the rapp_testing_tools package and into the [default_tests](https://github.com/rapp-project/rapp-platform/tree/master/rapp_testing_tools/scripts/default_tests) directory.

There are two ways of executing developed tests:
- Execute directly.
- Execute using the ROS framework.

#### Using the python executable directly 

The below example executes the qr_detection_test_1, five times in sequential
mode.

```shell
./rapp_run_test.py -i qr_detection_test_1.py -n 5
```

#### Using ROS framework

The below example executes all tests, once.

```shell
rosrun rapp_testing_tools rapp_run_test.py
```

## Developing RAPP integration tests using the RAPP-Testing-Tools

For further reading, on how to write and execute your own integration tests, using the rapp_testin_tools framework, please have a look at the technical documentation of the **rapp_testing_tools** package. [link](https://github.com/rapp-project/rapp-platform/tree/master/rapp_testing_tools)