# Metadatan rajapinnat (REST/JSON)

Metadatat päivitetään yleisesti kaksi kertaa vuorokaudessa ja asemien statustiedot tunnin välein.

Kamera-, LAM- ja tiesääasemien metadata tarjotaan [GeoJSON formaatissa](https://tools.ietf.org/html/rfc7946). Koordinaati ovat WGS84 desimaali -muodossa.

## Swagger API-dokumentaatio and hiekkalaatikko metadata-rajapintojen testaamiseen.

> [http://tie.digitraffic.fi/api/v1/data/documentation/swagger-ui.html#/metadata](https://tie.digitraffic.fi/api/v1/data/documentation/swagger-ui.html#/metadata)

## Kelikameroiden tiedot ja esiasennot

> [http://tie.digitraffic.fi/api/v1/metadata/camera-stations](http://tie.digitraffic.fi/api/v1/metadata/camera-stations)

Viesti sisältää kelikameroiden staattiset tiedot ja esiasennot

## Keliennusteiden tiejaksot (Ei tällä hetkellä jaossa)
> [http://tie.digitraffic.fi/api/v1/metadata/forecast-sections](http://tie.digitraffic.fi/api/v1/metadata/forecast-sections)

Viesti sisältää keliennusteiden tiejaksojen staattiset tiedot.

## LAM-pisteiden staattiset tiedot
> [http://tie.digitraffic.fi/api/v1/metadata/tms-stations](http://tie.digitraffic.fi/api/v1/metadata/tms-stations)

Viesti sisältää LAM-asemien staattiset tiedot.

## LAM-asemien anturit
> [http://tie.digitraffic.fi/api/v1/metadata/tms-sensors](http://tie.digitraffic.fi/api/v1/metadata/tms-sensors)

Viesti sisältää LAM-asemien antureiden staattiset tiedot.

## Tiesääasemat
> [http://tie.digitraffic.fi/api/v1/metadata/weather-stations](http://tie.digitraffic.fi/api/v1/metadata/weather-stations)

Viesti sisältää tiesääasemien staattiset tiedot.

## Tiesääasemien anturit
> [http://tie.digitraffic.fi/api/v1/metadata/weather-sensors](http://tie.digitraffic.fi/api/v1/metadata/weather-sensors)

Viesti sisältää tiesääasemien antureiden staattiset tiedot.

***

# Tiejaksojen hakeminen

Tiejaksojen tiedot löytyvät Liikenneviraston [Lataus- ja katselupalvelun](http://www.liikennevirasto.fi/avoindata/katselu-lataus) WFS-rajapinnasta.

## WFS-rajapinta
> https://julkinen.liikennevirasto.fi/inspirepalvelu/wfs?request=getcapabilities

## Tieosoiteverkko JSON-muodossa WFS-rajapinnasta
> https://julkinen.liikennevirasto.fi/inspirepalvelu/wfs?request=getfeature&&VERSION=2.0.0&OUTPUTFORMAT=json&TYPENAMES=avoin:tieosoiteverkko&SRSNAME=EPSG:3067

## Datan kuvailu
> https://extranet.liikennevirasto.fi/inspirepalvelu/avoin/wfs?SERVICE=WFS&REQUEST=DescribeFeaturetype&VERSION=2.0.0&TYPENAME=avoin:tieosoiteverkko

## Geoserverin dokumentaatiossa on WFS:n käyttöön yleistä ohjeistusta
> http://docs.geoserver.org/latest/en/user/services/wfs/reference.html
## Datasettien tarkempia kuvauksia
> http://www.liikennevirasto.fi/avoindata/tietoaineistot