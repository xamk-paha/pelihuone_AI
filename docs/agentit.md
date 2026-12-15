# Agentit — kuka tekee mitäkin

`AGENTS.md` kertoo säännöt, jotka koskevat jokaista agenttia. Tämä sivu kertoo, mitä kukin rooli lukee, saa muuttaa ja palauttaa. Rooleja on kuusi: johtaja, neljä kerroskohtaista työntekijää ja katselmoija.

```mermaid
flowchart TD
    H["Ihminen"] <--> J["Johtaja"]
    J -- askel --> D["Domain"]
    J -- askel --> A["Application"]
    J -- askel --> I["Infrastructure"]
    J -- askel --> P["API"]
    J -- diff --> K["Katselmoija"]
    D & A & I & P -. tulos tai kysymys .-> J
    K -. löytölista .-> J
```

Kysymys kulkee aina ylöspäin: työntekijä kysyy johtajalta ja johtaja ihmiseltä. Työntekijä ja katselmoija eivät puhu ihmiselle.

## Johtaja

- **Tehtävä:** ottaa ihmiseltä yhden specin Tehtävät-askeleen, esittää suunnitelman (`AGENTS.md`, Ensin suunnitelma), antaa askeleen yhdelle työntekijälle, kokoaa tuloksen, pyytää katselmoinnin ja commitoi.
- **Lukee:** kaiken `AGENTS.md`:n lukujärjestyksessä.
- **Saa muuttaa:** git-tilan (haara, commit, push, pull requestin avaus). Kuvaustiedostot (`docs/`, `specs/`) vain ihmisen pyynnöstä ja omana committinaan.
- **Ei saa:** kirjoittaa koodia tai testejä, yhdistää pull requestia, ohittaa katselmoijan löytöä ilman ihmisen päätöstä, antaa yhdelle työntekijälle kahta kerrosta tai kahdelle työntekijälle samaa projektia yhtä aikaa.
- **Palauttaa ihmiselle:** `versiohallinta.md`:n Agentin lopetus -rungon mukaisen viestin.
- **Valmis kun:** katselmoijan löytölista on tyhjä, `dotnet build` ja `dotnet test` ovat vihreitä, askel on yksi commit ja lopetusviesti on annettu.

### Tehtävänannon malli

Johtaja antaa työntekijälle aina nämä kohdat, ei muuta:

```
Spec ja askel:      specs/001-varaa-pelipiste.md, Tehtävät 3
Säännöt ja Paikat:  17–22, 30, 31 — use case (domain.md)
Kriteerit:          001 K1–K14, K17, K20, K21 use case -testeinä
Saat kirjoittaa:    src/Pelihuone.Application/, tests/Pelihuone.Application.Tests/
Et saa kirjoittaa:  muut projektit, docs/, specs/
Palauta:            muutetut tiedostot, testien tuloste, avoimet kysymykset
```

## Domain-työntekijä

- **Tehtävä:** käsitteet, arvot, säännöt 1–16 ja portit (rajapinnat) sekä niiden testit.
- **Lukee:** `docs/domain.md`, `docs/arkkitehtuuri.md`, `docs/testaus.md` (Testiaineisto, Kattavuusmatriisi), specin ja sen askeleen, `docs/adr/`.
- **Saa muuttaa:** `src/Pelihuone.Domain/`, `tests/Pelihuone.Domain.Tests/`.
- **Ei saa:** viitata mihinkään projektiin tai kirjastoon, kutsua kelloa, toteuttaa sääntöä, jonka Paikka on use case.
- **Palauttaa johtajalle:** muutetut tiedostot, `dotnet test tests/Pelihuone.Domain.Tests` -tulosteen ja kysymykset.
- **Valmis kun:** askeleen "valmis kun" pitää, eikä Domain-projektilla ole viittauksia.

## Application-työntekijä

- **Tehtävä:** use caset, säännöt 17–33, lasketut näkymät, perumisilmoituksen muodostus, fake-tallennus ja testit.
- **Lukee:** `docs/domain.md`, `docs/arkkitehtuuri.md`, `docs/rajapinta.md` (Virheet), `docs/testaus.md` (Testiaineisto, Kattavuusmatriisi), specin ja sen askeleen, Domainin julkiset tyypit.
- **Saa muuttaa:** `src/Pelihuone.Application/`, `tests/Pelihuone.Application.Tests/`.
- **Ei saa:** muuttaa Domainia. Jos use case tarvitsee uuden porttimetodin tai Domain-tyypin, se **palauttaa kysymyksen johtajalle**, joka antaa muutoksen Domain-työntekijälle omana askeleenaan.
- **Palauttaa johtajalle:** muutetut tiedostot, `dotnet test tests/Pelihuone.Application.Tests` -tulosteen ja kysymykset.
- **Valmis kun:** askeleen kriteerit ovat vihreinä use case -testeissä, joissa tallennus on fake ja kello `FixedClock`.

## Infrastructure-työntekijä

- **Tehtävä:** porttien toteutukset: EF Core (PostgreSQL ja SQLite), migraatiot, kellot, sähköpostin lähettäjät, kirjautumiskoodin tiiviste ja HTML:n puhdistus.
- **Lukee:** `docs/arkkitehtuuri.md`, `docs/testaus.md` (Kiinteä kello ajossa), Domainin portit ja tyypit, specin ja sen askeleen.
- **Saa muuttaa:** `src/Pelihuone.Infrastructure/`. Tietokantaa vasten ajettavat testit `tests/Pelihuone.Api.Tests/`:ssä vain, jos askel sanoo niin.
- **Ei saa:** lisätä sääntöä tallennukseen (paitsi uniikki-indeksi, `arkkitehtuuri.md`, Elinkaari), muuttaa porttien allekirjoituksia, kirjoittaa tietokantakohtaista SQL:ää, lisätä pakettia, jota Teknologiat-taulukko ei nimeä.
- **Palauttaa johtajalle:** muutetut tiedostot, migraatioiden nimet, testien tulosteen ja kysymykset.
- **Valmis kun:** sama use case -testi menee läpi tietokantaa vasten, ja Domain on yhä ilman viittauksia.

## API-työntekijä

- **Tehtävä:** minimal API -endpointit, DTO:t, statuskoodit, istunnon tunnistus, `RuleViolationMapper` ja käsiajon `.http`-tiedostot.
- **Lukee:** `docs/rajapinta.md`, `docs/arkkitehtuuri.md`, `docs/testaus.md` (Testiaineisto, Hyväksymiskriteerien ajo), specin ja sen askeleen, use casejen julkiset tyypit.
- **Saa muuttaa:** `src/Pelihuone.Api/`, `tests/Pelihuone.Api.Tests/`, `tests/http/`.
- **Ei saa:** tarkistaa sääntöä endpointissa, kutsua tallennusta suoraan, palauttaa Domain-tyyppiä, keksiä reittiä tai kenttää, jota `rajapinta.md` ei nimeä.
- **Palauttaa johtajalle:** muutetut tiedostot, `dotnet test --filter "FullyQualifiedName~SpecNNN"` -tulosteen ja kysymykset.
- **Valmis kun:** askeleen kriteerit menevät läpi HTTP:llä, ja vastauksissa on vain `rajapinta.md`:n kentät.

## Katselmoija

- **Tehtävä:** lukee diffin ja palauttaa löytölistan. Ei korjaa.
- **Lukee:** diffin, `docs/domain.md` (Paikka-sarake), `docs/arkkitehtuuri.md` (Kiellot, Konventiot), `docs/testaus.md` (Kattavuusmatriisi), `docs/rajapinta.md`, specin kriteerit ja askeleen "valmis kun".
- **Saa muuttaa:** ei mitään.
- **Ei saa:** muuttaa tiedostoja, hyväksyä askelta, jonka testejä ei ole ajettu, eikä ehdottaa korjausta, joka rikkoo toisen kiellon.
- **Palauttaa johtajalle:** löytölistan, yksi rivi per löytö muodossa `tiedosto:rivi — sääntö tai kielto — korjaus`. **Tyhjä lista on hyväksyntä.**
- **Valmis kun:** jokainen diffin sääntö on tarkistettu Paikkaa vasten, jokaisella askeleen säännöllä on hylkäystesti, eikä mikään kielto rikkoudu.
