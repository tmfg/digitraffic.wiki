The message contains all public camera presets and the baseurl where you can find the camera pictures. Camera picture URL is constructed from baseurl, presetid and .jpg file extension 


**For example**

     http://open.digitraffic.fi/weathercam/C0150201.jpg


    WSDL: http://stp.gofore.com/sujuvuus/ws/cameraPresets?wsdl

    IF: http://stp.gofore.com/sujuvuus/ws/cameraPresets

`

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


