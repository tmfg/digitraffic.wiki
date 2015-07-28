# Tieasemien tilatiedot

Viesti sisältää kaikien asematyyppien keruun ja anturilaskennan onnistumistiedon. Aseman 
tila annetaan LAM-asemia lukuunottamatta kaikille asematyypeille.

Viesti päivitetään kun Liikenneviraston palvelimelta saadaan uudet tilatiedot. Tyypillisesti 
siis **kerran 5 minuutissa**.

`<WRAP left round info 80%>`

**OpenDigitraffic**

WSDL: http://open.digitraffic.fi/services/roadStationStatuses?wsdl

IF: http://open.digitraffic.fi/services/roadStationStatuses

`</WRAP>`

`<WRAP left round info 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/roadStationStatuses?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/roadStationStatuses

`</WRAP>`





### Viestin kenttien selitykset:

*  **timestamp** viestin edellisen päivityksen aikaleima sekä UTC että paikallisessa ajassa
*  **roadstationstatusesdata** tieasemien tilatiedot
*  **roadstation** yhden tieaseman tilatiedot
*  **stationid** tieaseman tunniste
*  **roadstationstatus** tieaseman tila
*  **conditioncode** tieaseman tilan koodi
    * **0** = kunnossa
    * **1** = ongelmia tai vikaepäily
    * **2** = vahvistettu vika
    * **3** = vahvistettu, mutta ei korjata lähiaikoina
    * **4** = korjauspyyntö lähetetty
    * **5** = korjaushuolt  tehty
    * **6** = korjaus keskeytetty
*  **stationdatacollectionstatus** aseman keruun ja anturilaskennan onnistumistieto
*  **statuscode** tieaseman keruun ja anturilaskennan tilan koodi
    * **-1** = asema ei ole keruussa
    * **0** = keruu ja anturilaskenta onnistuivat
    * **1** = anturilaskennassa ongelmia (joku anturi ei saanut arvoa)
    * **2** = keruu ei onnistunut yhteyslaitteen puuttumisen vuoksi
    * **3** = asemaan ei saatu yhteyttä
    * **4** = linja varattu
    * **5** = yhteys syntyi, mutta asemalta ei saatu dataa
*  **updated** tilan päivitysajankohta


----





{{fbc>}}
