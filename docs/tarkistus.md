# Tarkistus — pelihuoneen varausjärjestelmä

Vaiheen 6 tarkistuskierros. Tiedosto siirretään pois reposta ennen koeajoa (`versiohallinta.md`, Repon alustus); palautuksessa se on mukana. Kolme osiota ohjeen mukaan: oma kierros, tekoälyn löydöt ja päätökset.

## Oma kierros

Luin kuvauksen ohjeen neljällä kysymyksellä: sääntö ilman paikkaa tai perustelua, lause joka sopisi mihin tahansa varausjärjestelmään, kriteeri jota ei voi todeta ajamalla, ja kohta jossa agentti joutuisi päättämään itse.

| Havainto | Mistä huomasin |
|----------|----------------|
| Omat dokumenttini ja asiakkaan vastaukset (Files2) eivät ehkä vastaa toisiaan, ja osa omista kohdistani oli jätetty tyhjäksi tai oletukseksi. | Vertasin asiakkaan vastauksia omiin tiedostoihini ja pyysin tekoälyä listaamaan erot (prompti 1). |
| Ylläpitäjän ja pääkäyttäjän oikeudet olivat epäselvät. | Tekoälyn vastauksesta "ylärajasta" (prompti 3). |
| Tiedostoissa saattoi vielä olla viittauksia kurssin esimerkkiin (tentti). | Oma epäily (prompti 3). |
| Muutama kohta oli jäänyt liian yleiseksi, esimerkiksi roolien oikeudet ja osa oletuksista, joten agentti olisi joutunut arvaamaan niissä. | Kun luin dokumentit itse läpi ennen tekoälyä ja pidin mielessä ohjeen neljä kysymystä. |

## Tekoälyn löydöt

Käytetyt promptit (sanatarkasti):

1. "Okei katso nyt […] FIles2 kansio sisältää 2 md tiedostoa vertaa niiden sisältöä karkeasti minun omiini. […] listaa kaikki mahdolliset asiat jotka ovat del.md tai […] files2 jotka ovat md tiedostojen infon mukaan diff omiini verrattuina […]" → löydöt 1–28
2. "ok onko […] Files2 nyt varmasti siten että aikasempien ohjeiden mukaisesti kaikki md tiedostojen osalta on ok ja samat jne?" → löydöt 29–31
3. "puhutaanko missään tiedostossa enää tentti varauksesta kuten onko kaikki tiedostot jo kirjoitettu vastaamaan tehtävän antoa? + jos ristiriitoja on […]" → löydöt 32–34
4. "tarkista vielä että kaikki md tiedostot vastaavat ohjetta ja jos sinulla on kontekstin kannalta hyviä ideoita eli lisäyksiä niin ehdota" → löydöt 35–46

| # | Löytö | Laji |
|---|-------|------|
| 1 | Viikkobudjetti ja budjettitasot, vaikka asiakas sanoi 4 h päivässä | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 2 | Vähimmäiskesto 30 min ja horisontti olivat oletuksia | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 3 | Ylläpitäjän tapahtuma oli sidottu aukioloaikoihin ja horisonttiin | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 4 | Ilmoitukset olivat ei-tavoite | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 5 | Pelipisteen tila oli "huollossa / käytössä" | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 6 | Uutisen HTML-editori oli ei-tavoite | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 7 | Sallitut domainit olivat pelkkä asetus | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 8 | Konsolien samanaikaisuudesta ei ollut sääntöä | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 9 | "Koneita on 6" auki, Steam Deck mukana | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 10 | Havainnot-taulukko oli tyhjä | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 11 | Opiskelija sai varata vain yhden pisteen | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 12 | Käyttöliittymä oli kokonaan ei-tavoite | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 13 | Aukioloajat 7–21 oletuksena | agentti joutuisi päättämään (oletus puuttui) |
| 14 | Kirjautumiskoodi voimassa 10 min | agentti joutuisi päättämään (oletus puuttui) |
| 15 | Vähimmäistauko 24 h estäisi kaksi varausta samana päivänä | agentti joutuisi päättämään (oletus puuttui) |
| 16 | Controllerit | tekninen päätös muistiinpanoista |
| 17 | Vain SQLite | tekninen päätös muistiinpanoista |
| 18 | Tilaus- ja havainnot-otsikot poikkesivat ohjeesta | ohjeen rakenne |
| 19 | Tarkennukset eivät sisältäneet asiakkaan vastauksia | ohjeen rakenne |
| 20 | `testaus.md`, `agentit.md`, `.editorconfig` puuttuivat | ohjeen rakenne |
| 21 | `AGENTS.md`:stä puuttuivat roolit ja testaus lukujärjestyksestä | ohjeen rakenne |
| 22 | `versiohallinta.md`:stä puuttuivat haarataulukko, PR-säännöt ja salaisuusvuoto | ohjeen rakenne |
| 23 | `arkkitehtuuri.md` viittasi ADR 0002:een, jota ei ole | agentti joutuisi päättämään (ristiriita tiedostojen välillä) |
| 24 | `arkkitehtuuri.md` viittasi speciin 008, jota ei ole | agentti joutuisi päättämään (ristiriita tiedostojen välillä) |
| 25 | Tietosuojatesti viittasi spec 001:n kriteeriin 50, kriteerejä oli 19 | agentti joutuisi päättämään (ristiriita tiedostojen välillä) |
| 26 | Valmis-lauseet puhuivat päiväkiintiöstä ja TV:stä, joita `domain.md` ei tuntenut | agentti joutuisi päättämään (ristiriita tiedostojen välillä) |
| 27 | `rajapinta.md`:n kartta-reitti otti pelisuodatuksen, joka on ei-tavoite | agentti joutuisi päättämään (ristiriita tiedostojen välillä) |
| 28 | Specit 003–006 käyttivät domainia `koulu.fi` ja Steam Deckiä | agentti joutuisi päättämään (ristiriita tiedostojen välillä) |
| 29 | Poikkeusosoitteet sallivat muun kuin xamk.fi-osoitteen, vaikka asiakas vaatii xamk.fi-päätteen | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 30 | Säännöt 4 ja 5 vapauttivat vain ylläpitäjän tapahtuman, vaikka asiakkaan mukaan ylläpitäjä saa varata milloin vain | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 31 | Ylläpitäjän tapahtumalla ei ollut ylärajaa | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 32 | Asiakkaan "admin saa varata milloin vain ja ylikirjoittaa" oli annettu ylläpitäjälle, vaikka ylläpitäjän ja pääkäyttäjän oikeuksia ei ollut eroteltu | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 33 | Esto koski vain varaamista; ei ollut sanottu, pääseekö estetty kirjautumaan ja kenet ylläpitäjä saa estää | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 34 | `domain.md`:ssä ja `havainnot.md`:ssä viitattiin kurssin esimerkin tenttijärjestelmään | ohjeen rakenne |
| 35 | `tilaus.md`:n Tarkennuksissa asiakkaan vastaukset olivat omin sanoin, vaikka ohje vaatii ne sanatarkasti | ristiriita tai aukko asiakkaan vastaukseen nähden |
| 36 | Sanaston rivi "Ylläpitäjän tapahtuma" sanoi yhä "milloin vain, peruu alle jäävät" | agentti joutuisi päättämään (ristiriita tiedostojen välillä) |
| 37 | Sanaston rivi "Esto" puhui vain varaamisesta | agentti joutuisi päättämään (ristiriita tiedostojen välillä) |
| 38 | Ohjeen nimeämä sana "varaaja" puuttui sanastosta | ohjeen rakenne |
| 39 | Kentällä "henkilömäärän yläraja" ei ollut oletusta | agentti joutuisi päättämään (oletus puuttui) |
| 40 | `docs/images/` oli tyhjä | ohjeen rakenne |
| 41 | Roolijako ja eston kirjautumiseste olivat oletuksia, mutta asiakkaalta ei kysytty | agentti joutuisi päättämään (oletus puuttui) |
| 42 | Tämän tiedoston rakenne poikkesi ohjeen kolmesta osiosta | ohjeen rakenne |
| 43 | `rajapinta.md`:stä puuttuivat specien 003–006 reitit, ja specit odottivat niitä | agentti joutuisi päättämään (ristiriita tiedostojen välillä) |
| 44 | Kattavuusmatriisissa oli aukot säännöille 2, 6, 8, 12, 28 ja 29 | sääntö ilman hylkäyskriteeriä |
| 45 | Kysymättä jääneiden riveiltä puuttui viittaus oletukseen | agentti joutuisi päättämään (oletus puuttui) |
| 46 | Ehdotetut lisäominaisuudet (äänestys, tilastot, huoltotila, kehityskoodi) | ohjeen rakenne |

## Päätökset

Tila: korjattu / hylätty / kysytään asiakkaalta. Korvattu = myöhempi päätös muutti ratkaisun.

| # | Tila | Mitä tehtiin | Miksi |
|---|------|--------------|-------|
| 1 | korjattu | Korvattu päivärajalla (sääntö 21) | Asiakkaan vastaus voittaa oletuksen. |
| 2 | korjattu | Merkitty vahvistetuiksi; horisontti 2 kk | Asiakas vastasi. |
| 3 | korvattu (ks. 32) | Säännöt 4 ja 5 eivät koske ylläpitäjän tapahtumaa | Asiakas: ylläpitäjä varaa milloin vain. |
| 4 | korjattu | Uusi sääntö 33 perumisilmoituksesta; kielto 12 päivitetty | Asiakas: poistosta pitää lähteä tieto. |
| 5 | korjattu | Sanat "rikki / toimiva" | Asiakkaan sanasto. |
| 6 | korjattu | Uutisen sisältö on HTML:ää ja puhdistetaan; editori seuraavaan versioon | Asiakas vaatii editorin, mutta UI ei ole tässä versiossa. |
| 7 | korjattu | `edu.xamk.fi` ja `xamk.fi` | Asiakas: osoite päättyy `xamk.fi`. |
| 8 | korjattu | Uusi sääntö 31 ja käsite poissulkeva pari | Asiakkaan sääntö. Pari on tieto, jotta sitä voi muuttaa ilman koodia. |
| 9 | korjattu | 8 pelipistettä: PC 1–6, PS5, Switch 2; Steam Deck poistettu | Huoneessa nähtiin 6 PC:tä ja 2 konsolia. |
| 10 | korjattu | Täytetty: numeroimattomat PC:t, konsolikaappi, ei ohjeita, vieraat | Huonekäynti. |
| 11 | korjattu | Uusi tilavaraus (sääntö 32), Tapahtuman laji; ADR 0001 lisäys | Asiakas: tavallinenkin käyttäjä voi varata koko tilan. |
| 12 | korjattu | Vaatimukset kirjattu `domain.md`:hen; rakennetaan seuraavassa versiossa | Päätös: kirjataan vaatimuksina, ei omaa speciä. |
| 13 | korjattu | Oletus ma–pe 8–18 | Oma kohta oli tyhjä; arvo on oletus. |
| 14 | korjattu | 15 min | Kuten yllä. |
| 15 | korjattu | Asetus säilyy, oletus 0 min | Päiväraja hoitaa saman asian, eikä 24 h sovi yhteen päivärajan kanssa. |
| 16 | korjattu | Minimal API | Päätös `del.md`:n pohjalta. |
| 17 | korjattu | PostgreSQL tuotannossa, SQLite paikallisesti ja testeissä | Päätös `del.md`:n pohjalta. |
| 18 | korjattu | Nimetty ohjeen mukaan | Ohjeen rakenne. |
| 19 | korjattu | Vastaukset kirjattu omin sanoin | Ohjeen vaihe 0. |
| 20 | korjattu | Kirjoitettu | Ohjeen vaiheet 4 ja 5. |
| 21 | korjattu | Lisätty | Ohjeen vaihe 5. |
| 22 | korjattu | Lisätty | Ohjeen vaihe 5. |
| 23 | korjattu | Viittaus poistettu, perustelu kirjoitettu Elinkaari-kohtaan | Agentti olisi etsinyt tai keksinyt ADR:n. |
| 24 | korjattu | Viittaus poistettu | Sama. |
| 25 | korjattu | Korjattu kriteeriin 18 | Sama. |
| 26 | korjattu | Lauseet ja domain yhtenäistetty (säännöt 21, 31) | Kaksi tiedostoa sanoi eri asiaa. |
| 27 | korjattu | Suodatus poistettu reitiltä | Reitti ja ei-tavoite olivat ristiriidassa. |
| 28 | korjattu | Päivitetty testiaineiston mukaisiksi | Yksi testiaineisto kaikille (`testaus.md`). |
| 29 | korjattu | Poikkeusosoitteet poistettu kaikkialta; spec 005 K3 testaa nyt, että pelkkä sisältäminen ei riitä | Asiakkaan vastaus voittaa. |
| 30 | korvattu (ks. 32) | Myös ylläpitäjän ja pääkäyttäjän pelipistevaraus vapautettu; spec 001 K25 | Asiakkaan vastaus koski kaikkia ylläpitäjän varauksia. |
| 31 | korjattu | Tapahtuman enimmäiskesto asetukseksi (oletus 10 h), sääntö 3; spec 002 K16 | Asiakas sanoi "koko päivä" ilman lukua; 10 h on oletus. |
| 32 | korjattu; kysytään asiakkaalta | Ohitus ja aukioloajan ulkopuolinen varaus vain pääkäyttäjälle; ylläpitäjän tapahtuma vain aukioloaikana tyhjään huoneeseen; horisontti kaikille; asetukset ylläpitäjälle. Kohdan 30 ratkaisu korvattu. Spec 001 K25, spec 002 K2, K3, K7, K8, K15–K18 | Tarkempi jako; oletus, kunnes asiakas vahvistaa. |
| 33 | korjattu; kysytään asiakkaalta | Sääntö 22 estää myös koodilla kirjautumisen, sääntö 25 muutettu. Spec 004 K9, K10, K15, K19 | Sama. |
| 34 | korjattu | Viittaukset poistettu | Ei kuulu tähän tehtävään. |
| 35 | korjattu | Vastaukset lainattu sanatarkasti lainausmerkeissä | Ohje vaatii vastaukset sanatarkasti. |
| 36 | korjattu | Rivi erottaa ylläpitäjän ja pääkäyttäjän tapahtuman | Jäänyt kohdan 32 muutoksesta. |
| 37 | korjattu | Rivi kattaa myös kirjautumisen | Jäänyt kohdan 33 muutoksesta. |
| 38 | korjattu | Lisätty (`Booking.UserId`) | Ohjeen vaihe 2. |
| 39 | korjattu | Oletus lisätty havaintoihin | Checkpoint: jokaisella avoimella on oletus. |
| 40 | avoin: käyttäjä lisää kuvat | Havaintoihin kuvattu, mitä kuvia sinne tulee; kuvat lisätään käsin | Kuvat ovat omasta huonekäynnistä. |
| 41 | kysytään asiakkaalta | Lisätty Kysymättä jääneisiin, ja `AGENTS.md`:n pysähtymissääntö mainitsee ne | Oletus ei ole asiakkaan vastaus. |
| 42 | korjattu | Järjestetty uudelleen | Ohjeen vaihe 6. |
| 43 | korjattu | Reitit, kentät ja virheet lisätty; specien viittaukset päivitetty | `AGENTS.md` kieltää keksimästä reittejä, joten agentti olisi pysähtynyt tai arvannut. |
| 44 | korjattu | Uusi spec 007 (huoneen hallinta) kriteereineen; sääntö 12 merkitty ohitetuksi testiksi kuten muut (!)-säännöt | Ohje: jokaisella säännöllä hylkäyskriteeri. |
| 45 | korjattu | Jokaisella rivillä viittaus `havainnot.md`:hen | Agentti löytää oletuksen suoraan. |
| 46 | hylätty | Ei otettu mukaan | Eivät ole ristiriidassa omien kanssa, eikä asiakas pyytänyt niitä. |

### Jäi asiakkaalle

- (!)-säännöt 10, 11, 12, 23 ja 26 odottavat vahvistusta (`tilaus.md`, Kysymättä jääneet).
- Aukioloajat, PC:iden tunnukset, ilmoitustapa, roolijako ja eston kirjautumiseste ovat oletuksia (`havainnot.md`, Avoimet).
