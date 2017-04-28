**HUOM :bangbang: Toiminnassa 31.8.2017 asti! Siirry käyttämään uusia REST/JSON-rajapintoja.**

Viesti sisältää viimeisimmät häiriötiedotteet datex2-formaatissa. 



Tiedotteiden hakuun on kaksi web service -operaatiota
`
Häiriötiedoterajapintaan tehty kutsu ilman maxAge-elementtiä palauttaa viimeisen 100 minuutin aikana julkaistut häiriötiedotekutsut. Häiriötiedoterajapinnan kutsu maxAge-elementin kanssa palauttaa uusimmat häiriötiedotteet n minuutin ajalta.

Uudet häiriötiedotteet käydään hakemassa **kolmen minuutin** välein Liikenneviraston palvelimelta.

---

WSDL: http://tie.digitraffic.fi/sujuvuus/ws/trafficDisorders?wsdl

IF: http://tie.digitraffic.fi/sujuvuus/ws/trafficDisorders

---

### Datex2.2.1 skeema käytössä 16.9.2015 asti

Liikennevirasto käyttää häiriötiedoterajapinnassa [muutettua Datex2.2.1-skeemaa](../../../metadata/blob/60298d76b0471e7486857f79672a67bffe643bc6/schema/DATEXIISchema_2_2_1_with_definitions_FI.xsd), joka on saatavissa osoitteesta

https://github.com/finnishtransportagency/metadata/blob/60298d76b0471e7486857f79672a67bffe643bc6/schema/DATEXIISchema_2_2_1_with_definitions_FI.xsd

### Datex 2.3 skeema 16.9.2015 alkaen

Liikennevirasto käyttää häiriötiedoterajapinnassa [Datex2 2.3 -skeemaa](https://raw.githubusercontent.com/finnishtransportagency/metadata/master/schema/DATEXIISchema_2_2_3_with_definitions.xsd), joka on saatavissa osoitteesta

https://raw.githubusercontent.com/finnishtransportagency/metadata/master/schema/DATEXIISchema_2_2_3_with_definitions.xsd


### Alert-C -pisteistö

http://www.liikennevirasto.fi/avoindata/tietoaineistot/tmc-paikannusnimisto

### Viestin kenttien selitykset:

*  **published** julkaisuaikaleima sekä UTC että paikallisessa ajassa

*  **d2LogicalModel** datex2 häiriötiedote. 
    * Viestin koko rakenne löytyy http://www.datex2.eu/