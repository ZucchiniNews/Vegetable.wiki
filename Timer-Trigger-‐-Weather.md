# Overview

The WeatherJob is an Azure Function designed to poll weather data at specific intervals. It ensures our historical database stays populated with consistent data points for our trend charts, independent of manual user searches.

## Key Logic: The "Separation of Concerns"
* **User Search**: Calls GetWeatherByCityAsync only. Data is shown in the UI but not saved to the database. This prevents "clutter" in our history if a user searches for the same city multiple times.

* **Timer Job**: Calls GetWeatherByCityAsync and then explicitly calls SaveWeatherHistoryAsync. This creates the official data points used by the frontend charts.

## Schedule (Cron Expression)
The job is currently configured to run 4 times a day (every 6 hours) at the start of the hour:
"0 0 0,6,12,18 * * *"
<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/0a9c6254-cb0e-4792-8735-c6199e773c70" />


### Technical Requirements for Deployment
To ensure the Function compiles and publishes correctly to Azure, the .csproj file must include the Windows 64-bit Runtime Identifier. This prevents "Missing Method" or "Architecture Mismatch" errors during the build process:
`<PropertyGroup>
  <RuntimeIdentifier>win-x64</RuntimeIdentifier>
</PropertyGroup>`






