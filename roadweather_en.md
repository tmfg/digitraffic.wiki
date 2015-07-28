# Current road weather station data

The message contains the latest measurement data from road weather stations.

The message contains, for each road weather station, the sensor values provided by the station.

The message is updated when we receive new road weather station data from FTA’s server. Typically this is once per 5 minutes.

`<WRAP left round box 80%>`

**OpenDigitraffic**

WSDL: http://open.digitraffic.fi/services/roadWeather?wsdl

IF: http://open.digitraffic.fi/services/roadWeather
`</WRAP>`

`<WRAP left round box 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/roadWeather?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/roadWeather
`</WRAP>`


`<WRAP left round download 100%>`
{{:meta_rws_stations_2014_09_23.xlsx|The static information of road weather station (XLSX)}}
updated: 24.9.2014

`<del>`{{:meta_rws_stations_2014.xls|The static information of road weather station (XLS)}}`</del>`
updated: 26.6.2014

`</WRAP>`

`<WRAP left round download 100%>`
{{:tiesaaasemien_anturit.xls|Available sensors of road weather station (XLS)}}
updated: 3.7.2014

`<del>`{{:meta_tarjottavat_anturit.xls|Available sensors of road weather station (XLS)}}`</del>`
`</WRAP>`

`<WRAP left round download 100%>`
{{:meta_rws_sensors.pdf|Sensor descriptions of road weather station (PDF)}}
`</WRAP>`
### Elements:


*  **timestamp** timestamp of the latest update of the message, both in UTC time zone and local (Finnish) time zone

*  **laststaticdataupdate** timestamp of the latest update of the road weather station static data in UTC time zone

*  **roadweather** data for one road weather station

*  **stationid** station identifier

*  **measurementtime** timestamp of median calculation for this link, in UTC and Finnish time zones

*  **airtemperature1** sensor 1 (ILMA)

*  **airtemperature1change** sensor 2 (ILMA_DERIVAATTA)

*  **roadsurfacetemperature1** sensor 3 (TIE_1)

*  **roadsurfacetemperature1change** sensor 4 (TIE_1_DERIVAATTA)

*  **roadsurfacetemperature2** sensor 5 (TIE_2)

*  **roadsurfacetemperature2change** sensor 6 (TIE_2_DERIVAATTA)

*  **groundtemperature1** sensor 7 (MAA_1)

*  **groundtemperature2** sensor 8 (MAA_2)

*  **dewpoint** sensor 9 (KASTEPISTE)

*  **freezingpoint1** sensor 10 (JAATYMISPISTE_1)

*  **freezingpoint2** sensor 11 (JAATYMISPISTE_2)

*  **averagewindspeed** sensor 16 (KESKITUULI)

*  **maxwindspeed** sensor 17 (MAKSIMITUULI)

*  **winddirection** sensor 18 (TUULENSUUNTA)

*  **humidity** sensor 21 (ILMAN_KOSTEUS)

*  **precipitation** sensor 22 (SADE)

*  **precipitationintensity** sensor 23 (SADE_INTENSITEETTI)

*  **precipitationsum** sensor 24 (SADESUMMA)

*  **precipitationtype** sensor 25 (SATEEN_OLOMUOTO_FD12P_PWD11)

*  **visibility** sensor 26 (NAKYVYYS)

*  **roadsurfaceconditions1** sensor 27 (KELI_1)

*  **roadsurfaceconditions2** sensor 28 (KELI_2)

*  **warning1** sensor 29 (VAROITUS_1)

*  **warning2** sensor 30 (VAROITUS_2)

*  **conductivity1** sensor 31 (JOHTAVUUS_1)

*  **conductivity2** sensor 32 (JOHTAVUUS_2)

*  **surfacesignal1** sensor 33 (PINTASIGNAALI_1)

*  **surfacesignal2** sensor 34 (PINTASIGNAALI_2)

*  **icefrequency1** sensor 35 (JAATAAJUUS_1)

*  **icefrequency2** sensor 36 (JAATAAJUUS_2)

*  **roaddewpointdifference** sensor 49 (KASTEPISTE_ERO_TIE)

*  **surfacemoisture1** sensor 50 (KOSTEUDEN_MAARA_1)

*  **surfacemoisture2** sensor 51 (KOSTEUDEN_MAARA_2)

*  **saltamount1** sensor 52 (SUOLAN_MAARA_1)

*  **saltamount2** sensor 53 (SUOLAN_MAARA_2)

*  **saltconcentration1** sensor 54 (SUOLAN_VAKEVYYS_1)

*  **saltconcentration2** sensor 55 (SUOLAN_VAKEVYYS_2)

*  **safetytemperature1** sensor 56 (TURVALLISUUSLAMPO_1)

*  **safetytemperature2** sensor 57 (TURVALLISUUSLAMPO_2)

*  **visibilitymeters** sensor 58 (NAKYVYYS_METRIA)

*  **sunup** sensor 98 (AURINKOUP)

*  **bright** sensor 99 (VALOISAA)

*  **fiberresponsesmall1** sensor 130 (KUITUVASTE_PIENI_1)

*  **fiberresponsesmall2** sensor 131 (KUITUVASTE_PIENI_2)

*  **fiberresponsebig1** sensor 132 (KUITUVASTE_SUURI_1)

*  **fiberresponsebig2** sensor 133 (KUITUVASTE_SUURI_2)

*  **airtemperature3** sensor 171 (ILMA3)

*  **roadsurfacetemperature3** sensor 172 (TIE3)

*  **humidity3** sensor 173 (ILMAN_KOSTEUS3)

*  **roadsurfacestate3** sensor 174 (TIENPINNAN_TILA3)

*  **warning3** sensor 175 (VAROITUS3)

*  **friction3** sensor 176 (KITKA3)

*  **wateramount3** sensor 177 (VEDEN_MAARA3)

*  **snowamount3** sensor 178 (LUMEN_MAARA3)

*  **iceamount3** sensor 179 (JAAN_MAARA3)

*  **friction3number** sensor 181 (KITKA3_LUKU)


----



{{fbc>}}
