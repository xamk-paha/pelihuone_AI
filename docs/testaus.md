# Testaus — pelihuoneen varausjärjestelmä

Tämä sivu ei toista `arkkitehtuuri.md`:n Testit-osiota (tasot ja projektit) eikä specien kriteerejä. Se kertoo, **millä aineistolla ja kellolla** kriteerit ajetaan, kuka ajaa ne ja milloin.

## Testiaineisto

Kaikki testit ja specit lähtevät tästä yhdestä lähtötilasta. Specin Given kertoo vain sen, mikä poikkeaa tästä. Jos spec tarvitsee jotain, mitä täällä ei ole, aineisto täydennetään täällä eikä specissä.

**Nyt:** maanantai 9.11.2026 klo 09.00 Helsingin aikaa (07.00Z). Specien lyhenteet: "ti" = 10.11., "to" = 12.11., "la" = 14.11.

**Pelihuone H**

| Asetus | Arvo | Lähde |
|--------|------|-------|
| Aukioloajat | ma–pe 08.00–18.00, la–su suljettu, ei poikkeuspäiviä | oletus (`havainnot.md`) |
| Rakeisuus | 15 min | oletus |
| Vähimmäiskesto | 30 min | asiakas |
| Enimmäiskesto | 4 h | oletus |
| Tapahtuman enimmäiskesto | 10 h | oletus |
| Päiväraja | 4 h | asiakas |
| Vähimmäistauko | 0 min (spec 001 kriteeri 12 asettaa 60 min) | oletus |
| Varaushorisontti | 2 kuukautta | asiakas |
| Ohjeversio | 3 | testiarvo |
| Poissulkeva pari | PS5 – Switch 2 | asiakas |

Kuittausikkunaa ja kuittauskoodin salaisuutta ei aseteta, koska säännöt 10, 11 ja 26 ovat (!)-merkittyjä.

**Pelipisteet**

| Tunnus | Alusta | Tila |
|--------|--------|------|
| PC 1, PC 2, PC 4, PC 5, PC 6 | PC | toimiva |
| PC 3 | PC | rikki |
| PS5 | PS5 | toimiva |
| Switch 2 | Switch 2 | toimiva |

Huoneessa ei ole varauksia, tilavarauksia eikä tapahtumia.

**Käyttäjät**

| Tunnus | Rooli | Sähköposti | Tila |
|--------|-------|------------|------|
| 123 | Opiskelija | `o123@edu.xamk.fi` | vahvistettu tänä lukuvuonna, ohjeversio 3 hyväksytty, ei estoa |
| 456 | Opiskelija | `o456@edu.xamk.fi` | kuten 123 |
| A | Ylläpitäjä | `a@xamk.fi` | vahvistettu |
| B | Ylläpitäjä | `b@xamk.fi` | vahvistettu |
| S | Pääkäyttäjä | `paa@xamk.fi` | konfiguraation pääkäyttäjä |

**Järjestelmäasetukset:** sallitut domainit `edu.xamk.fi` ja `xamk.fi`, lukuvuosi alkaa 1.8. Kirjautumiskoodi: 6 numeroa, voimassa 15 min, mitätöityy 5 väärän yrityksen jälkeen, enintään 3 pyyntöä 15 minuutissa. Laiteistunnon käyttämättömyysraja 180 päivää.

**Miten aineisto syntyy eri tasoilla.** Ei seedistä, koska käynnistys ei lisää demodataa (`arkkitehtuuri.md`, Ei-tavoitteet).

| Taso | Miten |
|------|-------|
| Domain | `Create(...)`- ja `new`-kutsuilla testin sisällä. `now` annetaan parametrina. Testi rakentaa vain sen osan aineistosta, jota sääntö tarvitsee. |
| Use case | `Application.Tests/Fakes/Testiaineisto.cs` täyttää `InMemory*Repository`-fakeihin yllä olevan tilan. `FixedClock` asetetaan arvoon *Nyt*. |
| API | Huone, asetukset ja pelipisteet tulevat testi-isännän konfiguraatiosta (`appsettings.Testing.json`). Varaukset ja tapahtumat luodaan API:n omilla reiteillä. **Oletus:** testi-isäntä lisää käyttäjät ja niiden laiteistunnot suoraan tallennukseen, koska kirjautumisreitit tulevat vasta specissä 005. Kun spec 005 on rakennettu, API-testit kirjautuvat sen reiteillä. |

## Kiinteä kello ajossa

Domainissa ja Applicationissa kelloa ei kutsuta (kielto 5), joten testissä kello on `FixedClock`. Ihminen ajaa kriteerit kuitenkin **käynnissä olevaa** ohjelmaa vasten, joten senkin kellon pitää olla asetettavissa.

- **Päätös:** Infrastructuressa on `ConfigurableClock`. Jos konfiguraatiossa on avain `Kello:KiinteäNyt` (ISO 8601, esim. `2026-11-09T07:00:00Z`), kello palauttaa sen. Muuten se palauttaa järjestelmän ajan.
- Arvo luetaan `IOptionsMonitor`illa. Kun `appsettings.Development.json`:ia muokataan, kello siirtyy ilman uudelleenkäynnistystä (esim. spec 001 kriteeri 17: ma 14.10).
- `ConfigurableClock` rekisteröidään vain ympäristöissä `Development` ja `Testing`. Tuotannossa on aina `SystemClock`, eikä avainta lueta. Tätä ei muuteta ilman ADR:ää.
- **Sähköpostit kehitysympäristössä:** kirjautumiskoodi ja perumisilmoitus eivät saa mennä lokiin (kielto 8). Kehitysympäristössä `IEmailSender` on `FileEmailSender`, joka kirjoittaa jokaisen viestin omaksi tiedostokseen kansioon `.dev-mail/` (`.gitignore`ssa). Tuotannossa on `SmtpEmailSender`, testeissä `RecordingEmailSender`.

## Hyväksymiskriteerien ajo

| Mitä | Komento tai tiedosto | Odotettu tuloste |
|------|----------------------|------------------|
| Yhden specin kriteerit API-tasolla | `dotnet test tests/Pelihuone.Api.Tests --filter "FullyQualifiedName~Spec001"` | `Passed!`, testien nimet kriteerinumeron järjestyksessä, ei ohitettuja |
| Domain-tason kriteerit | `dotnet test tests/Pelihuone.Domain.Tests` | `Passed!`, `Skipped` vain (!)-sääntöjen testeille |
| Rinnakkaisuus PostgreSQL:ää vasten | sama komento, kun `Tietokanta:TestiPostgres` on asetettu | spec 001 kriteeri 19 `Passed`; ilman asetusta `Skipped` syyllä "PostgreSQL ei konfiguroitu" |
| Käsiajo | `tests/http/spec-001.http`, `tests/http/spec-002.http`, … | jokaisen pyynnön statuskoodi ja `syy` sama kuin kriteerissä |

- Käsiajon tiedostossa on **yksi pyyntö per kriteeri**, ja otsikko on `### K<numero> — <Then lyhyesti>`. Jos kriteeri tarvitsee lähtötilan, sitä edeltävät pyynnöt ovat saman otsikon alla.
- Ennen käsiajoa: käynnistä API ympäristössä `Development` SQLitella, poista edellinen `*.db`-tiedosto ja aseta `Kello:KiinteäNyt` kriteerin Given-hetkeen. Ilmoitukset tarkistetaan `.dev-mail/`-kansiosta.
- **Ajojärjestys** on specien numerojärjestys: 001 → 002 → 003 → 004 → 005 → 006 → 007. Spec 002 olettaa, että varaaminen (001) toimii, ja specit 003 ja 004 perivät varauksia samaa reittiä.
- **Tulos kirjataan** commitin runkoon (ajetut kriteerit ja testien tuloste) ja pull requestin kuvaukseen (käsin ajetut kriteerit sekä ajamatta jääneet syineen). Ks. `versiohallinta.md`.

## Kattavuusmatriisi

Sääntö → Paikan taso → specin hylkäyskriteeri. Katselmoija tarkistaa diffin tätä vasten. Jokaisella säännöllä on hylkäyskriteeri. (!)-säännöillä se on ohitettu testi, kunnes asiakas vahvistaa säännön.

| # | Sääntö lyhyesti | Taso | Hylkäyskriteeri |
|---|-----------------|------|-----------------|
| 1 | Alku ennen loppua | Domain | 002 K5 |
| 2 | Asetukset johdonmukaiset | Domain | 007 K4, K5 |
| 3 | Kesto ja rakeisuus, ylläpitäjän tapahtuman enimmäiskesto | Domain | 001 K5, K6, K7, 002 K16 |
| 4 | Aukioloajat (ei pääkäyttäjää) | Domain | 001 K8, 002 K18; läpimeno 001 K25, 002 K7 |
| 5 | Horisontti kaikille, tapahtuma tulevaisuudessa | Domain | 001 K9, 002 K6, K8 |
| 6 | Tunnus, naapuruus ja poissulkeva pari | Domain | 007 K7, K9; läpimeno 007 K8 |
| 7 | Rikki-tilaista ei varata | Domain | 001 K10, 003 K10 |
| 8 | Asennus vain tuetulle alustalle, ei kahdesti | Domain | 007 K13, K14 |
| 9 | Peru vain ennen alkua, kerran | Domain | 001 K16, 002 K3 |
| 10 | Kuittaus (!) | Domain | ohitettu testi |
| 11 | Raukeaminen (!) | Domain | ohitettu testi |
| 12 | Jatko ja lopetus etuajassa (!) | Domain | ohitettu testi (jatkon spec kirjoitetaan, kun (!) on vahvistettu) |
| 13 | Tapahtuman peru vain ennen alkua | Domain | 002 K12 |
| 14 | Kirjautumiskoodi | Domain | 005 |
| 15 | Laiteistunto | Domain | 005 |
| 16 | Esto voimassa | Domain | 004 |
| 17 | Sama piste ei kahdelle | Use case | 001 K2, K19 |
| 18 | Tapahtuman tai tilavarauksen aikana ei varauksia | Use case | 001 K4, K22 |
| 19 | Yksi voimassa oleva varaus | Use case | 001 K11 |
| 20 | Vähimmäistauko | Use case | 001 K12 |
| 21 | Päiväraja | Use case | 001 K13 |
| 22 | Esto (varaus ja kirjautuminen), vahvistus, ohjeversio | Use case | 001 K14, 004 K4, K19, 005 |
| 23 | Automaattinen jäähy (!) | Use case | ohitettu testi |
| 24 | Tapahtumat ja päällekkäiset varaukset (pääkäyttäjä peruu, ylläpitäjä vain tyhjään) | Use case | 002 K3, K4, K10, K17 |
| 25 | Kuka estää kenet (ei pääkäyttäjää) | Use case | 004 K9–K12 |
| 26 | Kuittauskoodi (!) | Use case | ohitettu testi |
| 27 | Kirjautumiskoodin saanti (vain sallittu domain) | Use case | 005 K2, K3, K6 |
| 28 | Pistettä, jolla on varauksia, ei poisteta | Use case | 007 K10; läpimeno 007 K11 |
| 29 | Vähintään yksi pääkäyttäjä | Use case | 007 K16 |
| 30 | Roolin oikeudet | Use case | 002 K9, 003 K6, K13, 004, 006, 007 K2, K17 |
| 31 | PS5 ja Switch 2 eivät päällekkäin | Use case | 001 K20; läpimeno 001 K21 |
| 32 | Tilavaraus vain tyhjään huoneeseen | Use case | 001 K23 |
| 33 | Perumisilmoitus | Use case | 001 K24, 002 K2, K15, 003 K14; ei ilmoitusta 001 K15 |

## Milloin ja kuka

Roolit ovat `agentit.md`:ssä.

| Milloin | Kuka | Mitä ajaa tai lukee | Mihin tulos menee |
|---------|------|---------------------|-------------------|
| Askeleen aikana | Työntekijä | oman kerroksensa testiprojekti | palautus johtajalle |
| Ennen committia | Katselmoija | lukee muutokset ja vertaa niitä matriisiin, Paikkoihin ja kieltoihin | löytölista johtajalle; tyhjä lista on hyväksyntä |
| Ennen committia | Johtaja | `dotnet build`, `dotnet test`, askeleen "valmis kun" | commitin runko |
| Ennen pull requestin yhdistämistä | Ihminen | specin käsiajo `tests/http/spec-NNN.http` | pull requestin kuvaus |
| Ennen masteria | Ihminen | koko `dotnet test` (myös PostgreSQL-rinnakkaisuus) ja `arkkitehtuuri.md`:n Valmis-lauseet | pull requestin kuvaus (development → master) |

## Mitä ei testata

- Suorituskykyä ja kuormaa. Rinnakkaisuustesti (001 K19) on oikeellisuustesti, ei kuormatesti.
- Oikeaa sähköpostin lähetystä ja SMTP-yhteyttä.
- Käyttöliittymää; sitä ei ole tässä versiossa.
- (!)-sääntöjä ennen vahvistusta. Niiden testit on kirjoitettu, mutta ne ohitetaan.
- EF Corea sinänsä, gettereitä ja settereitä eikä DTO:n kenttien kopiointia erikseen.
