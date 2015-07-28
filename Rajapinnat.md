Ajantasaiset sujuvuustiedot
	




| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

http://tie.digitraffic.fi/services/trafficFluency

Ajantasaiset matka-aikatiedot
	

http://tie.digitraffic.fi/services//journeyTime

Edellisen päivän sujuvuuden historiatiedot
	

http://tie.digitraffic.fi/services/dayData

Edellisen päivän 12 viikon keskimääräiset päivittäiset sujuvuustiedot
	

http://tie.digitraffic.fi/services/averageDayData

Ajantasaiset LAM-mittaustiedot
	

http://tie.digitraffic.fi/services/lamData

Ajantasaiset vapaat nopeudet
	

http://tie.digitraffic.fi/services/freeFlowSpeeds

Tiesääasemien ajantasaiset mittaustiedot
	

http://tie.digitraffic.fi/services/roadWeather

Tieasemien tilatiedot
	

http://tie.digitraffic.fi/services/roadStationStatuses

Kelikameroiden esiasetukset
	

http://tie.digitraffic.fi/services/cameraPresets

Tiejaksojen keliennusteet
	

http://tie.digitraffic.fi/services/roadConditions

Häiriötiedotteet
	

http://tie.digitraffic.fi/services/trafficDisorders




| Rajapinta                                                                    | Open   | Pro    | 
| ---------                                                                    | ----   | ---    | 
| Ajantasaiset sujuvuustiedot                                                  | kyllä | kyllä | 
| Ajantasaiset matka-aikatiedot                                                | ei     | kyllä | 
| Edellisen päivän sujuvuuden historiatiedot                                 | ei     | kyllä | 
| Edellisen päivän 12 viikon keskimääräiset päivittäiset sujuvuustiedot | ei     | kyllä | 
| Ajantasaiset LAM-mittaustiedot                                               | kyllä | kyllä | 
| Ajantasaiset vapaat nopeudet                                                 | kyllä | kyllä | 
| Tiesääasemien ajantasaiset mittaustiedot                                   | kyllä | kyllä | 
| Tieasemien tilatiedot                                                        | kyllä | kyllä | 
| Kelikameroiden esiasetukset                                                  | kyllä | kyllä | 
| Tiejaksojen keliennusteet                                                    | kyllä | kyllä | 
| Häiriötiedotteet                                                           | kyllä | kyllä | 
| Liikenneviraston FTP-palvelin                                                | ei     | kyllä | 

## Open Digitraffic

Avoin ja ilmainen kaikille. Käyttäjältä vaaditaan rajapintakyselyn otsikkotietoihin sovelluksen tai ohjelman nimi ja yhteystieto (sähköpostiosoite). Avoimet rajapinnat ovat näillä ehdoilla käytettävissä toistaiseksi. Palvelun tuottaja varaa oikeuden muutoksiin.

Julkisen Digitrafficin käyttäjien kysymykset tulee esittää wikisivustolla. Tätä varten jokaiselta sivulta löytyy Comments -ominaisuus. 

#### HTTP-otsakkeet

Open Digitrafficin käyttö ei vaadi asiakastilin luomista, mutta rajapintoja hyödyntävistä ohjelmista pidetään kirjaa SOAP-pyyntöön liitettävillä HTTP-otsakkeilla (HTTP header). Liitä SOAP-pyynnön mukaan seuraavat HTTP-otsakkeet:

*  DT-User-Agent: Rajapintaa käyttävän ohjelman nimi ja versio. Esim. TrafficApp 1.0

*  DT-Contact-Info: Ohjelman kehittäjän sähköpostiosoite, esim. trafficapp@trafficapp.fi
## Pro Digitraffic

Tiedon hyödyntäjien tulee tehdä hyödyntäjäsopimus Liikenneviraston (Finnish Transport Agency, FTA) kanssa palvelurajapinnan käyttöön ottamiseksi. Digitraffic -asiakaspalvelu valmistelee sopimuksen Liikennevirastolle käyttäen tiedon hyödyntäjän ilmoittamia tietoja. Seuraavasta linkistä voit ladata sopimuspohjan, jossa on myös merkitty asiakaspalvelun tarvitsemat tiedot. Tiedot lähetetään sähköpostilla Digitraffic -asiakaspalveluun. 


{{ :email.png?nolink&200 |}}

`<WRAP center round download 60%>`
{{:digitraffic_malli.pdf|Digitraffic -hyödyntäjäsopimuksen malli (pdf)}}
`</WRAP>`


`<WRAP center round box 60%>`

**Asiakaspalvelun tarvitsemat tiedot:**

*  Yritys: nimi, postiosoite

*  Yhteyshenkilö: nimi, puh., sähköposti

*  Allekirjoittaja(t): nimi, titteli
`</WRAP>`
