Testing tools used for RAPP Platform integration tests.

The RAPP Testing Tools have been developed in consideration of providing to **RAPP developers**, a system integration suite.
While developing independent RIC modules, Web Services, Platform Agents, Robot Agents, the rapp_testing_tools package provides a way to test the functionality, system-wide.

All tests use the RappCloud python module,[python-rapp-api](https://github.com/rapp-project/rapp-api/tree/master/python), to communicate with RAPP Platform AI modules.

A test, written using the RAPP testing tools, is composed of, at-least, the following ingredients:

- The source code that describes the test (Python).
- (**Optional**) Data files used as a part of the test, if any are used. Data files can be, for example, image data files that will be transmitted to the RAPP Platform  in order to perform image processing algorithms on those.

The implementation of a test defines two stages;

- The test execution. 
- The validation of the returned results. 

> The developer, of the integration tests, is responsible to declare this set of valid results.


[[images/rapp-testing-tools-dia.png]]

Using the RAPP testing framework, several tests have been developed in order to report on functionality of the aforementioned RAPP modules and/or interface layers.
At least one test, for each module located under the RAPP Improvement Center, has been developed.
By executing specific, developed, test scripts, we can test the integration between the independent components, which constitute the RAPP system. Those are developed in a way to also test the functionality of the interface layers between a client-side process and the RAPP Services.


## Executing developed tests


The rapp_run_test.py script is used in order to execute developed tests.

##### Execution time arguments:
- [ **-i** ] : Give as input, the test name, to execute.

```shell
$ ./rapp_run_test_.py -i face_detection_test_1.py
```

- [ **-n** ] : Give number of execution of test(s).

```shell
$ ./rapp_run_test.py -i face_detection_test_1.py -n 10
```

- [ **-t** ] : Run the test in threaded mode which means that multible invocations can be done, simultaneous. Each test execution is handled by a standalone thread.

```shell
$ ./rapp_run_test.py -i face_detection_test_1.py -n 10 -t
```


-  [ **-c** ] :  Test classes can be used to execute a spesific family of tests. Using test classes all tests, under this class, will be executed. In most cases a test class is named after the relevant RAPP Platform ROS-Package; [ **face-detection, qr-detection, speech-detection, speech-detection-sphinx4, speech-detection-google, ontology, cognitive, tts** ]

```shell
$ ./rapp_run_test.py -i -c face-detection
```
 

**Note:**
If no test_name is provided as argument, all tests located under tests paths
are executed!!

There are two ways of executing developed tests:
- Execute directly.
- Execute under the ROS framework.

### Using the python executable, directly.

The below example executes the qr_detection_test_1, five times in sequential
mode.

```shell
$ ./rapp_run_test.py -i qr_detection_test_1.py -n 5
```

### Using ROS framework

The below example executes all tests, once.

```shell
$ rosrun rapp_testing_tools rapp_run_test.py
```


## Developing Tests

A template.py is located under the [default_tests](https://github.com/rapp-project/rapp-platform/tree/master/rapp_testing_tools/scripts/default_tests) directory of the rapp_testing_tools package.

```shell
$ <path_to_rapp_testing_tools_package>/scripts/default_tests
```

There are two ways of executing developed tests:
- Execute directly.
- Execute using the ROS framework.

#### Using the python executable directly 

The below example executes the qr_detection_test_1, five times in sequential
mode.

```shell
$ ./rapp_run_test.py -i qr_detection_test_1.py -n 5
```

#### Using ROS framework

The below example executes all tests, once.

```shell
$ rosrun rapp_testing_tools rapp_run_test.py
```

## Developing RAPP integration tests using the RAPP-Testing-Tools

For **for-in-depth** information (how to write and execute your own integration tests, using the rapp_testin_tools framework), please have a look at the technical documentation of the **rapp_testing_tools** package, [here](https://github.com/rapp-project/rapp-platform/tree/master/rapp_testing_tools).