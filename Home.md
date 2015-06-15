Welcome to the rapp-platform wiki!

Deployment comments:
* For sphinx4 deployment clone this repo: ```https://github.com/skerit/cmusphinx``` and install ```cmucltk``` and ```sphinxbase``` or ```multisphinx```
* If sphinx-4 crashes and reports ```broken pipe``` you haven't build the Sphinx-4 Java class. Don't forget to alter the path in ```rapp-platform/rapp_speech_detection_sphinx4/src/buildJava.sh```