**HUOM :bangbang: Toiminnassa 31.8.2017 asti! Siirry käyttämään uusia REST/JSON-rajapintoja.**

Viesti sisältää kaikkien julkisten kelikameroiden tiedot ja osoitteen mistä kelikamerakuvat 
löytyvät. Kuvan osoite muodostuu baseurl:sta, presetid:stä ja .jpg -tiedostopäätteestä. 

**Esimerkki**

Hae sivu http://tie.digitraffic.fi/sujuvuus/ws/cameraPresets , vastaus näyttää esimerkiksi tältä:

     <CameraPresetsResponse>
        <timestamp>
         <utc>2015-09-22T17:56:00Z</utc>
         <localtime>2015-09-22T20:56:00+03:00</localtime>
        </timestamp>
      <baseurl>http://weathercam.digitraffic.fi/</baseurl>
    <camerapresetsdata>
       <camerapreset>
          <cameraid>C01502</cameraid>
          <presetid>C0150200</presetid>
     ....

Poimi vastauksesta baseurl ja haluamasi kameran presetid. Muodosta niistä ja .jpg -tiedostopäätteestä kokonainen URL: 

http://weathercam.digitraffic.fi/C0150200.jpg

Tällä osoitteella voit hakea kelikamerakuvan:

![Kelikamerakuva C0150200](https://weathercam.digitraffic.fi/C0150200.jpg).



Liikenneviraston palvelimelta tarkistetaan kahden minuutin välein, ovatko esiasetukset 
muutuneet. Käytännössä esiasetukset eivät vaihdu kovinkaan usein. Varsinaiset 
kelikamerakuvat päivittyvät yleensä **10-20 minuutin välein**.

---

WSDL: http://tie.digitraffic.fi/sujuvuus/ws/cameraPresets?wsdl

IF: http://tie.digitraffic.fi/sujuvuus/ws/cameraPresets

---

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
    * Arvo **PUUTTUU** tarkoittaa, ettei suuntaa tiedetä

*  **presetname2** Esiasetuksen nimi 2

*  **nearestroadstationid** Lähimmän tieaseman tunniste 

*  **piclastmodified** kuvan edellisen päivityksen aikaleima sekä UTC että paikallisessa ajassa