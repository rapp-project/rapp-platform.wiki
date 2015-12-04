Currently, there does not exist a tool to automate generation of web_services. Developers must be familiar with developing server-side applications using Nodejs and have a minor knowledge on developing Web-Services using the HOP Framework.

While developing RAPP Platform Web Services, you might want to read on [HOP/hopjs](https://github.com/manuel-serrano/hop).

If you are not familiar with server-side applications, you might also have to read on [Nodejs](https://nodejs.org/en/).


## Hop.js made simple - Overview

Hop.js is a multitier extension of JavaScript. It allows a single JavaScript program to describe the client-side and the server-side components of a Web application. Its runtime environment ensures a consistent execution of the application on the server and on the client.

HopScript is based on JavaScript and aims at ensuring compatibility with this language

- HopScript fully supports ECMAScript 5
- HopScript also support some ECMAScript 6 features:
    - arrow functions.
    - default function parameters.
    - rest arguments.
    - let and const bindings.
    - symbols.
    - template strings.
    - promises.
    - typed Arrays.
- HopScript supports most Nodejs APIs (see Section Nodejs)

Hop programs execute in the context of a builtin web server. They define services, which are super JavaScript functions that get automatically invoked when HTTP requests are received. Functions and services are almost syntactically similar but the latter are defined using the service keyword:

```javascript
service hello() {
  return "hello world";
}
```

To run this program put this code in the file hello.js and execute:

```shell
$ hop -p 8080 hello.js
```

Hop extends JavaScript with the geniune HTML. if we want to modify our service to make it return an HTML document, we can use:

```javascript
service hello() {
  return <html><div>hello world</div></html>;
}
```

Hop is multitier. That is client-side codes are also implemented in Hop. The ~{ mark switches from server-side context to client-side context:

```javascript
service hello() {
  return <html><div onclick=~{ alert( "world" ) }>hello</html>;
}
```

Hop client-side code and server-side can also be mixed using the ${ mark:

```javascript
service hello( { who: "foo" } ) {
  return <html><div onclick=~{ alert( "Hi " + ${who} + "!") }>hello</html>;
}
```

## Integration with the ROS Framework

In most cases a HOP Web Service must be able to "**Talk ROS**", meaning that a stable interface between the two, HOP Web Service and ROS, must exist.

For the RAPP Platform requirements, we use the lightweight, [RosBridgeJS](https://github.com/klpanagi/RosBridgeJS) module.
This module has been developed under the RAPP Project to provide to HOP Services developers, an **easy-to-use** intermediate transport interface layer for calling ROS-Services through their hopjs applications.
It integrates a websocket client that allows connections to [rosbridge-websocket-server](http://wiki.ros.org/rosbridge_server) and a service controller to call ROS-Service(s).

Initiate rosbridgejs:

```javascript
/***
 * Import the RosBridgeJS module.
 */
var Rosbridge = require( '<path_to_RosBridgeJs_sources>/RosBridgeJS.js' );

/***
 * Initiate connection to rosbridge_websocket_server.
 *
 * By default, it tries to connect to ws://localhost:9090.
 * This is the default URL the rosbridge-websocket-server listens to.
 */
var ros = new ROS({hostname: '', port: '', reconnect: true, onconnection:
  function(){
    // .
  }
});

```


Fill request parameters for the ROS-Service:

```javascript
      /***
       * Fill Ros Service request msg parameters here.
       *   var args = {param1: '', param2: ''};
       *
       */
      var args = {
        imageFilename: 'face_image_frame.png'
      };
```

Declare/Implement the callback functions:

```javascript

      /***
       * Declare the ROS-Service response callback here!!
       * This callback function will be passed into the rosbridge service
       * controller and will be called when a response from rosbridge
       * websocket server arrives.
       */
      function callback(data){
      	 console.log(data);
      }

      /***
       * Declare the onerror callback.
       * The onerror callack function will be called by the service
       * controller as soon as an error occures, on service request.
       *
       */
      function onerror(e){
        console.log(e);
      }

```

Call the ROS-Service (/rapp/rapp_face_detection/detect_faces):

```javascript

     var rosSrvName = '/rapp/rapp_face_detection/detect_faces';

      /***
       * Call ROS-Service.
       * Input arguments:
       *   - rosSrvName: The name of the ROS-Service to call</li>
       *   - args: ROS-Service request message arguments</li>
       *   - objLiteral: An object literal to declare the onsuccess and
       *        onerror callbacks.
       *      { success: <onsuccess_callback>,fail: <onerror_callback> }
       *
       */
      ros.callService(rosSrvName, args,
        {success: callback, fail: onerror});
```

## Use the provided by us, HOP Service Creation Templates:

To make development of HOP Web Services more attractive and understandable, we provide two template source files:

- [web_service.template.js](https://github.com/rapp-project/rapp-platform/tree/master/rapp_web_services/services/templates/web_service.template.js)
- [web_services_post_file.template.js](https://github.com/rapp-project/rapp-platform/blob/master/rapp_web_services/services/templates/web_service_post_file.template.js)

Using these templates as a reference while developing HOP Web Services for a ROS-Service, might save you alot of hours studying!
In most cases, you might have to change just a few lines of code!

For more information read [here](https://github.com/rapp-project/rapp-platform/tree/master/rapp_web_services/services/templates).

## Where to store HOP Service source files and how to register the service under the HOP Server.

HOP Service source files are stored under the **services/** directory, of the rapp_web_services package.

Any **.js** file, stored under this directory with a **.service.js** extension, is considered to be a HOP Web Service source file.

HOP Server is responsible for registering those services, on run-time, as workers, so you will never have to write code to register your HOP Web Service. Just store the source file under the aforementioned directory with a **.service.js** extension.
