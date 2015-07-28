# Current journey times

`<WRAP center round important 100%>`
Digitraffic -announcement 23.6.2014: Travel Time Service

Finnish Transport Agency's Travel Time Service will be updated from existing camera based system to newer mobile network and GPS data based system.

Because of this update, there will be a break in travel time and travel time related data delivery from Digitraffic to utilisers starting at end of this month (June). The new system will start with testing period in July. Travel time data will be available from Digitraffic interfaces as soon as possible after testing period with small changes to existing interface spesifications. 

**Update - 10.2.2015**

The new Travel Time Service is still not in use, but we have opened some older travel time links nearby city of Helsinki. You can find these links from ”Travel time links (static information) XML” -file by searching link numbers that are less than thousand. These links will be in production also in the future with the new Travel Time Service.
`</WRAP>`
The message contains a median travel time (seconds) calculated from a 5 minute period. 
For each link there is a median number, and a timestamp of the latest update of the 
median. 

The message is updated each time we receive new median data from MTP. Normally this 
is once per minute. If MTP does not send us new data, the message is not updated.

`<WRAP left round alert 80%>`

**OpenDigitraffic**

The interface does not have access. 

A similar, but more extensive content available on the interface: [Current fluency data](trafficfluency_en)

`</WRAP>`

`<WRAP left round info 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/journeyTime?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/journeyTime
`</WRAP>`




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

*  **linkstat** data for a single link

*  **linkno** link identifier

*  **measurementtime** timestamp of median calculation for this link, in UTC and Finnish time zones

*  **medianjourneytime** median of travel times for this link, based on 5 minutes, in seconds

*  **nobs** number of observations that were used to calculate the median journey time. 
    * **-1** unknown.


----





{{fbc>}}
