Purpose

The Index page serves as the main news landing page (Temp).


Featured News Section

# Displays:

1. Large image
Category tag
Title
Summary
Date + reading time

2. Weather Section
Displays weather using Weather API
Shows:
Temperature
Condition
City

3. Latest News Section
------------------------------------------------------
Grid layout displaying multiple news cards:

* Image
* Category
* Title
* Date
* Reading time

# Additional Pages

Each category page uses MVC views:

* Local.cshtml → Local news
* Sweden.cshtml → National news
* World.cshtml → International news
* Sport.cshtml → Sports news

These pages are accessible via the navbar.

Weather Integration
WeatherService
---------------------------------------
Handles API calls to OpenWeather:

Fetches weather data
Converts response into models

-------------------------------------
Styling (CSS)

The UI is styled using:

Bootstrap (base layout)(soon to be implemented for the navbar sticky )
Custom CSS (site.css)

Includes:

News cards
Featured banner
Category pills
Responsive design

------------------------------
Future Improvements :-
* Connect news to database
* Add article details page
* Implement category filtering
* Improve Weather UI
* Add search functionality