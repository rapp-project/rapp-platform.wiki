#Methodology

The RAPP Knowrob wrapper ROS node is needed to expose specific services to the other ROS nodes and RPSs (similarly to the MySQL wrapper concept). In our implementation, the pure KnowRob ontology was enhanced after the insertion of extra classes derived from the OpenAAL ontology, as well as others needed to implement the desired RApps. The services provided by the RAPP Knowrob wrapper are detailed below.

#ROS Services

##Subclasses of
This service was created in order to return the subclasses of a specific ontology class. Apart from the basic functionality, one can perform recursive search in the ontology and not just in the classes’ immediate lower level connections.

Service URL: ```/rapp/rapp_knowrob_wrapper/subclasses_of```

Service type:
```bash
# Contains info about time and reference
Header header
# The class whose subclasses we want
string ontology_class
# True if the query is recursive
bool recursive
---
# Container for the subclasses
string[] results
# Possible error
string error
``` 

##Superclasses of

This service was created in order to return the superclasses of a specific ontology class. Apart from the basic functionality, one can perform recursive search in the ontology and not just in the classes’ immediate higher level connections.
Service URL: ```/rapp/rapp_knowrob_wrapper/superclasses_of```

Service type:
```bash
# Contains info about time and reference
Header header
# The class whose superclasses we want
string ontology_class
# True if the query is recursive
bool recursive
---
# Container for the superclasses
string[] results
# Possible error
string error
``` 

##Subclasses of

Service URL: ```/rapp/rapp_knowrob_wrapper/subclasses_of```

Service type:
```bash

---

``` 


#Launchers

##Standard launcher

Launches the **face detection** node and can be launched using
```
roslaunch rapp_face_detection face_detection.launch
```