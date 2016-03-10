# ROS Services

## Human2D detection 
Service URL: ```/rapp/rapp_human_detection/detect_humans```

Service type:
```bash
#Contains info about time and reference
Header header
#The image's filename to perform human detection
string imageFilename
---
#Container for detected face positions
geometry_msgs/PointStamped[] humans_up_left
geometry_msgs/PointStamped[] humans_down_right
string error
``` 

# Launchers

## Standard launcher

Launches the **human detection** node and can be launched using
```
roslaunch rapp_human_detection human_detection.launch
```

# HOP services

## URL
```localhost:9001/hop/human_detection ```

## Input / Output

```
Input = {
  “image”: “THE_ACTUAL_IMAGE_DATA”
}
```
```
Output = {
  “humans”: [
    {
      “top_left_x” : “T_P_X”,
      “top_left_y” : “T_P_Y”,
      “bottom_right_x” : “B_R_X”,
      “bottom_right_y” : “B_R_Y”
    },
    {
      …
    }
  ]
}
```
