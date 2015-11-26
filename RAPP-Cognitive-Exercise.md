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
# The test’s questions
string[] questions
# The list of answers for each test
string[] answers
# The correct answers for each test
string[] correct_answers
# Possible error
string error
``` 

