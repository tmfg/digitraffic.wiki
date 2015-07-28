# Current free flow speeds

`<WRAP center round important 100%>`
Digitraffic -announcement 23.6.2014: Travel Time Service

Finnish Transport Agency's Travel Time Service will be updated from existing camera based system to newer mobile network and GPS data based system.

Because of this update, there will be a break in travel time and travel time related data delivery from Digitraffic to utilisers starting at end of this month (June). The new system will start with testing period in July. Travel time data will be available from Digitraffic interfaces as soon as possible after testing period with small changes to existing interface spesifications. 
`</WRAP>`
The message contains the current free flow speed values for links and LAM stations.

When a link or a LAM station changes from winter speed limits to summer speed limits, or vice versa, the contents of this message change.

A batch process updates the messages once each day. The updated message is available at 03:30 Finnish time each night.


`<WRAP left round info 80%>`

**OpenDigitraffic**

WSDL: http://open.digitraffic.fi/services/freeFlowSpeeds?wsdl

IF: http://open.digitraffic.fi/services/freeFlowSpeeds

`</WRAP>`

`<WRAP left round info 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/freeFlowSpeeds?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/freeFlowSpeeds

`</WRAP>`






### Elements:

*  **timestamp** timestamp of the latest update of the message, both in UTC time zone and local (Finnish) time zone

*  **lastlamstaticdataupdate**  timestamp of the latest update of the LAM static data in UTC time zone

*  **lastlinkstaticdataupdate** timestamp of the latest update of the link static data in UTC time zone

*  **linkdynamicdata** free flow speeds for links

*  **linkstat** data for one link

*  **linkno** link identifier

*  **freeflowspeed** free flow speed for the link

*  **lamdynamicdata** free flow speeds for LAM stations

*  **lamstat** data for one LAM station

*  **lamid** LAM station identifier

*  **freeflowspeed1** free flow speed to direction 1

*  **freeflowspeed2** free flow speed to direction 2

----



{{fbc>}}
