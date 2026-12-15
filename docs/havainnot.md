# Havainnot — pelihuoneen varausjärjestelmä

Kirjattu pelihuoneessa käynnin ja asiakkaan kanssa käydyn keskustelun jälkeen. Tilauksen kysymykset ja vastaukset ovat `tilaus.md`:ssä. Tänne kirjataan se, mitä huoneessa nähtiin, ja oletukset niille kohdille, jotka jäivät auki.

## Tila

Pelihuonetta ylläpitää opiskelijakunta. Henkilökunta järjestää siellä tapahtumia, kuten turnauksia. Varausjärjestelmää ei vielä ole.

Huoneessa on **kahdeksan pelipistettä**:

| Pelipiste | Alusta | Mitä nähtiin |
|-----------|--------|--------------|
| PC 1 – PC 6 | PC | Kuusi pelitietokonetta. Koneissa ei vielä ollut numerotarroja. |
| PS5 | PlayStation 5 | Säilytetään lukitussa kaapissa. |
| Switch 2 | Nintendo Switch 2 | Säilytetään samassa lukitussa kaapissa. |

- Huoneessa ei ole esillä sääntöjä eikä käyttöohjeita.
- Huoneeseen saa tuoda myös muita kuin koulun opiskelijoita, mutta varaus tehdään aina jonkun käyttäjän nimissä.
- Aukioloaikoja ei ollut ovessa näkyvillä (ks. Avoimet).
- Rooleja on kolme: user, admin ja super admin. Domainissa ne ovat Opiskelija, Ylläpitäjä ja Pääkäyttäjä.

**Kuvat.** `docs/images/`-kansioon lisätään huonekäynnin kuvat käsin: pelipisteet (PC:t ilman numerotarroja), lukittu konsolikaappi ja ovi, jossa ei ole aukioloaikoja eikä sääntöjä. Kuvat ovat agentille kontekstia; teksti yllä on silti ratkaiseva.

## Nykyinen tapa

Varaukset tehdään nyt kahdella tavalla rinnakkain: Discord-kanavalla ja oven paperilapulla. Kumpikaan ei näe toista. Tilauksen kolme ongelmatapausta:

1. **Sama kone on luvattu kahdelle.** Toinen varasi Discordissa ja toinen lapulla samalle ajalle. → sääntö 17, ja konsoleilla myös sääntö 31
2. **Joku istuu koneella koko iltapäivän.** Kukaan ei rajaa, kuinka pitkään yksi ihminen saa varata. → säännöt 3 ja 21 (kesto ja päiväraja) sekä 10, 11 ja 23 (kuittaus, raukeaminen, jäähy)
3. **Turnauspäivänä koneilla istuu ihmisiä, jotka "varasivat viime viikolla".** Tapahtuma ei näy samassa paikassa kuin varaukset. → säännöt 18 ja 24 (pääkäyttäjän tapahtuma voittaa)

Kaikki kolme ratkeavat samalla tavalla: varaukset ja tapahtumat ovat yhdessä järjestelmässä, ja säännöt tarkistetaan siellä.

## Huoneessa selvinneet

| Kysymys (`tilaus.md`) | Mitä selvisi |
|------------------------|--------------|
| Mitä pelipisteitä on ja miten ne on merkitty? | 6 PC:tä ja 2 konsolia, yhteensä 8. PC:itä ei ole numeroitu. Tunnukset ovat oletus (ks. Avoimet). |
| Miksi konsoleita ei voi käyttää yhtä aikaa? | Asiakkaan sääntö on, ettei PS5:tä ja Switch 2:ta varata päällekkäin. Syytä ei nähty, koska konsolit olivat kaapissa. |
| Onko säännöt tai ohjeet näkyvillä? | Ei ole. Siksi ohjeet ovat järjestelmässä (`domain.md`, Ohjeet). |
| Saako mukaan tuoda muita? | Saa, mutta varaus on aina käyttäjän nimissä. Vieraita ei kirjata järjestelmään. |
| Onko valvoja tai avainvastaava? | Konsolit ovat lukossa, joten jollakulla on avain. Kuka, ei selvinnyt (ks. Avoimet). |
| Voiko ovelle laittaa tabletin? | Ei selvinnyt. |

**Ristiriita tilauksen kanssa:** tilaus puhuu vain siitä, ettei samaa pelipistettä anneta kahdelle. Asiakas lisäsi, että kahta eri pelipistettä (PS5 ja Switch 2) ei myöskään saa varata päällekkäin. Tästä tuli oma sääntö (`domain.md`, sääntö 31). Lisäksi tilaus sanoo, että opiskelija varaa *yhden pelipisteen*, mutta asiakas sanoi, että tavallinenkin käyttäjä voi varata koko tilan. Ratkaisu: tilavaraus (`domain.md`, sääntö 32; ADR 0001).

## Avoimet

Näihin ei ole asiakkaan vastausta. Oletukset ovat ehdotuksia, eikä asiakas ole vahvistanut niitä. **Jos tehtävä riippuu jostakin näistä, agentin pitää pysähtyä ja kysyä.**

### Huone ja pelipisteet

| Avoin kysymys | Oletus tänään |
|---------------|---------------|
| Mitkä ovat pelipisteiden tunnukset? | PC 1 – PC 6, PS5 ja Switch 2. Ylläpitäjä voi vaihtaa tunnuksen, kun tarrat tulevat. Tunnus ei ole koodissa. |
| Miten vierekkäisyys määritellään? | Ylläpitäjä kirjaa naapurit käsin. Etäisyys kuvassa ei ratkaise vierekkäisyyttä. |
| Kuka avaa konsolikaapin? | Ei ratkaista järjestelmässä. Ohjeisiin kirjataan, keneltä avain saadaan. |
| Miten konsoli varataan? | Konsoli on yksi pelipiste. Istumapaikkojen määrä on pelkkä tieto, ja varaaja vastaa seurueestaan. |
| Mitä tapahtuu, kun pelipiste merkitään rikki? | Pisteeseen ei oteta uusia varauksia, ja tila näkyy kaikille. Olemassa olevat varaukset jäävät voimaan, ja ylläpitäjä peruu ne käsin, jolloin varaaja saa ilmoituksen. |
| Johtaako vikailmoitus automaattisesti rikki-tilaan? | Ei. Ylläpitäjä päättää. |
| Montako ihmistä huoneessa saa olla? | Lukua ei tiedetä. Pelihuoneella on kenttä henkilömäärän ylärajalle, ja se näytetään ohjeissa, mutta järjestelmä ei valvo sitä, koska vieraita ei kirjata. |

### Pelit

| Avoin kysymys | Oletus tänään |
|---------------|---------------|
| Miten asennukset kirjataan? | Ylläpitäjä kirjaa ne käsin pelipisteittäin, joten PC 1:llä ja PC 2:lla voi olla eri pelit. Automaattinen synkronointi ei ole tavoite. |
| Onko konsolipelejä fyysisinä levyinä tai kasetteina? | Mahdollisesti, mutta fyysisiä kopioita ei kirjata tässä versiossa. |
| Kenen pelitilillä pelataan? | Ei tiedossa. Domainiin kirjataan vain tilin kuvaus, ei koskaan tunnuksia. (!) Yhdellä Steam-tilillä voi pelata vain yhdellä koneella kerrallaan. Jos PC:t jakavat tilin, peli voi näkyä kahdella pisteellä mutta olla pelattavissa vain toisella. **Tarkista ennen kuin tästä tehdään sääntö.** |

### Varaukset ja aika

| Avoin kysymys | Oletus tänään |
|---------------|---------------|
| Mitkä ovat aukioloajat? | Ma–pe 8–18, viikonloppuna suljettu. Yksi aikaväli tai suljettu jokaiselle viikonpäivälle. Aukioloaika ei ylitä keskiyötä. Poikkeuspäivät ovat mukana. |
| Mitkä ovat muut varausasetukset? | Arvot ovat asetuksia, eikä koodiin kirjoiteta lukuja (`arkkitehtuuri.md`, kielto 9). Vahvistetut: vähimmäiskesto 30 min, päiväraja 4 h, horisontti 2 kuukautta. Oletukset: rakeisuus 15 min, yhden varauksen enimmäiskesto 4 h, tapahtuman enimmäiskesto 10 h, vähimmäistauko 0 min, kuittaus aukeaa 10 min ennen alkua ja armoaika on 15 min. |
| Saako päivän neljä tuntia jakaa useaan varaukseen? | Saa. Päiväraja on summa, ei yhden varauksen pituus. Vähimmäistauko on olemassa asetuksena, mutta oletuksena se on 0, koska päiväraja estää jo koko iltapäivän varaamisen. |
| Mitä tapahtuu varauksille, kun päivä suljetaan poikkeuksella? | Ylläpitäjä peruu ne käsin, ja varaajat saavat ilmoituksen. |
| Mitä tapahtuu, kun tapahtuma järjestetään varausten päälle? | Pääkäyttäjän tapahtuma voittaa, ja alkamattomat varaukset perutaan syyllä "tapahtuma". Jos jokin varaus on jo käynnissä, tapahtumaa ei luoda. Ylläpitäjän tapahtuma hylätään, jos huone ei ole tyhjä. |
| Koskevatko aukioloajat ja horisontti ylläpitäjää? | Aukioloajat sitovat ylläpitäjää, mutta eivät pääkäyttäjää: vain pääkäyttäjä saa varata tai järjestää tapahtuman aukioloajan ulkopuolelle. Horisontti (2 kk) koskee kaikkia. Ks. Roolien jako. |
| Kuinka pitkä ylläpitäjän tapahtuma voi olla? | Ylläpitäjän järjestämä enintään 10 tuntia (asetus), eli yksi koko aukiolopäivä 8–18. Pääkäyttäjän tapahtumalla rajaa ei ole. Asiakas puhui "koko päivästä" antamatta tuntimäärää; luku on oletus. |
| Saako käyttäjä useamman pelipisteen samaan aikaan? | Ei yksittäisinä varauksina. Kaverit varaavat vierekkäiset pisteet kukin itse. Koko tilan voi varata tilavarauksena, jos huone on tyhjä. |
| Kuinka pitkä tavallisen käyttäjän tilavaraus voi olla? | Sama päiväraja kuin muillakin varauksilla (4 h). |

### Päiväraja

| Avoin kysymys | Oletus tänään |
|---------------|---------------|
| Kenellä on päiväraja? | Vain opiskelijoilla. Ylläpitäjiä ja pääkäyttäjiä se ei koske. |
| Mikä päivä lasketaan? | Kalenteripäivä huoneen paikallisessa ajassa. Varaus lasketaan sen päivän rajaan, jona se alkaa. |
| Kuluttaako peruttu, rauennut tai etuajassa lopetettu varaus päivärajaa? | Peruttu ei kuluta. Rauennut kuluttaa koko varatun ajan, mikä toimii pelotteena. Etuajassa lopetettu kuluttaa lopetukseen asti. |
| Kuluttaako tilavaraus päivärajaa? | Kuluttaa, koska sen tekee tavallinen käyttäjä. Ylläpitäjän tapahtuma ei kuluta. |

### Poisjäännit ja estot

| Avoin kysymys | Oletus tänään |
|---------------|---------------|
| Miten saapuminen todennetaan ilman kameroita? | Ovella on tabletti tai näyttö, jossa kuittauskoodi vaihtuu minuutin välein, ja varaaja syöttää koodin puhelimeensa. Jos tabletti ei ole mahdollinen, varavaihtoehto on QR-tarra pelipisteessä ja tarkistus kampuksen verkosta, mutta verkkotarkistuksen toimivuus pitää selvittää koulun IT:ltä. Pelkkää QR-tarraa ei käytetä, koska tarrasta otettu kuva toimii kotoa. |
| Onko raukeaminen asiakkaan perumissäännön vastainen? | (!) Tulkinta on, että raukeaminen on oma tilansa eikä perumista. Asiakkaan pitää vahvistaa tämä. Sama koskee etuajassa lopettamista. |
| Mitä poisjäänneistä seuraa? | Automaattista jäähyä ei ole tässä versiossa; ylläpitäjä päättää jäähystä. Sääntö 23 (!) odottaa asiakkaan vahvistusta. |
| Mitä esto koskee? | Varaamista ja kirjautumista. Uusi kirjautuminen koodilla hylätään, ja vastaus kertoo eston syyn ja päättymisajan. Jo avattu laiteistunto jää voimaan, joten sillä voi selata ja katsoa oman eston, mutta ei varata. Kirjautumatta voi selata kuten kuka tahansa. |
| Kenet saa estää? | Ylläpitäjä ja pääkäyttäjä voivat estää kenet tahansa paitsi pääkäyttäjän. Pääkäyttäjää ei voi estää, eikä kukaan estä itseään. |
| Mitä estetyn tuleville varauksille tapahtuu? | Alkamattomat varaukset perutaan syyllä "esto", ja varaaja saa ilmoituksen. |

### Roolien jako

Asiakas puhui "administa" erottelematta, kumpi rooli saa ohittaa rajat. Oletuksena opettaja on pääkäyttäjä, ja oikeudet on jaettu alla tarkemmin. Asiakkaan pitää vahvistaa jako.

| Avoin kysymys | Oletus tänään |
|---------------|---------------|
| Kuka saa ylikirjoittaa varauksia? | Vain pääkäyttäjä. Hänen tapahtumansa peruu alle jäävät alkamattomat varaukset, ja varaajat saavat ilmoituksen. Ylläpitäjän tapahtuma vaatii tyhjän huoneen. |
| Kuka saa varata milloin vain? | Pääkäyttäjä, myös iltaisin ja viikonloppuna. Ylläpitäjä on sidottu aukioloaikoihin. |
| Kuka muuttaa aukioloajat ja varausasetukset? | Ylläpitäjä (ja siten myös pääkäyttäjä). |
| Kuka antaa roolit? | Vain pääkäyttäjä. |

### Ilmoitukset

| Avoin kysymys | Oletus tänään |
|---------------|---------------|
| Miten varaajalle kerrotaan, että hänen varauksensa poistettiin? | Sähköpostilla samaan osoitteeseen, jolla hän kirjautuu. Viestissä on pelipiste, aika ja syy. |
| Milloin ilmoitus lähtee? | Aina, kun joku muu kuin varaaja itse peruu varauksen: ylläpitäjä, tapahtuma tai esto. Oma peruminen ei lähetä viestiä. |
| Mitä jos lähetys epäonnistuu? | Peruminen pysyy voimassa. Epäonnistuminen kirjataan lokiin ilman sähköpostiosoitetta. Uudelleenyritys ei ole tässä versiossa. |

### Tunnistautuminen

| Avoin kysymys | Oletus tänään |
|---------------|---------------|
| Mitkä domainit hyväksytään? | Kaksi päätettä, jotka molemmat loppuvat `xamk.fi`: `edu.xamk.fi` on opiskelijoiden ja `xamk.fi` henkilökunnan. Muita osoitteita ei hyväksytä, joten huoneen ulkopuolinen vieras ei saa tunnusta: hän pelaa kutsujansa varauksella. |
| Mitkä ovat kirjautumiskoodin rajat? | Koodi on 6 numeroa ja voimassa 15 minuuttia, ja se mitätöityy 5 väärän yrityksen jälkeen. Koodin voi pyytää enintään 3 kertaa 15 minuutissa. |
| Kuinka kauan laiteistunto on voimassa? | Istunto ei vanhene, kun laitetta käytetään. Se päättyy 180 päivän käyttämättömyyden jälkeen. |
| Miten valmistuneen pääsy päättyy? | Sähköposti vahvistetaan uudelleen lukuvuoden vaihtuessa (asetus, esim. 1.8.). Ilman vahvistusta voi selata mutta ei varata. |
| Miten ensimmäinen pääkäyttäjä syntyy? | Konfiguraatiosta, sähköpostiosoitteiden listana. |

### Tietosuoja ja laajeneminen

| Avoin kysymys | Oletus tänään |
|---------------|---------------|
| Kuka näkee varaajan nimen? | Kirjautumaton näkee vain tilan. Opiskelija näkee omat varauksensa. Muiden nimet näkyvät vain ylläpitäjälle. |
| Kuinka kauan henkilötietoja säilytetään? | Varausten käyttäjätunniste anonymisoidaan 12 kuukauden jälkeen. Käyttäjän poistopyyntö käsitellään samalla tavalla. |
| Miten toinen kampus otetaan mukaan? | Se ei ole tavoite tässä versiossa. Kampus on toinen Pelihuone. |

## Koeajo

> Ei vielä ajettu. Täytä ensimmäisen koeajon jälkeen, kun spec 001 on käyty läpi suunnittelutilassa.

- **Missä agentti kysyi:**
- **Missä se arvasi:**
- **Mikä lause puuttui:**

Koeajossa tarkistetaan vähintään seuraavat:

- [ ] Säännöt 1–16 ovat entiteeteissä tai arvoissa, ja säännöt 17–33 ovat use caseissa.
- [ ] Domainissa ei ole EF-viittausta eikä `DateTime.Now`-kutsua. Nyt-hetki tulee parametrina.
- [ ] Tapahtuma on koodissa `RoomEvent` eikä `Event`.
- [ ] Saatavuutta, päiväkäyttöä, raukeamista ja käyttöastetta ei tallenneta.
- [ ] Sääntö 17 ja Saatavuus kysyvät samaa `IsActive(now)`-metodia.
- [ ] (!)-merkittyjä sääntöjä ei ole toteutettu ennen vahvistusta.
- [ ] Kirjautumiskoodista tallennetaan vain tiiviste, ja pelitileistä vain kuvaus.

Tehty jo ennen koeajoa: sanastossa on Koodissa-sarake alusta asti, ja `AGENTS.md`:n mukaan suunnitelman kohta 1 listaa luetut tiedostot.
