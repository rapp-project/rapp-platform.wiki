RAPP Weather Reporter allows users to get details about current or future weather conditions. It provides two services; a) current weather conditions and b) weather forecast. The user has to provide his current city, which could be evaluated using [RAPP Geolocator](https://github.com/rapp-project/rapp-platform/wiki/RAPP-Geolocator).

# ROS Services

## Current Weather
Service URL: `/rapp/rapp_weather_reporter/current_weather`

Service Type:
```
# The desired city
string city
# The weather API
string weather_reporter
# The return value units
int8 metric
---
string error

string date
string temperature
string weather_description
string humidity
string visibility
string pressure
string wind_speed
string wind_temperature
string wind_direction
```

## Weather Forecast
Service URL: `/rapp/rapp_weather_reporter/weather_forecast`

Service Type:
```
# The desired city
string city
# The weather API
string weather_reporter
# The return value units
int8 metric
---
string error

rapp_platform_ros_communications/WeatherForecastMsg[] forecast
```

WeatherForecastMsg.msg

```
string high_temperature
string low_temperature
string description
string date
```

# Launchers

## Standard Launcher

Launches the rapp weather reporter node and can be invoked by executing:

`roslaunch rapp_weather_reporter weather_reporter.launch`