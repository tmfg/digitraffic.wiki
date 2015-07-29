The message contains for each link all the median data from the previous day: median travel time, average speed and fluency class. The message contains all the available medians for each link, so there are (at most) 1440 medians per each link.

A batch process updates the messages once each day. The updated message is available at 02:30 Finnish time each night.

Due to the large size of the message, it must not be retrieved more than once per each day.


    WSDL: http://stp.gofore.com/sujuvuus/ws/journeyTime?wsdl
    
    IF: http://stp.gofore.com/sujuvuus/ws/journeyTime


`<WRAP third column>`
`<WRAP left round download 100%>`
{{http://www.infotripla.fi/digitraffic/docs/LocationData.XML|Travel time links (static information) XML}}
`</WRAP>`
`</WRAP>`
`<WRAP third column>`
`<WRAP left round download 100%>`
{{http://www.infotripla.fi/digitraffic/docs/staticinformation.xsd|Static information schema XSD}}
`</WRAP>`
`</WRAP>`

`<WRAP third column>`
`<WRAP left round download 100%>`
{{:linkkiverkosto.pdf|Description of travel time link network on map (PDF)}}
`</WRAP>`
`</WRAP>`

`</WRAP>`

### Elements:

*  **timestamp** timestamp of the latest update of the message, both in UTC time zone and local (Finnish) time zone

*  **laststaticdataupdate** timestamp of the latest update of the link static data in UTC time zone

*  **linkstat** data for a single link. Attribute linkno = link identifier

*  **d** data for one minute, attributes:
    * **m** index of the minute. 0 = 00:00, 60 = 01:00, 1439 = 23:59
    * **tt** median travel time, in seconds 
    * **sp** average speed, km/h
    * **fc** = fluency class, see Virhe: Viitteen lähdettä ei löydy

*  **nobs** number of observations that were used to calculate the median journey time. 
    * **-1** unknown.

