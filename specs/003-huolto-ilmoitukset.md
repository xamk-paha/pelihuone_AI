# Spec 003 — Rikki-tila ja vikailmoitukset

## Tarina

Opiskelijana haluan ilmoittaa rikkinäisestä pelipisteestä, ja ylläpitäjänä haluan nähdä ilmoitukset sekä merkitä pisteen rikki tai taas toimivaksi, jotta kukaan ei varaa konetta, joka ei toimi.

## Käsitteet

Sanasto ja kentät: `docs/domain.md` (Vikailmoitus `FaultReport`, Pelipisteen tila `StationStatus`). Tässä ei uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|-----------|--------------|-----------------|
| Ilmoita vika | Kirjautunut käyttäjä. Pelipiste on olemassa, kuvaus ei tyhjä. Piste pysyy siinä tilassa, jossa se oli. | Muotovirhe tai tyhjä kuvaus → 400. Ei kirjautunut → 401. Pistettä ei ole → 404. |
| Listaa vikailmoitukset | Ylläpitäjä. Sivuina. Ilmoittaja näkyy tunnisteena ja näyttönimenä. | Opiskelija → 403. |
| Käsittele vikailmoitus | Ylläpitäjä. Ilmoitusta ei ole jo käsitelty. Käsitelty-hetki asetetaan. | Jo käsitelty → 409. Opiskelija → 403. Ilmoitusta ei ole → 404. |
| Merkitse rikki | Ylläpitäjä. Piste on olemassa. Tila näkyy kaikille. Tulevat voimassa olevat varaukset jäävät voimaan, ja vastaus listaa ne, jotta ylläpitäjä voi perua ne käsin. | Opiskelija → 403. Pistettä ei ole → 404. |
| Merkitse toimivaksi | Ylläpitäjä. Piste on olemassa. | Opiskelija → 403. Pistettä ei ole → 404. |

## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n riveihin, ei kopiota:

- 7 (rikki-tilaista ei varata) — Pelipiste; varaa-use case kysyy sitä specin 001 kautta
- 9 (peru vain ennen alkua, kerran) — Varaus; ylläpitäjän käsin tekemä perutus kulkee tämän kautta
- 30 (roolin oikeudet) — use case
- 33 (perumisilmoitus) — use case; ylläpitäjän perumisesta lähtee varaajalle ilmoitus

Käyttäytymiset-taulukon rivit "Ilmoita vika" (ei merkitse pistettä rikki automaattisesti) ja "Merkitse rikki / toimivaksi" (ei peru olemassa olevia varauksia) sitovat tätä speciä. Oletukset ovat `havainnot.md`:n kohdissa "Johtaako vikailmoitus automaattisesti rikki-tilaan?" ja "Mitä tapahtuu, kun pelipiste merkitään rikki?".

**Ennen toteutusta:**
- "Vikailmoituksen voi käsitellä vain kerran" -säännöllä ei ole riviä `domain.md`:ssä. Ehdotettu Paikka on **Vikailmoitus**, koska käsitelty-kenttä on ilmoituksen omaa dataa. Rivi lisätään `domain.md`:hen omassa commitissaan ennen tehtävää 1. Siihen asti kriteeri 8 odottaa.
- Reitit, kentät ja statuskoodit ovat `rajapinta.md`:n osiossa Rikki-tila ja vikailmoitukset. Muita reittejä ei keksitä.
- Ei ole sovittu, onko rikki-merkintä jo rikki olevalle pisteelle virhe vai tyhjä onnistuminen. Kysy ennen tehtävää 4.

## Hyväksymiskriteerit

Aloitustilanne on `docs/testaus.md`:n Testiaineisto-osio: PC 1 ja PC 2 ovat toimivia ja PC 3 rikki. Opiskelijat 123 ja 456, ylläpitäjä A. Nyt on maanantai 9.11.2026 klo 09.00, ellei toisin sanota.

1. **Given:** PC 2 on toimiva. **When:** 123 ilmoittaa vian PC 2:sta kuvauksella "näppäimistö ei toimi". **Then:** ilmoitus syntyy, ja vastaus kertoo tunnisteen, pelipisteen ja luontihetken. PC 2 on yhä toimiva.
2. **Given:** — **When:** 123 ilmoittaa vian tyhjällä kuvauksella. **Then:** hylätään, 400.
3. **Given:** — **When:** kirjautumaton ilmoittaa vian. **Then:** hylätään, 401.
4. **Given:** pistettä PC 9 ei ole. **When:** 123 ilmoittaa vian PC 9:stä. **Then:** hylätään, 404.
5. **Given:** kriteerin 1 ilmoitus. **When:** A listaa vikailmoitukset. **Then:** ilmoitus on listassa, ilmoittaja näkyy tunnisteena ja näyttönimenä, käsitelty puuttuu, eikä vastauksessa ole sähköpostia.
6. **Given:** — **When:** 123 listaa vikailmoitukset. **Then:** hylätään, 403.
7. **Given:** kriteerin 1 ilmoitus. **When:** A käsittelee sen. **Then:** käsitelty-hetki on nyt.
8. **Given:** ilmoitus on jo käsitelty. **When:** A käsittelee sen uudelleen. **Then:** hylätään, 409, syy "vikailmoitus on jo käsitelty". *(Odottaa sääntöriviä, ks. Ennen toteutusta.)*
9. **Given:** 456:lla on varaus PC 2:lle tiistaina 14.00–15.00. **When:** A merkitsee PC 2:n rikki. **Then:** PC 2 on rikki, 456:n varaus on yhä voimassa, ja vastaus listaa yhden tulevan varauksen.
10. **Given:** PC 2 on rikki. **When:** 123 varaa PC 2:n tiistaina 16.00–17.00. **Then:** hylätään, 409, syy "pelipiste on rikki".
11. **Given:** PC 2 on rikki. **When:** kirjautumaton hakee saatavuuden. **Then:** PC 2 on "rikki".
12. **Given:** PC 2 on rikki. **When:** A merkitsee sen toimivaksi ja 123 varaa PC 2:n tiistaina 16.00–17.00. **Then:** varaus syntyy.
13. **Given:** — **When:** 123 merkitsee PC 1:n rikki. **Then:** hylätään, 403.
14. **Given:** kriteerin 9 tilanne. **When:** A peruu 456:n varauksen. **Then:** varaus on peruttu syyllä "ylläpitäjä", ja 456 saa yhden perumisilmoituksen.

Kriteerit 7, 8 ja 10 ajetaan myös Domain-testeinä (Vikailmoitus, Pelipiste) ilman HTTP:tä.

## Ei-tavoitteet

- Ei ilmoitusta ylläpitäjälle uudesta vikailmoituksesta. Rikki-merkintä ei lähetä varaajalle mitään; ilmoitus lähtee vasta, kun ylläpitäjä peruu varauksen (sääntö 33).
- Vikailmoitus ei merkitse pistettä rikki automaattisesti, eikä rikki-merkintä peru varauksia automaattisesti.
- Ei pelipisteen lisäystä, siirtoa eikä poistoa (sääntö 28).
- Ei kuvaliitteitä, vikailmoituksen muokkausta eikä poistoa.
- Ei rikkoutumisen syytä eikä arviota korjauksesta. Kenttiä ei ole `domain.md`:ssä.
- Ei käyttöastetta eikä vikatilastoja.

## Tehtävät

Yksi askel per prompti. Jokaisella oma tarkistus.

1. **Domain: Vikailmoitus (`FaultReport`) ja pelipisteen tilan vaihto.** Sääntö 7 on jo specissä 001, joten tarkista se, älä kirjoita uudestaan. Valmis kun Domain-testit kriteereille 7, 8 ja 10 ovat vihreät.
2. **Domain: tallennuksen rajapinnat:** tallenna vikailmoitus, hae huoneen vikailmoitukset sivuina, hae ilmoitus tunnisteella, hae pisteen tulevat voimassa olevat varaukset. Valmis kun Application kääntyy niitä vasten ilman toteutusta.
3. **Application: ilmoita vika, listaa ja käsittele** (`ReportFault`; sääntö 30) muistitallennuksella. Valmis kun kriteerit 1, 2, 4–8 menevät läpi use case -testinä.
4. **Application: merkitse rikki ja toimivaksi** (`SetStationStatus`). Palauttaa tulevat varaukset eikä peru niitä. Saatavuus näyttää tilan. Valmis kun kriteerit 9–14 menevät läpi use case -testinä ja `RecordingEmailSender` näyttää yhden viestin kriteerissä 14.
5. **Infrastructure: tallennus vikailmoituksille.** Valmis kun samat use case -testit menevät läpi tietokantaa vasten.
6. **API: reitit `docs/rajapinta.md`:n mukaan** (osio Rikki-tila ja vikailmoitukset). Valmis kun kriteerit 1–14 menevät läpi HTTP:llä ja kriteeri 5 on tarkistettu vastauksesta.
