# Traffic disorders

The message contains the latest datex2 traffic disorders.

`<WRAP left round important 100%>`

**Pro and Open**:
There are two web service operations to get the message.

*  Operation that show the latest traffic disorder.

*  Operation that shows the latest traffic disorders within n-minutes (max 100 minutes)

`</WRAP>`


New traffic disorders are fetched from FTA’s server every three minutes.

`<WRAP left round box 80%>`

**OpenDigitraffic**

Contact to [service center](yhteystiedot_en) to use Pro -interface for free.

`</WRAP>`

`<WRAP left round box 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/trafficDisorders?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/trafficDisorders

`</WRAP>`



`<WRAP left round download 100%>`
[Datex2.2.1 skeema](https///github.com/finnishtransportagency/metadata/blob/60298d76b0471e7486857f79672a67bffe643bc6/schema/DATEXIISchema_2_2_1_with_definitions_FI.xsd)


{{:datex2-web_service-en.pdf|web service definition (PDF)}}

{{:alertc.pdf|Information about Alert-C location database (PDF)}}
`</WRAP>`


### Viestin kenttien selitykset:

*  **published** publish timestamp, both in UTC time zone and local (Finnish) time zone

*  **d2LogicalModel** datex2 traffic disorder message.  
    * Whole structure can be found löytyy http://www.datex2.eu/

{{fbc>}}
