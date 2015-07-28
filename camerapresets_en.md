# Camera presets

The message contains all public camera presets and the baseurl where you can find the camera pictures. Camera picture URL is constructed from baseurl, presetid and .jpg file extension 


`<WRAP left round tip 100%>`

**For example**

Open: http://open.digitraffic.fi/weathercam/C0150201.jpg

Pro: http://stp2.gofore.com/weathercam/C0150201.jpg

`</WRAP>`

The camera presets are updated from FTA’s server every two minutes. The message itself doesn’t change very often. The camera pictures are usually updated every 10-20 minutes.

`<WRAP left round box 80%>`

**OpenDigitraffic**

WSDL: http://open.digitraffic.fi/services/cameraPresets?wsdl

IF: http://open.digitraffic.fi/services/cameraPresets
`</WRAP>`

`<WRAP left round box 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/cameraPresets?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/cameraPresets

`</WRAP>`

`<WRAP left round download 100%>`

{{:kelikamerat_digitraficiin_2015_01_27.xlsx|The static information of weather cameras (XLSX)}}
updated: 4.3.2015


`<del>`{{:meta_rwcameras_2014_09_24.xlsx|The static information of weather cameras (XLSX)}}
updated: 24.9.2014`</del>`

**NOTE! Coordinates: ERTS89 (~WGS84)**

`<del>`{{:meta_rwcameras_wgs84.xls|The static information of weather cameras (XLSX)}}
updated: 09.06.2014`</del>`
`</WRAP>`




### Elements:

*  **timestamp** timestamp of the latest update of the message, both in UTC time zone and local (Finnish) time zone

*  **baseurl** url, where the camera pictures are found

*  **camerapresetsdata** every public camera preset

*  **camerapreset** single camera preset

*  **cameraid**  camera id

*  **presetid** preset id. camera id + number 00...99

*  **roadstationid** roadstaion id

*  **public** flag that tells if the camera is public or not. 
    * **false** = note public
    * **true** = public

*  **presetname1** preset name 1

*  **presetname2** preset name 2

*  **nearestroadstationid** id of the nearest road station 

*  **piclastmodified** last modified date of camera picture, both in UTC time zone and local (Finnish) time zone


----


{{fbc>}}
