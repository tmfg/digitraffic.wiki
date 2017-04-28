**HUOM :bangbang: Toiminnassa 31.8.2017 asti! Siirry käyttämään uusia REST/JSON-rajapintoja.**

Viesti sisältää kulloinkin voimassa olevat vapaat nopeudet sekä linkeille että LAM –
asemille.

Kun linkki tai LAM –asema vaihtuu talvinopeusrajoituksesta kesänopeuksiin tai päinvastoin, 
viestin sisältö muuttuu. 

**Viesti päivitetään eräajotyyppisesti kerran vuorokaudessa**. Päivitetty viesti on haettavissa 
03:30 Suomen aikaa.

---

WSDL: http://tie.digitraffic.fi/sujuvuus/ws/freeFlowSpeeds?wsdl
    
IF: http://tie.digitraffic.fi/sujuvuus/ws/freeFlowSpeeds

---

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