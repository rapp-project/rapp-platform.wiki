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
 - The Python RAPP-API is imported into our code in order to invoke Platform. Web Service requests.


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

Next we need to include the Python RAPP-API module and create an in instance of the RappCloud class which will allow us to invoke Platform Web Service calls.

```python
from RappCloud import RappCloud

class RappInterfaceTest:
    """ Integration test class """
    def __init__(self):
        self.rappCloud = RappCloud()
        pass

```

Load any files required for integration test on initialization of the RappInterfaceTest instance and declare the validation values.

```python
  def __init__(self):
    self.rappCloud = RappCloud()

    # Set the file path
    self.file_uri = 'PATH_TO_LOADED_FILE'
    # Set the valid results.
    self.valid_results = {}
```

Next we need to implement the validation function, **validate(self)**.

```python
  def validate(self, response):
    error = response['error']
    if error != "":
      return [error, self.elapsed_time]

    return_data = response['qr_centers']
    # Check if the returned data are equal to the expected
    if self.valid_results == return_data:
      return [True, self.elapsed_time]
    else:
      return ["Unexpected result : " + str(return_data), self.elapsed_time]
```

Notice that the validate() function has a parameter named response. This is the response object returned from the Platform Service call.
It is critical to return validation results as presented above!!

```python
return [True, self.elapsed_time]
```

If the response was succesfully validated,

```python
return ["Unexpected result : " + str(return_data), self.elapsed_time]
```

if the validation failed.


The [timeit](https://docs.python.org/2/library/timeit.html) python module is used to time the execution of the test.
**This will be raplaced in v0.6.0 release and execution time of each test will be calculated by the rapp-testing-core-engine.**

Implement the execution function. The execution function is called by the test-core-engine to execute implemented test.
The execution function must:

- Call the, **to-test**, Platform Web Service through the Python RAPP-API call.
- Invoke the validation function.

```python
def execute(self):
    start_time = timeit.default_timer()
    # Call the Python RappCloud service
    response = self.rappCloud.qr_detection(self.file_uri)
    end_time = timeit.default_timer()
    self.elapsed_time = end_time - start_time
    return self.validate(response)
```


You will notice that the above implementation of the execute() method calls the qr_detection Service!!

```python
response = self.rappCloud.qr_detection(self.file_uri)
```


