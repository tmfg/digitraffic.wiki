The message contains all public camera presets and the baseurl where you can find the camera pictures. Camera picture URL is constructed from baseurl, presetid and .jpg file extension 

**For example**

     http://open.digitraffic.fi/weathercam/C0150201.jpg

The camera presets are updated from FTA’s server every two minutes. The message itself doesn’t change very often. The camera pictures are usually updated every 10-20 minutes. 

    WSDL: http://tie.digitraffic.fi/sujuvuus/ws/cameraPresets?wsdl

    IF: http://tie.digitraffic.fi/sujuvuus/ws/cameraPresets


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


