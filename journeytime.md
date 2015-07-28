# Ajantasaiset matka-aikatiedot

`<WRAP center round important 100%>`

**Digitraffic -tiedote 23.6.2014:** Matka-aikatietopalvelu uudistuu

Matka-aikatietopalvelu uudistuu kesän 2014 aikana. Nykyisestä kamerapohjaisesta järjestelmästä siirrytään mobiiliverkon seurantaan pohjautuvaan palveluun, jota täydennetään GPS-pohjaisella tiedolla.

Uudistus aiheuttaa matka-aika- ja sujuvuustiedon tuotannossa katkoksen heinäkuun alusta alkaen. Uusi palvelu aloittaa toimintansa koekäyttövaiheella heinäkuun aikana. Tiedon hyödyntäminen Digitrafficin kautta säilyy pitkälti ennallaan, mutta voi vaatia pieniä muutoksia rajapintoja hyödyntävissä ohjelmissa. Käytännössä Muutokset tuovat mahdollisuuden välittää enemmän tiedon laatua kuvailevaa informaatiota. Uudistuksen yhteydessä matka-aikalinkkien verkko muuttuu. Uusi palvelu sisältää matka-aikalinkkejä huomattavasti nykyistä palvelua enemmän.

**Päivitys tiedotteeseen - 24.11.2014**

Uusi matka-aikatietopalvelu avataan tiedon hyödyntäjille vuoden 2015 alkupuolella.

**Päivitys tiedotteeseen - 10.2.2015**

Osa pääkaupunkiseudun vanhoista matka-aikalinkeistä on otettu uudelleen käyttöön Digitraffic -palvelussa. Kyseiset linkit jatkavat tiedon tuottamista myös jatkossa uuden matka-aikatietopalvelun tuottamien tietojen ohella. Ns. PKS-järjestelmän matka-aikalinkit ovat linkkinumeroiltaan 1-3 numeroisia (alle 1000).

`</WRAP>`
Viesti sisältää kullekin linkille viimeisimmän 5 minuutin mediaanimatka-ajan sekunteina, ja 
tiedon siitä milloin mediaani on päivitetty.

Viesti päivitetään aina kun uutta mediaanidataa on vastaanotettu MTP:stä, eli **noin kerran 
minuutissa.** Jos MTP ei lähetä uutta dataa normaalisti, viestin päivitysväli on vastaavasti 
pitempi.

`<WRAP left round alert 80%>`

**OpenDigitraffic**

rajattu avoimen käyttöoikeuden ulkopuolelle. Rajapintaan ei pääsyä.

Vastaava, mutta laajempi sisältö tarjolla rajapinnasta: [Ajantasaiset sujuvuustiedot](trafficfluency)
`</WRAP>`

`<WRAP left round info 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/journeyTime?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/journeyTime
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

*  **linkstat** yhden linkin tiedot

*  **linkno** linkin tunniste

*  **measurementtime** yksittäisen mediaanitiedon päivityshetki UTC ja paikallisessa ajassa

*  **medianjourneytime** 5 minuutin matka-aikamediaani sekunteina

*  **nobs** monestako yksittäisestä havainnosta mediaani on laskettu. 
    * **-1** = havaintojen lukumäärä ei tiedossa.


----


{{fbc>}}
