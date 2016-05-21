It is recommended to study on [Rapp-Testing-Tools](https://github.com/rapp-project/rapp-platform/wiki/RAPP-Testing-Tools) first.

Basic documentation on "**Developing Integration Tests**" can be found [here](https://github.com/rapp-project/rapp-platform/tree/master/rapp_testing_tools).

A more-in-depth information on how to write your first integration test is presented here.

The [template.py](https://github.com/rapp-project/rapp-platform/blob/master/rapp_testing_tools/scripts/default_tests/template.py) will be used as a reference.

Each integration test must have the following characteristics:

 - Each test is written as a seperate python source file (.py).
 - Each test is implemented as a RappInterfaceTest class.
 - The RappInterfaceTest class must define two member methods:
     - execute()
     - validate()
 - The [Python RAPP Platform API](https://github.com/rapp-project/rapp-api/tree/master/python) is used to call RAPP Platform Services.


So lets first create our RappInterfaceTest class which includes the aforementioned member methods.

```python
class RappInterfaceTest:
    """ Integration test class """
    def __init__(self):
        pass

    def execute(self):
        pass

    def validate(self):
        pass
```

From the Python RAPP Platform API import the required components. Instantiate a new `RappPlatformService` object and the Cloud Messages that will be used.


```python
from RappCloud import RappPlatformService
from RappCloud.CloudMsgs import (...)

class RappInterfaceTest:
    """ Integration test class """
    def __init__(self):
        self.svcClient = RappPlatformService()
        ...
```


Next we need to implement the validation function, `validate()`.

```python
  def validate(self, response):
    error = response.error
    if error != "":
      return [error, self.elapsed_time]

    # Validate Results
    if self.valid_results == response.serialize():
      return [True, self.elapsed_time]
    else:
      return ["Unexpected result : " + str(response.serialize()), self.elapsed_time]
```

Notice that the `validate()` function has a parameter named response. This is the response object returned from the Platform Service call.
It is critical to return validation results as presented above!!

```python
return [True, self.elapsed_time]
```

If the response was succesfully validated,

```python
return ["Unexpected result : " + str(response.serialize()), self.elapsed_time]
```

if the validation failed.


The [timeit](https://docs.python.org/2/library/timeit.html) python module is used to time the execution of the test.
**This will be deprecated in v0.7.0 release and execution time of each test will be calculated by the rapp-testing-core-engine.**

Implement the execution function.

The execution function must:

- Call the, **to-test**, RAPP Platform Web Service(s).
- Invoke the validation function.

```python
def execute(self):
    start_time = timeit.default_timer()
    msg = QrDetection(imageFilepath='PATH')
    response = self.svc.call(msg)
    end_time = timeit.default_timer()
    self.elapsed_time = end_time - start_time
    return self.validate(response)
```


You will notice that the above implementation of the `execute()` method calls the qr_detection Service!!

```python
msg = QrDetection(imageFilepath='PATH')
response = self.svc.call(msg)
```


