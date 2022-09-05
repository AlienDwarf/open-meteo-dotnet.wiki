Class OpenMeteoClient
===============

Handles communication with the Open-Meteo API.

###### Inheritance: OpenMeteoClient


###### Namespace: OpenMeteo


Definition
----------
```cs
public class OpenMeteoClient
```
Constructors
------------
##### Declaration
```cs
public OpenMeteoClient()
```
##### Parameters
| Type | Name | Description |
| ---- | ---- | ----------- |

Properties
----------

Methods
-------
### QueryAsync(string)
Gets weather data of a given location
##### Declaration
```cs
public async Task<WeatherForecast?> QueryAsync(string location)
```
##### Parameters
| Type | Name | Description |
| ---- | ---- | ----------- |
| string | location | Name of the location to search for |

##### Returns
| Type | Description |
| ---- | ----------- |
| Task<WeatherForecast?> | Awaitable Task of Weather data for the given location or `Task<null>` if there was an error |

-------------------

### QueryAsync(GeocodingOptions)
Performs two GET-Requests (first geocoding api for latitude,longitude, then weather forecast) to get weather data of a location
##### Declaration
```cs
public async Task<WeatherForecast?> QueryAsync(GeocodingOptions options)
```
##### Parameters
| Type | Name | Description |
| ---- | ---- | ----------- |
| GeocodingOptions | options | Geocoding options |

##### Returns
| Type | Description |
| ---- | ----------- |
| Task<WeatherForecast?> | Awaitable Task of Weather data for the given location or `Task<null>` if there was an error |


***

