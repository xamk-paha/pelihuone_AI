# ADR 0001 — Tapahtuma on oma käsite, joka estää varaukset; se ei ole varaus jokaiselle pisteelle

**Tila:** hyväksytty · **Päivä:** 2026-11-05

## Tilanne

Tapahtuma varaa koko pelihuoneen (turnaus). Samalle ajalle voi jo olla yksittäisiä pelipistevarauksia. Asiakkaan sääntö on "tapahtuman aikana ei ole yksittäisvarauksia" (säännöt 18 ja 24). Kysymys on, **mikä tapahtuma on mallissa**, jotta kolme asiaa pitää: uusi varaus tapahtuman päälle hylätään, tapahtuma tuo tilalle vain alkamattomat varaukset pois, ja Saatavuus näyttää tapahtuman.

## Vaihtoehdot

1. **Tapahtuma on oma käsite (`RoomEvent`).** Sillä on aikaväli ja Pelihuone. Varaa-use case hakee huoneen tapahtumat ja hylkää päällekkäisen. Tapahtuma-use case hakee päällekkäiset varaukset ja perii ne.
2. **Tapahtuma on `Booking` jokaiselle pelipisteelle.** Tapahtuma luo yhden varauksen per piste; päällekkäisyyssääntö 17 hoitaa estämisen sellaisenaan.
3. **Tapahtuma on `Booking` yhdelle erityiselle "koko huone" -pisteelle**, jonka kanssa jokainen varaus törmää.

## Päätös

Vaihtoehto 1.

## Seuraukset

- Sääntö 18 (tapahtuman aikana ei yksittäisvarauksia) on **use casessa**, koska varaa-use case tarvitsee haun huoneen tapahtumista. Se ei voi olla Varauksessa: yksi varaus ei tunne tapahtumia.
- Sääntö 24 (tapahtumat eivät mene päällekkäin, alkamattomat varaukset perutaan) on myös use casessa, ja perutus kulkee Varauksen säännön 9 kautta. Siksi käynnissä olevaa varausta ei voi perua tapahtumalla: "vain ennen alkua" pitää, kenen tahansa kautta.
- Sääntö 13 (tapahtuman voi perua vain ennen alkua) on Tapahtuman oma sääntö, sama muoto kuin säännössä 9.
- Vaihtoehto 2 olisi ratkaissut estämisen valmiiksi, mutta pelipisteiden lisäys tai poisto muuttaisi jo luotujen tapahtumien sisältöä, "koko huone" ei olisi enää yksi asia, ja tapahtuman peruminen vaatisi N varauksen perumisen. Se myös sekoittaisi käyttöasteen.
- Vaihtoehto 3 olisi sitonut tapahtuman yhteen pisteeseen, joka ei ole oikea laite, ja sääntö 8 (asennukset) ja 7 (rikki) joutuisivat poikkeamaan siitä.
- Hinta: Saatavuus ja varaa-use case kysyvät kahta lähdettä (varaukset ja tapahtumat). Kumpikin käyttää samaa aikavälin päällekkäisyystarkistusta Aikavälissä, jotta ne eivät ole eri mieltä.
- Tapahtumasarja on useita Tapahtumia, joista jokainen tarkistetaan erikseen. Sarjaan ei tule omaa päällekkäisyyssääntöä.
- Nyt-hetki annetaan parametrina kaikkialla (kielto 5 `arkkitehtuuri.md`:ssä).

## Lisäys 2026-12-13: tilavaraus ja ilmoitukset

Asiakas tarkensi, että tavallinenkin käyttäjä voi varata koko tilan ja että henkilökunta saa varata milloin vain ja ohittaa varauksia. Roolien jako on tarkennettu (`havainnot.md`, Roolien jako): ohitus kuuluu pääkäyttäjälle. Päätös pysyy, ja nämä tulivat sen päälle:

- **Tilavaraus on Tapahtuman laji** (`RoomEventKind.RoomBooking`) eikä uusi käsite. Se estää yksittäisvaraukset samalla tavalla kuin ylläpitäjän tapahtuma (sääntö 18), joten varaa-use case kysyy edelleen vain yhtä lähdettä huoneen tasolla. Ero on luonnissa: tilavaraus ja ylläpitäjän järjestämä tapahtuma hylätään, jos huoneessa on yksikin varaus (säännöt 32 ja 24), kun taas pääkäyttäjän tapahtuma peruu alle jäävät (sääntö 24).
- Vaihtoehto 2 (varaus jokaiselle pisteelle) olisi tilavarauksessa vielä huonompi: opiskelijan päivärajaan laskettaisiin kahdeksan varausta yhden sijaan.
- **Pääkäyttäjän tapahtuma ohittaa säännön 4** (aukioloaika); ylläpitäjän tapahtuma ja tilavaraus eivät. Horisontti (sääntö 5) koskee kaikkia. Rooli ei ole Tapahtuman dataa, joten use case antaa sen Pelihuoneen säännölle parametrina.
- **Perumisilmoitus** (sääntö 33): kun tapahtuma peruu varauksia, use case muodostaa yhden ilmoituksen per peruttu varaus ja antaa ne lähetykseen vasta onnistuneen tallennuksen jälkeen. Ilmoitus ei kulje Domainin kautta, koska sen vastaanottaja tarvitsee haun käyttäjästä.
- Pääkäyttäjän tapahtuma peruu myös alle jäävän tilavarauksen säännön 13 kautta; käynnissä oleva tilavaraus estää tapahtuman kuten käynnissä oleva varaus.
