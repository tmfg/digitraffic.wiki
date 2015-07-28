# Kelikameroiden esiasetukset

Viesti sisältää kaikkien julkisten kelikameroiden tiedot ja osoitteen mistä kelikamerakuvat 
löytyvät. Kuvan osoite muodostuu baseurl:sta, presetid:stä ja .jpg -tiedostopäätteestä. 


`<WRAP left round tip 100%>`

**Esimerkki**

Open: http://open.digitraffic.fi/weathercam/C0150201.jpg

Pro: http://stp2.gofore.com/weathercam/C0150201.jpg

`</WRAP>`



Liikenneviraston palvelimelta tarkistetaan kahden minuutin välein, ovatko esiasetukset 
muutuneet. Käytännössä esiasetukset eivät vaihdu kovinkaan usein. Varsinaiset 
kelikamerakuvat päivittyvät yleensä **10-20 minuutin välein**.

`<WRAP left round box 80%>`

**OpenDigitraffic**

WSDL: http://open.digitraffic.fi/services/cameraPresets?wsdl

IF: http://open.digitraffic.fi/services/cameraPresets
`</WRAP>`

`<WRAP left round box 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/cameraPresets?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/cameraPresets

`</WRAP>`


`<WRAP left round download 100%>`

{{:kelikamerat_digitraficiin_2015_01_27.xlsx|Kelikameroiden staattiset tiedot (XLSX)}}
päivitetty 4.3.2015

`<del>`{{:meta_rwcameras_2015_01_14.xlsx|Kelikameroiden staattiset tiedot (XLSX)}}
päivitetty 14.01.2015`</del>`

`<del>`{{:meta_rwcameras_2014_09_24.xlsx|Kelikameroiden staattiset tiedot (XLSX)}}
päivitetty 24.09.2014`</del>`

** HUOM! Koordinaatit ETRS89 (~WGS84)**

`</WRAP>`



### Viestin kenttien selitykset:

*  **timestamp** viestin edellisen päivityksen aikaleima sekä UTC että paikallisessa ajassa

*  **baseurl** urli, mistä kelikamerakuvat löytyvät

*  **camerapresetsdata** kaikki julkiset kameroiden esitiedot

*  **camerapreset** yhden kameran esitieto

*  **cameraid** Kameran tunniste

*  **presetid** Esiasennon tunniste. Kameran tunniste + numero 00...99

*  **roadstationid** Kameran tunniste

*  **public** Lippu joka kertoo onko kamera julkinen vai ei. 
    * **false** = ei julkinen
    * **true** = julkinen

*  **presetname1** Esiasetuksen nimi 1

*  **presetname2** Esiasetuksen nimi 2

*  **nearestroadstationid** Lähimmän tieaseman tunniste 

*  **piclastmodified** kuvan edellisen päivityksen aikaleima sekä UTC että paikallisessa ajassa

----



{{fbc>}}
