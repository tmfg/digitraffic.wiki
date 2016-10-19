# Data for Digitraffic services

### Swagger API-documentation and sandbox for Digitraffic-API
> [http://tie.digitraffic.fi/api/v1/metadata/documentation/](http://tie.digitraffic.fi/api/v1/metadata/documentation/swagger-ui.html#/data)


### Current data of cameras

**Urls**
> [http://tie.digitraffic.fi/api/v1/data/camera-data/camera-data](http://tie.digitraffic.fi/api/v1/data/camera-data/camera-data)
>
> [http://tie.digitraffic.fi/api/v1/data/camera-data/{id}](http://tie.digitraffic.fi/api/v1/data/camera-data/{id})

The message contains all public camera presets including url where you can find the camera pictures. For example image for camera preset C0150201 can be found at [http://weathercam.digitraffic.fi/C0150201.jpg](http://weathercam.digitraffic.fi/C0150201.jpg).

Fetch the page http://tie.digitraffic.fi/sujuvuus/ws/cameraPresets, the API response will look like this:

### Current fluency data of links including journey times

> [http://tie.digitraffic.fi/api/v1/data/fluency-current](http://tie.digitraffic.fi/api/v1/data/fluency-current)
>
> [http://tie.digitraffic.fi/api/v1/data/fluency-current/{id}](http://tie.digitraffic.fi/api/v1/data/fluency-current/{id})

The message contains for each link the latest 5 minute median, corresponding average speed, fluency class, and timestamp of the latest update.

The data is updated practically in realtime, but to ensure performance outbound messages are cached for one minute.

The message is updates each time we receive new median data from MTP. Normally this is once per minute. If MTP does not send us new data, the message is not updated.

### History data of links for previous day
> [http://tie.digitraffic.fi/api/v1/data/fluency-history-previous-day](http://tie.digitraffic.fi/api/v1/data/fluency-history-previous-day)
>
> [http://tie.digitraffic.fi/api/v1/data/fluency-history-previous-day/{id}](http://tie.digitraffic.fi/api/v1/data/fluency-history-previous-day/)

The message contains for each link all the median data from the previous day: median travel time, average speed and fluency class. The message contains all the available medians for each link, so there are (at most) 1440 medians per each link.

A batch process updates the messages once each day. The updated message is available at 02:30 Finnish time each night.

Due to the large size of the message, it must not be retrieved more than once per each day.

### History data of link for given month
> [http://tie.digitraffic.fi/api/v1/data/fluency-history/{id}?year={year}&month={month}](http://tie.digitraffic.fi/api/v1/data/fluency-history/{id}?year={year}&month={month})

The message contains history data for given link from the begining to the end of the given month.

### Current free flow speeds

> [http://tie.digitraffic.fi/api/v1/data/free-flow-speeds](http://tie.digitraffic.fi/api/v1/data/free-flow-speeds)
>
> [http://tie.digitraffic.fi/api/v1/data/free-flow-speeds/link/{id}](http://tie.digitraffic.fi/api/v1/data/free-flow-speeds/link/{id})
> 
> [http://tie.digitraffic.fi/api/v1/data/free-flow-speeds/tms/{id}](http://tie.digitraffic.fi/api/v1/data/free-flow-speeds/tms/{id})

The message contains the current free flow speed values for links and TMS stations.

When a link or a TMS station changes from winter speed limits to summer speed limits, or vice versa, the contents of this message change.

A batch process updates the messages once each day. The updated message is available at 03:30 Finnish time each night.

### Current data of TMS Stations (Traffic Measurement System / LAM)

> [http://tie.digitraffic.fi/api/v1/data/tms-data](http://tie.digitraffic.fi/api/v1/data/tms-data)
>
> [http://tie.digitraffic.fi/api/v1/data/tms-data/{id}](http://tie.digitraffic.fi/api/v1/data/tms-data/{id})

The message contains the latest measurement data from TMS Stations (Traffic Measurement System / LAM) stations.

The message contains all sensor data available, for each TMS station, including traffic volume in both directions and average speed in both directions.

The data is updated practically in realtime, but to ensure performance outbound messages are cached for one minute.

### Current data of Weather Stations

> [http://tie.digitraffic.fi/api/v1/data/weather-data](http://tie.digitraffic.fi/api/v1/data/weather-data)
>
> [http://tie.digitraffic.fi/api/v1/data/weather-data/{id}](http://tie.digitraffic.fi/api/v1/data/weather-data/{id})

The message contains the latest measurement data from road weather stations.

The message contains, for each road weather station, the sensor values provided by the station.

The data is updated practically in realtime, but to ensure performance outbound messages are cached for one minute.

# Metadata for Digitraffic services

Camera, TMS (LAM) and weather stations metadata is provided in [GeoJSON Format](http://geojson.org/geojson-spec.html).

### Swagger API-documentation and sandbox for Digitraffic-API
> [http://tie.digitraffic.fi/api/v1/metadata/documentation/](http://tie.digitraffic.fi/api/v1/metadata/documentation/swagger-ui.html#/metadata)

### The static information of weather camera presets
> [http://tie.digitraffic.fi/api/v1/metadata/camera-stations](http://tie.digitraffic.fi/api/v1/metadata/camera-stations)

The message contains static information of camera stations and presets.

### The static information of weather forecast sections
> [http://tie.digitraffic.fi/api/v1/metadata/forecast-sections](http://tie.digitraffic.fi/api/v1/metadata/forecast-sections)

The message contains static information of road weather forecast sections.

### The static information of TMS stations (Traffic Measurement System / LAM)
> [http://tie.digitraffic.fi/api/v1/metadata/tms-stations](http://tie.digitraffic.fi/api/v1/metadata/tms-stations)

The message contains static information of available TMS stations.

### The static information of available sensors of TMS stations (Traffic Measurement System / LAM)
> [http://tie.digitraffic.fi/api/v1/metadata/tms-sensors](http://tie.digitraffic.fi/api/v1/metadata/tms-sensors)

The message contains static information of available sensors of TMS stations.

### The static information of weather stations
> [http://tie.digitraffic.fi/api/v1/metadata/weather-stations](http://tie.digitraffic.fi/api/v1/metadata/weather-stations)

The message contains static information of weather stations.

### The static information of available sensors of weather stations
> [http://tie.digitraffic.fi/api/v1/metadata/weather-sensors](http://tie.digitraffic.fi/api/v1/metadata/weather-sensors)

The message contains static information of available sensors of weather stations.