# Tiesääasemien ajantasaiset mittaustiedot

Viesti sisältää tiesääasemien viimeisimmät mittaustiedot.

Viestissä on kullekin tiesääasemalle kyseisen aseman anturiarvot.

Viesti päivitetään, kun Liikenneviraston palvelimelta saadaan uudet tiesääasemien tiedot. 

**Tyypillisesti siis kerran 5 minuutissa**.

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
{{:meta_rws_stations_2014_09_23.xlsx|Tiesääasemien staattiset tiedot (XLSX)}}
päivitetty: 24.9.2014

`<del>`{{:meta_rws_stations_2014.xls|Tiesääasemien staattiset tiedot (XLS)}}`</del>`
päivitetty: 26.6.2014

`</WRAP>`

`<WRAP left round download 100%>`
{{:tiesaaasemien_anturit.xls|Tiesääasemissa tarjolla olevat anturit (XLS)}}
päivitetty: 3.7.2014

`<del>`{{:meta_tarjottavat_anturit.xls|Tiesääasemissa tarjolla olevat anturit (XLS)}}`</del>`
`</WRAP>`

`<WRAP left round download 100%>`
{{:meta_rws_sensors.pdf|Tiesääasemien anturitietojen kuvaus (PDF)}}
`</WRAP>`
### Viestin kenttien selitykset:



*  **timestamp** viestin edellisen päivityksen aikaleima sekä UTC että paikallisessa ajassa

*  **laststaticdataupdate** aikaleima UTC-ajassa kertoo, milloin tiesääasemien staattiset tiedot on viimeksi päivitetty

*  **roadweather** yhden tiesääaseman tiedot

*  **stationid** aseman tunniste

*  **measurementtime** yksittäisen aseman tietojen päivityshetki UTC ja paikallisessa ajassa

*  **airtemperature1** anturi 1 (ILMA)

*  **airtemperature1change** anturi 2 (ILMA_DERIVAATTA)

*  **roadsurfacetemperature1** anturi 3 (TIE_1)

*  **roadsurfacetemperature1change** anturi 4 (TIE_1_DERIVAATTA)

*  **roadsurfacetemperature2** anturi 5 (TIE_2)

*  **roadsurfacetemperature2change** anturi 6 (TIE_2_DERIVAATTA)

*  **groundtemperature1** anturi 7 (MAA_1)

*  **groundtemperature2** anturi 8 (MAA_2)

*  **dewpoint** anturi 9 (KASTEPISTE)

*  **freezingpoint1** anturi 10 (JAATYMISPISTE_1)

*  **freezingpoint2** anturi 11 (JAATYMISPISTE_2)

*  **averagewindspeed** anturi 16 (KESKITUULI)

*  **maxwindspeed** anturi 17 (MAKSIMITUULI)

*  **winddirection** anturi 18 (TUULENSUUNTA)

*  **humidity** anturi 21 (ILMAN_KOSTEUS)

*  **precipitation** anturi 22 (SADE)

*  **precipitationintensity** anturi 23 (SADE_INTENSITEETTI)

*  **precipitationsum** anturi 24 (SADESUMMA)

*  **precipitationtype** anturi 25 (SATEEN_OLOMUOTO_FD12P_PWD11)

*  **visibility** anturi 26 (NAKYVYYS)

*  **roadsurfaceconditions1** anturi 27 (KELI_1)

*  **roadsurfaceconditions2** anturi 28 (KELI_2)

*  **warning1** anturi 29 (VAROITUS_1)

*  **warning2** anturi 30 (VAROITUS_2)

*  **conductivity1** anturi 31 (JOHTAVUUS_1)

*  **conductivity2** anturi 32 (JOHTAVUUS_2)

*  **surfacesignal1** anturi 33 (PINTASIGNAALI_1)

*  **surfacesignal2** anturi 34 (PINTASIGNAALI_2)

*  **icefrequency1** anturi 35 (JAATAAJUUS_1)

*  **icefrequency2** anturi 36 (JAATAAJUUS_2)

*  **roaddewpointdifference** anturi 49 (KASTEPISTE_ERO_TIE)

*  **surfacemoisture1** anturi 50 (KOSTEUDEN_MAARA_1)

*  **surfacemoisture2** anturi 51 (KOSTEUDEN_MAARA_2)

*  **saltamount1** anturi 52 (SUOLAN_MAARA_1)

*  **saltamount2** anturi 53 (SUOLAN_MAARA_2)

*  **saltconcentration1** anturi 54 (SUOLAN_VAKEVYYS_1)

*  **saltconcentration2** anturi 55 (SUOLAN_VAKEVYYS_2)

*  **safetytemperature1** anturi 56 (TURVALLISUUSLAMPO_1)

*  **safetytemperature2** anturi 57 (TURVALLISUUSLAMPO_2)

*  **visibilitymeters** anturi 58 (NAKYVYYS_METRIA)

*  **sunup** anturi 98 (AURINKOUP)

*  **bright** anturi 99 (VALOISAA)

*  **fiberresponsesmall1** anturi 130 (KUITUVASTE_PIENI_1)

*  **fiberresponsesmall2** anturi 131 (KUITUVASTE_PIENI_2)

*  **fiberresponsebig1** anturi 132 (KUITUVASTE_SUURI_1)

*  **fiberresponsebig2** anturi 133 (KUITUVASTE_SUURI_2)

*  **airtemperature3** anturi 171 (ILMA3)

*  **roadsurfacetemperature3** anturi 172 (TIE3)

*  **humidity3** anturi 173 (ILMAN_KOSTEUS3)

*  **roadsurfacestate3** anturi 174 (TIENPINNAN_TILA3)

*  **warning3** anturi 175 (VAROITUS3)

*  **friction3** anturi 176 (KITKA3)

*  **wateramount3** anturi 177 (VEDEN_MAARA3)

*  **snowamount3** anturi 178 (LUMEN_MAARA3)

*  **iceamount3** anturi 179 (JAAN_MAARA3)

*  **friction3number** anturi 181 (KITKA3_LUKU)


----

{{fbc>}}
