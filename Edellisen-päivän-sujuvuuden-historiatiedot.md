
> Osa pääkaupunkiseudun vanhoista matka-aikalinkeistä on otettu uudelleen käyttöön Digitraffic -palvelussa. Kyseiset linkit jatkavat tiedon tuottamista myös jatkossa uuden matka-aikatietopalvelun tuottamien tietojen ohella. Ns. PKS-järjestelmän matka-aikalinkit ovat linkkinumeroiltaan 1-3 numeroisia (alle 1000).

Viesti sisältää kullekin linkille edellisen vuorokauden mediaanitiedot: matka-ajan, 
keskinopeuden ja sujuvuusluokan. Viesti sisältää kullekin linkille kaikki edellisen 
vuorokauden 5 minuutin mediaanit, eli maksimissaan 1440 kappaletta per linkki.

Viesti päivitetään eräajotyyppisesti kerran vuorokaudessa. Päivitetty viesti on haettavissa 
02:30 Suomen aikaa.

Viestin suuresta koosta johtuen viestiä ei kannata (tarpeettomasti, kun **päivitys on kerran 
vuorokaudessa**) hakea toistuvasti samana päivänä.



    WSDL: http://tie.digitraffic.fi/services/dayData?wsdl

    IF: http://tie.digitraffic.fi/services/dayData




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

*  **linkstat** yhden linkin tiedot. Attribuutti linkno = linkin tunniste

*  **d** sisältää yhden minuutin tiedot, attribuutit:
    * **m** minuutin indeksi vuorokauden sisällä. 0 = 00:00, 60 = 01:00, 1439 = 23:59
    * **tt** 5 minuutin mediaanimatka-aika sekunneissa 
    * **sp** keskinopeus km/h
    * **fc** = sujuvuusluokka, katso 3.1

*  **nobs** monestako yksittäisestä havainnosta mediaani on laskettu. 
    * **-1** = havaintojen lukumäärä ei tiedossa


