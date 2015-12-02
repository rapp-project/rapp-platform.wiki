Currently, we support and maintain RAPP-API(s) for the following programming languages:

- Python
- JavaScript
- C++

Under the [rapp-api repository](https://github.com/rapp-project/rapp-api) you can find more information regarding implemented and tested Rapp-Platform Service calls.

As the integration tests are written in Python and uses the [Python-Rapp-APi](https://github.com/rapp-project/rapp-api/tree/master/python) it is a good practice to start on the python-rapp-api.

### Python Rapp-API Overview

The Python Rapp-API package can be found under the rapp-api/python/ directory, or [here](https://github.com/rapp-project/rapp-api/tree/master/python).

The package includes the following components:

- RappCloud.py: For each developed HOP Web Service this class includes a method that is used to call the relevant HOP Web Service.
- CloudInterface: Service controller that handles HOP Web Service calls. It is actually an implementation of an HTTP.Post service controller.
- Configuration files: Configuration files which includes information on:
    - Platform authentication credentials, [auth.cfg](https://github.com/rapp-project/rapp-api/blob/master/python/RappCloud/config/auth.cfg). The default user for authentication is the **rapp** user. Platform-side authentication is handled by the HOP Server!!
    - Platform address information, [platform.cfg](https://github.com/rapp-project/rapp-api/blob/master/python/RappCloud/config/platform.cfg). Here both the Platform ipv4-address and HOP Server listening port are declared.
    - Platform HOP Web Services information, [services.yaml](https://github.com/rapp-project/rapp-api/blob/master/python/RappCloud/config/services.yaml). Each developed HOP Web Service has its own entry into this file.

To extend the Python-Rapp-API with a new HOP Web Service call entry you have to:

- Implement the specific RappCloud class member function.
- Append the relevant HOP Web Service name into the **services.yaml** file.


### Implement a RappCloud class member function as a HOP Web Service API call.

Lets say we want to implement the face_detection API call. The face_detection HOP Web Service has one input parameter that is a file (image frame).

We implement a member function, named face_detection with one input parameter, named **file_uri**. This parameter is the system path to an image file we want to perform face_detection on.

```python
class RappCloud:
	...
	...

	def face_detection(self, fileUri):
		pass
```

As you can see the above code just declares the API method and does nothing.

HTTP .post requests can have the following fields:

 - payload: The payload declares simple {parameter, value} pairs (param1: value).
 - files: Used to transfer files over the Web, using multipart/form-data post requests.

So lets declare two variables into our code to describe the aforementioned fields.

```python
	def face_detection(self, fileUri):
		payload = {}
		files = {}
		
```

The face_detection HOP Web Service has one input parameter, named file_uri. We have to declare the **file_uri** field and append data into that field. Though keep in mind that the **file_uri** field holds the name of the trasfered, to the Platform HOP Web Service, file. To ensure that HOP Service incoming requests will never have conflicts on file_names because if this happens files on Platform will overwrite each other, we append a random identity as the file's name postfix ( **image1.png --> image1-akji12.png** ).
The RappCloud class holds an instance of the [Random String Generator](https://github.com/rapp-project/rapp-api/blob/master/python/RappCloud/RandStrGen/RandStrGen.py) class to perform these kind of operations.
To append a unique postfix to the file's name call the **__appendRandStr** member:

```python
	def face_detection(self, fileUri):
		fileName = self.__appendRandStr(fileUri)
		payload = {}
		files = {
			'file_uri': (fileName, open(fileUri, 'rb'))
		}
		
```

Notice that we leave the payload to be an empty field!!!

Finally we need call the CloudInterface service controller. RappCloud class holds an instance of the CloudInterface class.

```python
	def face_detection(self, fileUri):
		fileName = self.__appendRandStr(fileUri)
		payload = {}
		files = {
			'file_uri': (fileName, open(fileUri, 'rb'))
		}
		
		url = self.serviceUrl_['face_detection']

		returnData = CloudInterface.callService(url, payload, files, self.auth_)
		return returnData
		
```

Though one last step is required in order to make the above code execute correctly
We need to add the Face-Detection HOP Web Service name into the [services.yaml](https://github.com/rapp-project/rapp-api/blob/master/python/RappCloud/config/services.yaml) file.

```yaml

services:
  list:
    - face_detection

    ...
```

Make sure to check the Platform Authentication credentials ([auth.cfg](https://github.com/rapp-project/rapp-api/blob/master/python/RappCloud/config/auth.cfg)) and Platform Parameters ([platform.cfg](https://github.com/rapp-project/rapp-api/blob/master/python/RappCloud/config/platform.cfg)).

By default, Platform Parameters point to the locally installed RAPP-Platform. Read the **platfrom.cfg** file on how to change these parameters, if for example you installed the RAPP-Platform on a remote machine.