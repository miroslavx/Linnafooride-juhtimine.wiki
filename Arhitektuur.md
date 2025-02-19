---

## Arhitektuur

### Frontend (React/Vue.js)
**Selgitus:**
Frontend vastutab kasutajaliidese eest, mis võimaldab liiklusandmete reaalajas kuvamist ja süsteemi haldamist. Peamised funktsioonid:
- **Liiklusinfo visualiseerimine** kaardirakenduse kaudu.
- **Administratiivne juhtpaneel**, kus saab seadistada valgusfooride eelistusi ja vaadata statistikat.
- **Statistika ja aruandlus**, et analüüsida liiklusvooge ja teha otsuseid optimeerimiseks.

### Backend (Node.js)
**Selgitus:**
Backend haldab süsteemi loogikat ja suhtlust erinevate komponentidega:
- **REST API teenused**, mis vahendavad liiklusandmeid.
- **Andmetöötlus**, kus analüüsitakse sensoritest ja kaameratest saadud liiklusinfot.
- **Fooride juhtimise loogika**, mis määrab, millal ja kui kaua foor peaks põlema.
- **Reaalajas andmete töötlemine**, et süsteem saaks kiiresti reageerida muutuvatele liiklusoludele.

### Andmebaas (PostgreSQL)
**Selgitus:**
Andmebaasis salvestatakse kogu liiklusinfo:
- **Liiklusandmete kogumine**, et analüüsida ja optimeerida fooride tööd.
- **Statistika ja ajalooliste andmete säilitamine**, et teha tulevikus paremaid otsuseid.
- **Süsteemi logi**, et monitoorida süsteemi tööd ja leida vigu.

### Riistvara integratsioon
**Selgitus:**
Süsteem suhtleb erinevate füüsiliste seadmetega:
- **Liikluskaamerad** ja **andurid**, mis tuvastavad liiklusvoogusid.
- **Foorikontrollerid**, mis saavad käske süsteemilt ja reguleerivad valgussignaale.
- **IoT seadmed**, mis võimaldavad kaugjuhtimist ja monitooringut.

---
