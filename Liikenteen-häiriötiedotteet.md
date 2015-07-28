
Viesti sisältää viimeisimmät häiriötiedotteet datex2-formaatissa. 



Tiedotteiden hakuun on kaksi web service -operaatiota
`
Häiriötiedoterajapintaan tehty kutsu ilman maxAge-elementtiä palauttaa viimeisen 100 minuutin aikana julkaistut häiriötiedotekutsut. Häiriötiedoterajapinnan kutsu maxAge-elementin kanssa palauttaa uusimmat häiriötiedotteet n minuutin ajalta.

Uudet häiriötiedotteet käydään hakemassa **kolmen minuutin** välein Liikenneviraston palvelimelta.


    WSDL: http://tie.digitraffic.fi/services/trafficDisorders?wsdl

    IF: http://tie.digitraffic.fi/services/trafficDisorders


[Datex2.2.1 skeema](../../../metadata/blob/60298d76b0471e7486857f79672a67bffe643bc6/schema/DATEXIISchema_2_2_1_with_definitions_FI.xsd)


Liikennevirasto käyttää häiriötiedoterajapinnassa [muutettua Datex2.2.1-skeemaa](../../../metadata/blob/60298d76b0471e7486857f79672a67bffe643bc6/schema/DATEXIISchema_2_2_1_with_definitions_FI.xsd), joka on saatavissa osoitteesta

    https://github.com/finnishtransportagency/metadata/blob/60298d76b0471e7486857f79672a67bffe643bc6/schema/DATEXIISchema_2_2_1_with_definitions_FI.xsd


{{:alertc.pdf|Ohje Alert-C -pisteistön käytöstä}}


### Viestin kenttien selitykset:

*  **published** julkaisuaikaleima sekä UTC että paikallisessa ajassa

*  **d2LogicalModel** datex2 häiriötiedote. 
    * Viestin koko rakenne löytyy http://www.datex2.eu/

