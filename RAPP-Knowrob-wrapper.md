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
# true if successful
bool success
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
# true if successful
bool success
``` 

##Is sub-super-class of

This service was created in order to investigate two classes’ semantic relations. Apart from the basic functionality, one can perform recursive search in the ontology and not just in the classes’ immediate higher or lower level connections.
Service URL: ```/rapp/rapp_knowrob_wrapper/is_subsuperclass_of```

Service type:
```bash
# Contains info about time and reference
Header header
# The parent class
string parent_class
# The child class
string child_class
# True if the query is recursive
bool recursive
---
# true if successful
# True if the semantic condition applies
bool result
# Possible error
string error
# true if successful
bool success
``` 

##Create instance

This service was created in order to create an instance related to a specific ontology class. One can also store a file and comments. This service is not public but it is employed from the RIC nodes. Ownership of the new instance is assigned to the provided user which is an instance of the class Person within the ontology. The assignment involves setting an ontology attribute. The username provided in the input is the username of the user in the MySQL database and not the name of the user’s instance in the ontology. The second is also stored within the MySQL database the service acquires it by querying the MySQL database (with the username as input) through the MySQL wrapper. In case no ontology instance name (alias) is defined a new one is created utilizing the Create ontology alias service described below and the Ontology and MySQL database are updated accordingly.
Service URL: ```/rapp/rapp_knowrob_wrapper/create_instance```

Service type:
```bash
# Contains info about time and reference
Header header
# The user to whom the instance belongs
string username
# The instance’s ontology class
string ontology_class
# A file url (if needed)
string file_url
# Comments (if needed)
string comments
---
# A unique id 
string instance_name
# Possible error
string error
# true if successful
bool success
``` 

##Create ontology alias

This service was created in order to create an alias for a user within the ontology. A user ontology alias is basically an instance of the class Person that exists within the ontology. The user’s ontology alias is stored within the MySQL database in the respective column of the table User. This service accepts the MySQL username of the user and performs a check by querying the MySQL database in order to identify if an ontology alias has already been defined. If that is the case it simply returns that ontology alias. If not, it creates the ontology alias instance within the ontology, stores this information in the MySQL database and finally it returns the newly created user ontology alias. In the case that a new ontology alias is created both the ontology and the MySQL need to be updated. The service ensures that either both are updated in tandem or in case one fails no modifications take place in the other. This is critical to preserving proper synchronization between the MySQL database and the ontology.
Service URL: ```/rapp/rapp_knowrob_wrapper/create_ontology_alias```

Service type:
```bash
# Contains info about time and reference
Header header
# The user to whom the instance belongs
string username
---
# A unique id 
string ontology_alias
# Possible error
string error
# true if successful
bool success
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