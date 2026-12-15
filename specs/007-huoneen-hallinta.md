# Spec 007 — Huoneen hallinta: asetukset, pelipisteet, pelit ja roolit

## Tarina

Ylläpitäjänä haluan muuttaa aukioloaikoja ja varausasetuksia, lisätä ja poistaa pelipisteitä sekä kirjata pelit ja asennukset itse, koska asiakas vaatii, että jokaista sääntöä voi muuttaa ilman ohjelmointia. Pääkäyttäjänä haluan nimittää uusia ylläpitäjiä, jotta opiskelijakunnan vaihtuvat vastuuhenkilöt saavat oikeudet ilman, että kukaan muuttaa konfiguraatiota.

## Käsitteet

`docs/domain.md` (Pelihuone, Aukioloajat, Poikkeuspäivä, Varausasetukset, Pelipiste, Naapuri, Poissulkeva pari, Peli, Asennus, Rooli). Ei uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|-----------|--------------|-----------------|
| Aseta aukioloajat ja poikkeuspäivät | Ylläpitäjä. Jokaiselle viikonpäivälle yksi aikaväli tai suljettu; aukioloaika ei ylitä keskiyötä. Olemassa olevat varaukset jäävät voimaan. | Muotovirhe → 400. Opiskelija → 403. Sääntö hylkää → 409 ja syy. |
| Aseta varausasetukset | Ylläpitäjä. Asetukset ovat johdonmukaiset (sääntö 2). Olemassa olevat varaukset jäävät voimaan. | Muotovirhe → 400. Opiskelija → 403. Ristiriitaiset asetukset → 409 ja syy; vanhat asetukset pysyvät. |
| Lisää pelipiste | Ylläpitäjä. Tunnus on huoneessa yksilöllinen, alusta on PC, PS5 tai Switch 2. Uusi piste on toimiva. | Muotovirhe → 400. Opiskelija → 403. Tunnus käytössä → 409. |
| Aseta naapurit / poissulkeva pari | Ylläpitäjä. Molemmat pisteet ovat samassa huoneessa, eikä piste ole oma naapurinsa tai parinsa. Tieto tallentuu molempiin suuntiin. | Opiskelija → 403. Pistettä ei ole → 404. Sääntö hylkää → 409. |
| Poista pelipiste | Ylläpitäjä. Pisteellä ei ole tulevia voimassa olevia varauksia. | Opiskelija → 403. Pistettä ei ole → 404. Tulevia varauksia → 409 (merkitse rikki sen sijaan). |
| Lisää peli pelilistaan | Ylläpitäjä. Nimi ei tyhjä, vähintään yksi alusta. | Muotovirhe → 400. Opiskelija → 403. |
| Kirjaa tai poista asennus | Ylläpitäjä. Peli tukee pisteen alustaa, eikä samaa peliä ole jo kirjattu pisteelle. | Opiskelija → 403. Peliä tai pistettä ei ole → 404. Sääntö hylkää → 409. |
| Anna rooli | Pääkäyttäjä. Kohde on olemassa. Muutoksen jälkeen pääkäyttäjiä on vähintään yksi. | Ylläpitäjä tai opiskelija → 403. Kohdetta ei ole → 404. Viimeinen pääkäyttäjä menettäisi roolin → 409. |

## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n riveihin:

- 2 (varausasetukset johdonmukaiset) — Varausasetukset (arvo)
- 6 (tunnus yksilöllinen; naapuruus ja pari symmetrisiä, ei itseensä, sama huone) — Pelihuone
- 8 (asennus vain tuetulle alustalle, ei kahdesti) — Pelipiste
- 28 (pistettä, jolla on tulevia varauksia, ei poisteta) — use case
- 29 (pääkäyttäjiä vähintään yksi) — use case
- 30 (asetukset, pisteet ja pelit ylläpitäjälle; roolit vain pääkäyttäjälle) — use case

Roolien jako (asetukset ylläpitäjälle, roolit pääkäyttäjälle) on oletus (`havainnot.md`, Roolien jako). Jos askel riippuu siitä, kysy.

## Hyväksymiskriteerit

Aloitustilanne on `docs/testaus.md`:n Testiaineisto-osio: nyt on maanantai 9.11.2026 klo 09.00. "Ti" on tiistai 10.11. Ylläpitäjä A, pääkäyttäjä S (ainoa pääkäyttäjä), opiskelijat 123 ja 456.

1. **Given:** — **When:** A asettaa aukioloajaksi ma–pe 08.00–20.00, ja sen jälkeen 123 varaa PC 1:n ti 18.00–19.00. **Then:** asetus tallentuu, ja varaus syntyy.
2. **Given:** — **When:** 123 asettaa aukioloajat. **Then:** hylätään, 403.
3. **Given:** 123:lla on varaus PC 1:lle ti 14.00–15.00. **When:** A merkitsee tiistain suljetuksi poikkeuspäivänä. **Then:** poikkeuspäivä tallentuu, ja 123:n varaus on yhä voimassa.
4. **Given:** enimmäiskesto on 4 h. **When:** A asettaa vähimmäiskestoksi 5 h. **Then:** hylätään, 409, syy "varausasetukset ovat ristiriidassa", ja vähimmäiskesto on yhä 30 min.
5. **Given:** rakeisuus on 15 min. **When:** A asettaa vähimmäiskestoksi 40 min. **Then:** hylätään, 409, syy "kesto ei ole rakeisuuden monikerta".
6. **Given:** — **When:** A lisää pelipisteen PC 7 (PC). **Then:** piste syntyy toimivana, ja saatavuus näyttää sen vapaana.
7. **Given:** — **When:** A lisää pelipisteen tunnuksella PC 1. **Then:** hylätään, 409, syy "tunnus on jo käytössä".
8. **Given:** — **When:** A asettaa PC 1:n naapuriksi PC 2:n. **Then:** PC 1:n naapureissa on PC 2, ja PC 2:n naapureissa on PC 1.
9. **Given:** — **When:** A asettaa poissulkevaksi pariksi PC 1 – PC 1. **Then:** hylätään, 409, syy "piste ei voi olla oma parinsa".
10. **Given:** 123:lla on varaus PC 1:lle ti 14.00–15.00. **When:** A poistaa PC 1:n. **Then:** hylätään, 409, syy "pelipisteellä on tulevia varauksia", ja PC 1 on yhä olemassa.
11. **Given:** PC 4:llä ei ole varauksia. **When:** A poistaa PC 4:n. **Then:** piste on poistettu, eikä se näy saatavuudessa.
12. **Given:** — **When:** A lisää pelilistaan pelin "Counter-Strike 2" alustalle PC ja kirjaa sen asennukseksi PC 1:lle. **Then:** peli on pelilistassa, ja PC 1:n asennuksissa on Counter-Strike 2.
13. **Given:** kriteerin 12 peli. **When:** A kirjaa sen asennukseksi PS5:lle. **Then:** hylätään, 409, syy "peli ei tue pisteen alustaa".
14. **Given:** kriteerin 12 asennus. **When:** A kirjaa saman pelin PC 1:lle uudelleen. **Then:** hylätään, 409, syy "peli on jo kirjattu tälle pisteelle".
15. **Given:** — **When:** S antaa 456:lle roolin Ylläpitäjä. **Then:** 456:n rooli on Ylläpitäjä.
16. **Given:** S on ainoa pääkäyttäjä. **When:** S vaihtaa oman roolinsa Ylläpitäjäksi. **Then:** hylätään, 409, syy "pääkäyttäjiä pitää olla vähintään yksi".
17. **Given:** — **When:** A antaa 456:lle roolin Ylläpitäjä. **Then:** hylätään, 403.

Kriteerit 4, 5, 7–9 ja 13–14 ajetaan myös Domain-testeinä (säännöt 2, 6 ja 8). Kriteerit 10, 11 ja 16 ovat use case -sääntöjä (28, 29).

## Ei-tavoitteet

- Ei olemassa olevien varausten perumista tai siirtoa, kun asetukset, aukioloajat tai pisteet muuttuvat.
- Ei pelipisteen siirtoa toiseen huoneeseen eikä uuden huoneen luontia.
- Ei pohjakuvan latausta; sijainti annetaan lukuina.
- Ei asennusten etäasennusta koneille: asennus on pelkkä kirjaus.
- Ei sallittujen domainien hallintaa API:n kautta (konfiguraatiosta, ks. spec 005).
- Ei asetusmuutosten historiaa.

## Tehtävät

Yksi askel per prompti. Jokaisella oma tarkistus.

1. **Domain: säännöt 2, 6 ja 8** Varausasetuksiin, Pelihuoneeseen ja Pelipisteeseen. *Jos spec 001 on tehty, Varausasetukset ja Pelihuone ovat jo olemassa — lisää vain puuttuvat säännöt.* Valmis kun Domain-testit kriteereille 4, 5, 7–9, 13 ja 14 ovat vihreät.
2. **Domain: tallennuksen rajapinnat:** tallenna huone ja asetukset, hae pisteen tulevat varaukset, tallenna peli, laske pääkäyttäjät, tallenna käyttäjän rooli. Valmis kun Application kääntyy niitä vasten.
3. **Application: asetukset ja pelipisteet** (säännöt 28, 30) muistitallennuksella. Valmis kun kriteerit 1–11 menevät läpi use case -testinä.
4. **Application: pelit, asennukset ja roolit** (säännöt 29, 30). Valmis kun kriteerit 12–17 menevät läpi use case -testinä.
5. **Infrastructure: tallennus** pelipisteille, naapureille, pareille, peleille, asennuksille ja rooleille. Valmis kun samat use case -testit menevät läpi SQLitea vasten.
6. **API: reitit `docs/rajapinta.md`:n mukaan** (osio Huoneen hallinta). Valmis kun kriteerit 1–17 menevät läpi HTTP:llä.
