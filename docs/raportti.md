# Raportti — miten pelihuoneen kuvaus tehtiin

Tässä raportissa kerron, miten tein pelihuonetehtävän (05-Pelihuone README) vaiheet 0–6. Käyn jokaisen vaiheen läpi samalla tavalla: ensin mitä tein itse, sitten millä promptilla käytin tekoälyä, mitä se vastasi ja mitä siitä päätin ottaa mukaan valmiiseen dokumenttiin. Vaihetta 7 eli koeajoa agentilla en ole tehnyt, koska se ei kuulu palautukseen.

## Työtapa ja lähteet

Jokaisen dokumentin tein samalla tavalla kuin ohjeessa neuvotaan. Ensin kirjoitin oman version ja otin mallia tenttijärjestelmän esimerkeistä (`examples/`), mutta vain rakenteen, en tekstiä. Sen jälkeen tarkistutin dokumentin tekoälyllä ja korjasin sen löytämät puutteet.

| Lähde | Mitä siinä oli | Mihin käytin |
|-------|----------------|--------------|
| Tehtävänanto (05-Pelihuone README) ja `examples/` | Vaiheet, mitä tiedostoja tarvitaan, checkpointit ja malli jokaisesta tiedostosta | Katsoin niistä, miten dokumentti rakennetaan ja milloin se on valmis |
| Files2: `tilaus.md` | Asiakkaan vastaukset tarkentaviin kysymyksiin | Kopioin vastaukset sellaisinaan `tilaus.md`:n Tarkennuksiin, koska ohje vaatii sen |
| Files2: `havainnot.md` | Muistiinpanot huonekäynniltä: 6 PC:tä, 2 konsolia lukitussa kaapissa, ei sääntöjä seinällä ja vieraat sallittu | Kirjasin ne `havainnot.md`:n Tila- ja Huoneessa selvinneet -osioihin |
| Omat muistiinpanot (`del.md`) | Ajatuksia kielestä, tietokannasta ja arkkitehtuurista sekä "30 min / 4 h" | Siirsin sisällön oikeisiin dokumentteihin ja poistin tiedoston sen jälkeen |
| Tekoäly: Claude Code (VS Code) | — | Vertailuun, tarkistamiseen ja korjauksiin, aina vasta oman version jälkeen |

Tekoälyn kanssa minulla oli koko ajan kaksi sääntöä:

- Se ei saanut koskea lähdekansioihin.
- Sen piti aina ensin kertoa suunnitelmansa eli mitä se aikoo muuttaa. Vasta kun olin hyväksynyt tai korjannut suunnitelman, se sai muuttaa tiedostoja. Lopulliset dokumentit syntyivät siis niin, että hyväksyin suunnitelman ja tekoäly teki hyväksytyt muutokset.

Eniten käytin tekoälyä **omien dokumenttieni vertaamiseen Files2:een**. Pyysin sitä etsimään kohdat, jotka olin jättänyt tyhjiksi, joissa oli pelkkä oletus tai jotka olivat ristiriidassa asiakkaan vastausten tai huoneen muistiinpanojen kanssa. Jos asiakkaan vastaus ja oma oletukseni olivat eri mieltä, valitsin aina asiakkaan vastauksen.

---

## Vaihe 0 — Tilaus (`docs/tilaus.md`)

**Mitä tein itse ensin.** Aloitin lukemalla asiakkaan tilauksen ja kopioin sen tiedoston alkuun lainaukseksi. Sen jälkeen keksin asiakkaalle kysymyksiä kolmesta aiheesta: mitä tiloja ja laitteita on, keitä käyttäjät ovat ja mitä sääntöjä varauksiin tarvitaan. Jos kysymykseen sai vastauksen vain käymällä huoneessa, laitoin sen Huoneessa selvitettävien listaan. Omat ideani, kuten roolit, koneiden numerointi ja huoneen ohjeet, kirjoitin Lisäyksiin.

Tunnilla kysyin tarkentavat kysymykset opettajalta, joka vastasi asiakkaan roolissa. Vastaukset ovat Files2:n `tilaus.md`:ssä, ja lyhyesti ne olivat nämä:

- **Varauksen rajat:** yksi käyttäjä saa varata enintään 4 tuntia päivässä, lyhin varaus on 30 minuuttia, ja varata voi enintään kaksi kuukautta etukäteen. Sääntöjä pitää pystyä muuttamaan, ja järjestelmää pitää pystyä laajentamaan.
- **Adminin ja superadminin oikeudet:** admin saa varata koko tilan koko päiväksi milloin vain, ohittaa muiden varauksia, merkitä laitteen rikkinäiseksi tai toimivaksi sekä lisätä pelejä ja uutisia. Kun admin poistaa jonkun varauksen, siitä lähtee ilmoitus. Superadmin voi lisäksi tehdä uusia admineja.
- **Käyttöliittymä:** suomi ja englanti, rikkinäiset laitteet näkyvät käyttäjälle, pelitoivelista, etusivulla uutiset ja pelilista, XAMKin värit, vaalea ja tumma teema, huoneen säännöt sekä kalenteri ja kartta koneiden numeroista.
- **Tilin luonti:** käyttäjä antaa sähköpostin ja vahvistaa sen koodilla, joka tulee sähköpostiin. Osoitteen pitää päättyä `xamk.fi`.
- **Konsolit:** PS5:tä ja Switch 2:ta ei voi varata samaan aikaan.

**Prompti.** Kun oma versio oli valmis:

> "Okei katso nyt […] FIles2 kansio sisältää 2 md tiedostoa vertaa niiden sisältöä karkeasti minun omiini. […] listaa kaikki mahdolliset asiat jotka ovat del.md tai […] files2 jotka ovat md tiedostojen infon mukaan diff omiini verrattuina eli jos omassa md tiedostossani on kohta jätetty tyhjäksi tai ei spesificoitu yms niin oletus arvoisesti myös informaatio on väärin omissa tiedostoissani […]"

**Vastaus.** Tarkennuksistani puuttuivat asiakkaan vastaukset. Otsikot poikkesivat ohjeesta. Kysymättä jääneissä oli kysymyksiä, joihin asiakas oli jo vastannut (esim. Steam Deck ja aikabudjetti).

**Mitä otin mukaan.** Otsikot ohjeen mukaisiksi. Asiakkaan vastaukset kopioitiin Files2:n `tilaus.md`:stä Tarkennuksiin sanatarkasti, koska ohje vaatii sen. Vastatut kysymykset poistettiin Kysymättä jääneistä. Lisäsin kaksi uutta kysymystä asiakkaalle: kuka saa ohittaa varauksia, ja estääkö esto kirjautumisen.

## Vaihe 1 — Havainnot (`docs/havainnot.md`)

**Mitä tein itse ensin.** Huonekäynnillä selvisi, että huoneessa on kuusi pelikonetta ja kaksi konsolia (PS5 ja Switch). Koneissa ei vielä ollut numeroita, ja konsolit pidetään lukitussa kaapissa. Seinillä ei ollut sääntöjä eikä ohjeita. Huoneeseen saa tuoda myös ulkopuolisia, mutta varauksen pitää aina olla jonkun käyttäjän nimissä. Nämä havainnot ovat Files2:n `havainnot.md`:ssä.

Sen jälkeen kirjasin tilauksesta kolme ongelmatapausta (sama kone luvattu kahdelle, joku istuu koneella koko iltapäivän, turnauspäivä) ja merkitsin jokaiseen säännön, joka sen korjaa.

**Prompti.** Sama vertailuprompti kuin vaiheessa 0. Sen jälkeen varmistin vielä:

> "ok onko […] Files2 nyt varmasti siten että aikasempien ohjeiden mukaisesti kaikki md tiedostojen osalta on ok ja samat jne?"

**Vastaus.** Huoneen tiedot olivat ristiriidassa omien merkintöjeni kanssa: minulla oli "koneita 6" auki ja mukana Steam Deck. Monelta avoimelta kohdalta puuttui oletus: aukioloajat, kirjautumiskoodin voimassaolo, vähimmäistauko ja henkilömäärän yläraja.

**Mitä otin mukaan.** Tila korjattiin Files2:n huonemuistiinpanojen mukaan: kahdeksan pelipistettä (PC 1–6 ilman numerotarroja, PS5 ja Switch 2 lukitussa kaapissa), ei sääntöjä seinällä, ja vieraita saa tuoda, mutta varaus tehdään käyttäjän nimissä. Jokaiselle avoimelle kohdalle annettiin oletus (esim. ma–pe 8–18, koodi voimassa 15 min, tauko 0 min, tapahtuma enintään 10 h). Lisäsin osion **Roolien jako**: vain pääkäyttäjä ohittaa varauksia ja varaa aukioloajan ulkopuolelle. Se on oletus, joka odottaa asiakkaan vahvistusta. Kuvat lisään `docs/images/`-kansioon itse.

## Vaihe 2 — Domain (`docs/domain.md`)

**Mitä tein itse ensin.** Luin tilauksen ja havainnot, ja niiden perusteella aloin luoda käsitteitä: pelipiste, varaus, tapahtuma, aukioloajat ja varausasetukset. Ensimmäisessä versiossa oli 30 sääntöä Paikkoineen sekä viikkokohtainen aikabudjetti ja budjettitasot. Jokaisen säännön paikan ratkaisin kysymällä, mitä tietoa tarkistus tarvitsee. Ensimmäisen version tein kokonaan itse ilman tekoälyä. Myöhemmin kävin säännöt uudestaan läpi tilausta, asiakkaan vastauksia ja havaintoja vasten ja paransin niitä, joissa oli puutteita. Vasta sen jälkeen annoin tekoälyn tarkistaa dokumentin alla olevilla prompteilla.

**Prompti.** Vertailuprompti (vaihe 0) ja sen jälkeen:

> "puhutaanko missään tiedostossa enää tentti varauksesta kuten onko kaikki tiedostot jo kirjoitettu vastaamaan tehtävän antoa? + jos ristiriitoja on esim Ylläpitäjän tapahtumalla ei ollut ylärajaa oletan että tarkoitat milloin admin voi muokata/kirjautua yms […]"

**Vastaus.** Asiakas sanoi 4 h *päivässä*, ei viikossa. PS5:n ja Switch 2:n samanaikaisuudesta puuttui sääntö. Tavallinenkin käyttäjä voi varata koko tilan, ja ylläpitäjän poistamasta varauksesta pitää lähteä ilmoitus. Laitteen tilat ovat asiakkaan sanoin "rikki / toimiva". Roolijakoni ei erotellut ylläpitäjää ja pääkäyttäjää tarpeeksi tarkasti. Sanastossa oli kaksi viittausta kurssin esimerkkiin (tentti). Tekoäly kysyi myös, tehdäänkö käyttöliittymän vaatimuksille oma spec, ja vastasin: "Kirjaa vaatimuksina, ei speciä".

**Mitä otin mukaan.**

- Päiväraja korvasi budjetin (sääntö 21).
- Uudet säännöt 31 (konsolipari), 32 (tilavaraus tyhjään huoneeseen) ja 33 (perumisilmoitus).
- Roolit tarkennettiin: ylläpitäjän tapahtuma vain aukioloaikana tyhjään huoneeseen, pääkäyttäjä saa ohittaa, ja estetty ei pääse kirjautumaan.
- Käyttöliittymän vaatimukset kirjattiin domainiin vaatimuksina.
- Tentti-viittaukset poistettiin.

Lopullisessa `domain.md`:ssä on 33 sääntöä, joilla jokaisella on Paikka ja syy, sekä Sanasto, Käsitteet, Arvo vai luku, Lasketut näkymät, Käyttäytymiset ja Yksi päätös.

## Vaihe 3 — Specit (`specs/001`–`007`)

**Mitä tein itse ensin.** Kirjoitin specit 001–006 samalla rungolla: Tarina, Käsitteet, Tekemiset, Säännöt ja Paikka, Given–When–Then ja Ei-tavoitteet. Ohje pyysi specit 001 ja 002; specit 003–006 tein, koska asiakkaan vastaukset toivat mukaan rikki-tilan ja ilmoitukset, estot, kirjautumisen ja pelitoiveet. Kriteereissä oli myös hylkäyksiä. Kriteerejä varten kävin läpi `domain.md`:n säännöt, jotka koskevat kyseistä speciä, ja mietin jokaiselle tilanteen, jossa varaus onnistuu, ja tilanteen, jossa se hylätään. Then-osan kirjoitin niin, että lopputuloksen näkee suoraan vastauksesta. Tekoälyn annoin tarkistaa kriteerit vasta, kun olin kirjoittanut ne itse.

**Prompti.** Samat promptit kuin edellä ja viimeisenä:

> "tarkista vielä että kaikki md tiedostot vastaavat ohjetta ja jos sinulla on kontekstin kannalta hyviä ideoita eli lisäyksiä niin ehdota"

**Vastaus.** Kriteerit olivat ristiriidassa uusien sääntöjen kanssa, esimerkiksi testiaika ja Steam Deck. Konsoliparilta, tilavaraukselta ja ilmoitukselta puuttuivat kriteerit. Kattavuusmatriisissa osalla säännöistä ei ollut yhtään hylkäyskriteeriä.

**Mitä otin mukaan.** Kaikki specit käyttävät nyt samaa aloitustilannetta (`testaus.md`). Puuttuvat kriteerit lisättiin, ja tein uuden **spec 007:n** (huoneen hallinta), jotta jokaisella säännöllä on hylkäyskriteeri. Specejä on seitsemän, ja niissä on yhteensä 137 Given–When–Then-kriteeriä.

## Vaihe 4 — Arkkitehtuuri, rajapinta, ADR ja testaus

**Mitä tein itse ensin.** Kirjoitin ensin `arkkitehtuuri.md`:n, jossa kerroin neljä projektia, mihin suuntaan ne saavat viitata toisiinsa, mitä ei saa tehdä, kuinka kauan mikäkin elää ja mitä ei rakenneta. Sen jälkeen tein `rajapinta.md`:n ja ADR 0001:n. ADR:ssä vertasin kolmea tapaa toteuttaa tapahtuma ja päädyin siihen, että tapahtuma on oma käsite. Ensimmäisessä versiossa käytin vielä controllereita ja pelkkää SQLiteä, vaikka muistiinpanoihini (`del.md`) olin jo kirjoittanut "minimal api" ja "postgresql sqllite". `testaus.md`:tä en ollut tehnyt ollenkaan.

**Prompti.** Sama vertailuprompti kuin vaiheessa 0. Tekoäly kysyi minulta kaksi teknistä valintaa, ja vastasin: "Minimal API" ja "PostgreSQL + SQLite testeihin".

**Vastaus.** Arkkitehtuurissa oli viittaukset ADR 0002:een ja speciin 008, vaikka kumpaakaan ei ollut olemassa. `testaus.md` puuttui. Rajapinnasta puuttuivat specien 003–007 reitit, ja koska `AGENTS.md` kieltää agenttia keksimästä reittejä itse, agentti olisi jäänyt jumiin.

**Mitä otin mukaan.**

- Vaihdoin arkkitehtuuriin minimal API:n (`Endpoints/`), ja tietokannaksi tuli PostgreSQL tuotantoon ja SQLite testeihin. Kieltoja on nyt 14, ja viittaukset olemattomiin tiedostoihin otin pois.
- Lisäsin rajapintaan reitit kaikille speceille.
- Tein uuden `testaus.md`:n, jossa on yksi yhteinen testiaineisto, kiinteä kellonaika testejä varten ja taulukko siitä, mikä kriteeri testaa minkäkin säännön.
- ADR:ään lisäsin osion tilavarauksesta ja roolijaosta. Itse päätös pysyi samana.

## Vaihe 5 — AGENTS.md, agentit, versiohallinta ja tehtävät

**Mitä tein itse ensin.** Kirjoitin `AGENTS.md`:n, jossa kerroin agentille, missä järjestyksessä tiedostot luetaan, mitä se ei saa tehdä, milloin sen pitää pysähtyä kysymään, miten työ tarkistetaan ja milloin askel on valmis. Lisäksi tein lyhyen `versiohallinta.md`:n ja kirjoitin jokaiseen speciin Tehtävät-osion. `agentit.md`:tä ja `.editorconfig`ia en ollut vielä tehnyt.

**Prompti.** Pyysin tekoälyä vertaamaan kansiota tehtävänannon README:hen:

> "voitko katsoa alkuperäisen ohjeen readme:stä minkä näköinen Pelihuone_AI kuuluisi olla ja muotoilla sen samanlaiseksi? tämän hetkisten tiedostojen periaatteella? älä koske […] kansioihin muuta muuten pelihuone kansion sisältö samanlaiseksi kun ohjeessa sanotaan"

**Vastaus.** `AGENTS.md`:ssä ei kerrottu agenttien rooleista, eikä `testaus.md` ollut lukujärjestyksessä. Versiohallinnasta puuttui taulukko haaroista, ohje repon alustamiseen, säännöt pull requesteille (ihminen yhdistää, ei agentti) ja ohje siihen, mitä tehdään, jos salaisuus päätyy repoon. `agentit.md` ja `.editorconfig` puuttuivat kokonaan.

**Mitä otin mukaan.**

- Tein `agentit.md`:n, jossa on kuusi roolia: johtaja, neljä työntekijää (yksi jokaiselle kerrokselle) ja katselmoija. Jokaisesta kerrotaan, mikä sen tehtävä on, mitä se lukee, mitä se saa ja ei saa muuttaa, mitä se palauttaa ja milloin sen työ on valmis.
- Lisäsin `AGENTS.md`:hen roolit, säännön siitä, että agentti esittää aina ensin suunnitelman, ja pysähtymissäännön roolijaosta, koska asiakas ei ole vielä vahvistanut sitä.
- Laajensin `versiohallinta.md`:tä. Siinä sanotaan nyt selvästi, että johtaja commitoi, mutta pull requestin yhdistää ihminen.
- Tein `.editorconfig`in ja kokonaisen `.gitignore`n.
- Kävin Tehtävät-osiot läpi niin, että jokaisessa specissä on 6–8 askelta ja jokaisella askeleella on oma "valmis kun" -ehto.

## Vaihe 6 — Tarkistuskierros (`docs/tarkistus.md`)

**Mitä tein itse ensin.** Ennen tekoälyä luin kaikki dokumentit itse läpi ja pidin mielessä ohjeen neljä kysymystä. Etsin sääntöjä, joilta puuttui paikka tai perustelu, lauseita, jotka olisivat sopineet mihin tahansa varausjärjestelmään, kriteerejä, joita ei voisi oikeasti testata, ja kohtia, joissa agentti joutuisi arvaamaan. Näistä jäi mieleen kolme asiaa, jotka pyysin tekoälyä tarkistamaan:

- vastaavatko omat dokumenttini varmasti Files2:n asiakkaan vastauksia ja huoneen muistiinpanoja
- kuka saa tehdä mitäkin, koska roolien oikeudet tuntuivat epäselviltä
- onko tiedostoihin jäänyt vielä viittauksia kurssin tenttiesimerkkiin

**Prompti.** Käytin samoja neljää promptia, jotka on lainattu aiemmissa vaiheissa, tässä järjestyksessä: ensin vertailu Files2:een, sitten varmistus, että kaikki on kunnossa, sitten tentti-viittaukset ja roolien ristiriidat ja lopuksi tarkistus tehtävänantoa vasten. Joka kerta tekoäly kertoi ensin suunnitelmansa, ja minä joko hyväksyin sen tai pyysin muuttamaan sitä.

**Vastaus.** Tekoäly löysi kaikkiaan 46 asiaa, ja ne ovat listattuna `tarkistus.md`:ssä. Muutama esimerkki: olin sallinut joitain poikkeusosoitteita, vaikka asiakkaan mukaan sähköpostin pitää päättyä `xamk.fi`, sanastossa oli vielä vanhentuneita rivejä, kattavuusmatriisin mukaan osalta säännöistä puuttui hylkäävä kriteeri, ja rajapinnasta puuttui reittejä.

**Mitä otin mukaan.** Päätin jokaisesta löydöstä, korjaanko sen, hylkäänkö sen vai kysynkö asiasta asiakkaalta, ja kirjasin syyn `tarkistus.md`:hen. Ehdotetut lisäominaisuudet (äänestys, tilastot ja huoltotila) jätin pois, koska asiakas ei ollut pyytänyt niitä. Asiakkaalta pitää vielä varmistaa (!)-merkityt säännöt 10, 11, 12, 23 ja 26 sekä oletukseksi jääneet asiat: aukioloajat, PC:iden tunnukset, miten ilmoitukset lähetetään, roolijako ja se, estääkö esto myös kirjautumisen.

---

## Jos aloittaisin uuden järjestelmän

Jos aloittaisin uuden järjestelmän, jonka AI-agentti rakentaa, tekisin sen samassa järjestyksessä kuin tämän:

1. **Tilaus ja tarkennukset** (`tilaus.md`). Kysyisin asiakkaalta kaikki asiat, joihin vastaus on jokin arvo tai sääntö. Jos jätän jotain kysymättä, agentti arvaa sen puolestani.
2. **Havainnot** (`havainnot.md`). Kävisin itse katsomassa, miltä tilanne oikeasti näyttää, koska agentti ei pysty siihen. Jokaiselle asialle, joka jää auki, kirjoittaisin oletuksen, ettei agentti keksi omaansa.
3. **Domain** (`domain.md`). Kirjoittaisin sanaston asiakkaan omilla sanoilla ja jokaiselle säännölle paikan. Paikan päättäisin miettimällä, mitä tietoa säännön tarkistamiseen tarvitaan.
4. **Specit** (`specs/`). Kirjoittaisin, mitä tehdään ja miten tiedän sen olevan valmis: Given–When–Then-kriteerit, joissa on mukana myös hylätyt tapaukset, ja lista siitä, mitä ei tehdä.
5. **Rakenne** (`arkkitehtuuri.md`, `rajapinta.md`, ADR). Päättäisin kerrokset, kiellot ja sen, mitä rajapinta lupaa. Isommat päätökset kirjaisin ADR:ään perusteluineen.
6. **Ohje agentille** (`AGENTS.md`, `agentit.md`, `versiohallinta.md`, tehtävät). Kertoisin, missä järjestyksessä tiedostot luetaan, kuka tekee mitäkin ja milloin pitää pysähtyä kysymään. Specin pilkkoisin pieniksi askeliksi.
7. **Tarkistus ennen agenttia.** Lukisin kaiken ensin itse ja antaisin sitten tekoälyn lukea kuvauksen niin kuin agentti sen lukisi. Se kertoisi, missä kohdissa se joutuisi arvaamaan.
8. **Agentti töihin.** Käynnistäisin agentin ensin suunnittelutilassa ja lukisin sen suunnitelman ennen kuin hyväksyn sen. Agentti tekisi yhden askeleen kerrallaan, ja tarkistaisin jokaisen askeleen itse.

**Miksi näin:** Päätökset kannattaa kirjoittaa tiedostoihin ennen koodia, koska prompti häviää, kun sessio loppuu, mutta tiedosto jää ja seuraava sessio voi lukea sen. Agentti ei ole käynyt huoneessa eikä puhunut asiakkaan kanssa, joten kaiken, mitä ei ole kirjoitettu, se joutuu arvaamaan.

---

## Esityksen muistilista

| Vaihe | Yhdellä lauseella |
|-------|-------------------|
| 0 Tilaus | Asiakkaan vastaukset ovat Files2:sta sellaisinaan, ja kaikelle, mitä ei kysytty, on oletus havainnoissa. |
| 1 Havainnot | Huoneessa on 8 pelipistettä, konsolit ovat lukossa eikä seinällä ole sääntöjä; jokaiselle avoimelle asialle on oletus. |
| 2 Domain | 33 sääntöä, joilla kaikilla on paikka; viikkobudjetin tilalle tuli päiväraja, ja roolijako odottaa asiakkaan vahvistusta. |
| 3 Specit | 7 speciä samalla testiaineistolla, ja jokaisella säännöllä on testi, jossa se hylkää väärän tapauksen. |
| 4 Rakenne | Minimal API, PostgreSQL ja testeissä SQLite; ADR:ssä päätin, että tapahtuma on oma käsite. |
| 5 Ohje | Johtaja jakaa työt, työntekijät tekevät kukin oman kerroksensa ja katselmoija tarkistaa; pull requestin yhdistää ihminen. |
| 6 Tarkistus | Ensin luin itse, sitten tekoäly; löytöjä tuli 46, ja jokaisesta päätin, mitä teen ja miksi. |
