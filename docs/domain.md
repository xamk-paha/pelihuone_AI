# Domain — pelihuoneen varausjärjestelmä

(!) = sääntö odottaa asiakkaan vahvistusta (ks. `tilaus.md`, Kysymättä jääneet). Agentti ei toteuta (!)-merkittyä sääntöä ennen kuin merkki on poistettu.

## Sanasto

Asiakkaan sanat. Sama sana koodissa.

| Sana | Koodissa | Yksi lause |
|------|----------|------------|
| **Pelihuone** | `GameRoom` | Yksi huone: pelipisteet, aukioloajat, varausasetukset, päiväraja ja ohjeet. Nyt yksi, ensi vuonna useampi. |
| **Pelipiste** | `GamingStation` | Huoneen yksi laite tunnuksella, esim. "PC 1" tai "PS5". Varauksen kohde. |
| **Alusta** | `Platform` | PC, PS5 tai Switch 2. |
| **Pelipisteen tila** | `StationStatus` | Toimiva (`Working`) tai rikki (`Broken`). Asiakkaan sanat; näkyy kaikille. |
| **Sijainti** | `Position` | Pelipisteen paikka huoneessa suhteellisina koordinaatteina (x, y välillä 0–1). |
| **Naapuri** | `Neighbours` | Ylläpitäjän kirjaama tieto siitä, mitkä pelipisteet ovat vierekkäin. |
| **Poissulkeva pari** | `ExclusivePair` | Kaksi pelipistettä, joita ei saa varata päällekkäin, vaikka ne ovat eri laitteita. Nyt PS5 ja Switch 2. |
| **Peli** | `Game` | Pelikatalogin peli: nimi ja alustat, joilla se toimii. |
| **Asennus** | `Installation` | Peli on asennettuna tietylle pelipisteelle. |
| **Aikaväli** | `TimeSlot` | Alku ja loppu. Sekä varauksella että tapahtumalla on aikaväli. |
| **Aukioloajat** | `OpeningHours` | Viikonpäiväkohtainen aikaväli tai suljettu. |
| **Poikkeuspäivä** | `OpeningException` | Yksittäinen päivä, jolloin huone on suljettu tai auki eri aikaan. |
| **Varausasetukset** | `BookingPolicy` | Rakeisuus, vähimmäis- ja enimmäiskesto, tapahtuman enimmäiskesto, vähimmäistauko, varaushorisontti, päiväraja ja kuittausikkuna. |
| **Varaaja** | `Booking.UserId` | Käyttäjä, jonka nimissä varaus on. Hän vastaa myös mukanaan tuomistaan vieraista, joita ei kirjata. Ei oma käsite, vaan Varauksen kenttä. |
| **Varaus** | `Booking` | Yhden käyttäjän varaus yhdelle pelipisteelle yhdeksi aikaväliksi. |
| **Saapumisen kuittaus** | `CheckIn` | Varaaja vahvistaa olevansa paikalla syöttämällä ovella näkyvän koodin. (!) |
| **Kuittauskoodi** | `CheckInCode` | Ovella olevalla näytöllä näkyvä, minuutin välein vaihtuva koodi. (!) |
| **Rauennut** | `ExpiredNoShow` | Varaus, jonka saapumista ei kuitattu ajoissa. Lasketaan, ei tallenneta. (!) |
| **Tapahtuma** | `RoomEvent` | Koko pelihuoneen varaus. Kaksi lajia: ylläpitäjän tapahtuma (järjestäjänä ylläpitäjä tai pääkäyttäjä) ja opiskelijan tilavaraus. |
| **Ylläpitäjän tapahtuma** | `RoomEventKind.StaffEvent` | Henkilökunnan järjestämä, esim. turnaus. Ylläpitäjän järjestämä on aukioloaikana ja vain tyhjässä huoneessa; pääkäyttäjän järjestämä voi olla milloin vain ja peruu alle jäävät varaukset. |
| **Tilavaraus** | `RoomEventKind.RoomBooking` | Opiskelijan varaus koko huoneelle. Onnistuu vain tyhjään huoneeseen eikä peru mitään. |
| **Tapahtumasarja** | `EventSeries` | Toistuva ylläpitäjän tapahtuma, esim. viikoittainen peli-ilta. Jokainen kerta on oma Tapahtumansa. |
| **Käyttäjä** | `User` | Koulun sähköpostilla tunnistettu henkilö, jolla on yksi rooli. |
| **Rooli** | `Role` | Opiskelija (`Student`), Ylläpitäjä (`Admin`) tai Pääkäyttäjä (`SuperAdmin`). |
| **Kirjautumiskoodi** | `LoginCode` | Sähköpostiin lähetetty kertakäyttöinen koodi. |
| **Laiteistunto** | `DeviceSession` | Yhden laitteen kirjautuminen. Pysyy voimassa niin kauan kuin laitetta käytetään. |
| **Esto** | `Suspension` | Ylläpitäjän tai pääkäyttäjän antama kielto varata ja kirjautua uudelleen. Jäähyllä on loppu, porttikiellolla ei. |
| **Päiväraja** | `DailyLimit` | Kuinka paljon varausaikaa opiskelija saa käyttää yhden päivän aikana. |
| **Päivän käyttö** | `UsedToday` | Opiskelijan saman päivän varauksista kertynyt aika. Lasketaan, ei tallenneta. |
| **Perumisilmoitus** | `CancellationNotice` | Viesti varaajalle, kun joku muu peruu hänen varauksensa. |
| **Saatavuus** | `Availability` | Mikä on vapaana nyt ja tänään. Lasketaan, ei tallenneta. |
| **Ohjeet** | `RoomGuidelines` | Huoneen säännöt tekstinä, versionumerolla. |
| **Uutinen** | `NewsPost` | Ylläpitäjän julkaisema tiedote etusivulle. Sisältö on HTML:ää. |
| **Vikailmoitus** | `FaultReport` | Käyttäjän ilmoitus rikkinäisestä pelipisteestä. |
| **Pelitoive** | `GameRequest` | Opiskelijan toive uudesta pelistä toivelistalle. |

Valinnat:
- "Kone", "paikka" vai "pelipiste" → **pelipiste**, koska konsoli ei ole kone ja paikka sekoittuu sijaintiin.
- "Tila" → **pelihuone**, koska "tila" tarkoittaa jo olion tilaa (toimiva/rikki).
- "Huollossa" → **rikki**, koska asiakas käyttää sanoja rikki ja toimiva.
- Tapahtuma on `RoomEvent`, ei `Event`: `Event` sekoittuu C#:n eventteihin ja domain-eventteihin, joita tässä ei ole.
- Tilavaraus on Tapahtuman laji eikä oma käsite, koska molemmat varaavat koko huoneen ja estävät yksittäisvaraukset samalla tavalla (ADR 0001).
- SOV:n "user"-rooli on **Opiskelija** (`Student`), jotta rooli ei sekoitu `User`-olioon.
- Pelipisteen tyyppi (PC/konsoli) korvattiin **alustalla**, koska PS5 ja Switch 2 eroavat toisistaan peleiltään.
- Jäähy ja porttikielto ovat sama käsite **Esto**; ne eroavat vain siinä, onko loppua.
- Viikko- tai kuukausibudjetti korvattiin **päivärajalla**, koska asiakas sanoi neljä tuntia päivässä.
- Tunnisteet ovat koodissa englanniksi; sarake "Koodissa" on ainoa sallittu vastine (näin agentti ei keksi omia nimiä).

## Käsitteet

Kentät sanoina.

- **Pelihuone:** nimi, aukioloajat, poikkeuspäivät, varausasetukset, ohjeet (teksti ja versio), henkilömäärän yläraja, kuittauskoodin salaisuus, pelipisteet, poissulkevat parit.
- **Pelipiste:** tunnus, alusta, sijainti, naapurit, istumapaikkojen määrä, tila (toimiva/rikki), varustelu (vapaa teksti), esteetön (kyllä/ei), pelitili (kuvaus, esim. "huoneen Steam-tili" — **ei koskaan tunnuksia**), asennukset.
- **Peli:** nimi, alustat.
- **Asennus:** peli, kirjattu.
- **Uutinen:** otsikko, sisältö (HTML, puhdistettu tallennettaessa), julkaisija, julkaistu.
- **Varausasetukset:** rakeisuus, vähimmäiskesto, enimmäiskesto, tapahtuman enimmäiskesto, vähimmäistauko, varaushorisontti, päiväraja, kuittausikkuna (kuinka paljon ennen alkua se aukeaa, ja armoaika alun jälkeen).
- **Varaus:** pelihuone, pelipiste, käyttäjä, aikaväli, luotu, kuitattu (voi puuttua), lopetettu etuajassa (voi puuttua), peruttu (voi puuttua), perumisen syy (varaaja, ylläpitäjä, tapahtuma, esto), perujan tunniste, vapaamuotoinen perumisen selitys (voi puuttua).
- **Tapahtuma:** pelihuone, laji (ylläpitäjän tapahtuma / tilavaraus), nimi, aikaväli, järjestäjä, sarja (voi puuttua), peruttu (voi puuttua).
- **Perumisilmoitus:** varaus, vastaanottaja (käyttäjä), syy, selitys, lähetetty (voi puuttua).
- **Käyttäjä:** tunniste, sähköposti, näyttönimi, rooli, sähköposti vahvistettu (hetki), hyväksytty ohjeversio.
- **Kirjautumiskoodi:** sähköposti, koodin tiiviste (ei itse koodia), luotu, vanhenee, väärät yritykset, käytetty.
- **Laiteistunto:** käyttäjä, laitteen kuvaus, luotu, viimeksi käytetty, mitätöity (voi puuttua).
- **Esto:** kohdekäyttäjä, alku, loppu (voi puuttua = porttikielto), syy, antaja, kumottu (voi puuttua).
- **Vikailmoitus:** pelipiste, ilmoittaja, kuvaus, luotu, käsitelty (voi puuttua).
- **Pelitoive:** pelin nimi, alusta, toivoja, luotu, päätös (hyväksytty/hylätty, voi puuttua), käsittelijä.
- **Järjestelmäasetukset:** sallitut sähköpostidomainit (`edu.xamk.fi`, `xamk.fi`), lukuvuoden alkupäivä, poisjääntiraja ja jäähyn pituus, laiteistunnon käyttämättömyysraja.

Varaus on aina yhden käyttäjän nimissä. Mukana olevia vieraita ei kirjata.

## Invariantit

Paikan ratkaisee kysymys: *mitä tietoa tarkistus tarvitsee?* Yhden olion oma data → entiteetti tai arvo. Haku tai toinen olio → use case. Nyt-hetki annetaan aina parametrina, jotta säännöt voi testata ilman kelloa. Kaikki raja-arvot ovat asetuksia, koska asiakas haluaa voida muuttaa jokaista sääntöä.

| # | Sääntö | Paikka | Miksi juuri siinä |
|---|--------|--------|-------------------|
| 1 | Aikavälin alku on ennen loppua | **Aikaväli** (arvo) | Virheellistä väliä ei voi luoda. |
| 2 | Varausasetukset ovat johdonmukaiset: vähimmäiskesto ≤ enimmäiskesto ≤ päiväraja, kestot ovat rakeisuuden monikertoja, armoaika < vähimmäiskesto | **Varausasetukset** (arvo) | Asetukset tarkistetaan yhdessä; ristiriitaista asetusta ei voi tallentaa. |
| 3 | Varauksen ja tilavarauksen kesto on vähimmäis- ja enimmäiskeston välillä, ja alku ja loppu osuvat rakeisuuden rajoille. Ylläpitäjän järjestämä tapahtuma on enintään tapahtuman enimmäiskeston mittainen; pääkäyttäjän tapahtumaa raja ei koske. | **Pelihuone** | Asetukset ovat huoneen omaa dataa. Estää "koko iltapäivän" ja viiden minuutin aukot. Järjestäjän roolin kertoo use case kutsuessaan. |
| 4 | Varaus ja tilavaraus ovat kokonaan aukioloaikojen sisällä, poikkeuspäivät huomioiden. Aukioloaika ei ylitä keskiyötä. Sääntö koskee myös ylläpitäjää; vain pääkäyttäjän tekemä varaus tai tapahtuma saa olla aukioloajan ulkopuolella. | **Pelihuone** | Aukioloajat ja poikkeuspäivät ovat huoneen omaa dataa. Varaajan tai järjestäjän roolin kertoo use case kutsuessaan. |
| 5 | Varaus ja tilavaraus alkavat aikaisintaan kuluvassa rakeisuusjaksossa, tapahtuma tulevaisuudessa. Kaikki alkavat enintään varaushorisontin päässä; horisontti koskee jokaista roolia. | **Pelihuone** | Horisontti on huoneen asetus. Kuluva jakso sallii "varaa nyt" -varauksen paikan päällä. |
| 6 | Pelipisteen tunnus on huoneessa yksilöllinen. Naapuruus ja poissulkeva pari ovat symmetrisiä, piste ei ole oma parinsa, ja molemmat ovat samassa huoneessa. | **Pelihuone** | Huone tuntee omat pelipisteensä. |
| 7 | Rikki-tilassa olevaa pelipistettä ei voi varata | **Pelipiste** (Pelihuone kysyy) | Tila on pelipisteen omaa dataa. |
| 8 | Peli asennetaan vain alustalle, jota se tukee; samaa peliä ei asenneta kahdesti | **Pelipiste** | Alusta ja asennukset ovat pelipisteen omaa dataa. |
| 9 | Varauksen voi perua vain ennen sen alkua ja vain kerran | **Varaus** | Alku ja peruttu-kenttä ovat varauksen omaa dataa. Pätee, perui sen varaaja, ylläpitäjä, tapahtuma tai esto. |
| 10 | Saapumisen voi kuitata vain kerran, vain kuittausikkunassa ja vain voimassa olevaan varaukseen. (!) | **Varaus** | Aikaväli ja kuitattu-kenttä ovat varauksen omaa dataa. |
| 11 | Varaus, jota ei ole kuitattu armoajan loppuun mennessä, on rauennut eikä ole voimassa. (!) | **Varaus** (`IsActive(now)`) | Raukeamista ei ajeta taustatyönä vaan se lasketaan. Säännöt 17–19 ja Saatavuus kysyvät samaa metodia, joten ne eivät voi olla eri mieltä. |
| 12 | Varausta voi jatkaa vain sen ollessa käynnissä. Etuajassa voi lopettaa vain kuitatun, käynnissä olevan varauksen; loppu pyöristetään ylös rakeisuuteen. Lopetus (!) | **Varaus** | Aikaväli ja kuittaus ovat varauksen omaa dataa. Jatkon muut ehdot ovat use casessa (17, 18, 20, 21, 31). |
| 13 | Tapahtuman voi perua vain ennen sen alkua ja vain kerran | **Tapahtuma** | Sama kuin säännössä 9. |
| 14 | Kirjautumiskoodi on kertakäyttöinen, vanhenee ja mitätöityy liian monen väärän yrityksen jälkeen | **Kirjautumiskoodi** | Kaikki tarvittava on koodin omaa dataa. |
| 15 | Mitätöity tai liian kauan käyttämättä ollut laiteistunto ei kelpaa | **Laiteistunto** | Istunnon omaa dataa. |
| 16 | Esto on voimassa alusta loppuun (tai toistaiseksi), ellei sitä ole kumottu. Syy on pakollinen. | **Esto** | Eston omaa dataa. |
| 17 | Samaa pelipistettä ei varata kahdelle päällekkäin | **Use case** (varaa, jatka) | Vaatii haun saman pisteen voimassa olevista varauksista. Rinnakkaiset pyynnöt: haku ja tallennus yhtenä yksikkönä — miten, on infrastruktuurin asia; sääntö ei muutu. |
| 18 | Tapahtuman tai tilavarauksen aikana ei ole yksittäisvarauksia | **Use case** (varaa, jatka) | Vaatii haun huoneen tapahtumista. Toinen suunta on säännöissä 24 ja 32. |
| 19 | Käyttäjällä on enintään yksi voimassa oleva varaus kerrallaan | **Use case** (varaa, tilavaraa) | Haku käyttäjän varauksista. Vierekkäiset paikat varaa kukin itse. Päivään saa silti mahtua useampi peräkkäinen varaus. |
| 20 | Käyttäjän kahden varauksen väli on vähintään vähimmäistauko (oletus 0 min) | **Use case** (varaa, jatka) | Haku käyttäjän varauksista. Asetus on olemassa, jotta asiakas voi ottaa tauon käyttöön ilman koodimuutosta. |
| 21 | Opiskelijan varaukset ja tilavaraukset yhden päivän aikana ovat yhteensä enintään päivärajan verran. Varaus lasketaan sen päivän rajaan, jona se alkaa. | **Use case** (varaa, jatka, tilavaraa) | Vaatii summan käyttäjän saman päivän varauksista. Ei koske ylläpitäjiä eikä pääkäyttäjiä. |
| 22 | Varata voi vain, jos käyttäjällä ei ole voimassa olevaa estoa, sähköposti on vahvistettu kuluvana lukuvuonna ja voimassa oleva ohjeversio on hyväksytty. Myös koodilla kirjautuminen hylätään, kun käyttäjällä on voimassa oleva esto. | **Use case** (varaa, tilavaraa, kirjaudu koodilla) | Vertaa käyttäjää, estoja ja pelihuoneen ohjeversiota — kolme oliota. |
| 23 | Jos käyttäjällä on poisjääntirajan verran rauenneita varauksia tarkastelujaksolla, hänelle syntyy automaattinen jäähy | **Use case** (varaa) | Vaatii haun. Tarkistetaan seuraavan varausyrityksen yhteydessä, joten taustatyötä ei tarvita. (!) |
| 24 | Ylläpitäjän tapahtumat eivät mene päällekkäin keskenään. Pääkäyttäjän tapahtuma peruu päällekkäiset alkamattomat varaukset ja tilavaraukset; jos jokin niistä on jo alkanut, tapahtumaa ei luoda. Ylläpitäjän järjestämä tapahtuma luodaan vain, jos aikavälillä ei ole yhtään varausta tai tilavarausta, eikä se peru mitään. Sarjan jokainen kerta tarkistetaan erikseen. | **Use case** (järjestä tapahtuma) | Koskee muita tapahtumia ja montaa varausta. Perutus kulkee sääntöjen 9 ja 13 kautta. |
| 25 | Ylläpitäjä ja pääkäyttäjä voivat estää kenet tahansa paitsi pääkäyttäjän; pääkäyttäjää ei voi estää kukaan, eikä kukaan estä itseään. Esto peruu kohteen alkamattomat varaukset. | **Use case** (anna esto) | Vertaa kahden käyttäjän rooleja ja koskee montaa varausta. |
| 26 | Kuittauskoodi on oikea vain, jos se vastaa pelihuoneen salaisuudesta tälle hetkelle laskettua koodia | **Use case** (kuittaa) | Tarvitsee Pelihuoneen ja Varauksen. (!) |
| 27 | Kirjautumiskoodin saa vain sähköpostiin, joka päättyy sallittuun domainiin (`edu.xamk.fi`, `xamk.fi`). Muita osoitteita ei hyväksytä missään tilanteessa. Sähköposti on yksilöllinen. Uusi koodi mitätöi saman osoitteen edellisen. Koodipyyntöjä on rajattu määrä aikayksikössä. | **Use case** (pyydä koodi) | Vaatii järjestelmäasetukset ja haun aiemmista koodeista. |
| 28 | Pelipistettä, jolla on tulevia varauksia, ei poisteta | **Use case** (poista pelipiste) | Vaatii haun. Poiston sijaan piste merkitään rikki. |
| 29 | Pääkäyttäjiä on aina vähintään yksi | **Use case** (anna rooli) | Vaatii laskennan kaikista käyttäjistä. |
| 30 | Kukin rooli tekee vain sen, mihin sillä on oikeus (ks. Roolit) | **Use case** | Tarvitsee kirjautuneen käyttäjän ja kohteen. |
| 31 | Poissulkevan parin pisteitä (PS5 ja Switch 2) ei varata päällekkäin | **Use case** (varaa, jatka) | Vaatii haun parin toisen pisteen varauksista. Yksi varaus ei tiedä toisen pisteen varauksia. |
| 32 | Tilavaraus onnistuu vain, jos huoneessa ei ole aikavälillä yhtään voimassa olevaa varausta, tilavarausta eikä tapahtumaa. Tilavaraus ei peru mitään. | **Use case** (tilavaraa) | Vaatii haun koko huoneen varauksista ja tapahtumista. Erottaa opiskelijan tilavarauksen pääkäyttäjän tapahtumasta, joka voittaa. |
| 33 | Kun varauksen tai tilavarauksen peruu joku muu kuin varaaja itse (ylläpitäjä, tapahtuma tai esto), varaajalle syntyy perumisilmoitus | **Use case** (peru, järjestä tapahtuma, anna esto) | Vaatii varaajan tiedot ja perujan. Use case muodostaa ilmoituksen, ja lähetys on infrastruktuuria (`IEmailSender`). |

Säännöt 1–16 voi tarkistaa yhden olion omasta datasta, eikä niitä voi ohittaa tulemalla toisesta suunnasta. Säännöt 17–33 ovat use casessa, koska ne tarvitsevat haun tai useamman olion.

## Roolit

Oikeusjako on asiakkaan vastaus (`tilaus.md`, Tarkennukset) täydennettynä oletuksilla (`havainnot.md`). Kun asiakkaan vastaus ei erottele ylläpitäjää ja pääkäyttäjää, jako on oletus (`havainnot.md`, Roolien jako). Jokaisella roolilla on myös edellisen rivin oikeudet.

| Rooli | Saa tehdä |
|-------|-----------|
| Kirjautumaton | Katsoa saatavuutta, pelejä, uutisia ja ohjeita. Pyytää kirjautumiskoodia. |
| Opiskelija (`Student`) | Varata pelipisteen tai koko tilan (tilavaraus), jatkaa, lopettaa, kuitata ja perua omia varauksiaan. Katsoa omat varauksensa ja päivän käyttönsä. Ilmoittaa vian, lisätä pelitoiveen, hallita omia laiteistuntojaan. |
| Ylläpitäjä (`Admin`) | Järjestää tapahtuman aukioloaikana tyhjään huoneeseen (enintään tapahtuman enimmäiskesto) ja perua tapahtumia. Perua kenen tahansa alkamattoman varauksen syyllä. Antaa ja kumota estoja muille kuin pääkäyttäjille. Asettaa aukioloajat, poikkeuspäivät ja varausasetukset. Merkitä pelipisteen rikki tai toimivaksi. Hallita pelipisteitä, naapureita, poissulkevia pareja, pelejä, asennuksia, uutisia ja ohjeita. Käsitellä vikailmoitukset ja pelitoiveet. Mitätöidä käyttäjän laiteistunnot. |
| Pääkäyttäjä (`SuperAdmin`) | Varata pelipisteen ja järjestää tapahtuman myös aukioloajan ulkopuolelle. Järjestää tapahtuman varausten päälle, jolloin alkamattomat varaukset perutaan ja varaajat saavat ilmoituksen. Nimittää ylläpitäjiä ja jakaa roolit. Hallita sallittuja domaineja. Pääkäyttäjää ei voi estää. |

Ensimmäiset pääkäyttäjät tulevat konfiguraatiosta, koska muuten kukaan ei voisi nimittää ketään.

## Tunnistautuminen

Ei salasanoja. Rekisteröityminen ja kirjautuminen ovat sama kulku:

1. Käyttäjä syöttää sähköpostin. Jos se ei pääty sallittuun domainiin, kulku päättyy selvään virheeseen (domain ei ole salaisuus). Sääntö 27.
2. Järjestelmä lähettää koodin. Vain koodin tiiviste tallennetaan. Lähetys on infrastruktuuria (`IEmailSender`); domain ei tiedä, miten viesti lähtee.
3. Oikea koodi luo laiteistunnon, paitsi jos käyttäjällä on voimassa oleva esto: silloin kirjautuminen hylätään ja vastaus kertoo eston syyn ja lopun (sääntö 22). Ensimmäisellä kerralla syntyy myös käyttäjä roolilla Opiskelija; hän valitsee näyttönimen ja hyväksyy ohjeet.
4. Laiteistunto pysyy voimassa niin kauan kuin laitetta käytetään (sääntö 15). Käyttäjä näkee laitteensa ja voi kirjautua ulos yhdeltä tai kaikilta.
5. Lukuvuoden vaihtuessa sähköposti vahvistetaan uudelleen uudella koodilla ilman uloskirjautumista. Ilman vahvistusta voi selata mutta ei varata (sääntö 22). Tämä sulkee valmistuneen opiskelijan pääsyn, vaikka istunto olisi yhä auki.

## Arvo vai luku

- **Aikaväli on arvo:** kaksi hetkeä, joilla on yhteinen sääntö, eikä omaa identiteettiä.
- **Varausasetukset ovat arvo:** asetuksilla on keskinäinen sääntö (2), eikä niillä ole identiteettiä.
- **Aukioloajat ja poikkeuspäivä ovat arvoja:** ne vastaavat kysymykseen "mahtuuko tämä väli?".
- **Sijainti on arvo:** x ja y välillä 0–1, joten pisteet pysyvät paikoillaan, vaikka näkymän koko vaihtuu. **Vierekkäisyyttä ei lasketa etäisyydestä**, sillä kaksi konetta voi olla kuvassa lähekkäin mutta selät vastakkain. Naapuruus kirjataan erikseen (sääntö 6).
- **Poissulkeva pari on arvo:** kaksi pelipisteen tunnusta ilman järjestystä. PS5–Switch 2 ja Switch 2–PS5 ovat sama pari.
- **Aika:** varaukset tallennetaan hetkinä, aukioloajat paikallisena aikana (Europe/Helsinki). Kesäaikaan siirtyminen ei siirrä varauksia.
- **Pelipisteen tunnus jää merkkijonoksi:** yksilöllisyys on Pelihuoneen sääntö.
- **Päiväraja jää kestoksi:** sillä ei ole omaa sääntöä irrallaan säännöstä 21.
- **Sähköposti on arvo** (`Email`): muoto tarkistetaan luotaessa, ja se tallennetaan pienillä kirjaimilla. Domain-tarkistus on use casessa, koska sallitut domainit ovat asetuksia.

## Lasketut näkymät

Mitään näistä ei tallenneta, koska tallennettu kopio voi erota lähteestään.

- **Saatavuus:** voimassa olevista varauksista (`IsActive(now)`), tapahtumista ja tilavarauksista, poissulkevista pareista, aukioloajoista, poikkeuspäivistä ja pelipisteiden tiloista. Tilat ovat vapaa / varattu / tapahtuma / rikki. Kun PS5 on varattu, Switch 2 näkyy varattuna samalle ajalle. Rauennut varaus näkyy heti vapaana, jolloin paikalla oleva voi tehdä "varaa nyt" -varauksen. Kirjautumaton ei näe varaajaa.
- **Päivän käyttö:** opiskelijan saman päivän varauksista ja tilavarauksista. Peruttu ei kuluta; rauennut kuluttaa koko varatun ajan; etuajassa lopetettu kuluttaa lopetukseen asti. Jos varaus perutaan, käyttö korjaantuu itsestään.

## Käyttäytymiset

| Tekeminen | Kuka aloittaa | Sitovat säännöt | Mitä se ei tee |
|-----------|---------------|-----------------|----------------|
| Pyydä kirjautumiskoodi | Kuka tahansa | 27 | Ei luo käyttäjää vielä. |
| Kirjaudu koodilla | Kuka tahansa | 14, 22 | Ei pyydä salasanaa. Ei päästä estettyä sisään. |
| Vahvista sähköposti uudelleen | Käyttäjä | 14 | Ei kirjaa ulos. |
| Kirjaudu ulos laitteelta / kaikilta | Käyttäjä tai ylläpitäjä | 15, 30 | Ei peru varauksia. |
| Hyväksy ohjeet | Käyttäjä | — | Ei hyväksy tulevia versioita etukäteen. |
| Varaa pelipiste (myös "varaa nyt") | Opiskelija, ylläpitäjä tai pääkäyttäjä | 1, 3, 4, 5, 7, 17–23, 30, 31 | Ei varaa useampaa pistettä. Vain pääkäyttäjän varaus saa olla aukioloajan ulkopuolella. |
| Tee tilavaraus | Opiskelija | 1, 3, 4, 5, 19, 21, 22, 30, 32 | Ei peru kenenkään varausta. |
| Kuittaa saapuminen (!) | Varaaja | 10, 26 | Ei todista, että varaaja pysyy paikalla. |
| Jatka varausta | Varaaja | 3, 4, 12, 17, 18, 20, 21, 31 | Ei ohita enimmäiskestoa eikä päivärajaa. |
| Lopeta etuajassa (!) | Varaaja | 12 | Ei palauta lopetusta edeltävää aikaa päivän käyttöön. |
| Peru varaus | Varaaja tai ylläpitäjä | 9, 30, 33 | Ei poista varausta; peruttu jää näkyviin syineen. Varaajan oma peruminen ei lähetä ilmoitusta. |
| Järjestä tapahtuma / sarja | Ylläpitäjä tai pääkäyttäjä | 1, 3, 4, 5, 13, 24, 30, 33 | Ylläpitäjän tapahtuma ei peru varauksia eikä ylitä aukioloaikaa tai tapahtuman enimmäiskestoa. Pääkäyttäjän tapahtuma ei ole sidottu aukioloaikaan. Kumpikaan ei ohita horisonttia eikä kuluta päivärajaa. |
| Peru tapahtuma tai tilavaraus | Ylläpitäjä, tilavarauksen tekijä | 13, 30, 33 | Ei palauta tapahtuman perumia varauksia. |
| Anna tai kumoa esto | Ylläpitäjä tai pääkäyttäjä | 16, 25, 30, 33 | Ei kirjaa ulos; estetty voi yhä selata. |
| Lisää tai siirrä pelipiste, aseta naapurit ja poissulkevat parit | Ylläpitäjä | 6, 30 | Ei siirrä varauksia toiselle pisteelle. |
| Poista pelipiste | Ylläpitäjä | 28, 30 | Ei poista pistettä, jolla on tulevia varauksia. |
| Merkitse rikki / toimivaksi | Ylläpitäjä | 30 | Ei peru olemassa olevia varauksia. |
| Kirjaa tai poista asennus | Ylläpitäjä | 8, 30 | Ei asenna mitään koneelle — kirjaa vain tiedon. |
| Ilmoita vika | Opiskelija | — | Ei merkitse pistettä rikki automaattisesti. |
| Lisää pelitoive / käsittele toive | Opiskelija / ylläpitäjä | 30 | Hyväksyntä ei asenna peliä; asennus kirjataan erikseen. |
| Lisää peli pelilistaan | Ylläpitäjä | 30 | Ei kirjaa asennusta mihinkään pisteeseen. |
| Muokkaa ohjeita | Ylläpitäjä | 30 | Kasvattaa versiota, mutta ei säilytä vanhaa tekstiä. |
| Julkaise uutinen | Ylläpitäjä | 30 | Ei lähetä ilmoitusta. Ei tallenna skriptejä HTML:ssä. |
| Aseta aukioloajat, poikkeuspäivät, varausasetukset | Ylläpitäjä | 2, 30 | Ei muuta eikä peru olemassa olevia varauksia. |
| Anna rooli | Pääkäyttäjä | 29, 30 | Ei luo käyttäjää. |
| Hallitse sallittuja domaineja | Pääkäyttäjä | 30 | Ei mitätöi olemassa olevia istuntoja. |
| Katso saatavuus | Kuka tahansa | — | Ei näytä varaajaa kirjautumattomalle. Ei suodata pelin mukaan. |
| Katso päivän käyttö | Opiskelija | 30 | Ei näytä muiden käyttöä. |

## Käyttöliittymän vaatimukset

Asiakas vaatii käyttöliittymän (`tilaus.md`, Tarkennukset). Sitä ei rakenneta tässä versiossa (`arkkitehtuuri.md`, Ei-tavoitteet), mutta backend tehdään niin, ettei mikään vaatimus vaadi myöhemmin sääntömuutosta:

- **Kieli suomi / englanti:** virheissä on aina koodi (`paallekkainen-varaus`) suomenkielisen viestin lisäksi, joten käyttöliittymä voi kääntää koodin.
- **Etusivu:** uutiset (HTML) ja pelilista saadaan omilla reiteillään.
- **Säännöt ja ohjeet:** Ohjeet-käsite, versioitu.
- **Kalenteri:** saatavuus päivälle kaikista pelipisteistä kerralla.
- **Kartta pelikoneiden numeroilla:** sijainti, tunnus ja naapurit ovat jo pelipisteen tietoja.
- **XAMKin värit sekä vaalea ja tumma teema:** pelkkää käyttöliittymää, ei backendin asia.

## Ei-tavoitteet tässä versiossa

Agentti ei rakenna näitä, vaikka ne tuntuisivat luontevilta:

- Käyttöliittymä (vaatimukset yllä kirjattu seuraavaa versiota varten).
- Muut ilmoitukset kuin perumisilmoitus ja kirjautumiskoodi: ei muistutuksia, ei Discordia, ei push-ilmoituksia.
- Turnauksiin ilmoittautuminen ja osallistujaraja.
- Maksut, arvostelut, chat, Discord-botti.
- Salasanat ja sähköpostiosoitteen vaihto.
- Automaattinen pelilistan synkronointi koneilta tai Steamista.
- Pohjakuvan tiedosto, naapurihaku ja pelisuodatus saatavuudessa.
- Lautapelit, fyysiset pelikopiot ja tallennustilan laskenta.
- Automaattinen jäähy (sääntö 23 (!)), tilastot, käyttöaste, loki ja varaushistoria.

## Laajeneminen

Toinen kampus on toinen Pelihuone. Jokainen sääntö kulkee Pelihuoneen kautta, joten mikään ei oleta yhtä huonetta. Sallitut domainit ovat järjestelmän asetus eivätkä huoneen, koska toisella kampuksella voi olla eri domain. Poissulkevat parit ovat huoneen tietoja, joten toisen huoneen konsolit eivät vaikuta tähän. Tallennustapa ratkaistaan silloin, eikä se muuta yhtään sääntöä.

## Yksi päätös

"Varauksen voi perua vain ennen alkua" on **Varauksessa**, koska alku ja peruttu-kenttä ovat varauksen omaa dataa. Sama sääntö pitää, perui sen varaaja, ylläpitäjä, tapahtuma tai esto, joten tapahtumaa ei voi luoda käynnissä olevan varauksen päälle eikä esto peru käynnissä olevaa. Kenelläkään ei ole oikotietä. "Samaa pelipistettä ei kahdelle" ja "PS5 ja Switch 2 eivät päällekkäin" ovat **use casessa**, koska ne vaativat haun toisten varauksista; yksi varaus ei tiedä toisista. Molemmat voisi laittaa endpointtiin, ja silloin seuraava reitti unohtaisi ne.
