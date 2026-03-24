Weather Application
=======================

### Overview
-----------

integrates with the **OpenWeather API** to retrieve:

*   Geographic coordinates of a city
    
*   Current weather data
    
*   Weather conditions (description + icon)
    
*   Additional details like temperature, humidity, and wind (expandable)
    
(see [Open Weather Map](https://home.openweathermap.org/))

### 
### 🔹 WeatherControllers

*   Handle incoming HTTP requests
    
*   Pass data to services
    
*   Return views
        

### 🔹 WeatherService

*   Handle API calls
    
    *   Gets coordinates from city name
        
    *   Fetches weather data from OpenWeather API
        

### 🔹 Models

*   Represent API data
    
*   Used for JSON deserialization
    

#### Current Models

*   WeatherResponse
    
*   MainInfo
    
*   WeatherInfo
    
*   GeoLocation
    
*   SysInfo (added for country info)
    

!!! Application Flow
-------------------

1.  User enters a city name
    
2.  WeatherController receives the request
    
3.  WeatherService:
    
    *   Calls geolocation API to get coordinates
        
    *   Calls weather API using coordinates
        
4.  Weather data is returned
    
5.  Data is displayed in the view
    

🌍 External API [Open Weather Map](https://home.openweathermap.org/)
-----------------------------


### 1\. Geocoding API

*   Converts city name into latitude and longitude
    
*   /geo/1.0/direct
    

### 2\. Weather API

*   Returns current weather data
    
*   /data/2.5/weather
    

🌤️ Weather Data Displayed
--------------------------

The application displays:

*   🌡️ Temperature (temp)
    
*   🌡️ Feels like (feels\_like)
    
*   ☁️ Weather description (description)
    
*   🖼️ Weather icon (icon)
    
*   🌍 City name
    
*   🌎 Country
    
*   💧 Humidity
    
*   🌬️ Wind speed (expandable)
    

🖼️ Weather Icons
-----------------

OpenWeather provides icons for weather conditions.

### Icon URL Format:

https://openweathermap.org/img/wn/{icon}@2x.png

⚙️ Configuration
----------------

### 🔑 API Key Setup

Our API key is added in appsettings.json:
`"WeatherApi": {  "ApiKey": "OUR_API_KEY"}`