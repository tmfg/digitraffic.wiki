# Current data from LAM stations

The message contains the latest measurement data from LAM stations.

The message contains, for each LAM station, traffic volume in both directions and average speed in both directions.

The message is updated when we receive new LAM station data from FTA’s server. Typically this is once per 5 minutes.



`<WRAP left round info 80%>`

**OpenDigitraffic**

WSDL: http://open.digitraffic.fi/services/lamData?wsdl

IF: http://open.digitraffic.fi/services/lamData

`</WRAP>`

`<WRAP left round info 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/lamData?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/lamData

`</WRAP>`




`<WRAP left round download 100%>`
{{:meta_traffic_stations_2014_09_23.xlsx|The static information of automatic measuring devices (XLSX)}}
updated: 24.9.2014

`<del>`{{:meta_traffic_stations_2014.xls|The static information of automatic measuring devices (XLS)}}`</del>`
updated: 26.6.2014

`</WRAP>`


### Elements:

*  **timestamp** timestamp of the latest update of the message, both in UTC time zone and local (Finnish) time zone

*  **laststaticdataupdate** timestamp of the latest update of the LAM static data in UTC time zone

*  **lamdata** data for one LAM station

*  **lamid** LAM station identifier

*  **measurementtime** timestamp of median calculation for this link, in UTC and Finnish time zones

*  **trafficvolume1** traffic volume, in 5 minutes, to direction 1

*  **trafficvolume2** traffic volume, in 5 minutes, to direction 2

*  **averagespeed1** average speed to direction 1

*  **averagespeed2** average speed to direction 2



----


{{fbc>}}

