# Tilaus — pelihuoneen varausjärjestelmä

Kirjattu luokassa ennen huoneessa käyntiä. Asiakkaan roolissa on kurssin opettaja. Tilaus on lainaus. Tarkennuksissa asiakkaan vastaukset ovat sanatarkkoja lainauksia, ei tulkintoja. Tulkinnat ovat `domain.md`:ssä.

## Tilaus

> Opiskelijakunta ylläpitää kampuksen pelihuonetta. Siellä on pelitietokoneita ja konsoleita. Nyt varaukset tehdään Discord-kanavalla ja oven paperilapulla. Se ei toimi: sama kone on luvattu kahdelle, joku istuu koneella koko iltapäivän, ja turnauspäivänä tilassa on ihmisiä, jotka "varasivat koneen viime viikolla".
>
> Opiskelijan pitää pystyä varaamaan yksi pelipiste tietyksi ajaksi. Henkilökunnan pitää pystyä järjestämään tapahtuma, joka varaa koko tilan. Kenen tahansa pitää nähdä, mikä on vapaana juuri nyt ja tänään.
>
> Säännöt ovat ehdottomia: samaa pelipistettä ei saa kahdelle samaan aikaan, tapahtuman aikana ei ole yksittäisvarauksia, varaus on aukioloaikojen sisällä, varauksella on yläraja, ja varauksen voi perua vain ennen sen alkua.
>
> Sääntöjen ei pidä olla kiinni tallennustavassa. Ensi vuonna tila laajenee toiselle kampukselle, ja silloin katsotaan uudestaan, mihin data menee.
>
> Seuraava tekijä ei ole käynyt huoneessa eikä muista tätä keskustelua. Ennen kuin se kirjoittaa ohjelman, sen pitää lukea reposta kieli, säännöt ja niiden paikka, osien rajat ja se, miten repoa käsitellään.

## Tarkennukset

Asiakkaan vastaukset sanatarkasti lainausmerkeissä. Tulkinnat ovat `domain.md`:ssä ja oletukset `havainnot.md`:ssä.

| Kysymys | Asiakkaan vastaus |
|---------|-------------------|
| Mitkä varauksen rajoitukset täsmentävät asiakkaan tilausta? | "Käyttäjän varaus saa kestää enintään 4 tuntia päivässä, ja varauksen vähimmäispituus on 30 minuuttia. Varauksen voi tehdä enintään kaksi kuukautta etukäteen. Kaikkien sääntöjen pitää olla muokattavissa ja järjestelmän laajennettavissa." |
| Mitä lisäoikeuksia adminilla ja superadminilla on? | "Admin voi varata koko tilan koko päiväksi ja tehdä varauksia milloin vain, ylikirjoittaa varauksia sekä asettaa laitteiden tilaksi "rikki" tai "toimiva". Admin voi lisätä pelejä ja etusivun uutisia HTML-editorilla. Jos admin poistaa käyttäjän varauksen, asiakkaalle lähetetään ilmoitus. Superadmin voi lisäksi lisätä admineja." |
| Mitä käyttäjän käyttöliittymässä ja etusivulla pitää olla? | "Ohjelmaa voi käyttää suomeksi tai englanniksi. Rikkinäisen laitteen tila näkyy käyttäjälle, ja käyttäjä voi lisätä pelejä toivelistalle. Etusivulla näytetään uutisia ja pelilista. Ohjelmassa käytetään XAMKin värejä, ja siinä on light/dark-teema, pelihuoneen säännöt ja ohjeet sekä varaustilan kalenteri ja pelikoneiden numerot näyttävä kartta." |
| Millä tavalla käyttäjä luo tilin? | "Käyttäjä antaa sähköpostiosoitteen ja vahvistaa sen sähköpostitse saadulla koodilla. Sähköpostiosoitteen pitää päättyä `xamk.fi`." |
| Onko laitteiden samanaikaiseen varaamiseen liittyviä lisärajoituksia? | "Nintendo Switch 2:ta ja PlayStation 5:tä ei voi varata samaan aikaan." |

## Lisäykset

Omia muistiinpanoja ennen tarkennuksia. Näistä selvitetyt on siirretty Tarkennuksiin tai `havainnot.md`:hen.

- **Käyttäjät:** user, admin ja super admin. Domainissa Opiskelija, Ylläpitäjä ja Pääkäyttäjä.
- **Pelipisteet:** numeroidut koneet. Jokaisesta tiedetään asennetut pelit ja paikka huoneessa. Numero kiinnittyy paikkaan, jotta vierekkäisen paikan voi varata kartalta.
- **Huoneen ohjeet:** miten huoneessa toimitaan ja mitä ei saa tehdä.
- **Levytila:** esim. 1 TB per kone. Ei lasketa tässä versiossa.
- **Asennukset:** vain ylläpitäjä lisää ja poistaa pelejä (ks. Tarkennukset).

## Suunnittelussa sovitut

Kirjattu suunnittelukeskustelusta `domain.md`:n ensimmäisen version jälkeen. Asiakkaan myöhemmät vastaukset ohittavat nämä.

- **Kirjautuminen:** ilman salasanaa. Sähköpostin domain tarkistetaan, koodi kirjaa laitteen sisään, ja kirjautuminen pysyy voimassa mahdollisimman pitkään.
- **Estot:** ylläpitäjä ja pääkäyttäjä voivat antaa jäähyn tai porttikiellon varaamiseen.
- **Pelit:** PC:illä voi olla eri pelit, ja konsolien pelit kirjataan erikseen.
- **Huonekartta:** käyttöliittymä näyttää koneiden paikat huoneen kuvan päällä.
- **Poisjäännit:** huoneessa ei ole kameroita, joten varaaja voi jättää tulematta, ja piste seisoo tyhjänä.
- ~~**Budjetti:** viikko- tai kuukausibudjetti per opiskelija.~~ Korvattu asiakkaan vastauksella: neljä tuntia päivässä.

## Huoneessa selvitettävät

Nämä kysymykset vietiin huoneeseen. Vastaukset ovat `havainnot.md`:n kohdassa Huoneessa selvinneet.

- Mitä pelipisteitä huoneessa on, miten ne on merkitty ja missä ne sijaitsevat?
- Miten konsolit on kytketty, ja miksi niitä ei voi käyttää yhtä aikaa?
- Onko huoneessa näkyvillä sääntöjä tai ohjeita?
- Kuka huoneessa saa olla, ja saako mukaan tuoda muita?
- Onko huoneessa valvoja tai avainvastaava?
- Voiko ovelle laittaa tabletin tai näytön kuittauskoodia varten?

## Kysymättä jääneet

Huomattiin `domain.md`:tä ja specejä kirjoittaessa, ja ne pitää kysyä asiakkaalta. Oletukset ovat `havainnot.md`:ssä. (!)-merkityt sitovat `domain.md`:n sääntöjä, joita ei toteuteta ennen vastausta.

| Kysymys | Vastaus |
|---------|---------|
| (!) Saako varauksen, jonka saapumista ei kuitattu, vapauttaa alun jälkeen? Asiakkaan sääntö sanoo "perua vain ennen alkua". | Ei kysytty. Oletus `havainnot.md`:ssä. |
| (!) Saako varaaja lopettaa varauksensa etuajassa ja vapauttaa pisteen? | Ei kysytty. Oletus `havainnot.md`:ssä. |
| (!) Johtavatko toistuvat poisjäännit automaattiseen jäähyyn, vai päättääkö ylläpitäjä? | Ei kysytty. Oletus `havainnot.md`:ssä. |
| Mitä aukioloajat ovat? | Ei kysytty. Oletus `havainnot.md`:ssä. |
| Saako tavallisen käyttäjän koko tilan varaus olla neljää tuntia pidempi? | Ei kysytty. Oletus: ei, sama päiväraja. |
| Kenen pelitilillä pelataan, ja jakavatko PC:t saman tilin? | Ei kysytty. Oletus `havainnot.md`:ssä. |
| Mitä pelipisteen varauksille tapahtuu, kun piste merkitään rikki tai päivä suljetaan? | Ei kysytty. Oletus `havainnot.md`:ssä. |
| Kuka avaa konsolikaapin, ja milloin? | Ei kysytty. Oletus `havainnot.md`:ssä. |
| Millä tavalla varaajalle ilmoitetaan poistetusta varauksesta? | Ei kysytty. Oletus: sähköposti. |
| Hyväksytäänkö sähköpostin uudelleenvahvistus kerran lukuvuodessa? | Ei kysytty. Oletus `havainnot.md`:ssä. |
| Näkeekö kuka tahansa, kuka pisteen on varannut? | Ei kysytty. Oletus `havainnot.md`:ssä. |
| Kuinka kauan varaustietoja saa säilyttää käyttäjään yhdistettyinä? | Ei kysytty. Oletus `havainnot.md`:ssä. |
| Mikä on huoneen henkilömäärän yläraja? | Ei kysytty. Oletus `havainnot.md`:ssä. |
| Kuka saa ohittaa varauksia ja varata aukioloajan ulkopuolelle: jokainen admin vai vain superadmin? | Ei kysytty. Oletus: vain pääkäyttäjä (`havainnot.md`, Roolien jako). |
| Estääkö esto myös kirjautumisen, vai vain varaamisen? | Ei kysytty. Oletus: myös uuden kirjautumisen (`havainnot.md`, Poisjäännit ja estot). |
