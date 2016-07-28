As previously stated [here](https://github.com/rapp-project/rapp-platform/wiki/How-to-write-the-API-for-a-HOP-service%3F) we provide and maintain API(s) for the following programming languages:

 - Python
 - JavaScript
 - C++

For simplicity, we will describe the procedure of calling a HOP Web Service using the **python rapp-platform-api**.

We assume that you have previously read on [How-to-write-the-API-for-a-HOP-Service](https://github.com/rapp-project/rapp-platform/wiki/How-to-write-the-API-for-a-HOP-service%3F) and implemented the respective Cloud Message class.

Usage of the Python implementation of the rapp-platform-api is also described [here](https://github.com/rapp-project/rapp-api/tree/master/python#calling-rapp-platform-services---api-usage)


You can also use [curl](https://curl.haxx.se/) cli to make calls to the RAPP Platform Web Services. An example of calling the `ontology_subclasses_of` web service, using `curl-cli` is presented below:


```bash
curl -X POST -d 'json={"ontology_class":"Oven", "recursive": true}' -H "Accept-Token:rapp_token" localhost:9001/hop/ontology_subclasses_of
```

```http
POST /hop/ontology_subclasses_of HTTP/1.1
Host: localhost:9001
User-Agent: curl/7.49.1
Accept: */*
Accept-Token:rapp_token
Content-Length: 49
Content-Type: application/x-www-form-urlencoded

json={"ontology_class":"Oven", "recursive": true}

HTTP/1.1 200 Ok

Content-Length: 211
Connection: keep-alive
Content-type: application/json; charset=UTF-8
Server: Hop

{"results":["http://knowrob.org/kb/knowrob.owl#Oven","http://knowrob.org/kb/knowrob.owl#MicrowaveOven","http://knowrob.org/kb/knowrob.owl#RegularOven","http://knowrob.org/kb/knowrob.owl#ToasterOven"],"error":""}
```

