# Ajantasaiset vapaat nopeudet

`<WRAP center round important 100%>`
Digitraffic -tiedote 23.6.2014: Matka-aikatietopalvelu uudistuu

Matka-aikatietopalvelu uudistuu kesän 2014 aikana. Nykyisestä kamerapohjaisesta järjestelmästä siirrytään mobiiliverkon seurantaan pohjautuvaan palveluun, jota täydennetään GPS-pohjaisella tiedolla.

Uudistus aiheuttaa matka-aika- ja sujuvuustiedon tuotannossa katkoksen heinäkuun alusta alkaen. Uusi palvelu aloittaa toimintansa koekäyttövaiheella heinäkuun aikana. Tiedon hyödyntäminen Digitrafficin kautta säilyy pitkälti ennallaan, mutta voi vaatia pieniä muutoksia rajapintoja hyödyntävissä ohjelmissa. Käytännössä Muutokset tuovat mahdollisuuden välittää enemmän tiedon laatua kuvailevaa informaatiota. Uudistuksen yhteydessä matka-aikalinkkien verkko muuttuu. Uusi palvelu sisältää matka-aikalinkkejä huomattavasti nykyistä palvelua enemmän. 
`</WRAP>`
Viesti sisältää kulloinkin voimassa olevat vapaat nopeudet sekä linkeille että LAM –
asemille.

Kun linkki tai LAM –asema vaihtuu talvinopeusrajoituksesta kesänopeuksiin tai päinvastoin, 
viestin sisältö muuttuu. 

**Viesti päivitetään eräajotyyppisesti kerran vuorokaudessa**. Päivitetty viesti on haettavissa 
03:30 Suomen aikaa.


`<WRAP left round info 80%>`

**OpenDigitraffic**

WSDL: http://open.digitraffic.fi/services/freeFlowSpeeds?wsdl

IF: http://open.digitraffic.fi/services/freeFlowSpeeds

`</WRAP>`

`<WRAP left round info 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/freeFlowSpeeds?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/freeFlowSpeeds

`</WRAP>`






### Viestin kenttien selitykset:

*  **timestamp** viestin edellisen päivityksen aikaleima sekä UTC että paikallisessa ajassa

*  **lastlamstaticdataupdate** aikaleima UTC-ajassa kertoo, milloin LAM asemien staattiset tiedot on viimeksi päivitetty

*  **lastlinkstaticdataupdate** aikaleima UTC-ajassa kertoo, milloin linkkien staattiset tiedot on viimeksi päivitetty

*  **linkdynamicdata** linkkien vapaat nopeudet

*  **linkstat** yhden linkin tiedot

*  **linkno** linkin tunniste

*  **freeflowspeed** vapaa nopeus

*  **lamdynamicdata** LAM asemien vapaat nopeudet

*  **lamstat** yhden LAM aseman tiedot

*  **lamid** aseman tunniste

*  **freeflowspeed1** vapaa nopeus suuntaan 1

*  **freeflowspeed2** vapaa nopeus suuntaan 2

----



{{fbc>}}
