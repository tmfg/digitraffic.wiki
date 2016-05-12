`Huom! Tämä rajapinta ei ole tällä hetkellä käytössä!`

> Osa pääkaupunkiseudun vanhoista matka-aikalinkeistä on otettu uudelleen käyttöön Digitraffic -palvelussa. Kyseiset linkit jatkavat tiedon tuottamista myös jatkossa uuden matka-aikatietopalvelun tuottamien tietojen ohella. Ns. PKS-järjestelmän matka-aikalinkit ovat linkkinumeroiltaan 1-3 numeroisia (alle 1000).

Viesti sisältää edelliselle vuorokaudelle laskettuja keskimääräisiä sujuvuustietoja. Tiedot on 
laskettu 12 edellisen viikon tietojen perusteella. Esimerkiksi tiistaina viesti sisältää 
maanantain sujuvuustiedot, jotka on laskettu 12 edellisen maanantain perusteella. 

Viestissä on kullekin linkille keskimääräiset sujuvuustiedot edellisen vuorokauden joka 
minuutille. Samaan tapaan kuin ”edellisen päivän sujuvuuden historiatiedot” –viestissä, 
kullekin linkille on tietoja 1440 kappaletta.

Viesti päivitetään eräajotyyppisesti kerran vuorokaudessa. Päivitetty viesti on haettavissa 
03:00 Suomen aikaa. Viestin suuresta koosta johtuen viestiä ei saa (tarpeettomasti, kun **päivitys on kerran 
vuorokaudessa**) hakea toistuvasti samana päivänä.

---

WSDL: (http://tie.digitraffic.fi/sujuvuus/ws/averageDayData?wsdl)
    
IF: (http://tie.digitraffic.fi/sujuvuus/ws/averageDayData)

---

### Viestin kenttien selitykset:

*  **timestamp** viestin edellisen päivityksen aikaleima sekä UTC että paikallisessa ajassa

*  **laststaticdataupdate** aikaleima UTC-ajassa kertoo, milloin linkkien staattiset tiedot on viimeksi päivitetty

*  **weekday** kertoo minkä viikonpäivän tiedoista on kyse. Viikonpäivän nimi englanniksi.

*  **linkstat** yhden linkin tiedot. Attribuutti linkno = linkin tunniste

*  **d** sisältää yhden minuutin tiedot, attribuutit:
    * **m** minuutin indeksi vuorokauden sisällä. 0 = 00:00, 60 = 01:00, 1439 = 23:59
    * **tt** 5 minuutin mediaanimatka-aika sekunneissa 
    * **sp** keskinopeus km/h
