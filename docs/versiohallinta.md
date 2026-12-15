# Versiohallinta — pelihuoneen varausjärjestelmä

Roolit ovat `agentit.md`:ssä. Tämä sivu kertoo, kuka saa tehdä minkäkin git-toimen ja miten työ päätyy repoon.

## Haarat

| Haara | Mitä siinä on | Kuka luo | Kuka yhdistää siihen |
|-------|---------------|----------|----------------------|
| `master` | Julkaistu linja: vain se, mikä on käyty läpi ja jonka `arkkitehtuuri.md`:n Valmis-lauseet pitävät | ihminen, repon alustuksessa | ihminen, pull requestilla `development`ista |
| `development` | Työlinja. Feature-haarat lähtevät siitä ja palaavat siihen. | ihminen, repon alustuksessa | ihminen, pull requestilla feature-haarasta |
| `feature/NNN-aihe` | Yhden specin työ, sama numero kuin specillä: `feature/001-varaa-pelipiste` | johtaja | ei kukaan; poistetaan yhdistämisen jälkeen |

- Yksi spec, yksi feature-haara.
- `master`iin ja `development`iin ei pushata suoraan.

## Repon alustus

1. `docs/tarkistus.md` siirretään pois reposta (kopio talteen) ennen koeajoa, koska koeajon agentin ei pidä lukea tarkistuskierroksen keskustelua. Palautusversiossa se on mukana.
2. Ensimmäisessä commitissa on vain kuvaus: `AGENTS.md`, `docs/`, `specs/`, `.gitignore` ja `.editorconfig`. Koodia ei ole. Agentti lukee nämä ennen ensimmäistä koodiriviä.
3. `development` luodaan `master`ista heti ensimmäisen commitin jälkeen.

## Spec ennen koodia

- Uusi ominaisuus alkaa uudella `specs/NNN-*.md`-tiedostolla, joka commitoidaan **ennen** ensimmäistä koodiriviä.
- Kuvauksen muutos ja koodin muutos ovat eri commiteissa. Jos sääntö muuttuu, järjestys on `domain.md` → spec → koodi, jokainen omana committinaan.
- Kun asiakas vahvistaa (!)-säännön, merkki poistetaan omassa commitissaan ennen toteutusta.
- Uusi rakennepäätös on uusi ADR tai lisäys vanhaan, ei hiljainen muutos.
- Työntekijä ei muuta `docs/`- eikä `specs/`-tiedostoja.

## Askeleen työnkulku

1. Johtaja varmistaa, että ollaan oikealla feature-haaralla.
2. Johtaja antaa yhden Tehtävät-askeleen yhdelle työntekijälle (`agentit.md`, Tehtävänannon malli).
3. Työntekijä tekee askeleen ja palauttaa tuloksen.
4. Katselmoija lukee diffin. Löydöt korjataan saman työntekijän kautta ennen committia.
5. `dotnet build` ja `dotnet test` ovat vihreitä. Punaista testiä tai varoitusta ei commitoida.
6. Johtaja commitoi. **Yksi askel = yksi commit.**
7. Kun specin kaikki askeleet on tehty, johtaja avaa pull requestin `development`iin.

## Commit

- Otsikko kertoo asiakkaan sanoin, mitä järjestelmä nyt tekee, ei mitä tiedostoa muutettiin.
- Runko kertoo specin ja askeleen, säännöt, ajetut kriteerit ja testien tulosteen.
- Testi ja toteutus ovat samassa commitissa. Pelkkä muotoilu on oma commitinsa.

Esimerkki:

```text
Toista konsolia ei voi varata, kun toinen on varattu

Spec 001, askel 3: BookStation tarkistaa säännöt 17–22 ja 31
domain.md:n Paikan mukaan (use case).

Kriteerit K1–K14, K17, K20, K21 vihreinä use case -testeinä.
dotnet test: Passed 38, Failed 0, Skipped 4 (säännöt 10, 11, 23, 26).
```

## Pull request

- Agentti (johtaja) avaa pull requestin. **Ihminen yhdistää.** Agentti ei yhdistä omaa eikä muiden pull requestia, vaikka kaikki tarkistukset olisivat vihreitä.
- Otsikko on specin nimi: `001 Varaa pelipiste`.
- Kuvaus: askeleet commiteittain, käsin ajetut kriteerit tuloksineen, ajamatta jääneet kriteerit syineen.
- Yhdistetään merge-committina, jotta jokainen askel näkyy historiassa.
- Ei rebasea jaettuun haaraan, ei force pushia mihinkään haaraan.

## Mitä ei repoon

`.gitignore` vartioi tätä listaa, mutta sääntö pätee, vaikka tiedostoa yritettäisiin lisätä käsin:

- Tietokantatiedostot (`*.db`), käännöstulos (`bin/`, `obj/`), `.vs/`, `TestResults/`, `.dev-mail/`.
- Tokenit, salasanat, PostgreSQL-yhteysmerkkijono, SMTP-tunnukset, kuittauskoodin salaisuus, pelitilien tunnukset, konekohtaiset asetukset (`appsettings.*.local.json`, `.env`).
- Ensimmäisten pääkäyttäjien sähköpostit: ne tulevat `dotnet user-secrets`istä tai ympäristömuuttujasta.
- `05-Pelihuone/` (viitemateriaali). `docs/tarkistus.md` poistetaan ennen koeajoa (ks. Repon alustus).

**Jos salaisuus pääsi repoon:** salaisuus vaihdetaan heti, koska poistava commit jättää sen historiaan. Johtaja kertoo asiasta lopetusviestin ensimmäisellä rivillä, eikä yritä siivota historiaa itse. Ihminen päättää historian siivoamisesta.

## Agentin lopetus

Session päättää johtaja viestillä, jossa on tässä järjestyksessä:

1. Haara, ja onko se pushattu (jos ei, miksi).
2. Commitit: lyhyt hash ja otsikko.
3. Ajetut tarkistukset tulosteineen: `dotnet build`, `dotnet test`, käsin ajetut kriteerit.
4. Ajamatta jääneet kriteerit ja syy.
5. Katselmoijan löydöt, joita ei korjattu, ja syy.
6. Avoimet kysymykset ihmiselle, viitattuna `domain.md`:n sääntöön tai `havainnot.md`:n Avoimet-kohtaan.
7. Jos askel jäi kesken: mihin jäätiin ja mikä kysymys pysäytti.

Pelkkä "valmis" ei kelpaa.
