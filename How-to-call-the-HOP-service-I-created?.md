As previously stated [here](https://github.com/rapp-project/rapp-platform/wiki/How-to-write-the-API-for-a-HOP-service%3F) we support API(s) for:

 - Python
 - JavaScript
 - C++

For simplicity, we will describe the procedure of calling a HOP Web Service using Python API calls.

We assume that you have previously read on [How-to-write-the-API-for-a-HOP-Service] and implemented the relevant API call for the HOP Web Service.

Calling a HOP Web Service is pretry much simple.

Import the Python RAPP-API module into your code and invoke the relevant API function.

```python
from RappCloud import RappCloud

rappCloud = RappCloud()

rappCloud.ontology_subclasses_of('Oven')
```

The above sample presents a call to the ontology_subclasses_of HOP Web Service.