#Methodology

In our case we desire a flexible speech recognition module, capable of multi-language extension and good performance on limited or generalized language models. For this reason, Sphinx-4 was selected. Since we aim for speech detection services for RApps regardless of the actual robot at hand, we decided to install Sphinx-4 in the RAPP Cloud and provide services for uploading or streaming audio, as well as configuring the ASR towards language or vocabulary-specific decisions.

The RAPP Speech Detection using Sphinx component diagram is depicted in the figure.

[[images/sphinx_speech_component_diagram.png]]

#ROS Services

## Speech Recognition using Sphinx service
The Sphinx4 ROS node provides a ROS service, dedicated to perform speech recognition.

Service URL: ```/???```

Service type:
```bash
# The language we want ASR for
string language
# The limited vocabulary. If this is empty a general vocabulary is supposed
string[] words
# The language model in the form of grammar
string[] grammar
# The language model in the form of sentences
string[] sentences
# The audio file path
string path
# The audio file type
string audio_source
# The user requesting the ASR
String user
---
# The words recognized
string[] words
# Possible error
string error
``` 

#HOP services

##Speech recognition sphinx RPS

The speech_recognition_sphinx RPS is of type 3 since it contains a HOP service frontend, contacting a RAPP ROS node, which utilizes the Sphinx4 library. The speech_recognition_sphinx RPS can be invoked using the following URI: 

Service URL: ```http://rapp.ee.auth.gr:9001/hop/speech_recognition_sphinx```

###Input/Output
The speech_recognition_sphinx RPS has several input arguments, which are encoded in JSON format in an ASCII string representation.

The speech_detection_sphinx RPS returns the recognized words in JSON forma.

```
Input = {
  “language”: “gr, en”
  “words”: “[WORD_1, WORD_2 …]”
  “grammar”: “[WORD_1, WORD_2 …]”
  “sentences”: “[WORD_1, WORD_2 …]”
  “path”: “AUDIO_FILE_URI”
  “audio_source”: “nao_ogg, nao_wav_1_ch, nao_wav_4_ch, headset”
  “user”: “USERNAME”
}
```
```
Output = {
  “words”: “[WORD_1, WORD_2 …]
  “error”: “Possible error”
}
```
