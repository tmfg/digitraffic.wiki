** NOTE: bangbang: End of life on August 31, 2017! Start using new REST/JSON-APIS before that.**

The message contains weather forecasts for road parts. The element roadconditionsdata is specified in the schema provided by Foreca:

http://keli.foreca.fi/digitraffic/Tiejaksokeli_XMLSchema_V1.0.5.xsd 

---

WSDL: http://tie.digitraffic.fi/sujuvuus/ws/roadConditions?wsdl
    
IF: http://tie.digitraffic.fi/sujuvuus/ws/roadConditions

---

### Elements:

*  **timestamp** timestamp of the latest update of the message, both in UTC time zone and local (Finnish) time zone

*  **roadconditionsdata** contains the road weather forecasts as specified in the Foreca's schema
