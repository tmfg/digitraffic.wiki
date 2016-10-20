# Digitrafficin data-rajapinnat

### Swagger API-dokumentaatio and hiekkalaatikko data-rajapintojen testaamiseen
> [http://tie.digitraffic.fi/api/v1/metadata/documentation/](https://tie.digitraffic.fi/api/v1/data/documentation/swagger-ui.html#/data)


### Kelikamerat

> [http://tie.digitraffic.fi/api/v1/data/camera-data/camera-data](http://tie.digitraffic.fi/api/v1/data/camera-data/camera-data)
>
> [http://tie.digitraffic.fi/api/v1/data/camera-data/{id}](http://tie.digitraffic.fi/api/v1/data/camera-data/{id})

Viesti sisältää kaikkien julkisten kelikameroiden tiedot ja osoitteen mistä kelikamerakuvat löytyvät. Esim. esiasennon C0150201 kuva löytyy osoitteesta [http://weathercam.digitraffic.fi/C0150201.jpg](http://weathercam.digitraffic.fi/C0150201.jpg).

### Ajantasaiset linkkien sujuvuustiedot sisältäen matka-aikatiedot

> [http://tie.digitraffic.fi/api/v1/data/fluency-current](http://tie.digitraffic.fi/api/v1/data/fluency-current)
>
> [http://tie.digitraffic.fi/api/v1/data/fluency-current/{id}](http://tie.digitraffic.fi/api/v1/data/fluency-current/{id})

Viesti sisältää kullekin linkille viimeisimmän 5 minuutin mediaanimatka-ajan sekunteina, vastaavan keskinopeuden, sujuvuusluokan, ja tiedon siitä milloin tiedot on päivitetty.

Viesti päivitetään aina kun uutta mediaanidataa on vastaanotettu MTP:stä, eli noin kerran minuutissa. Jos MTP ei lähetä uutta dataa normaalisti, viestin päivitysväli on vastaavasti pitempi.

### Edellisen päivän sujuvuuden historiatiedot

> [http://tie.digitraffic.fi/api/v1/data/fluency-history-previous-day](http://tie.digitraffic.fi/api/v1/data/fluency-history-previous-day)
>
> [http://tie.digitraffic.fi/api/v1/data/fluency-history-previous-day/{id}](http://tie.digitraffic.fi/api/v1/data/fluency-history-previous-day/{id})

Viesti sisältää kullekin linkille edellisen vuorokauden mediaanitiedot: matka-ajan, keskinopeuden ja sujuvuusluokan. Viesti sisältää kullekin linkille kaikki edellisen vuorokauden 5 minuutin mediaanit, eli maksimissaan 1440 kappaletta per linkki.

Viesti päivitetään eräajotyyppisesti kerran vuorokaudessa. Päivitetty viesti on haettavissa 02:30 Suomen aikaa.

Viestin suuresta koosta johtuen viestiä ei kannata (tarpeettomasti, kun päivitys on kerran vuorokaudessa) hakea toistuvasti samana päivänä.

### Sujuvuuden historiatiedot halutulta kuulta
> [http://tie.digitraffic.fi/api/v1/data/fluency-history/{id}?year={year}&month={month}](http://tie.digitraffic.fi/api/v1/data/fluency-history/{id}?year={year}&month={month})

Viesti sisältää halutun linkin yhden kuukauden kaikki historiatiedot.

### Ajantasaiset vapaat nopeudet

> [http://tie.digitraffic.fi/api/v1/data/free-flow-speeds](http://tie.digitraffic.fi/api/v1/data/free-flow-speeds)
>
> [http://tie.digitraffic.fi/api/v1/data/free-flow-speeds/link/{id}](http://tie.digitraffic.fi/api/v1/data/free-flow-speeds/link/{id})
> 
> [http://tie.digitraffic.fi/api/v1/data/free-flow-speeds/tms/{id}](http://tie.digitraffic.fi/api/v1/data/free-flow-speeds/tms/{id})

Viesti sisältää kulloinkin voimassa olevat vapaat nopeudet sekä linkeille että LAM – asemille.

Kun linkki- tai LAM–asema vaihtuu talvinopeusrajoituksesta kesänopeuksiin tai päinvastoin, viestin sisältö muuttuu.

Viesti päivitetään eräajotyyppisesti kerran vuorokaudessa. Päivitetty viesti on haettavissa 03:30 Suomen aikaa.

### Ajantasaiset LAM mittaustiedot

> [http://tie.digitraffic.fi/api/v1/data/tms-data](http://tie.digitraffic.fi/api/v1/data/tms-data)
>
> [http://tie.digitraffic.fi/api/v1/data/tms-data/{id}](http://tie.digitraffic.fi/api/v1/data/tms-data/{id})

Viesti sisältää LAM (Liikenteen Automaattinen Mittaus)–asemien mittaustiedot.

Viestissä on kullekin LAM-asemalle liikennemäärä molempiin suuntiin, ja mitattu keskinopeus molempiin suuntiin.

Tietoa päivitetään lähes reaaliaikaisesti, mutta ulospäin tarjottavaa viestiä pidetään välimuistissa minuutin ajan ts. se päivittyy minuutin välein.

### Tiesääasemien ajantasaiset mittaustiedot

> [http://tie.digitraffic.fi/api/v1/data/weather-data](http://tie.digitraffic.fi/api/v1/data/weather-data)
>
> [http://tie.digitraffic.fi/api/v1/data/weather-data/{id}](http://tie.digitraffic.fi/api/v1/data/weather-data/{id})

Viesti sisältää tiesääasemien viimeisimmät mittaustiedot.

Viestissä on kullekin tiesääasemalle kyseisen aseman anturiarvot.

Tietoa päivitetään lähes reaaliaikaisesti, mutta ulospäin tarjottavaa viestiä pidetään välimuistissa minuutin ajan ts. se päivittyy minuutin välein.

# Digitraffic-palveluiden metadatat

Kamera-, LAM- ja tiesääasemien metadata tarjotaan [GeoJSON formaatissa](https://tools.ietf.org/html/rfc7946).

### Swagger API-dokumentaatio and hiekkalaatikko metadata-rajapintojen testaamiseen.

> [http://tie.digitraffic.fi/api/v1/metadata/documentation/](https://tie.digitraffic.fi/api/v1/metadata/documentation/swagger-ui.html#/metadata)

### Kelikameroiden tiedot ja esiasennot

> [http://tie.digitraffic.fi/api/v1/metadata/camera-stations](http://tie.digitraffic.fi/api/v1/metadata/camera-stations)

Viesti sisältää kelikameroiden staattiset tiedot ja esiasennot

### Keliennusteiden tiejaksot
> [http://tie.digitraffic.fi/api/v1/metadata/forecast-sections](http://tie.digitraffic.fi/api/v1/metadata/forecast-sections)

Viesti sisältää keliennusteiden tiejaksojen staattiset tiedot.

### LAM-pisteiden staattiset tiedot
> [http://tie.digitraffic.fi/api/v1/metadata/tms-stations](http://tie.digitraffic.fi/api/v1/metadata/tms-stations)

Viesti sisältää LAM-asemien staattiset tiedot.

### LAM-asemien anturit
> [http://tie.digitraffic.fi/api/v1/metadata/tms-sensors](http://tie.digitraffic.fi/api/v1/metadata/tms-sensors)

Viesti sisältää LAM-asemien antureiden staattiset tiedot.

### Tiesääasemat
> [http://tie.digitraffic.fi/api/v1/metadata/weather-stations](http://tie.digitraffic.fi/api/v1/metadata/weather-stations)

Viesti sisältää tiesääasemien staattiset tiedot.

### Tiesääasemien anturit
> [http://tie.digitraffic.fi/api/v1/metadata/weather-sensors](http://tie.digitraffic.fi/api/v1/metadata/weather-sensors)

Viesti sisältää tiesääasemien antureiden staattiset tiedot.