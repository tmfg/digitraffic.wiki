# Ajantasaiset LAM-mittaustiedot

Viesti sisältää LAM –asemien mittaustiedot.

Viestissä on kullekin LAM-asemalle liikennemäärä molempiin suuntiin, ja mitattu 
keskinopeus molempiin suuntiin.

Viesti päivitetään, kun Liikenneviraston palvelimelta saadaan uudet LAM –asemien tiedot. 
Tyypillisesti siis **kerran 5 minuutissa.**


`<WRAP left round info 80%>`

**OpenDigitraffic**

WSDL: http://open.digitraffic.fi/services/lamData?wsdl

IF: http://open.digitraffic.fi/services/lamData

`</WRAP>`

`<WRAP left round info 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/lamData?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/lamData

`</WRAP>`




`<WRAP left round download 100%>`
{{:meta_traffic_stations_2014_09_23.xlsx|LAM-pisteiden staattiset tiedot (XLSX)}} päivitetty: 24.9.2014

`<del>`{{:meta_traffic_stations_2014.xls|LAM-pisteiden staattiset tiedot (XLS)}}`</del>`
päivitetty: 26.6.2014

`</WRAP>`

### Viestin kenttien selitykset:

*  **timestamp** viestin edellisen päivityksen aikaleima sekä UTC että paikallisessa ajassa

*  **laststaticdataupdate** aikaleima UTC-ajassa kertoo, milloin LAM -asemien staattiset tiedot on viimeksi päivitetty

*  **lamdata** yhden LAM aseman tiedot

*  **lamid** aseman tunniste

*  **measurementtime** yksittäisen aseman tietojen päivityshetki UTC ja paikallisessa ajassa

*  **trafficvolume1** 5 minuutin liikennemäärä suuntaan 1

*  **trafficvolume2** 5 minuutin liikennemäärä suuntaan 2

*  **averagespeed1** keskinopeus suuntaan 1

*  **averagespeed2** keskinopeus suuntaan 2


----



{{fbc>}}
