# Arkkitehtuuri — pelihuoneen varausjärjestelmä

## Osat

Neljä projektia ja niiden testit. Ei enempää.

| Osa | Saa tehdä |
|-----|-----------|
| **Domain** | Käsitteet, arvot ja säännöt 1–16 (`docs/domain.md`). Tallennuksen rajapinnat (mitä tarvitaan, ei miten). Kellon rajapinta. Sähköpostin lähetyksen ja tiivistyksen rajapinnat. Ei viittauksia mihinkään. |
| **Application** | Use caset: yhden tekemisen kulku ja säännöt 17–33. Lasketut näkymät: saatavuus, päivän käyttö. Perumisilmoituksen muodostus. Sääntövirhe on paluuarvo. |
| **Infrastructure** | Tallennuksen toteutus (EF Core; PostgreSQL tuotannossa, SQLite paikallisesti ja testeissä). Kello. Sähköpostin lähetys. Kirjautumiskoodin tiiviste ja satunnaisuus. HTML:n puhdistus. |
| **API** | HTTP sisään ja ulos minimal API -endpointeilla: reitit, DTO:t, statuskoodit, istunnon tunnistus pyynnöstä. Ei sääntöjä. |

Testiprojektit: `Domain.Tests` (säännöt 1–16 ilman mitään muuta), `Application.Tests` (use caset muistitallennuksella ja kiinteällä kellolla), `Api.Tests` (hyväksymiskriteerit HTTP:llä SQLitea vasten).

## Teknologiat

Perus C#-backend. Ei muita kirjastoja kuin nämä; uusi riippuvuus on pysähtymisen paikka (`AGENTS.md`).

| Tarve | Valinta | Miksi juuri tämä |
|-------|---------|------------------|
| Alusta | .NET 10 (LTS), C# 14, `global.json` kiinnittää SDK:n `10.0.x` | Yksi versio koko solutionille; agentti ei valitse. |
| Web | ASP.NET Core minimal API (`MapGroup`, `TypedResults`), `Microsoft.AspNetCore.OpenApi` | Reitit ovat ohuita funktioita, jotka vain kutsuvat use casea; ei controller-luokkia, joihin sääntö voisi livahtaa. |
| Tallennus | EF Core 10. Tuotannossa PostgreSQL (`Npgsql.EntityFrameworkCore.PostgreSQL`), paikallisesti ja `Api.Tests`:ssä SQLite (`Microsoft.EntityFrameworkCore.Sqlite`). Migraatiot koodissa (`dotnet ef migrations`), oma migraatiosarja kummallekin. | Tuotanto tarvitsee oikean palvelimen ja rinnakkaisuuden; kehitys ja testit toimivat yhdellä tiedostolla ilman palvelinta. Säännöt eivät tiedä kummasta on kyse. |
| Testit | xUnit, `Microsoft.AspNetCore.Mvc.Testing` (`WebApplicationFactory`) API-testeihin | Ei mock-kirjastoa: fake-toteutukset kirjoitetaan käsin `Application.Tests`-projektiin. |
| Aika | `DateTimeOffset` hetkille (UTC), `TimeOnly` aukioloajoille, `TimeSpan` kestoille, `DateOnly` päiville; `IClock` Domainissa | Kesäaika ei siirrä varauksia (`domain.md`, Arvo vai luku). |
| Tunnisteet | `Guid` entiteeteille, merkkijono pelipisteen tunnukselle (`"PC 1"`) | `domain.md`: tunnus on asiakkaan sana, ei surrogaatti. |
| Tiiviste | `SHA-256` + suola konfiguraatiosta kirjautumiskoodille; `RandomNumberGenerator` koodille ja istuntotunnisteelle (32 tavua, base64url) | Koodi on lyhytikäinen; raskaampaa KDF:ää ei tarvita. |
| HTML | `HtmlSanitizer` (Ganss.Xss) uutisen sisällölle Infrastructuressa, rajapinta `IHtmlSanitizer` Domainissa | Uutinen on HTML:ää editorista; skripti ei saa päätyä tallennukseen. |
| Konfiguraatio | `appsettings.json` + `appsettings.Development.json`; salaisuudet `dotnet user-secrets` | Oletusasetukset, ensimmäiset pääkäyttäjät, tietokantayhteys ja SMTP ovat konfiguraatiota, eivät koodia. |
| Lokitus | `Microsoft.Extensions.Logging`, konsoli | Ei Serilogia tänään. Lokiin ei koodia, tiivistettä eikä sähköpostia (kielto 8). |

Projektiasetukset `Directory.Build.props`:ssa kaikille: `Nullable` päällä, `ImplicitUsings` päällä, `TreatWarningsAsErrors` päällä, `EnforceCodeStyleInBuild` päällä (jotta `.editorconfig` valvoo käännöksessä), `GenerateDocumentationFile` päällä (jotta puuttuva XML-kommentti on virhe), `LangVersion` 14.

## Kansiorakenne

```
Pelihuone.sln
global.json
Directory.Build.props
.editorconfig
.gitignore
AGENTS.md
docs/            specs/
src/
  Pelihuone.Domain/
    Rooms/        GameRoom.cs  GamingStation.cs  Platform.cs  StationStatus.cs  Position.cs  ExclusivePair.cs
                  OpeningHours.cs  OpeningException.cs  BookingPolicy.cs
    Bookings/     Booking.cs  BookingStatus.cs  CancellationReason.cs  CancellationNotice.cs  TimeSlot.cs
    Events/       RoomEvent.cs  RoomEventKind.cs
    Users/        User.cs  Role.cs  Email.cs  LoginCode.cs  DeviceSession.cs  Suspension.cs
    Catalog/      Game.cs  Installation.cs  GameRequest.cs  FaultReport.cs  NewsPost.cs  RoomGuidelines.cs
    Shared/       Result.cs  RuleViolation.cs  IClock.cs
    Ports/        IBookingRepository.cs  IRoomRepository.cs  IRoomEventRepository.cs  IUserRepository.cs
                  ISessionRepository.cs  ILoginCodeRepository.cs  ISuspensionRepository.cs
                  ISystemSettings.cs  IEmailSender.cs  ICodeHasher.cs  IHtmlSanitizer.cs  IUnitOfWork.cs
  Pelihuone.Application/
    Bookings/     BookStation.cs  BookRoom.cs  CancelBooking.cs  ExtendBooking.cs  EndBookingEarly.cs  CheckIn.cs
    Availability/ GetAvailabilityNow.cs  GetAvailabilityForDay.cs  GetUsedToday.cs
    Events/       OrganizeRoomEvent.cs  CancelRoomEvent.cs  ListRoomEvents.cs
    Notices/      CancellationNoticeSender.cs
    Auth/         RequestLoginCode.cs  LoginWithCode.cs  Logout.cs  SetDisplayName.cs  AcceptGuidelines.cs
    Rooms/        AddStation.cs  MoveStation.cs  SetStationStatus.cs  SetNeighbours.cs  SetExclusivePair.cs  RemoveStation.cs  ...
    Access/       Suspend.cs  LiftSuspension.cs  AssignRole.cs  SetAllowedDomains.cs
    Settings/     SetOpeningHours.cs  SetOpeningException.cs  SetBookingPolicy.cs  SetSystemSettings.cs
    Content/      ReportFault.cs  RequestGame.cs  AddGame.cs  PublishNews.cs  UpdateGuidelines.cs  ...
    Shared/       ICurrentUser.cs  Page.cs
  Pelihuone.Infrastructure/
    Persistence/  PelihuoneDbContext.cs  Migrations/Postgres/  Migrations/Sqlite/  Repositories/  EfUnitOfWork.cs
    Time/         SystemClock.cs  ConfigurableClock.cs
    Auth/         Sha256CodeHasher.cs  SmtpEmailSender.cs  FileEmailSender.cs
    Content/      GanssHtmlSanitizer.cs
  Pelihuone.Api/
    Endpoints/    BookingEndpoints.cs  AvailabilityEndpoints.cs  RoomEventEndpoints.cs  AuthEndpoints.cs  ...
    Contracts/    (pyyntö- ja vastaus-DTO:t reiteittäin, `rajapinta.md`:n kentät)
    Auth/         SessionAuthenticationHandler.cs
    Errors/       RuleViolationMapper.cs   (syy → statuskoodi + viesti)
    Program.cs    appsettings.json
tests/
  Pelihuone.Domain.Tests/        (yksi tiedosto per entiteetti tai arvo)
  Pelihuone.Application.Tests/   Fakes/ (InMemory*Repository, FixedClock, RecordingEmailSender, Testiaineisto) + yksi tiedosto per use case
  Pelihuone.Api.Tests/           (yksi tiedosto per spec: Spec001VaraaPelipisteTests.cs …)
  http/                          (käsiajon pyynnöt: spec-001.http …, ks. testaus.md)
```

Alikansio on vain ryhmittely; namespace seuraa kansiota (`Pelihuone.Domain.Bookings`). Uusi kansio tai projekti on pysähtymisen paikka.

## Suunta

Riippuvuudet osoittavat sisäänpäin. Kieltoina:

- Domain ei viittaa mihinkään projektiin eikä tietokanta-, HTTP- tai sähköpostikirjastoon.
- Application viittaa vain Domainiin.
- Infrastructure viittaa Domainiin ja Applicationiin, ei API:in.
- API viittaa Applicationiin ja kokoaa Infrastructuren composition rootissa (`Program.cs`). API ei viittaa Domainin tyyppeihin vastauksissaan.

```mermaid
flowchart LR
    API["Pelihuone.Api<br/>endpointit, DTO:t, koodit"] --> APP["Pelihuone.Application<br/>use caset, säännöt 17–33"]
    APP --> DOM["Pelihuone.Domain<br/>käsitteet, säännöt 1–16, portit"]
    INF["Pelihuone.Infrastructure<br/>EF Core, PostgreSQL / SQLite, kello, SMTP"] --> APP
    INF --> DOM
    API -. "composition root" .-> INF
```

Kääntäjä valvoo: väärä projektiviittaus ei käänny.

## Konventiot

- **Perusta:** Microsoftin C#-koodauskäytännöt ja .NET-nimeämisohjeet (PascalCase tyypeille, metodeille ja julkisille jäsenille; camelCase parametreille ja paikallisille muuttujille; `_camelCase` yksityisille kentille; `I`-etuliite rajapinnoille; `Async`-pääte asynkronisille metodeille). Yksi tyyppi per tiedosto, tiedoston nimi on tyypin nimi.
- **Ei `var`-avainsanaa.** Tyyppi kirjoitetaan aina näkyviin: `Booking booking = ...`, `IReadOnlyList<Booking> active = ...`. `.editorconfig` pakottaa tämän (`csharp_style_var_* = false:error`).
- **Kommentit:** jokaisella luokalla, rajapinnalla, enumilla ja metodilla on XML-dokumentaatiokommentti (`/// <summary>`), joka kertoo suomeksi, mitä se tekee ja minkä `domain.md`:n säännön tai specin kriteerin se toteuttaa (`/// Toteuttaa säännön 9: peru vain ennen alkua.`). Metodin parametrit ja paluuarvo dokumentoidaan (`<param>`, `<returns>`). Rivikommentteja (`//`) käytetään, kun rivi ei selitä itseään: miksi tarkistus on tässä järjestyksessä, miksi pyöristetään ylös, mikä kriteeri rivin kattaa. Puuttuva XML-kommentti julkisesta jäsenestä on varoitus (`CS1591`), ja varoitukset ovat virheitä.
- **Kieli:** tunnisteet koodissa englanniksi `domain.md`:n Koodissa-sarakkeesta. Reitit, virheviestit, kommentit, testien kuvaukset ja commit-viestit suomeksi asiakkaan sanoin.
- **Use case** on luokka `<Verbi><Kohde>` (`BookStation`, `CancelBooking`, `OrganizeRoomEvent`) ja sillä on yksi metodi `Execute(<Verbi><Kohde>Command, CancellationToken)`. Pyyntö on `record`-tyyppi `...Command` tai `...Query`, vastaus `Result<T>`.
- **Result:** `Result<T>` on joko arvo tai `RuleViolation(Code, Message, Details)`. `Code` on kebab-case-tunnus (`paallekkainen-varaus`), `Message` asiakkaan sanoin, `Details` sanakirja (`rajapinta.md`, Virheet). Poikkeus heitetään vain, kun jokin on rikki, ei kun sääntö hylkää.
- **Arvot** ovat `readonly record struct` tai `sealed record`, luodaan tehdasmetodilla `Create(...)`, joka palauttaa `Result<T>`. Virheellistä arvoa ei voi luoda.
- **Entiteetit** ovat `sealed class`, kentät `private set`, muutokset vain metodeilla, jotka palauttavat `Result` (`booking.Cancel(by, reason, now)`). Ei julkisia settereitä, ei parametritonta julkista konstruktoria (EF saa `private`-konstruktorin).
- **Nyt-hetki ja asetukset** annetaan metodille parametrina (`now`, `policy`), ei luokan kenttänä.
- **Tilat** ovat `enum` (`BookingStatus.Active`, `CheckedIn`, `Cancelled`). Lasketut tilat (`ExpiredNoShow`, `Ended`) ovat metodeja (`booking.StatusAt(now)`), eivät enum-arvoja tietokannassa.
- **Portit** (rajapinnat) ovat Domainin `Ports/`-kansiossa, nimi `I<Kohde>Repository`; metodit kertovat tarpeen (`FindActiveForStation(stationId, slot)`), eivät kyselyä. `IUnitOfWork.CommitAsync()` päättää yksikön; use case kutsuu sitä kerran.
- **Endpointit** ovat staattisia `Map<Kohde>Endpoints(this IEndpointRouteBuilder)`-laajennusmetodeja, yksi tiedosto per reittiryhmä. Endpoint vain lukee pyynnön, kutsuu yhtä use casea ja muuntaa `Result`in vastaukseksi `RuleViolationMapper`illa.
- **Testien nimet** `Metodi_Tilanne_Lopputulos` suomeksi: `Varaa_PaallekkainenVali_HylkaaPaallekkainenVaraus`. Jokainen testi viittaa kommentissa specin kriteeriin: `// spec 001 kriteeri 2`. API-testit ajavat kriteerit järjestyksessä samoilla tunnuksilla kuin spec (123, 456, A, PC 1).
- **DTO:t** ovat `record`-tyyppejä `Contracts/`-kansiossa, nimi `<Reitti>Request` / `<Reitti>Response`. Domain-tyyppiä ei palauteta eikä oteta vastaan.
- **Muotoilu:** `dotnet format` ennen committia; `.editorconfig` repon juuressa (4 välilyöntiä, ei `var`, file-scoped namespace, aaltosulkeet aina myös yksirivisissä `if`-lauseissa, `this.`-etuliitettä ei käytetä, `using`-rivit tiedoston alussa aakkosjärjestyksessä).

## Kiellot

1. Älä tarkista päällekkäisyyttä, tapahtumaa, päivärajaa tai poissulkevaa paria endpointissa. Niillä on Paikka `domain.md`:ssä (säännöt 17–21, 31, 32), ja se on use case.
2. Älä tarkista aikavälin muotoa, kestoa tai aukioloaikaa use casessa tai endpointissa. Ne ovat Aikavälin, Varauksen ja Pelihuoneen omaa dataa (säännöt 1–5).
3. Älä vie EF Corea, PostgreSQL:n tai SQLiten nimeä tai `DbContext`iä Domainiin tai Applicationiin. Älä kirjoita tietokantakohtaista SQL:ää; sama koodi ajetaan molempia vasten.
4. Älä anna API:n ohittaa use casea ja kutsua tallennusta suoraan.
5. Älä kutsu järjestelmän kelloa (`DateTime.Now`, `DateTimeOffset.UtcNow`) Domainissa tai Applicationissa. Nyt-hetki tulee `IClock`-rajapinnan kautta, jonka toteutus on Infrastructuressa. Testissä kello on kiinteä ja siirrettävä.
6. Älä tallenna saatavuutta, päivän käyttöä, rauennut-tilaa tai käyttöastetta. Ne lasketaan joka kysymyksellä (`domain.md`, Lasketut näkymät). Rauennut varaus on tietokannassa `Active`; `IsActive(now)` kertoo totuuden.
7. Älä aja taustaprosessia, ajastinta tai `BackgroundService`-palvelua raukeamiselle, estojen päättymiselle tai istuntojen vanhenemiselle. Kaikki lasketaan `now`-parametrista.
8. Älä tallenna kirjautumiskoodia selväkielisenä. Vain tiiviste. Älä palauta koodia, tiivistettä tai sähköpostiosoitetta missään vastauksessa tai lokissa; käyttäjä näkyy tunnisteena ja näyttönimenä.
9. Älä kirjoita lukuja 30 min, 4 h, 10 h, 2 kk, 15 min, 10 min tai 8–18 koodiin. Ne ovat Varausasetuksia ja Aukioloaikoja, jotka luetaan Pelihuoneesta ja annetaan säännöille parametrina. Oletusarvot ovat vain `appsettings.json`:ssa ja testiaineistossa.
10. Älä nimeä tapahtumaa `Event`iksi. Se on `RoomEvent` (`domain.md`, Sanasto).
11. Älä toteuta (!)-merkittyä sääntöä (10 check-in, 11 raukeaminen, 12 lopetus etuajassa, 23 automaattinen jäähy, 26 kuittauskoodi) ennen kuin merkki on poistettu `domain.md`:stä. Kirjoita sen testi, mutta merkitse se ohitettavaksi (`[Fact(Skip = "odottaa asiakkaan vahvistusta")]`).
12. Älä lähetä muita viestejä kuin kirjautumiskoodi ja perumisilmoitus (sääntö 33). Use case muodostaa ilmoituksen ja antaa sen `IEmailSender`ille vasta, kun `IUnitOfWork.CommitAsync()` on onnistunut; epäonnistunut lähetys ei peru perumista.
13. Älä lisää NuGet-pakettia, jota Teknologiat-taulukko ei nimeä. Ei MediatR:ää, AutoMapperia, FluentValidationia, Serilogia, Moqia.
14. Älä tallenna uutisen HTML:ää puhdistamatta. Puhdistus tehdään use casessa `IHtmlSanitizer`illa ennen tallennusta, ei endpointissa.

## Elinkaari

Muistissa pidetty tallennus (testit) elää prosessin ajan, koska varaukset eivät saa nollautua pyyntöjen välillä. Tietokantaan kytketty tallennus (`DbContext`) elää yhden pyynnön ajan (scoped), koska yhteys on kallis ja pyynnöt eivät saa jakaa toistensa tilaa. Ne eivät ole sama asia: ensimmäinen *on* tila, toinen *avaa yhteyden* tilaan.

Kello on yksi koko prosessille (singleton), koska sillä ei ole tilaa. Testissä sen tilalla on kiinteä kello, jota testi siirtää. Use caset ovat scoped, koska ne saavat scoped-tallennuksen.

Tietokanta valitaan käynnistyksessä konfiguraatiosta (`Tietokanta:Tyyppi` = `Postgres` tai `Sqlite`). Muuta eroa ei ole: samat repositoriot, sama `DbContext`.

Päällekkäisyystarkistus ja tallennus tehdään samassa yksikössä (`IUnitOfWork`, tietokannan transaktio), jotta kaksi samanaikaista pyyntöä samalle pisteelle eivät molemmat onnistu. PostgreSQL:ssä transaktio on `Serializable`, jotta haku ja lisäys eivät lomitu. Lisäksi tietokannassa on varmistuksena uniikki-indeksi (pelipiste, alku) voimassa oleville varauksille; se ei korvaa sääntöä 17 vaan vartioi sitä, jos transaktio jostain syystä ohitetaan.

## Varauksen tilat ja varaa-use casen kulku

```mermaid
stateDiagram-v2
    [*] --> Active : Varaa (säännöt 1, 3–5, 7, 17–23, 30, 31)
    Active --> Cancelled : Peru ennen alkua (9)<br/>syy: varaaja / admin / tapahtuma / esto<br/>muu kuin varaaja → ilmoitus (33)
    Active --> CheckedIn : Check-in ikkunassa (10) (!)
    Active --> ExpiredNoShow : laskettu, now > alku + armoaika (11) (!)
    CheckedIn --> Ended : laskettu, now ≥ loppu
    CheckedIn --> Ended : Lopeta etuajassa (12) (!)
    Active --> Ended : laskettu, now ≥ loppu (ilman kuittausta)
    note right of ExpiredNoShow : ei tallenneta
    note right of Ended : ei tallenneta
```

Tietokantaan kirjoitetaan vain `Active`, `CheckedIn` ja `Cancelled`. Muut tilat ovat `booking.StatusAt(now)`-metodin tuloksia.

```mermaid
sequenceDiagram
    participant E as BookingEndpoints
    participant U as BookStation (use case)
    participant R as GameRoom / GamingStation / Booking (Domain)
    participant P as Portit (repositoriot, IClock)
    participant DB as Tietokanta

    E->>U: Execute(BookStationCommand)
    U->>P: clock.Now(), room.Policy, FindStation(tunnus)
    U->>R: TimeSlot.Create (1), room.IsOpen (4), Booking.Create (3, 5), station.CanBook (7)
    R-->>U: Result
    U->>P: FindActiveForStation, FindActiveForPairedStation, FindEventsOverlapping, FindUserBookingsOnDay, FindActiveSuspensions
    U->>U: säännöt 17, 18, 19, 20, 21, 22, 31
    alt sääntö hylkää
        U-->>E: Result.Fail(RuleViolation)
        E-->>E: RuleViolationMapper → 409 / 422 + syy + viesti
    else kaikki läpi
        U->>P: bookings.Add(booking), unitOfWork.Commit()
        P->>DB: INSERT (transaktio)
        U-->>E: Result.Ok(booking)
        E-->>E: BookingResponse (rajapinta.md:n kentät)
    end
```

## Testit

Kolme tasoa, kolme projektia. Jokaisella säännöllä on testi tasolla, joka vastaa sen Paikkaa `domain.md`:ssä. Jokaisella specin hyväksymiskriteerillä on testi vähintään yhdellä tasolla; specin loppurivi "ajetaan myös Domain-testeinä" kertoo, mitkä kahdella. Testiaineisto, kello ajossa ja kattavuusmatriisi ovat `testaus.md`:ssä.

| Taso | Projekti | Mitä todistaa | Mitä ei saa olla |
|------|----------|---------------|------------------|
| **Domain-testit** | `Pelihuone.Domain.Tests` | Säännöt 1–16: arvo ei synny virheellisenä (`TimeSlot.Create` 14.10 → hylkäys), entiteetin metodi hylkää (`booking.Cancel` alun jälkeen → `RuleViolation`), laskettu tila (`StatusAt(now)`), asetusten johdonmukaisuus. Yksi testiluokka per entiteetti tai arvo. | Ei tallennusta, ei fakeja, ei web-palvelinta, ei `Task`-koodia. Vain `new` ja parametrina annettu `now`. |
| **Use case -testit** | `Pelihuone.Application.Tests` | Säännöt 17–33 ja lasketut näkymät: päällekkäisyys, tapahtuma, tilavaraus, päiväraja, poissulkeva pari, esto, roolit, ilmoitus, saatavuus. Fake-tallennus (`InMemoryBookingRepository`), `FixedClock`, `RecordingEmailSender`. Yksi testiluokka per use case. | Ei EF:ää, ei tietokantaa, ei HTTP:tä. Fake on lista, ei mock-kirjasto. |
| **API-testit** | `Pelihuone.Api.Tests` | Specin kriteerit sellaisenaan HTTP:llä `WebApplicationFactory`-isännällä ja SQLitella tilapäistiedostossa: statuskoodi, `syy`, vastauksen kentät (`rajapinta.md`), kriteerit "vastauksessa ei ole sähköpostia". Yksi testiluokka per spec, testit kriteerinumeron järjestyksessä. | Ei yksikkötestejä endpointille erikseen; kriteeri on testi. Ei oikeaa SMTP:tä. |

Pakolliset testit tasoittain:

- **Jokaiselle säännölle 1–33 vähintään yksi hylkäystesti** (sääntö hylkää) ja yksi läpimenotesti. Kattavuus luetaan speceistä ja `testaus.md`:n kattavuusmatriisista.
- **Jokaiselle `rajapinta.md`:n virheriville** API-testi, joka tuottaa koodin 400, 401, 403, 404, 409, 422 ja 429 ainakin kerran.
- **Rinnakkaisuustesti:** kaksi `BookStation`-kutsua samalle pisteelle ja välille samasta lähtötilasta tuottaa yhden varauksen (spec 001 kriteeri 19). Ajetaan SQLitea vasten `Api.Tests`:ssä ja PostgreSQL:ää vasten, kun yhteys on konfiguroitu (`Tietokanta:TestiPostgres`); ilman yhteyttä PostgreSQL-versio ohitetaan nimetysti.
- **Tietosuojatesti** API-tasolla: jokaisen vastauksen runko tarkistetaan säännöllisellä lausekkeella, ettei siinä ole `@`-merkkiä sähköpostin muodossa, 6-numeroista koodia eikä tiivistettä (spec 001 kriteeri 18, spec 005).
- **Kellotesti** Domain-tasolla: sama varaus, kello siirretään alun yli, `Cancel` hylkää. Todistaa, että kelloa ei lueta koneesta.
- **Arkkitehtuuritesti** `Domain.Tests`:ssä: `typeof(Booking).Assembly.GetReferencedAssemblies()` ei sisällä `Microsoft.EntityFrameworkCore`-, `Microsoft.AspNetCore`- eikä `Pelihuone.Application`-viittausta (kiellot 3, 4).
- **Asetustesti** use case -tasolla: sama pyyntö onnistuu asetuksilla A ja hylätään asetuksilla B ilman koodimuutosta (kielto 9).
- **Ilmoitustesti** use case -tasolla: ylläpitäjän peruminen tuottaa täsmälleen yhden viestin `RecordingEmailSender`iin, varaajan oma peruminen ei yhtään (sääntö 33).
- **(!)-säännöille** testi kirjoitetaan ja merkitään `[Fact(Skip = "odottaa asiakkaan vahvistusta: sääntö 10")]`. Ohitetun testin nimi näkyy `dotnet test`-tulosteessa.

Mitä ei testata: getterit ja setterit, DTO:n kenttien kopiointi erikseen (API-testi kattaa), EF:n toimivuus sinänsä, SMTP-yhteys.

Komennot ja mitä niiden pitää tulostaa:

```
dotnet build                      →  Build succeeded. 0 Warning(s) 0 Error(s)
dotnet test tests/Pelihuone.Domain.Tests        →  Passed! ... Skipped: N (N = (!)-sääntöjen testit), kesto alle 2 s
dotnet test                       →  Passed! kaikki kolme projektia; Skipped-rivit nimeävät (!)-säännön
dotnet test --filter "FullyQualifiedName~Spec001"  →  spec 001:n kriteerit järjestyksessä
```

Hyväksymiskriteerien ajaminen HTTP:llä ihmisen toimesta (`AGENTS.md`, Tarkistukset) tehdään samoilla pyynnöillä, jotka `Api.Tests` lähettää; testiprojekti on siis myös ajettava dokumentti.

## Ei-tavoitteet

Koottu specien ei-tavoitteista. Agentti ei rakenna näitä, vaikka ne tuntuisivat luontevilta:

- Ei käyttöliittymää tässä versiossa. Asiakkaan vaatimukset (kieli, teema, värit, kalenteri, kartta, etusivu) on kirjattu `domain.md`:hen seuraavaa versiota varten; backend palauttaa sisällön ja virhekoodit niin, että käyttöliittymä voi rakentua niiden päälle.
- Ei muita ilmoituksia kuin kirjautumiskoodi ja perumisilmoitus: ei muistutuksia, ei Discordia, ei push-viestejä.
- Ei CQRS:ää, ei domain-eventtejä, ei bounded contexteja, ei MediatR:ää, ei outbox-taulua.
- Ei pilveä, ei Dockeria, ei CI:tä, ei reverse proxya. PostgreSQL-palvelin on ylläpidon asia, ja yhteys tulee konfiguraatiosta.
- Ei toista pelihuonetta tässä versiossa. Jokainen sääntö kulkee silti Pelihuoneen kautta.
- Ei salasanoja, ei OAuthia, ei JWT-kirjastoa: istuntotunniste on satunnainen merkkijono, jonka Infrastructure tallentaa.
- Ei taustaprosesseja.
- Ei pohjakuvan tiedostoa, naapurihakua eikä pelisuodatusta saatavuudessa.
- Ei lautapelejä, fyysisiä pelikopioita eikä tallennustilan laskentaa.
- Ei automaattista jäähyä, ei tilastoja, ei käyttöastetta, ei lokia, ei varaushistoriaa.
- Käynnistys ei lisää demodataa. Pelipisteet, asetukset ja ensimmäinen pääkäyttäjä tulevat konfiguraatiosta tai API:n kautta.

## Valmis

Sanoin, ei skriptinä:

- Toinen varaus samalle pisteelle päällekkäiselle välille hylätään, ja vastaus kertoo syyn asiakkaan sanoin.
- Varaus tapahtuman tai tilavarauksen ajalle hylätään. Pääkäyttäjän tapahtuma varausten päälle peruu alkamattomat, palauttaa niiden määrän ja lähettää jokaiselle varaajalle ilmoituksen; ylläpitäjän tapahtuma samaan kohtaan hylätään.
- Vain pääkäyttäjä saa varata tai järjestää tapahtuman aukioloajan ulkopuolelle, ja horisontti koskee kaikkia.
- Estetty käyttäjä ei voi varata eikä kirjautua uudelleen, eikä pääkäyttäjää voi estää.
- Opiskelija ei saa viidettä tuntia samalle päivälle, vaikka tunnit olisivat eri varauksissa.
- PS5 ja Switch 2 eivät ole varattuina samaan aikaan, ja saatavuus näyttää toisen varattuna, kun toinen on.
- Tilavaraus onnistuu vain tyhjään huoneeseen eikä peru kenenkään varausta.
- Varausta ei voi perua alun jälkeen, perui sen kuka tahansa.
- Rikki-tilassa olevaa pelipistettä ei voi varata, ja tila näkyy kaikille.
- Kirjautumaton näkee vapaat pisteet mutta ei yhtään nimeä; kukaan ei näe sähköpostia tai koodia missään vastauksessa.
- Sääntöjen 1–16 testit eivät käynnistä web-palvelinta eivätkä avaa tietokantaa, ja kelloa voi siirtää ilman odottamista.
- Kun asetus muuttuu, vanhat varaukset eivät muutu, ja uusi varaus tarkistetaan uusilla arvoilla ilman uudelleenkäännöstä.
- Sama sovellus käynnistyy sekä SQLitella että PostgreSQL:llä pelkällä konfiguraatiomuutoksella.
- `dotnet build` tulostaa `0 Warning(s)`, ja `dotnet test` tulostaa ohitetut testit nimettyinä (!)-säännön mukaan.
