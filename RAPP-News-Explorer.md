Rapp News Explorer allows users to search for news articles employing various news search engine APIs. The user can specify the desired news search engine, topics (i.e. sports, economy, headlines, etc.), desired keywords, language/region (can be specified employing [RAPP Geolocator](https://github.com/rapp-project/rapp-platform/wiki/RAPP-Geolocator)), etc. The node returns a list of related articles.

# ROS Services

## Fetch News

Service URL: `/rapp/rapp_news_explorer/fetch_news`

Service Type:

NewsExplorerSrv.srv
```
# Request
# The news search engine
string newsEngine
# Desired keywords
string[] keywords
# Reject list of previously read articles, in order to avoid duplicates
string[] excludeTitles
# Language/Region
string regionEdition
# Main topics, i.e. sports, politics etc
string topic
# Number of news stories
int8 storyNum

---
# Response
string error           # Error description

# List of news articles
rapp_platform_ros_communications/NewsStoryMsg[] stories
```

NewsStoryMsg.msg
```
# Article title
string title
# Article brief content
string content
# Article publisher
string publisher
# Article publication date
string publishedDate
# Article original url
string url
```

# Launchers

## Standard launcher
Launches the rapp_news_explorer node and can be invoked by executing:

`roslaunch rapp_news_explorer news_explorer.launch`