# Spec 001 — Varaa pelipiste

## Tarina

Opiskelijana haluan varata yhden pelipisteen tai tyhjän huoneen tietyksi ajaksi ja nähdä, mikä on vapaana juuri nyt ja tänään, jotta pääsen pelaamaan eikä kukaan istu samalla koneella koko iltapäivää.

## Käsitteet

Sanasto ja kentät: `docs/domain.md`. Tässä ei uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|-----------|--------------|-----------------|
| Varaa pelipiste | Käyttäjä on opiskelija ilman estoa, vahvistettu sähköposti, ohjeet hyväksytty. Piste on toimiva, väli on aukioloaikana, rakeisuudessa ja kestorajoissa, ei päällekkäin varauksen, poissulkevan parin, tapahtuman tai tilavarauksen kanssa, ja käyttäjän päiväraja, tauko ja yksi-varaus-kerrallaan -raja pitävät. Vain pääkäyttäjä saa varata aukioloajan ulkopuolelta; horisontti koskee kaikkia. | Muotovirhe → 400. Väli, jonka alku ei ole ennen loppua tai joka ei osu rakeisuuteen → 422. Muu sääntö → 409 ja syy. |
| Varaa nyt | Sama kuin yllä; alku on kuluva rakeisuusjakso. | Sama kuin yllä. |
| Tee tilavaraus | Samat käyttäjän ehdot kuin yllä. Huoneessa ei ole aikavälillä yhtään varausta, tilavarausta eikä tapahtumaa. | Huone ei ole tyhjä → 409. Muut kuten yllä. |
| Peru varaus | Varaus ei ole alkanut eikä peruttu. Varaaja peruu omansa, ylläpitäjä kenen tahansa. Ylläpitäjän perumisesta lähtee varaajalle ilmoitus. | Alkanut tai jo peruttu → 409. Toisen varaus opiskelijana → 403. |
| Katso saatavuus / kartta | Aina, myös kirjautumatta. Vapaa / varattu / tapahtuma / rikki; ei varaajaa. | — |
| Katso omat varaukset | Kirjautunut opiskelija. Mukana päivän käyttö. | Ei kirjautunut → 401. |

## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n riveihin, ei kopiota:

- 1 (alku ennen loppua) — Aikaväli
- 3 (kesto ja rakeisuus) — Pelihuone
- 4 (aukioloajat; ei koske pääkäyttäjän varausta) — Pelihuone
- 5 (horisontti, kuluva jakso; koskee kaikkia rooleja) — Pelihuone
- 7 (rikki-tilaista ei varata) — Pelipiste
- 9 (peru vain ennen alkua, kerran) — Varaus
- 17 (sama piste ei kahdelle) — use case
- 18 (tapahtuman tai tilavarauksen aikana ei yksittäisvarauksia) — use case; ADR 0001
- 19 (yksi voimassa oleva varaus kerrallaan) — use case
- 20 (vähimmäistauko) — use case
- 21 (päiväraja) — use case
- 22 (esto, vahvistettu sähköposti, ohjeversio) — use case
- 30 (roolin oikeudet) — use case
- 31 (PS5 ja Switch 2 eivät päällekkäin) — use case
- 32 (tilavaraus vain tyhjään huoneeseen) — use case; ADR 0001
- 33 (perumisilmoitus, kun joku muu peruu) — use case

**Ei vielä:** säännöt 10, 11, 23 ja 26 ovat (!)-merkittyjä. Kunnes merkki poistetaan, `IsActive(now)` on tosi jokaiselle perumattomalle varaukselle, kuittausta ei vaadita eikä jäähyjä synny. Tämä on kirjattu `tilaus.md`:n Kysymättä jääneisiin.

## Hyväksymiskriteerit

Aloitustilanne on `docs/testaus.md`:n Testiaineisto-osio: nyt on maanantai 9.11.2026 klo 09.00, huone on auki ma–pe 8–18, ja varauksia ei ole. "Ti" on tiistai 10.11. Given kertoo vain poikkeaman.

1. **Given:** PC 1 on vapaa. **When:** 123 varaa PC 1:n ti 14.00–15.30. **Then:** varaus syntyy ja vastaus kertoo pisteen, aikavälin ja päivän käytön (1 h 30 min).
2. **Given:** 123:lla on varaus PC 1:lle ti 14.00–15.30. **When:** 456 varaa PC 1:n ti 15.00–16.00. **Then:** hylätään, 409, syy "pelipiste on jo varattu tälle ajalle".
3. **Given:** 123:lla on varaus PC 1:lle ti 14.00–15.30. **When:** 456 varaa PC 1:n ti 15.30–16.30. **Then:** varaus syntyy (loppu on yksinomainen).
4. **Given:** ylläpitäjän tapahtuma ti 16.00–18.00. **When:** 123 varaa PC 2:n ti 17.00–18.00. **Then:** hylätään, 409, syy "huoneessa on tapahtuma tällä ajalla".
5. **Given:** — **When:** 123 varaa PC 1:n ti 10.00–14.30. **Then:** hylätään, 409, syy "varaus ylittää enimmäiskeston".
6. **Given:** — **When:** 123 varaa PC 1:n ti 14.00–14.15. **Then:** hylätään, 409, syy "varaus on lyhyempi kuin vähimmäiskesto".
7. **Given:** — **When:** 123 varaa PC 1:n ti 14.07–14.52. **Then:** hylätään, 422 (ei rakeisuuden rajoilla).
8. **Given:** — **When:** 123 varaa PC 1:n ti 17.30–18.30. **Then:** hylätään, 409, syy "varaus ei ole aukioloajan sisällä".
9. **Given:** nyt on ma 9.11. 09.00. **When:** 123 varaa PC 1:n ma 11.1.2027 14.00–15.00. **Then:** hylätään, 409, syy "varaus on varaushorisontin ulkopuolella".
10. **Given:** PC 3 on rikki. **When:** 123 varaa PC 3:n ti 14.00–15.00. **Then:** hylätään, 409, syy "pelipiste on rikki".
11. **Given:** 123:lla on voimassa oleva varaus ti 14.00–15.00. **When:** 123 varaa PC 2:n ti 16.00–17.00. **Then:** hylätään, 409, syy "sinulla on jo voimassa oleva varaus".
12. **Given:** vähimmäistauko on asetettu 60 minuuttiin, ja kello on ti 15.05. 123:n varaus päättyi ti 15.00. **When:** 123 varaa ti 15.30–16.30. **Then:** hylätään, 409, syy "varausten välillä pitää olla vähintään 60 minuuttia".
13. **Given:** kello on ti 13.00, ja 123:n tämän päivän päättyneet varaukset ovat yhteensä 3 h 30 min. **When:** 123 varaa PC 1:n ti 14.00–15.00. **Then:** hylätään, 409, syy "päivän varausraja ylittyisi". Varaus 14.00–14.30 onnistuisi.
14. **Given:** 123:lla on voimassa oleva esto. **When:** 123 varaa PC 1:n ti 14.00–15.00. **Then:** hylätään, 409, syy "varaaminen on estetty".
15. **Given:** 123:lla on varaus ti 14.00–15.00. **When:** 123 peruu sen. **Then:** varaus on peruttu, syy "varaaja", päivän käyttö pienenee, eikä ilmoitusta lähde.
16. **Given:** 123:lla on varaus ma 08.30–09.30, ja nyt on ma 09.00. **When:** 123 peruu sen. **Then:** hylätään, 409, syy "varaus on jo alkanut".
17. **Given:** kello on ma 14.10, PC 1 on vapaa. **When:** 123 varaa "nyt" ma 14.00–15.00. **Then:** varaus syntyy (alku on kuluvassa rakeisuusjaksossa).
18. **Given:** 456 on varannut PC 1:n ma 09.00–10.00. **When:** kirjautumaton hakee saatavuuden. **Then:** PC 1 on "varattu", PC 3 on "rikki", eikä vastauksessa ole varaajan tietoja.
19. **Given:** rinnakkain kaksi pyyntöä PC 1:lle ti 14.00–15.00. **Then:** täsmälleen yksi onnistuu ja toinen saa 409.
20. **Given:** 123 on varannut PS5:n ti 14.00–16.00. **When:** 456 varaa Switch 2:n ti 15.00–17.00. **Then:** hylätään, 409, syy "toinen konsoli on varattu tälle ajalle". Saatavuus näyttää Switch 2:n varattuna ti 14.00–16.00.
21. **Given:** 123 on varannut PS5:n ti 14.00–16.00. **When:** 456 varaa PC 1:n ti 14.00–16.00. **Then:** varaus syntyy (pari koskee vain PS5:tä ja Switch 2:ta).
22. **Given:** huoneessa ei ole varauksia ti 10.00–12.00. **When:** 123 tekee tilavarauksen ti 10.00–12.00, ja sen jälkeen 456 varaa PC 2:n ti 11.00–12.00. **Then:** tilavaraus syntyy; 456:n varaus hylätään, 409, syy "huoneessa on tilavaraus tällä ajalla".
23. **Given:** 456:lla on varaus PC 2:lle ti 11.00–12.00. **When:** 123 tekee tilavarauksen ti 10.00–12.00. **Then:** hylätään, 409, syy "huone ei ole tyhjä tällä ajalla", eikä 456:n varausta peruta.
24. **Given:** 123:lla on varaus ti 14.00–15.00. **When:** ylläpitäjä A peruu sen selityksellä "laitehuolto". **Then:** varaus on peruttu syyllä "ylläpitäjä", 123 saa täsmälleen yhden ilmoituksen, jossa ovat piste, aika ja selitys, ja vastauksessa ilmoitus lähti: kyllä.
25. **Given:** huone on lauantaina suljettu. **When:** pääkäyttäjä S varaa PC 1:n la 14.00–16.00. **Then:** varaus syntyy (aukioloaika ei sido pääkäyttäjää). Sama pyyntö ylläpitäjältä A tai opiskelijalta 123 hylätään kuten kriteerissä 8.

Kriteerit 3, 5–8, 10, 15 (osittain) ja 16 ajetaan myös Domain-testeinä ilman HTTP:tä. Kriteeri 19 ajetaan tietokantaa vasten.

## Ei-tavoitteet

- Ei useamman pisteen varaamista kerralla; kaverit varaavat kukin itse tai tekevät tilavarauksen (kriteerit 11 ja 22).
- Ei kuittausta, raukeamista, etuajassa lopetusta eikä automaattista jäähyä ennen kuin (!)-merkit on poistettu.
- Ei varauksen jatkamista tässä specissä.
- Ei muistutuksia eikä ilmoitusta varaajan omasta perumisesta.
- Ei pelien asennusten, vikailmoitusten tai pelitoiveiden hallintaa.
- Ei kirjautumisen toteutusta; käyttäjä tulee valmiina laiteistunnosta.
- Ei käyttöliittymää; saatavuus ja kartta palauttavat vain tiedot.

## Tehtävät

Yksi askel per prompti. Jokaisella oma tarkistus.

1. **Domain: Aikaväli, Varausasetukset, Pelihuone, Pelipiste, poissulkeva pari, Varaus, Tapahtuman laji ja säännöt 1–7, 9.** Nyt-hetki parametrina; `IsActive(now)` ilman kuittausta. Valmis kun Domain-testit kriteereille 3, 5–8, 10 ja 16 ovat vihreät eikä Domain viittaa mihinkään.
2. **Domain: tallennuksen rajapinnat** Pelihuoneelle, Varaukselle, Tapahtumalle ja Käyttäjälle sekä `IEmailSender`: hae huone, hae pisteen ja parin voimassa olevat varaukset aikavälille, hae käyttäjän varaukset päivälle, hae huoneen tapahtumat aikavälille, tallenna. Valmis kun Application kääntyy niitä vasten ilman toteutusta.
3. **Application: varaa pelipiste** (säännöt 17–22, 30, 31) muistitallennuksella testissä. Valmis kun kriteerit 1–14, 17, 20, 21 ja 25 menevät läpi use case -testinä.
4. **Application: tilavaraus** (säännöt 18, 19, 21, 22, 32). Valmis kun kriteerit 22 ja 23 menevät läpi use case -testinä.
5. **Application: peru varaus, perumisilmoitus ja Saatavuus** (sääntö 33, `IsActive(now)` yhteinen). Valmis kun kriteerit 15, 16, 18 ja 24 menevät läpi use case -testinä ja `RecordingEmailSender` näyttää yhden viestin kriteerissä 24 ja nolla kriteerissä 15.
6. **Infrastructure: tallennus, kello ja sähköposti** PostgreSQL:lle ja SQLitelle, sis. rinnakkaisten pyyntöjen suojaus. Valmis kun sama use case -testi menee läpi SQLitea vasten, kriteeri 19 menee läpi ja Domain-projektissa ei ole tallennusviittausta.
7. **API: endpointit, DTO:t ja koodit** `docs/rajapinta.md`:n mukaan. Valmis kun kriteerit 1–25 menevät läpi HTTP:llä ja kriteeri 18 on tarkistettu vastauksesta.
8. **Siivous:** `arkkitehtuuri.md`:n Valmis-kohta luettu rivi riviltä diffiä vasten. Valmis kun jokaiseen lauseeseen voi osoittaa testin tai vastauksen.
