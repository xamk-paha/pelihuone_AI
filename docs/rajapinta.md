# Rajapinta — pelihuoneen varausjärjestelmä

Tässä kuvataan specien 001–007 tarvitsemat reitit. Tekeminen, jolla ei ole speciä (uutiset, ohjeiden muokkaus, varauksen jatko), saa reittinsä, kun sen spec kirjoitetaan. Reittiä, jota täällä ei ole, ei keksitä.

## Versio

Kaikki reitit polun `api/v1` alla. Rikkova muutos (kenttä katoaa tai vaihtaa nimeä) on uusi versio, ei hiljainen muutos.

## Reitit

### Varaukset ja tapahtumat (specit 001 ja 002)

| Verbi ja polku | Tekeminen | Kuka |
|----------------|-----------|------|
| GET `huoneet/{id}/saatavuus` | Mikä on vapaana nyt ja tänään | Kaikki |
| GET `huoneet/{id}/kartta` | Huonekartan tiedot: saatavuus, sijainnit, tunnukset, naapurit | Kaikki |
| POST `varaukset` | Varaa pelipiste (myös "varaa nyt") | Opiskelija, ylläpitäjä, pääkäyttäjä |
| GET `varaukset` | Omat varaukset sivuina | Opiskelija |
| POST `varaukset/{id}/peru` | Peru varaus | Varaaja, ylläpitäjä |
| POST `tilavaraukset` | Varaa koko huone (tilavaraus) | Opiskelija |
| POST `tapahtumat` | Järjestä tapahtuma (tai sarja) | Ylläpitäjä, pääkäyttäjä |
| GET `tapahtumat` | Listaa tapahtumat ja tilavaraukset sivuina | Kaikki |
| POST `tapahtumat/{id}/peru` | Peru tapahtuma tai tilavaraus | Ylläpitäjä, tilavarauksen tekijä |

### Rikki-tila ja vikailmoitukset (spec 003)

| Verbi ja polku | Tekeminen | Kuka |
|----------------|-----------|------|
| PUT `pelipisteet/{id}/tila` | Merkitse rikki tai toimivaksi | Ylläpitäjä |
| POST `vikailmoitukset` | Ilmoita vika | Kirjautunut |
| GET `vikailmoitukset` | Listaa vikailmoitukset sivuina | Ylläpitäjä |
| POST `vikailmoitukset/{id}/kasittele` | Merkitse käsitellyksi | Ylläpitäjä |

### Estot (spec 004)

| Verbi ja polku | Tekeminen | Kuka |
|----------------|-----------|------|
| POST `estot` | Anna esto | Ylläpitäjä, pääkäyttäjä |
| POST `estot/{id}/kumoa` | Kumoa esto | Ylläpitäjä, pääkäyttäjä |
| GET `estot` | Listaa estot sivuina | Ylläpitäjä |
| GET `oma/esto` | Katso oma esto | Kirjautunut |

### Kirjautuminen ja oma tili (spec 005)

| Verbi ja polku | Tekeminen | Kuka |
|----------------|-----------|------|
| POST `kirjautuminen/koodi` | Pyydä kirjautumiskoodi | Kuka tahansa |
| POST `kirjautuminen` | Kirjaudu koodilla | Kuka tahansa |
| POST `oma/vahvista` | Vahvista sähköposti uudelleen koodilla | Kirjautunut |
| PUT `oma/nayttonimi` | Aseta näyttönimi | Kirjautunut |
| POST `oma/ohjeet/hyvaksy` | Hyväksy huoneen nykyiset ohjeet | Kirjautunut |
| GET `oma/istunnot` | Omat laiteistunnot | Kirjautunut |
| POST `istunnot/{id}/ulos` | Kirjaudu ulos yhdeltä laitteelta | Istunnon omistaja, ylläpitäjä |
| POST `kayttajat/{id}/istunnot/ulos` | Kirjaudu ulos kaikilta laitteilta | Käyttäjä itse, ylläpitäjä |

### Pelitoiveet (spec 006)

| Verbi ja polku | Tekeminen | Kuka |
|----------------|-----------|------|
| POST `pelitoiveet` | Esitä toive | Kirjautunut |
| GET `oma/pelitoiveet` | Omat toiveet sivuina | Kirjautunut |
| GET `pelitoiveet` | Listaa toiveet sivuina | Ylläpitäjä |
| POST `pelitoiveet/{id}/kasittele` | Hyväksy tai hylkää | Ylläpitäjä |

### Huoneen hallinta (spec 007)

| Verbi ja polku | Tekeminen | Kuka |
|----------------|-----------|------|
| PUT `huoneet/{id}/aukioloajat` | Aseta aukioloajat ja poikkeuspäivät | Ylläpitäjä |
| PUT `huoneet/{id}/varausasetukset` | Aseta varausasetukset | Ylläpitäjä |
| POST `huoneet/{id}/pelipisteet` | Lisää pelipiste | Ylläpitäjä |
| DELETE `pelipisteet/{id}` | Poista pelipiste | Ylläpitäjä |
| PUT `pelipisteet/{id}/naapurit` | Aseta naapurit | Ylläpitäjä |
| POST `huoneet/{id}/poissulkevat-parit` | Aseta poissulkeva pari | Ylläpitäjä |
| POST `pelit` | Lisää peli pelilistaan | Ylläpitäjä |
| GET `pelit` | Pelilista | Kaikki |
| POST `pelipisteet/{id}/asennukset` | Kirjaa asennus | Ylläpitäjä |
| DELETE `pelipisteet/{id}/asennukset/{peliId}` | Poista asennus | Ylläpitäjä |
| PUT `kayttajat/{id}/rooli` | Anna rooli | Pääkäyttäjä |

Rooli luetaan kirjautuneesta käyttäjästä (laiteistunto). Sarake kertoo, kenelle reitti on tarkoitettu; use case tarkistaa oikeuden (sääntö 30), ei endpoint.

## Kentät sanoina

Vastauksessa on nämä kentät, **ei muita**. Domain-oliota ei palauteta sellaisenaan.

| Reitti | Sisään | Ulos |
|--------|--------|------|
| Saatavuus | päivä (valinnainen, oletus tänään) | pelipisteet (tunnus, alusta, tila: vapaa / varattu / tapahtuma / rikki), seuraava muutoshetki |
| Kartta | — | saatavuus, sijainnit (x, y), naapurit, pohjakuvan osoite (voi puuttua) |
| Varaa | pelipisteen tunnus, alku, loppu | varauksen tunniste, pelipiste, aikaväli, päivän käyttö varauksen jälkeen |
| Omat varaukset | sivu, sivukoko | sivu, sivukoko, kokonaismäärä, varaukset (tunniste, pelipiste, aikaväli, peruttu, perumisen syy, selitys), päivän käyttö tänään |
| Peru varaus | selitys (valinnainen; ylläpitäjältä odotetaan) | tunniste, peruttu-hetki, perumisen syy, lähtikö ilmoitus (kyllä/ei) |
| Tilavaraus | alku, loppu | tilavarauksen tunniste, aikaväli, päivän käyttö varauksen jälkeen |
| Järjestä tapahtuma | nimi, alku, loppu, toistosääntö (valinnainen, sarjalle) | tapahtumien tunnisteet ja aikavälit, peruttujen varausten määrä, lähetettyjen ilmoitusten määrä |
| Listaa tapahtumat | sivu, sivukoko | sivu, sivukoko, kokonaismäärä, tapahtumat (tunniste, laji, nimi, aikaväli, peruttu) |
| Peru tapahtuma | — | tunniste, peruttu-hetki |
| Merkitse rikki / toimiva | tila (rikki / toimiva) | pelipiste, tila, tulevat voimassa olevat varaukset (tunniste, aikaväli) |
| Ilmoita vika | pelipisteen tunnus, kuvaus | ilmoituksen tunniste, luotu |
| Listaa vikailmoitukset | sivu, sivukoko | sivuina: tunniste, pelipiste, kuvaus, ilmoittaja (tunniste, näyttönimi), luotu, käsitelty |
| Anna esto | kohdekäyttäjä, alku, loppu (valinnainen), syy | tunniste, kohde, alku, loppu, syy, peruttujen varausten määrä |
| Listaa estot | sivu, sivukoko | sivuina: tunniste, kohde ja antaja (tunniste, näyttönimi), alku, loppu, syy, voimassa, kumottu |
| Oma esto | — | voimassa (kyllä/ei), syy, loppu — ei antajaa |
| Pyydä koodi | sähköposti | ei kenttiä (koodi ei koskaan vastauksessa) |
| Kirjaudu | sähköposti, koodi, laitteen kuvaus | istuntotunniste, käyttäjän tunniste, uusi käyttäjä (kyllä/ei) |
| Omat istunnot | — | istunnot (tunniste, laitteen kuvaus, luotu, viimeksi käytetty) — ei istuntotunnistetta |
| Esitä toive | pelin nimi, alusta | toiveen tunniste, luotu |
| Listaa toiveet | sivu, sivukoko | sivuina: tunniste, pelin nimi, alusta, toivoja ja käsittelijä (tunniste, näyttönimi), päätös |
| Käsittele toive | päätös (hyväksytty / hylätty) | tunniste, päätös, käsittelijä |
| Aseta aukioloajat | viikonpäivittäin alku ja loppu tai suljettu; poikkeuspäivät | tallennetut aukioloajat |
| Aseta varausasetukset | rakeisuus, vähimmäis- ja enimmäiskesto, tapahtuman enimmäiskesto, vähimmäistauko, horisontti, päiväraja | tallennetut asetukset |
| Lisää pelipiste | tunnus, alusta, sijainti (x, y), istumapaikat, esteetön | pelipisteen tunniste, tila |
| Kirjaa asennus | pelin tunniste | pelipiste, asennukset |
| Anna rooli | rooli | käyttäjän tunniste, rooli |

Varaajan nimeä tai sähköpostia ei ole kirjautumattoman eikä toisen opiskelijan vastauksessa. Tilavarauksen nimi on muille näkyvissä vain muodossa "tilavaraus". Ylläpitäjä näkee varaajan vain tapahtumien ja varausten hallinnassa.

## Virheet

Jokaisessa virheessä on `syy` (kebab-case-koodi, esim. `paallekkainen-varaus`) ja `viesti` suomeksi. Käyttöliittymä voi kääntää koodin englanniksi.

| Tilanne | Koodi | Miksi |
|---------|-------|-------|
| Puuttuva tai väärän tyyppinen kenttä | 400 | Muotovirhe tarkistetaan rajalla ennen use casea. |
| Ei kirjautunut | 401 | Reitti vaatii käyttäjän. |
| Kirjautunut, mutta rooli ei riitä, toisen varaus (sääntö 30), tai eston kohde on pääkäyttäjä tai antaja itse (sääntö 25) | 403 | Käyttäjä tunnetaan, oikeutta ei ole. |
| Pelipistettä, varausta tai tapahtumaa ei ole | 404 | Tunniste ei osu. |
| Sääntö hylkää: päällekkäisyys, toinen konsoli varattu, tapahtuma tai tilavaraus, huone ei ole tyhjä, kesto, aukioloaika, horisontti, päiväraja, tauko, esto (varaus tai kirjautuminen), rikki, jo peruttu, jo käsitelty tai alkanut, domain ei sallittu, koodi ei kelpaa, ristiriitaiset asetukset, tunnus käytössä, asennus ei sovi, viimeinen pääkäyttäjä | 409 | Pyyntö oli muodoltaan oikea, mutta tila ei salli sitä. Valittiin 409 eikä 422, koska kyse on aina tilasta, ei sisällöstä. |
| Aikaväli, jonka alku ei ole ennen loppua, tai väli joka ei osu rakeisuuteen | 422 | Sisältö on väärä, tila ei. Vain nämä kaksi tässä versiossa. |
| Liian monta kirjautumiskoodipyyntöä | 429 | Sääntö 27, reitti `kirjautuminen/koodi`. |

Sääntövirhe on **paluuarvo** use casesta, ei poikkeus. Rajalla se muuttuu koodiksi ja viestiksi, joka nimeää rikotun säännön asiakkaan sanoin ("pelipiste on jo varattu tälle ajalle", "toinen konsoli on varattu tälle ajalle", "tapahtuma on tällä ajalla"). Poikkeus jää yllätyksille: tietokanta ei vastaa.

Epäonnistunut perumisilmoituksen lähetys ei ole virhe: peruminen onnistuu, ja vastauksen "lähtikö ilmoitus" on ei.

## Paginaatio

Listat palautetaan sivuina: sivu, sivukoko, kokonaismäärä. Oletus 20, enintään 100. Saatavuutta ja karttaa ei sivuteta: pelipisteitä on kahdeksan, ja ne kuuluvat yhteen näkymään.

## Aika

Hetket kulkevat UTC:nä ISO 8601 -muodossa. Aukioloajat, poikkeuspäivät ja päiväraja tulkitaan huoneen paikallisena aikana (Europe/Helsinki).
