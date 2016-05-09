RAPP Web Services are implemented on top of the [hop.js](http://hop.inria.fr/home/index.html) framework.
>   Hop.js is a multitier extension of JavaScript. It allows a single JavaScript program to describe the client-side and the server-side components of a Web application.
    Its runtime environment ensures a consistent execution of the application on the server and on the client.
    Hop programs execute in the context of a builtin web server. They define services, which are super JavaScript functions that get automatically invoked when HTTP requests are received.

A framework has been developed, build ontop of hop.js, for easily implementing Web Services for the RAPP Platform. Zero knowledge of hop.js is required.
Additionally, Web Services are fully parametrized through single configuration files:

- services.json
- workers.json

If you are not familiar with server-side applications, you might also have to read on [Nodejs](https://nodejs.org/en/).


## RAPP Web Services framework

For easily implementing and launching Web Services for the RAPP Platform, the RAPP Web Services framework has been developed. It consists of a [WebService](https://github.com/rapp-project/rapp-platform/tree/master/rapp_web_services/src/webService) implementation. build ontop of hop.js and an engine that allows to assign specific Web Services to Worker threads (Web Workers).


### Web Service implementation

Web Services are implemented in a single function implementation:

```js
function svcImpl(req, resp, ros){
 // Web service implementation here.
}
```

This is the onrequest callback function to feed to the engine and will be called as soon as a request arrives.

> The **req** (request) and **res** (response) objects are passed so you can access the request properties and craft and return responses. Additionally a **ros** object is passed that allows connections to ROS thought the rosbridge-websocket transport layer.


### Web Service configuration and registration.

Web Services are fully parametrized through the [services.json](https://github.com/rapp-project/rapp-platform/blob/master/rapp_web_services/config/services/services.json) file. This file includes Web Services to be launched (along with the Web Service parameters),
that was previously declared in the [workers.json](https://github.com/rapp-project/rapp-platform/blob/master/rapp_web_services/config/services/workers.json) file.

Below is the face_detection entry:

```js
"face_detection": {
  "launch": true,
  "anonymous": false,
  "name": "face_detection",
  "url_name": "face_detection",
  "namespace": "",
  "ros_connection": true,
  "timeout": 45000
}
```

Where:

- launch (Boolean): If true this Web Service will be launched.
- anonymous (Boolean): If true, this service will be anonymous, which means that it will be assigned a random url path.
- name (String): The service name.
- urlname (String): The service urlname. Service name can be different from the urlname.
- namespace (String): Namespace for the urlname to append as a prefix to the service url name. For example, a service with **urlname="faca_detection"** and **namespace="computervision"** will be translated to **/computervision/face_detection**
- timeout (String): Request timeout value.
- ros_connection (Boolean): If true, a ros object that allowes for calls to the ROS Services will be passed to the onrequest callback function.


### Run a Web Service within an existing Web Worker

Web services run within server-side workers (Web Workers). A worker can include more than one web service. We consider server-side workers to be forked processes, thus allowing concurrent execution.

To run a Web Service within a Web Worker, just specify the service name in the **services** field of the worker in the [worker.json](https://github.com/rapp-project/rapp-platform/blob/master/rapp_web_services/config/services/workers.json) file.

For example, the **weather_report** worker holds the **weather_report_current** and **weather_report_forecast** Web Services:

```js
"weather_report": {
  "launch": true,
  "path": "workers/weather_report/worker.js",
  "services": [
    "weather_report_forecast",
    "weather_report_current"
  ]
}
```


### Where to store Web Service implementation source file(s) and how to launch it.

Source files are stored under the [services](https://github.com/rapp-project/rapp-platform/tree/master/rapp_web_services/services) directory, of the [rapp_web_services](https://github.com/rapp-project/rapp-platform/tree/master/rapp_web_services) package.

Web Services are automatically loaded from single .js files, as node.js modules. Make sure you export the Web Service implementation function:

```js
function svcImpl(req, resp, ros){
 // Web service implementation here.
}

...

module.exports = svcImpl;

```



## Further study

You can check on already implemented Web Services [here](https://github.com/rapp-project/rapp-platform/tree/master/rapp_web_services/services).

The RAPP WebService code API is documented [here]().

Documentation of the RAPP Web Services package can be found [here](https://github.com/rapp-project/rapp-platform/tree/master/rapp_web_services).
