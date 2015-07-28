# Kelikameroiden esiasetukset

Viesti sisältää kaikkien julkisten kelikameroiden tiedot ja osoitteen mistä kelikamerakuvat 
löytyvät. Kuvan osoite muodostuu baseurl:sta, presetid:stä ja .jpg -tiedostopäätteestä. 


**Esimerkki**

   http://tie.digitraffic.fi/weathercam/C0150201.jpg



Liikenneviraston palvelimelta tarkistetaan kahden minuutin välein, ovatko esiasetukset 
muutuneet. Käytännössä esiasetukset eivät vaihdu kovinkaan usein. Varsinaiset 
kelikamerakuvat päivittyvät yleensä **10-20 minuutin välein**.


WSDL: http://tie.digitraffic.fi/services/cameraPresets?wsdl

IF: http://tie.digitraffic.fi/services/cameraPresets
`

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
