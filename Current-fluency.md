# Current fluency


The message contains for each link the latest 5 minute median, corresponding average 
speed, fluency class, and timestamp of the latest update.

The message is updates each time we receive new median data from MTP. Normally this 
is once per minute. If MTP does not send us new data, the message is not updated.


    WSDL: http://open.digitraffic.fi/services/trafficFluency?wsdl
    
    IF: http://open.digitraffic.fi/services/trafficFluency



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

*  **timestamp** p timestamp of the latest update of the message, both in UTC time zone and local (Finnish) time zone

*  **laststaticdataupdate** timestamp of the latest update of the link static data in UTC time zone

*  **linkstat**  data for a single link

*  **linkno** link identifier

*  **measurementtime** timestamp of median calculation for this link, in UTC and Finnish time zones

*  **journeytimenow** median of travel times for this link, based on 5 minutes, in seconds

*  **midspeednow** a decimal number for average speed in km/h, calculated based on the median travel time

*  **fluencyclassnow**  index of the fluency class
    * **1** = stationary traffic
    * **2** = queuing traffic
    * **3** = slow traffic
    * **4** = heavy traffic
    * **5** = traffic flowing freely

*  **nobs** number of observations that were used to calculate the median journey time. 
    * **-1** = unknown

