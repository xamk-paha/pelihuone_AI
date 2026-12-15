# Spec 004 — Estot: jäähy ja porttikielto

## Tarina

Ylläpitäjänä haluan antaa opiskelijalle jäähyn tai porttikiellon varaamiseen ja kumota sen, jotta sääntöjä rikkova ei voi varata. Hän voi silti yhä kirjautua ja nähdä eston syyn.

## Käsitteet

Sanasto ja kentät: `docs/domain.md` (Esto `Suspension`). Jäähy on esto, jolla on loppu, ja porttikielto esto ilman loppua. Tässä ei uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|-----------|--------------|-----------------|
| Anna esto | Ylläpitäjä tai pääkäyttäjä estää kenet tahansa muun kuin pääkäyttäjän. Kohde ei ole antaja itse. Syy ei tyhjä, ja loppu puuttuu (porttikielto) tai on alun jälkeen. Kohteen alkamattomat varaukset perutaan syyllä "esto", ja käynnissä oleva varaus jää voimaan. | Muotovirhe tai tyhjä syy → 400. Loppu ei ole alun jälkeen → 422. Kohde on pääkäyttäjä, kohde on oma itse tai opiskelija antaa → 403. Kohdetta ei ole → 404. |
| Kumoa esto | Ylläpitäjä tai pääkäyttäjä. Estoa ei ole jo kumottu. Perutut varaukset eivät palaa. | Jo kumottu → 409. Rooli ei riitä → 403. Estoa ei ole → 404. |
| Listaa estot | Ylläpitäjä. Sivuina. Kohde ja antaja näkyvät tunnisteena ja näyttönimenä. Voimassa-tieto lasketaan nyt-hetkestä. | Opiskelija → 403. |
| Katso oma esto | Kirjautunut käyttäjä. Voimassa olevan eston syy ja loppu, tai tieto siitä, ettei estoa ole. | Ei kirjautunut → 401. |

## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n riveihin, ei kopiota:

- 9 (peru vain ennen alkua, kerran) — Varaus; eston tekemä perutus kulkee tämän kautta
- 16 (esto voimassa alusta loppuun tai toistaiseksi, ellei kumottu; syy pakollinen) — Esto
- 22 (estetty ei varaa eikä kirjaudu koodilla) — use case; varaaminen jo specissä 001, tässä todennetaan, ja kirjautumisen esto tulee kriteeriin 19
- 25 (ylläpitäjä ja pääkäyttäjä estävät kenet tahansa paitsi pääkäyttäjän; ei itseään; esto peruu alkamattomat) — use case
- 30 (roolin oikeudet) — use case

Samalle käyttäjälle voi olla useampi esto. `domain.md` ei kiellä sitä, ja sääntö 22 kysyy vain, onko yksikin voimassa.

**Ei vielä:** sääntö 23 (automaattinen jäähy poisjäänneistä) on (!)-merkitty. Tässä specissä esto syntyy vain ylläpitäjän tai pääkäyttäjän antamana.

**Ennen toteutusta:**
- "Eston voi kumota vain kerran" ei ole sanottu säännössä 16, vaikka kumottu-kenttä on Eston omaa dataa. Tarkennus lisätään sääntöön 16 ennen tehtävää 1. Siihen asti kriteeri 14 odottaa.
- Kumoamisen oikeudelle ei ole omaa riviä. Tämä spec olettaa, että kumoaminen noudattaa sääntöä 25 samoin kuin antaminen. Vahvista ennen tehtävää 3.
- Säännön 25 hylkäykset (väärä kohderooli, oma itse) saavat tässä 403:n, koska kyse on oikeudesta eikä tilasta. Valinta on kirjattu `rajapinta.md`:n Virheet-osioon, ja reitit ovat sen osiossa Estot.

## Hyväksymiskriteerit

Aloitustilanne on `docs/testaus.md`:n Testiaineisto-osio. Opiskelijat 123 ja 456, ylläpitäjät A ja B, pääkäyttäjä S. Nyt on maanantai 9.11.2026 klo 09.00, ellei toisin sanota.

1. **Given:** 123:lla ei ole varauksia. **When:** A antaa 123:lle jäähyn ma 09.00 – seuraava ma 09.00 syyllä "sääntörikkomus". **Then:** esto syntyy, ja vastaus kertoo tunnisteen, kohteen, alun, lopun, syyn ja peruttujen varausten määrän 0.
2. **Given:** 123:lla on varaus PC 1:lle tiistaina 14.00–15.00. **When:** A antaa 123:lle eston. **Then:** esto syntyy, 123:n varaus on peruttu syyllä "esto", ja vastaus kertoo yhden perutun varauksen.
3. **Given:** kello 14.30, ja 123:n varaus PC 1:lle 14.00–15.00 on käynnissä. **When:** A antaa 123:lle eston. **Then:** esto syntyy, käynnissä oleva varaus on yhä voimassa, ja peruttujen määrä on 0.
4. **Given:** 123:lla on voimassa oleva esto. **When:** 123 varaa PC 1:n. **Then:** hylätään, 409, syy "varaaminen on estetty".
5. **Given:** kriteerin 1 jäähy. **When:** kello siirretään seuraavaan maanantaihin 10.00 ja 123 varaa PC 1:n 14.00–15.00. **Then:** varaus syntyy.
6. **Given:** A on antanut 123:lle porttikiellon ilman loppua. **When:** kello siirretään 60 päivää eteenpäin ja 123 varaa. **Then:** hylätään, 409, syy "varaaminen on estetty".
7. **Given:** — **When:** A antaa 123:lle eston ilman syytä. **Then:** hylätään, 400.
8. **Given:** — **When:** A antaa eston, jonka loppu on ennen alkua. **Then:** hylätään, 422.
9. **Given:** — **When:** A antaa eston ylläpitäjälle B syyllä "sääntörikkomus". **Then:** esto syntyy.
10. **Given:** — **When:** A antaa eston pääkäyttäjälle S. **Then:** hylätään, 403, syy "pääkäyttäjää ei voi estää".
11. **Given:** — **When:** S antaa eston itselleen. **Then:** hylätään, 403.
12. **Given:** — **When:** opiskelija 123 antaa eston 456:lle. **Then:** hylätään, 403.
13. **Given:** kriteerin 2 tilanne. **When:** A kumoaa 123:n eston ja 123 varaa PC 1:n tiistaina 16.00–17.00. **Then:** esto on kumottu, uusi varaus syntyy, eikä kriteerissä 2 peruttu varaus palaa.
14. **Given:** esto on jo kumottu. **When:** A kumoaa sen uudelleen. **Then:** hylätään, 409, syy "esto on jo kumottu". *(Odottaa sääntöriviä, ks. Ennen toteutusta.)*
15. **Given:** S on antanut eston ylläpitäjälle B. **When:** A kumoaa sen. **Then:** esto on kumottu (kumoaminen ei riipu antajasta).
16. **Given:** 123:lla on kriteerin 1 jäähy. **When:** 123 katsoo oman estonsa ja hakee saatavuuden. **Then:** vastaus kertoo syyn "sääntörikkomus" ja lopun, eikä antajan tietoja. Saatavuus vastaa normaalisti.
17. **Given:** kriteerien 1 ja 9 estot. **When:** A listaa estot. **Then:** molemmat ovat listassa, voimassa-tieto on tosi, kohde ja antaja näkyvät tunnisteena ja näyttönimenä, eikä vastauksessa ole sähköpostia.
18. **Given:** käyttäjää 999 ei ole. **When:** A antaa eston 999:lle. **Then:** hylätään, 404.
19. **Given:** 123:lla on kriteerin 1 jäähy, ja hän on pyytänyt kirjautumiskoodin uudelle laitteelle. **When:** hän kirjautuu oikealla koodilla. **Then:** hylätään, 409, syy "kirjautuminen on estetty", vastaus kertoo eston syyn ja lopun, eikä laiteistuntoa synny. Kun kello siirretään jäähyn yli, kirjautuminen onnistuu.

Kriteerit 5, 6, 8 ja 13 (voimassaolo) ajetaan myös Domain-testeinä Eston omana sääntönä, ja kriteeri 3 Varauksen säännön 9 kautta.

## Ei-tavoitteet

- Ei automaattista jäähyä poisjäänneistä ennen kuin säännön 23 (!)-merkki on poistettu.
- Ei ilmoitusta estetylle (sähköposti, Discord, push).
- Esto ei mitätöi jo avattuja laiteistuntoja; niillä voi selata ja katsoa oman eston. Uusi kirjautuminen hylätään (kriteeri 19).
- Ei perutun varauksen palautusta, kun esto kumotaan tai päättyy.
- Ei eston muokkausta eikä pidentämistä. Esto kumotaan, ja tilalle annetaan uusi.
- Ei valitusmenettelyä, estotilastoja eikä varaushistoriaa.

## Tehtävät

Yksi askel per prompti. Jokaisella oma tarkistus.

1. **Domain: Esto (`Suspension`) ja sääntö 16:** voimassa nyt-hetkellä (`IsActiveAt(now)`), kumoa kerran, syy pakollinen. Valmis kun Domain-testit kriteereille 5, 6, 8, 13 ja 14 ovat vihreät.
2. **Domain: tallennuksen rajapinnat:** tallenna esto, hae esto tunnisteella, hae käyttäjän estot, hae huoneen estot sivuina, hae käyttäjän alkamattomat varaukset. Jos spec 001 on tehty, käyttäjän estojen haku on jo olemassa, joten tarkista se. Valmis kun Application kääntyy niitä vasten.
3. **Application: anna ja kumoa esto** (`Suspend`, `LiftSuspension`; säännöt 25 ja 30, perutus säännön 9 kautta) muistitallennuksella. Valmis kun kriteerit 1–3, 7–15 ja 18 menevät läpi use case -testinä. Kriteeri 19 tehdään kirjaudu koodilla -use caseen (spec 005), kun se on olemassa.
4. **Application: listaa estot ja katso oma esto.** Varaa-use case käyttää samaa `IsActiveAt(now)`-metodia. Valmis kun kriteerit 4–6, 16 ja 17 menevät läpi use case -testinä.
5. **Infrastructure: tallennus estoille.** Esto ja perutukset tallennetaan yhtenä yksikkönä. Valmis kun samat use case -testit menevät läpi tietokantaa vasten.
6. **API: reitit `docs/rajapinta.md`:n mukaan** (osio Estot). Valmis kun kriteerit 1–19 menevät läpi HTTP:llä ja kriteerit 16–17 on tarkistettu vastauksesta.
