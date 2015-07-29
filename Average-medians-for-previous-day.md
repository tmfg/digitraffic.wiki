The message contains average median data calculated for the previous day. Averages are calculated from the data for the last 12 weeks. The message contains averages to the previous weekday. When requested on Wednesday, the message contains averages for the 12 previous Tuesdays.

The message contains average medians for each link, for each minute of the previous weekday. As in “history data for previous day” –message, each link has 1440 rows of data (at most).

A batch process updates the messages once each day. The updated message is available at 03:00 Finnish time each night.

Due to the large size of the message, it must not be retrieved more than once per each day.

`

    WSDL: http://stp.gofore.com/sujuvuus/ws/journeyTime?wsdl
    
    IF: http://stp.gofore.com/sujuvuus/ws/journeyTime

`<WRAP left round download 100%>`
{{http://www.infotripla.fi/digitraffic/docs/LocationData.XML|Travel time links (static information) XML}}
`</WRAP>`

`<WRAP left round download 100%>`
{{http://www.infotripla.fi/digitraffic/docs/staticinformation.xsd|Static information schema XSD}}
`</WRAP>`

`<WRAP left round download 100%>`
{{:linkkiverkosto.pdf|Description of travel time link network on map (PDF)}}
`</WRAP>`


### Elements:

*  **timestamp** timestamp of the latest update of the message, both in UTC time zone and local (Finnish) time zone

*  **laststaticdataupdate** timestamp of the latest update of the link static data in UTC time zone

*  **weekday** name of the weekday the data is for (in English)

*  **linkstat** data for a single link. Attribute linkno = link identifier

*  **d** data for one minute, attributes:
    * **m** index of the minute. 0 = 00:00, 60 = 01:00, 1439 = 23:59
    * **tt** average median travel time, in seconds 
    * **sp** average speed, km/h

