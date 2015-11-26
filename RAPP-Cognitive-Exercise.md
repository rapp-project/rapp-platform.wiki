#Methodology

The RAPP Cognitive exercise system aims to provide the Robot users a means of performing basic cognitive exercises. The cognitive tests supported belong to three distinct categories, a) Arithmetic, b) Reasoning/Recall, c) Awareness. A number of subcategories exist within each category. Tests have been implemented for all subcategories in different variations and difficulty settings. The NAO robot is used in order to dictate the test questions to the user and record the answers. A user performance history is being kept in the ontology that aids in keeping track of the user’s cognitive test performance and in adjusting the difficulty of the tests he is presented with. Based on past performance the test difficulty adapts to the user’s specific needs in each test category separately in order to accurately reflect the user’s individual cognitive strengths and weaknesses. To preserve the user’s interest different tests are selected for each category using a least recently used model. To further enhance variation, even tests of the same subcategory exist in different variations. The RAPP Cognitive exercise system component diagram is depicted below.

insert image 


#ROS Services

##Test Selector
This service was created in order to select the appropriate test for a user given its type. The service will load the user’s past performance from the ontology, determine the appropriate difficulty setting for the specific user and return the least recently used test of its type. In case no test type is provided then the least recently used test type category will be selected.

Service URL: ```/rapp/rapp_cognitive_exercise/cognitive_exercise_chooser```

Service type:
```bash
# Contains info about time and reference
Header header
# The username of the user
string username
# The test type requested
String testType
---
# The test’s name
string test
#The test’s type
string testeType
#The test’s sub type
string testSubType
The test’s language
string language
# The test’s questions
string[] questions
# The list of answers for each test
string[][] answers
# The correct answers for each test
string[] correct_answers
# Possible error
string error
``` 

##Record User Performance
This service was created in order to record the performance, meaning the score, of a user after completing a cognitive exercise test. The name of the test, its type and the user’s score are provided as input arguments. Within the service, a Unix timestamp is automatically generated. The timestamp reflects the time at which the test was performed. The service returns the name of the test performance entry that was created in the ontology.

Service URL: ```/rapp/rapp_cognitive_exercise/record_user_cognitive_test_performance```

Service type:
```bash
# Contains info about time and reference
Header header
# The username of the user
string username
# The type of the test
string testType
# The test which was performed
string test
# The score the user achieved on the test
String score
---
# Container for the subclasses
String user_cognitive_test_performance_entry
# Possible error
string error
``` 

##Cognitive Test creator
This service was created in order to create a cognitive test in the special xml format required and register it to the ontology. It accepts as an input a specially formatted text file containing all the information required for the test including its type, subtype, difficulty, questions, answers etc. The service formats the above information in an xml file and registers the test along with some vital information like it’s type and difficulty setting to the ontology. The service returns a bool variable that is true if xml creation and ontology registration were successful. Any possible error is contained in the error string variable also returned.

Service URL: ```/rapp/rapp_cognitive_exercise/cognitive_test_creator```

Service type:
```bash
# Contains info about time and reference
Header header
# The text file containing the test information
string inputFile
---
# True if test creation and registration to the ontology was successfull
bool success
# Possible error
string error
``` 
