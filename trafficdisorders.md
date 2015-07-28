# Häiriötiedot

Viesti sisältää viimeisimmät häiriötiedotteet datex2-formaatissa. 
`<WRAP left round important 100%>`

**Pro ja Open**:
Tiedotteiden hakuun on kaksi web service -operaatiota

*  Operaatio joka palauttaa uusimman liikennetiedotteen

*  Operaatio joka palauttaa uusimmat liikennetiedotteet n minuutin ajalta (maksimi 100 minuuttia)
`</WRAP>`


Uudet häiriötiedotteet käydään hakemassa **kolmen minuutin** välein Liikenneviraston palvelimelta.

`<WRAP left round box 80%>`

**OpenDigitraffic**

Open ja Pro -puolen rajapinnat samoja. Pyydä kaikille avoimen rajapinnan tunnukset sähköpostilla [asiakaspalvelusta](yhteystiedot).

`</WRAP>`

`<WRAP left round box 80%>`

**ProDigitraffic**

WSDL: http://stp.gofore.com/sujuvuus/ws/trafficDisorders?wsdl

IF: http://stp.gofore.com/sujuvuus/ws/trafficDisorders

`</WRAP>`

`<WRAP left round download 100%>`
[Datex2.2.1 skeema](https///github.com/finnishtransportagency/metadata/blob/60298d76b0471e7486857f79672a67bffe643bc6/schema/DATEXIISchema_2_2_1_with_definitions_FI.xsd)

{{:datex2-web_service.pdf|rajapintakuvaus (PDF)}}

{{:alertc.pdf|Ohje Alert-C -pisteistön käytöstä}}

`</WRAP>`


### Viestin kenttien selitykset:

*  **published** julkaisuaikaleima sekä UTC että paikallisessa ajassa

*  **d2LogicalModel** datex2 häiriötiedote. 
    * Viestin koko rakenne löytyy http://www.datex2.eu/

{{fbc>}}
