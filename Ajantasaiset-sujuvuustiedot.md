**HUOM :bangbang: Toiminnassa 31.8.2017 asti! Siirry käyttämään uusia REST/JSON-rajapintoja.**

# Ajantasaiset sujuvuustiedot

> Osa pääkaupunkiseudun vanhoista matka-aikalinkeistä on otettu uudelleen käyttöön Digitraffic -palvelussa. Kyseiset linkit jatkavat tiedon tuottamista myös jatkossa uuden matka-aikatietopalvelun tuottamien tietojen ohella. Ns. PKS-järjestelmän matka-aikalinkit ovat linkkinumeroiltaan 1-3 numeroisia (alle 1000).


Viesti sisältää kullekin linkille viimeisimmän 5 minuutin mediaanimatka-ajan sekunteina, 
vastaavan keskinopeuden, sujuvuusluokan, ja tiedon siitä milloin tiedot on päivitetty.

Viesti päivitetään aina kun uutta mediaanidataa on vastaanotettu MTP:stä, eli **noin kerran 
minuutissa**. Jos MTP ei lähetä uutta dataa normaalisti, viestin päivitysväli on vastaavasti 
pitempi.

---

WSDL: http://tie.digitraffic.fi/sujuvuus/ws/trafficFluency?wsdl

IF: http://tie.digitraffic.fi/sujuvuus/ws/trafficFluency

---

### Viestin kenttien selitykset:

*  **timestamp** viestin edellisen päivityksen aikaleima sekä UTC että paikallisessa ajassa

*  **laststaticdataupdate** aikaleima UTC-ajassa kertoo, milloin linkkien staattiset tiedot on viimeksi päivitetty

*  **linkstat** yhden linkin tiedot

*  **linkno** linkin tunniste

*  **measurementtime** yksittäisen mediaanitiedon päivityshetki UTC ja paikallisessa ajassa

*  **journeytimenow** 5 minuutin matka-aikamediaani sekunteina

*  **midspeednow** edellisestä laskettu keskinopeus km/h desimaalilukuna

*  **fluencyclassnow** sujuvuusluokan numero
    * **1** = liikenne seisoo
    * **2** = liikenne pysähtelee
    * **3** = liikenne hidasta
    * **4** = liikenne jonoutunut
    * **5** = liikenne sujuvaa

*  **nobs** monestako yksittäisestä havainnosta mediaani on laskettu. 
    * **-1** = havaintojen lukumäärä ei tiedossa

