The message contains weather forecasts for road parts. The element roadconditionsdata is specified in the schema provided by Foreca:

http://keli.foreca.fi/digitraffic/Tiejaksokeli_XMLSchema_V1.0.5.xsd 


    WSDL: http://tie.digitraffic.fi/sujuvuus/ws/roadConditions?wsdl
    
    IF: http://tie.digitraffic.fi/sujuvuus/ws/roadConditions


### Viestin kenttien selitykset:

*  **timestamp** timestamp of the latest update of the message, both in UTC time zone and local (Finnish) time zone

*  **roadconditionsdata** contains the road weather forecasts as specified in the Foreca's schema

