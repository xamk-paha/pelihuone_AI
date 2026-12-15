# Spec 002 — Järjestä tapahtuma

## Tarina

Ylläpitäjänä tai pääkäyttäjänä haluan järjestää tapahtuman (esim. turnauksen), joka varaa koko pelihuoneen tietyksi ajaksi (pääkäyttäjänä myös illalla tai viikonloppuna), jotta turnauspäivänä tilassa ei ole ihmisiä, joilla on varaus samalle ajalle, ja jotta jokainen, jonka varaus jää tapahtuman alle, saa siitä tiedon.

## Käsitteet

`docs/domain.md`. Ei uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|-----------|--------------|-----------------|
| Järjestä tapahtuma | Käyttäjä on ylläpitäjä tai pääkäyttäjä. Nimi ei tyhjä, väli alkaa tulevaisuudessa ja horisontin sisällä, eikä se ole päällekkäin toisen ylläpitäjän tapahtuman kanssa. **Ylläpitäjä:** väli on aukioloaikana ja enintään tapahtuman enimmäiskeston mittainen, eikä aikavälillä ole yhtään varausta tai tilavarausta. **Pääkäyttäjä:** aukioloaika ja enimmäiskesto eivät koske; päällekkäisistä varauksista tai tilavarauksista ei ole yksikään alkanut, ja alkamattomat perutaan syyllä "tapahtuma", jolloin jokaisen varaaja saa ilmoituksen. | Muotovirhe → 400. Alku ei ole ennen loppua → 422. Opiskelija → 403. Muu sääntö → 409 ja syy. |
| Järjestä sarja | Kuten yllä; jokainen kerta tarkistetaan erikseen. Jos yksikin kerta hylätään, mitään ei luoda eikä yhtään ilmoitusta lähde. | Sama kuin yllä; vastaus nimeää hylätyn kerran. |
| Peru tapahtuma | Tapahtuma ei ole alkanut eikä peruttu. | Alkanut tai jo peruttu → 409. Opiskelija → 403. |
| Listaa tapahtumat | Aina. Sivuina. Mukana myös tilavaraukset lajeineen. | — |

## Säännöt ja Paikka

- 1 (alku ennen loppua) — Aikaväli
- 3 (ylläpitäjän tapahtuman enimmäiskesto) — Pelihuone
- 4 (aukioloajat) — Pelihuone; **ei koske** pääkäyttäjän tapahtumaa
- 5 (tapahtuma alkaa tulevaisuudessa ja horisontin sisällä; koskee kaikkia) — Pelihuone
- 9 (peru varaus vain ennen alkua, kerran) — Varaus; perutus kulkee tämän kautta
- 13 (tapahtuman voi perua vain ennen alkua, kerran) — Tapahtuma; myös alle jäävän tilavarauksen perutus
- 24 (ei päällekkäisiä ylläpitäjän tapahtumia; pääkäyttäjän tapahtuma peruu päällekkäiset alkamattomat, ja alkanut varaus estää sen; ylläpitäjän tapahtuma vain tyhjään huoneeseen) — use case; ADR 0001
- 30 (vain ylläpitäjä tai pääkäyttäjä) — use case
- 33 (perumisilmoitus jokaiselle, jonka varaus perutaan) — use case

Tapahtuma ei kuluta päivärajaa (`havainnot.md`, Päiväraja), joten sääntö 21 ei koske sitä.

## Hyväksymiskriteerit

Aloitustilanne on `docs/testaus.md`:n Testiaineisto-osio: nyt on maanantai 9.11.2026 klo 09.00. "To" on torstai 12.11. ja "la" lauantai 14.11. Ylläpitäjä A, pääkäyttäjä S, opiskelijat 123 ja 456.

1. **Given:** ei tapahtumia eikä varauksia. **When:** A järjestää turnauksen to 14.00–18.00. **Then:** tapahtuma syntyy, ja peruttujen varausten ja ilmoitusten määrä on 0.
2. **Given:** 123:lla on varaus PC 1:lle to 15.00–16.00. **When:** S järjestää turnauksen to 14.00–18.00. **Then:** tapahtuma syntyy, 123:n varaus on peruttu syyllä "tapahtuma", vastaus kertoo yhden perutun varauksen ja yhden ilmoituksen, ja 123 saa ilmoituksen, jossa on tapahtuman nimi.
3. **Given:** 123:n varaus ma 08.30–10.00 on käynnissä (nyt ma 09.00). **When:** S järjestää tapahtuman ma 09.30–12.00. **Then:** hylätään, 409, syy "tapahtuman aikana on jo alkanut varaus", eikä yhtään varausta peruta.
4. **Given:** tapahtuma E to 14.00–18.00. **When:** A järjestää toisen to 17.00–20.00. **Then:** hylätään, 409, syy "huoneessa on jo tapahtuma tällä ajalla".
5. **Given:** — **When:** A järjestää tapahtuman, joka päättyy ennen alkua. **Then:** hylätään, 422.
6. **Given:** — **When:** A järjestää tapahtuman, joka alkaa ma 08.00 (menneisyydessä). **Then:** hylätään, 409, syy "tapahtuman pitää alkaa tulevaisuudessa".
7. **Given:** huone on lauantaina suljettu. **When:** S järjestää tapahtuman la 18.00–22.00. **Then:** tapahtuma syntyy (pääkäyttäjän tapahtuma ei ole sidottu aukioloaikoihin).
8. **Given:** — **When:** S järjestää tapahtuman neljän kuukauden päähän. **Then:** hylätään, 409, syy "varaus on varaushorisontin ulkopuolella" (horisontti koskee myös pääkäyttäjää).
9. **Given:** — **When:** opiskelija 123 järjestää tapahtuman. **Then:** hylätään, 403.
10. **Given:** viikoittainen sarja 4 kertaa torstaisin 14.00–18.00 alkaen to 12.11., ja kolmannella kerralla (to 26.11.) on jo toinen tapahtuma. **When:** A järjestää sarjan. **Then:** hylätään, 409, vastaus nimeää kolmannen kerran, eikä yhtään tapahtumaa synny eikä ilmoitusta lähde.
11. **Given:** tapahtuma E ti 14.00–18.00. **When:** A peruu E:n. **Then:** E on peruttu; E:n perumat varaukset eivät palaa.
12. **Given:** E on alkanut. **When:** A peruu E:n. **Then:** hylätään, 409, syy "tapahtuma on jo alkanut".
13. **Given:** tapahtuma E käynnissä. **When:** kirjautumaton hakee saatavuuden. **Then:** kaikki pisteet ovat "tapahtuma", paitsi PC 3, joka on "rikki".
14. **Given:** 27 tapahtumaa. **When:** listataan sivukoolla 20. **Then:** ensimmäinen sivu antaa 20 ja kokonaismäärän 27; toinen sivu antaa 7.
15. **Given:** 456:lla on tilavaraus to 15.00–16.00. **When:** S järjestää turnauksen to 14.00–18.00. **Then:** tapahtuma syntyy, 456:n tilavaraus on peruttu syyllä "tapahtuma", ja 456 saa ilmoituksen.
16. **Given:** torstain aukioloaika on poikkeuksella 07.00–20.00, ja tapahtuman enimmäiskesto on 10 h. **When:** A järjestää tapahtuman to 07.00–18.00 (11 h). **Then:** hylätään, 409, syy "tapahtuma on pidempi kuin tapahtuman enimmäiskesto". To 08.00–18.00 onnistuisi, ja S:n pyyntö 07.00–18.00 onnistuisi.
17. **Given:** 123:lla on varaus PC 1:lle to 15.00–16.00. **When:** A järjestää turnauksen to 14.00–18.00. **Then:** hylätään, 409, syy "huone ei ole tyhjä tällä ajalla", eikä 123:n varausta peruta eikä ilmoitusta lähde.
18. **Given:** huone on lauantaina suljettu. **When:** A järjestää tapahtuman la 18.00–22.00. **Then:** hylätään, 409, syy "varaus ei ole aukioloajan sisällä".

Kriteerit 4–6 ja 16 ajetaan myös Domain-testeinä siltä osin kuin ne koskevat Aikaväliä ja Pelihuonetta; kriteerit 7, 8 ja 18 Pelihuoneen sääntöinä 4 ja 5 järjestäjän roolin kanssa; kriteerit 11 ja 12 Tapahtuman omana sääntönä.

## Ei-tavoitteet

- Ei ilmoitusta tapahtuman perumisesta niille, joiden varaukset se jo perui. Perutut varaukset jäävät näkyviin syineen.
- Ei perutun varauksen palautusta, kun tapahtuma perutaan.
- Ei turnausilmoittautumista eikä osallistujarajaa.
- Ei yksittäisen sarjan kerran poistoa; sarjan kerta perutaan tapahtumana.
- Ei sarjan muokkausta jälkikäteen.
- Ei sitä, että tapahtuma kuluttaa päivärajaa.

## Tehtävät

1. **Domain:** Tapahtuma (`RoomEvent`, laji), Tapahtumasarja (`EventSeries`) ja säännöt 1, 3 (tapahtuman enimmäiskesto), 4 ja 5 järjestäjän roolin kanssa sekä 13. Valmis kun Domain-testit kriteereille 4–8, 11, 12, 16 ja 18 ovat vihreät. *Jos spec 001 on jo tehty, Aikaväli ja Pelihuone ovat valmiina — tarkista, älä kirjoita uudestaan.*
2. **Application:** järjestä tapahtuma ja sarja (säännöt 24, 30; perutus Varauksen säännön 9 ja Tapahtuman säännön 13 kautta) muistitallennuksella. Valmis kun kriteerit 1, 3–10 ja 16–18 menevät läpi use case -testinä.
3. **Application:** perumisilmoitukset tapahtuman perumille (sääntö 33). Valmis kun kriteerit 2 ja 15 menevät läpi ja `RecordingEmailSender` näyttää yhden viestin per peruttu varaus ja nolla kriteereissä 10 ja 17.
4. **Application:** peru tapahtuma ja listaa tapahtumat; Saatavuus huomioi tapahtumat. Valmis kun kriteerit 11–14 menevät läpi use case -testinä.
5. **Infrastructure:** tallennus tapahtumille ja sarjoille; sarjan luonti yhtenä yksikkönä (kaikki tai ei mitään); ilmoitukset lähtevät vasta tallennuksen jälkeen. Valmis kun sama use case -testi menee läpi SQLitea vasten.
6. **API:** endpointit `docs/rajapinta.md`:n mukaan. Valmis kun kriteerit 1–18 menevät läpi HTTP:llä.
