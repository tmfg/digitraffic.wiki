**HUOM :bangbang: Toiminnassa 31.8.2017 asti! Siirry käyttämään uusia REST/JSON-rajapintoja.**

Viesti sisältää LAM (Liikenteen Automaattinen Mittaus)–asemien mittaustiedot.

Viestissä on kullekin LAM-asemalle liikennemäärä molempiin suuntiin, ja mitattu 
keskinopeus molempiin suuntiin.

Viesti päivitetään, kun Liikenneviraston palvelimelta saadaan uudet LAM –asemien tiedot. 
Tyypillisesti siis **kerran 5 minuutissa.**

---

WSDL: http://tie.digitraffic.fi/sujuvuus/ws/lamData?wsdl 

IF: http://tie.digitraffic.fi/sujuvuus/ws/lamData

---

### Viestin kenttien selitykset:

*  **timestamp** viestin edellisen päivityksen aikaleima sekä UTC että paikallisessa ajassa

*  **laststaticdataupdate** aikaleima UTC-ajassa kertoo, milloin LAM -asemien staattiset tiedot on viimeksi päivitetty

*  **lamdata** yhden LAM aseman tiedot

*  **lamid** aseman tunniste

*  **measurementtime** yksittäisen aseman tietojen päivityshetki UTC ja paikallisessa ajassa

*   **trafficvolume1** 5 minuutin liikennemäärä suuntaan 1 (0 => 1-2 autoa/5 min, 5 => 5-6 autoa/5 min, jne.)

    1 on tierekisteriosoitteen mukaan kasvavaan suuntaan. Siis 4-tiellä Lahteen, jos ollaan Korsossa.

*   **trafficvolume2** 5 minuutin liikennemäärä suuntaan 2 (0 => 1-2 autoa/5 min, 5 => 5-6 autoa/5 min, jne.)

    2 on tierekisteriosoitteen mukaan laskevaan suuntaan. Siis 4-tiellä Helsinkiin, jos ollaan edelleen Korsossa.

*  **averagespeed1** keskinopeus suuntaan 1

*  **averagespeed2** keskinopeus suuntaan 2