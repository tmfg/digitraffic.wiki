# Tieliikenteen Digitraffic uudistuu

Tieliikenteen Digitraffic-palvelu uudistuu syksyn aikana. Uudistuksen tavoitteena on lopettaa vanha sopimusperusteinen Pro Digitraffic -palvelu ja tuoda rajapinnan osoitteisto digitraffic.fi -domainin alle. Rajapinnan kehitystä jatketaan myöhemmin syksyllä uusilla rajapintatyypeillä ja tietosisällöillä. Digitrafficin koko tietosisältö on jatkossa saatavilla avoimen datan periaatteiden mukaisesti Creative Commons 4.0 Nimeä -käyttöluvalla.


### Uusi vs. vanha rajapinta

Uuden rajapinnan keskeisimmät erot vanhoihin Pro- ja Open DIgitraffic -palveluihin verrattuna ovat:

* uusi osoitteisto. Rajapinnat löytyvät jatkossa http://tie.digitraffic.fi -osoitteen takaa
* kirjautumista ei enää tarvita: Uudistuksen myötä uusia rajapintoja voi käyttää ilman basic-authentikaatiota, ws-authentikaatiota tai erityisiä header-parametrejä.

### Kelikamerakuvat

Kelikameroiden jakelupalvelimen osoite tulee muuttumaan. Uusi jakeluosoite ei ole vielä varmistunut, mutta se tulee näkymään normaalisti kelikameroiden esiasetus-viestien baseUrl-parametrissä.

### Häiriötiedoterajapinta

Häiriötiedoterajapinnan toiminnallisuus tulee muuttumaan. Häiriötiedoterajapintaan tehty kutsu ilman maxAge-elementtiä palauttaa 100 vimeisen minuutin aikana julkaistut häiriötiedotekutsut. Häiriötiedoterajapinnan kutsu maxAge-elementin kanssa toimii kuten ennenkin.

### Aikataulu

Alkuperäisen aikataulun mukaan uudistetun rajapinnan oli tarkoitus avautua testikäyttöön heinäkuussa 2015 ja vanhojen rajapintojen lopettaa toimintansa 31.8.2015. Uudistustyö on osoittautunut arvioitua haasteellisemmaksi ja vanhat rajapintaosoitteet jatkavat toimintaansa vielä syyskuun 2015 ajan.
Ilmoitamme uusien rajapintaosoitteiden avautumisesta [Google-keskusteluryhmässä](https://groups.google.com/forum/#!forum/roaddigitrafficfi) ja [Liikenneviraston www-sivuilla](http://www.liikennevirasto.fi/avoindata).
Kannattaa myös tutustua uuden rajapinnan wiki-sivustoon: https://github.com/finnishtransportagency/digitraffic/wiki

 
### Uuden rajapinnan osoitteet

| Rajapinta                                                                    | url   |     | 
| ---------                                                                    | ----   | ---    | 
| Ajantasaiset sujuvuustiedot                                                  | http://tie.digitraffic.fi/sujuvuus/ws/trafficFluency |  | 
| Ajantasaiset matka-aikatiedot                                                | http://tie.digitraffic.fi/sujuvuus/ws//journeyTime     |  | 
| Edellisen päivän sujuvuuden historiatiedot                                 | http://tie.digitraffic.fi/sujuvuus/ws/dayData     |  | 
| Edellisen päivän 12 viikon keskimääräiset päivittäiset sujuvuustiedot | http://tie.digitraffic.fi/sujuvuus/ws/averageDayData     |  | 
| Ajantasaiset LAM-mittaustiedot                                               | http://tie.digitraffic.fi/sujuvuus/ws/lamData |  | 
| Ajantasaiset vapaat nopeudet                                                 | http://tie.digitraffic.fi/sujuvuus/ws/freeFlowSpeeds |  | 
| Tiesääasemien ajantasaiset mittaustiedot                                   | http://tie.digitraffic.fi/sujuvuus/ws/roadWeather |  | 
| Tieasemien tilatiedot                                                        | http://tie.digitraffic.fi/sujuvuus/ws/roadStationStatuses |  | 
| Kelikameroiden esiasetukset                                                  | http://tie.digitraffic.fi/sujuvuus/ws/cameraPresets |  | 
| Tiejaksojen keliennusteet                                                    | http://tie.digitraffic.fi/sujuvuus/ws/roadConditions |  | 
| Häiriötiedotteet                                                           | http://tie.digitraffic.fi/sujuvuus/ws/trafficDisorders |  | 


Lisätietoja: digitraffic@liikennevirasto.fi