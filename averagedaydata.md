# Edellisen päivän 12 viikon keskimääräiset päivittäiset sujuvuustiedot 

`<WRAP center round important 100%>`

**Digitraffic -tiedote 23.6.2014:** Matka-aikatietopalvelu uudistuu

Matka-aikatietopalvelu uudistuu kesän 2014 aikana. Nykyisestä kamerapohjaisesta järjestelmästä siirrytään mobiiliverkon seurantaan pohjautuvaan palveluun, jota täydennetään GPS-pohjaisella tiedolla.

Uudistus aiheuttaa matka-aika- ja sujuvuustiedon tuotannossa katkoksen heinäkuun alusta alkaen. Uusi palvelu aloittaa toimintansa koekäyttövaiheella heinäkuun aikana. Tiedon hyödyntäminen Digitrafficin kautta säilyy pitkälti ennallaan, mutta voi vaatia pieniä muutoksia rajapintoja hyödyntävissä ohjelmissa. Käytännössä Muutokset tuovat mahdollisuuden välittää enemmän tiedon laatua kuvailevaa informaatiota. Uudistuksen yhteydessä matka-aikalinkkien verkko muuttuu. Uusi palvelu sisältää matka-aikalinkkejä huomattavasti nykyistä palvelua enemmän.

**Päivitys tiedotteeseen - 24.11.2014**

Uusi matka-aikatietopalvelu avataan tiedon hyödyntäjille vuoden 2015 alkupuolella.

`</WRAP>`
Viesti sisältää edelliselle vuorokaudelle laskettuja keskimääräisiä sujuvuustietoja. Tiedot on 
laskettu 12 edellisen viikon tietojen perusteella. Esimerkiksi tiistaina viesti sisältää 
maanantain sujuvuustiedot, jotka on laskettu 12 edellisen maanantain perusteella. 

Viestissä on kullekin linkille keskimääräiset sujuvuustiedot edellisen vuorokauden joka 
minuutille. Samaan tapaan kuin ”edellisen päivän sujuvuuden historiatiedot” –viestissä, 
kullekin linkille on tietoja 1440 kappaletta.

Viesti päivitetään eräajotyyppisesti kerran vuorokaudessa. Päivitetty viesti on haettavissa 
03:00 Suomen aikaa. Viestin suuresta koosta johtuen viestiä ei saa (tarpeettomasti, kun **päivitys on kerran 
vuorokaudessa**) hakea toistuvasti samana päivänä.

`<WRAP left round alert 80%>`

**OpenDigitraffic**

rajattu avoimen käyttöoikeuden ulkopuolelle. Rajapintaan ei pääsyä.

Käyttäjä voi itse muodostaa historiatiedot.
`</WRAP>`

`<WRAP left round info 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/averageDayData?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/averageDayData

`</WRAP>`



`<WRAP left round download 100%>`
{{http://www.infotripla.fi/digitraffic/docs/LocationData.XML|Matka-aikalinkkien staattinen tieto (XML)}}
`</WRAP>`

`<WRAP left round download 100%>`
{{http://www.infotripla.fi/digitraffic/docs/staticinformation.xsd|Staattisen tiedon skeemakuvaus (XSD)}}
`</WRAP>`

`<WRAP left round download 100%>`
{{:linkkiverkosto.pdf|Matka-aikalinkkiverkoston yleiskuvaus karttapohjalla (PDF)}}
`</WRAP>`


### Viestin kenttien selitykset:

*  **timestamp** viestin edellisen päivityksen aikaleima sekä UTC että paikallisessa ajassa

*  **laststaticdataupdate** aikaleima UTC-ajassa kertoo, milloin linkkien staattiset tiedot on viimeksi päivitetty

*  **weekday** kertoo minkä viikonpäivän tiedoista on kyse. Viikonpäivän nimi englanniksi.

*  **linkstat** yhden linkin tiedot. Attribuutti linkno = linkin tunniste

*  **d** sisältää yhden minuutin tiedot, attribuutit:
    * **m** minuutin indeksi vuorokauden sisällä. 0 = 00:00, 60 = 01:00, 1439 = 23:59
    * **tt** 5 minuutin mediaanimatka-aika sekunneissa 
    * **sp** keskinopeus km/h


----





{{fbc>}}
