# REST/JSON-rajapinnat

Rajapintakuvaukset löytyvät [Swagger-dokumentaatiosta](https://meri.digitraffic.fi/api/v1/metadata/documentation/swagger-ui.html)

Sekä metadataa että dataa päivitetään reaaliaikaisesti.

# WebSocket-rajapinnat

Laivojen sijainteja voi kuunnella WebSocket-rajapinnoista:

Kaikkien laivojen seuraaminen
> ws://meri-test.digitraffic.fi/api/v1/plain-websockets/locations

Yhden laivan seuraaminen mmsi:n perusteella
> ws://localhost:9001/api/v1/plain-websockets/locations/{mmsi}
