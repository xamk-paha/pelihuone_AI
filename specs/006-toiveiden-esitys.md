# Spec 006 — Esitä pelitoive

## Tarina

Opiskelijana haluan toivoa uutta peliä tai asennusta tietylle alustalle, ja ylläpitäjänä haluan nähdä toiveet ja hyväksyä tai hylätä ne, jotta huoneen pelit vastaavat sitä, mitä siellä halutaan pelata.

## Käsitteet

Sanasto ja kentät: `docs/domain.md` (Pelitoive `GameRequest`, Alusta `Platform`). Toive viittaa peliin nimellä, ei pelikatalogin Peliin. Tässä ei uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|-----------|--------------|-----------------|
| Esitä toive | Kirjautunut käyttäjä. Pelin nimi ei tyhjä, ja alusta on PC, PS5 tai Switch 2. Esto ei estä toivomista. | Muotovirhe, tyhjä nimi tai tuntematon alusta → 400. Ei kirjautunut → 401. |
| Katso omat toiveet | Kirjautunut käyttäjä. Sivuina, mukana päätös. | Ei kirjautunut → 401. |
| Listaa toiveet | Ylläpitäjä. Sivuina. Toivoja ja käsittelijä näkyvät tunnisteena ja näyttönimenä. | Opiskelija → 403. |
| Käsittele toive | Ylläpitäjä hyväksyy tai hylkää. Toivetta ei ole jo käsitelty. Hyväksyntä ei asenna peliä. | Jo käsitelty → 409. Opiskelija → 403. Toivetta ei ole → 404. |

## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n riveihin, ei kopiota:

- 30 (roolin oikeudet) — use case

Käyttäytymiset-taulukon rivi "Toivo peliä / käsittele toive" (hyväksyntä ei asenna peliä) sitoo tätä speciä. Asennus kirjataan erikseen säännön 8 kautta, eikä se kuulu tähän speciin. Oletus on `havainnot.md`:n kohdassa "Kuka asentaa ja poistaa pelejä?".

Sama toive voi tulla useammalta tai samalta opiskelijalta kahdesti. `domain.md` ei kiellä sitä.

**Ennen toteutusta:**
- "Toiveen voi käsitellä vain kerran" -säännöllä ei ole riviä `domain.md`:ssä. Ehdotettu Paikka on **Pelitoive**, koska päätös ja käsittelijä ovat toiveen omaa dataa. Rivi lisätään `domain.md`:hen omassa commitissaan ennen tehtävää 1. Siihen asti kriteeri 11 odottaa.
- Reitit, kentät ja statuskoodit ovat `rajapinta.md`:n osiossa Pelitoiveet. Muita reittejä ei keksitä.

## Hyväksymiskriteerit

Aloitustilanne on `docs/testaus.md`:n Testiaineisto-osio. Opiskelijat 123 ja 456, ylläpitäjät A ja B. Nyt on maanantai 9.11.2026 klo 09.00.

1. **Given:** — **When:** 123 toivoo peliä "Hades" alustalle PC. **Then:** toive syntyy, ja vastaus kertoo tunnisteen, pelin nimen, alustan ja luontihetken. Päätös puuttuu.
2. **Given:** — **When:** 123 toivoo peliä tyhjällä nimellä. **Then:** hylätään, 400.
3. **Given:** — **When:** 123 toivoo peliä alustalle "Xbox". **Then:** hylätään, 400.
4. **Given:** — **When:** kirjautumaton toivoo peliä. **Then:** hylätään, 401.
5. **Given:** 123:lla on voimassa oleva esto. **When:** 123 toivoo peliä "Celeste" alustalle Switch 2. **Then:** toive syntyy.
6. **Given:** 123:lla ja 456:lla on kummallakin yksi toive. **When:** 123 katsoo omat toiveensa. **Then:** listassa on vain 123:n toive.
7. **Given:** kriteerin 6 toiveet. **When:** A listaa toiveet. **Then:** molemmat ovat listassa, toivoja näkyy tunnisteena ja näyttönimenä, eikä vastauksessa ole sähköpostia.
8. **Given:** — **When:** 123 listaa kaikki toiveet. **Then:** hylätään, 403.
9. **Given:** kriteerin 1 toive. **When:** A hyväksyy sen. **Then:** päätös on "hyväksytty", käsittelijä on A, ja 123 näkee päätöksen omissa toiveissaan.
10. **Given:** 456:n toive. **When:** A hylkää sen. **Then:** päätös on "hylätty".
11. **Given:** kriteerin 9 hyväksytty toive. **When:** B hylkää sen. **Then:** hylätään, 409, syy "toive on jo käsitelty", ja päätös on yhä "hyväksytty". *(Odottaa sääntöriviä, ks. Ennen toteutusta.)*
12. **Given:** — **When:** 123 hyväksyy oman toiveensa. **Then:** hylätään, 403.
13. **Given:** toivetta 999 ei ole. **When:** A hyväksyy sen. **Then:** hylätään, 404.
14. **Given:** kriteerin 9 hyväksytty toive "Hades" PC:lle. **When:** haetaan PC 1:n ja PC 2:n asennukset. **Then:** Hadesta ei ole kummallakaan.
15. **Given:** 27 toivetta. **When:** A listaa ne sivukoolla 20. **Then:** ensimmäinen sivu antaa 20 ja kokonaismäärän 27; toinen sivu antaa 7.

Kriteerit 9–11 ajetaan myös Domain-testeinä Pelitoiveen omana sääntönä.

## Ei-tavoitteet

- Hyväksyntä ei asenna peliä eikä lisää sitä pelikatalogiin. Asennus kirjataan erikseen.
- Ei äänestystä eikä samanlaisten toiveiden yhdistämistä.
- Ei hylkäyksen perustelua. Kenttää ei ole `domain.md`:ssä.
- Ei ilmoitusta toivojalle päätöksestä.
- Ei toiveen muokkausta eikä perumista.
- Ei hintaa, kauppalinkkiä eikä pelitilin tietoja.

## Tehtävät

Yksi askel per prompti. Jokaisella oma tarkistus.

1. **Domain: Pelitoive (`GameRequest`) ja päätös** (hyväksy / hylkää kerran, käsittelijä, nyt-hetki parametrina). Valmis kun Domain-testit kriteereille 9–11 ovat vihreät.
2. **Domain: tallennuksen rajapinnat:** tallenna toive, hae toive tunnisteella, hae käyttäjän toiveet sivuina, hae huoneen toiveet sivuina. Valmis kun Application kääntyy niitä vasten.
3. **Application: esitä toive ja omat toiveet** (`RequestGame`) muistitallennuksella. Valmis kun kriteerit 1–6 menevät läpi use case -testinä.
4. **Application: listaa ja käsittele toive** (sääntö 30). Valmis kun kriteerit 7–15 menevät läpi use case -testinä.
5. **Infrastructure: tallennus toiveille.** Valmis kun samat use case -testit menevät läpi tietokantaa vasten.
6. **API: reitit `docs/rajapinta.md`:n mukaan** (osio Pelitoiveet). Valmis kun kriteerit 1–15 menevät läpi HTTP:llä ja kriteeri 7 on tarkistettu vastauksesta.
