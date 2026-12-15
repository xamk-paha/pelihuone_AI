# AGENTS.md — pelihuoneen varausjärjestelmä

Tämä repo on kuvaus ennen koodia. Tiedosto koskee jokaista agenttia roolista riippumatta; roolikohtaiset rajat ovat `docs/agentit.md`:ssä.

## Lue tässä järjestyksessä

1. `docs/domain.md` — sanasto, invariantit ja se, mihin kerrokseen kukin kuuluu
2. `docs/arkkitehtuuri.md` — projektit, viittausten suunta, kiellot, mitä ei rakenneta ja milloin työ on valmis
3. `docs/rajapinta.md` — reitit, kentät sanoina, statuskoodit
4. `docs/testaus.md` — testiaineisto, kello ajossa, kriteerien ajo, kattavuusmatriisi
5. `docs/versiohallinta.md` — haarat, commit, pull request, mitä ei repoon, lopetus
6. `docs/agentit.md` — oma roolisi: mitä luet, mitä saat muuttaa, mitä palautat
7. `docs/adr/` — tehdyt rakennepäätökset
8. Se `specs/NNN-*.md`, jota pyydetty muutos koskee, ja vain sen **Tehtävät**-osion pyydetty askel

Taustaksi, kun jokin tuntuu puuttuvan: `docs/tilaus.md` (asiakkaan vastaukset) ja `docs/havainnot.md` (mitä huoneessa nähtiin ja mitkä oletukset tehtiin).

`docs/raportti.md` on opettajalle kirjoitettu kuvaus siitä, miten dokumentit tehtiin. Se ei ole ohje agentille, eikä sitä lueta.

Työntekijä lukee kohdista 1–8 vain sen, minkä `docs/agentit.md` sen roolille nimeää. Johtaja ja katselmoija lukevat kaiken.

## Roolit

```mermaid
flowchart LR
    H["Ihminen"] <--> J["Johtaja"]
    J --> T["Työntekijät:<br/>Domain · Application ·<br/>Infrastructure · API"]
    J --> K["Katselmoija"]
    T -.-> J
    K -.-> J
```

- **Johtaja** on ainoa, joka puhuu ihmiselle ja tekee git-toimia. Se jakaa askeleen, kokoaa tuloksen ja commitoi. Se ei kirjoita koodia.
- **Työntekijä** saa yhden askeleen ja kirjoittaa vain oman kerroksensa projektiin ja sen testiprojektiin.
- **Katselmoija** lukee diffin Paikka-saraketta, kieltoja ja kriteerejä vasten ja palauttaa löytölistan. Se ei muuta tiedostoja. Tyhjä lista on hyväksyntä.
- Yksityiskohdat: `docs/agentit.md`.

## Ensin suunnitelma

Ennen kuin yhtään tiedostoa muutetaan, johtaja esittää ihmiselle suunnitelman pyydetylle askeleelle:

1. mitä se luki,
2. mihin tiedostoihin askel koskee,
3. kenelle työntekijälle kukin osa annetaan,
4. kunkin säännön kerros `domain.md`:n rivinumerolla,
5. testit, joilla askel todistetaan valmiiksi.

Johtaja odottaa hyväksyntää ennen ensimmäistä tehtävänantoa.

## Älä

- Älä keksi käsitettä, projektia, reittiä, roolia tai haaraa, jota kuvaus ei nimeä. Koodin tunnisteet ovat `domain.md`:n Koodissa-sarakkeesta (`RoomEvent`, ei `Event`).
- Älä aloita tutoriaalista äläkä yleisestä Clean Architecture -pohjasta. Projektit ovat `docs/arkkitehtuuri.md`:n neljä, ei enempää.
- Älä tee useampaa tehtävälistan askelta yhdellä kertaa, vaikka se tuntuisi tehokkaalta.
- Älä kutsu kelloa Domainissa tai Applicationissa. Nyt-hetki annetaan parametrina.
- Älä toteuta `domain.md`:n (!)-merkittyä sääntöä, ennen kuin merkki on poistettu.
- Älä tallenna laskettua: saatavuutta, päivän käyttöä, raukeamista, käyttöastetta.
- Älä muuta `docs/`- tai `specs/`-tiedostoja työntekijänä.
- Älä yhdistä pull requestia. Ihminen yhdistää.

## Pysähdy ja kysy, jos

- säännöllä ei ole Paikkaa `docs/domain.md`:ssä
- spec on ristiriidassa `docs/`-tiedostojen kanssa
- `docs/havainnot.md`:n **Avoimet**-kohta koskee tehtävää, jota teet
- joudut valitsemaan statuskoodin, kentän nimen tai kirjaston, jota `docs/rajapinta.md` tai `docs/arkkitehtuuri.md` ei mainitse
- askel vaatisi kirjoittamista projektiin, johon roolisi ei saa kirjoittaa
- askel riippuu ylläpitäjän ja pääkäyttäjän oikeuksien erosta: jako on oletus, jota asiakas ei ole vahvistanut (`docs/havainnot.md`, Roolien jako)

Työntekijä kysyy johtajalta, johtaja ihmiseltä. Arvaus näyttää aivan koodilta. Kysymys on halvempi.

## Tarkistukset

- Käännös: `dotnet build` repon juuressa → `0 Warning(s) 0 Error(s)`.
- Testit: `dotnet test` → `Passed!`; `Skipped` vain (!)-sääntöjen testeille. Domain-testit eivät käynnistä web-palvelinta eivätkä avaa tietokantaa.
- Yhden specin kriteerit: `dotnet test --filter "FullyQualifiedName~Spec001"` → kriteerit järjestyksessä, kaikki läpi.
- Hyväksymiskriteerit käsin: specin Given–When–Then-rivit ajetaan HTTP-kutsuina käynnissä olevaa APIa vasten `docs/testaus.md`:n aineistolla ja kellolla. Ihminen ajaa ne; "valmis" ilman ajoa ei kelpaa.

## Definition of Done

Sama joka askeleelle:

- askeleen kriteerit on ajettu ja ne menevät läpi,
- katselmoijan löytölista on tyhjä,
- askeleen jokainen sääntö on testattu myös hylkäävällä tapauksella,
- askel on yksi commit, jonka otsikko on asiakkaan sanoin,
- repossa ei ole tietokantatiedostoa, käännöstulosta, yhteysmerkkijonoa, kuittauskoodin salaisuutta, pelitilin tunnuksia eikä tokenia,
- session lopussa johtaja kirjoittaa `docs/versiohallinta.md`:n Agentin lopetus -kohdan mukaisen viestin.
