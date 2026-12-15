# Spec 005 — Käyttäjien luonti ja kirjautuminen

## Tarina

Opiskelijana haluan kirjautua koulun sähköpostilla ilman salasanaa, niin että ensimmäisellä kerralla minulle syntyy käyttäjä. Silloin voin valita näyttönimen, hyväksyä ohjeet ja varata, ja pysyn kirjautuneena niin kauan kuin käytän laitetta.

## Käsitteet

Sanasto ja kentät: `docs/domain.md` (Käyttäjä `User`, Kirjautumiskoodi `LoginCode`, Laiteistunto `DeviceSession`, Järjestelmäasetukset) sekä luku **Tunnistautuminen**. Tässä ei uusia sanoja.

## Tekemiset

| Tekeminen | Onnistuu kun | Epäonnistuu kun |
|-----------|--------------|-----------------|
| Pyydä kirjautumiskoodi | Kuka tahansa. Sähköposti päättyy sallittuun domainiin, eikä pyyntöraja ole täynnä. Uusi koodi mitätöi saman osoitteen edellisen. Vastauksessa ei ole koodia. | Muotovirhe → 400. Domain ei sallittu → 409 ja syy. Pyyntöraja täynnä → 429. |
| Kirjaudu koodilla | Koodi on oikea, voimassa, käyttämätön eikä mitätöity. Syntyy laiteistunto. Ensimmäisellä kerralla syntyy myös käyttäjä: rooli Opiskelija (tai Pääkäyttäjä, jos osoite on konfiguraation listassa), sähköposti vahvistettu nyt. | Muotovirhe → 400. Koodi ei kelpaa → 409, sama syy kaikissa tapauksissa. Voimassa oleva esto → 409, syy "kirjautuminen on estetty" (spec 004, kriteeri 19). |
| Vahvista sähköposti uudelleen | Kirjautunut käyttäjä syöttää uuden koodin. Vahvistettu-hetki päivittyy, ja sama istunto jatkuu. | Ei kirjautunut → 401. Koodi ei kelpaa → 409. |
| Aseta näyttönimi | Kirjautunut käyttäjä. Nimi ei tyhjä. | Tyhjä → 400. Ei kirjautunut → 401. |
| Hyväksy ohjeet | Kirjautunut käyttäjä. Hyväksytty ohjeversio on huoneen nykyinen versio. | Ei kirjautunut → 401. |
| Katso omat laiteistunnot | Kirjautunut käyttäjä. Laitteen kuvaus, luotu ja viimeksi käytetty, mutta ei istuntotunnistetta. | Ei kirjautunut → 401. |
| Kirjaudu ulos laitteelta / kaikilta | Kirjautunut käyttäjä omista istunnoistaan, tai ylläpitäjä kenen tahansa istunnoista. Varaukset jäävät voimaan. | Ei kirjautunut → 401. Toisen istunnot opiskelijana → 403. |

## Säännöt ja Paikka

Vain viittaukset `docs/domain.md`:n riveihin, ei kopiota:

- 14 (koodi kertakäyttöinen, vanhenee, mitätöityy väärien yritysten jälkeen) — Kirjautumiskoodi
- 15 (mitätöity tai liian kauan käyttämättä ollut istunto ei kelpaa) — Laiteistunto
- 22 (vahvistettu sähköposti kuluvana lukuvuonna, voimassa oleva ohjeversio hyväksytty) — use case; varaa-use case specissä 001, tässä todennetaan
- 27 (vain sallittu domain, sähköposti yksilöllinen, uusi koodi mitätöi edellisen, pyyntöraja) — use case
- 30 (roolin oikeudet) — use case

Kielto 8 (`arkkitehtuuri.md`) sitoo jokaista kriteeriä: koodista tallennetaan vain tiiviste, eikä koodi, tiiviste tai sähköposti näy missään vastauksessa tai lokissa.

**Ennen toteutusta:**
- Koodin rajat ja istunnon käyttämättömyysraja ovat `havainnot.md`:n **Avoimissa** (Tunnistautuminen). Alla olevat luvut ovat testiasetuksia, eivät sovittuja arvoja. Koodiin ei kirjoiteta niitä (kielto 9).
- Koodi 429 on `arkkitehtuuri.md`:n Testit-osion statuskoodilistassa. Reitit ovat `rajapinta.md`:n osiossa Kirjautuminen ja oma tili, ja 429 on sen Virheet-osiossa. Use case -tasolla kriteeri 6 tarkistetaan syynä.
- "Koodi ei kelpaa" on tarkoituksella sama syy väärälle, vanhentuneelle, käytetylle ja mitätöidylle koodille, jotta vastaus ei kerro, mikä meni pieleen. Vahvista ennen tehtävää 3.

## Hyväksymiskriteerit

Aloitustilanne on `docs/testaus.md`:n Testiaineisto-osio; ohjeversio 3. Järjestelmäasetukset: sallitut domainit `edu.xamk.fi` ja `xamk.fi`, konfiguraation pääkäyttäjä `paa@xamk.fi`, lukuvuosi alkaa 1.8. Kirjautumiskoodi (testiasetus): 6 numeroa, voimassa 15 min, mitätöityy 5 väärän yrityksen jälkeen, enintään 3 pyyntöä 15 minuutissa. Istunnon käyttämättömyysraja (testiasetus) 180 päivää. Testissä koodi luetaan tallentavasta lähettäjästä (`RecordingEmailSender`), ei vastauksesta. Nyt on maanantai 9.11.2026 klo 09.00, ellei toisin sanota.

1. **Given:** käyttäjää `uusi@edu.xamk.fi` ei ole. **When:** hän pyytää koodin. **Then:** lähettäjä saa yhden viestin tähän osoitteeseen, vastauksessa ei ole koodia, eikä käyttäjää vielä ole.
2. **Given:** — **When:** `joku@gmail.com` pyytää koodin. **Then:** hylätään, 409, syy "sähköpostin domain ei ole sallittu".
3. **Given:** — **When:** `vieras@xamk.fi.esimerkki.com` pyytää koodin. **Then:** hylätään, 409, syy "sähköpostin domain ei ole sallittu" (osoitteen pitää päättyä domainiin, pelkkä sisältäminen ei riitä), eikä viestiä lähde.
4. **Given:** — **When:** `Uusi@Edu.Xamk.FI` pyytää koodin ja kirjautuu sillä. **Then:** käyttäjän sähköposti on tallennettu muodossa `uusi@edu.xamk.fi`.
5. **Given:** `uusi@edu.xamk.fi` on pyytänyt koodin K1. **When:** hän pyytää koodin K2 ja kirjautuu ensin K1:llä, sitten K2:lla. **Then:** K1 hylätään, 409, syy "koodi ei kelpaa"; K2 kelpaa.
6. **Given:** `uusi@edu.xamk.fi` on pyytänyt 3 koodia 15 minuutin sisällä. **When:** hän pyytää neljännen. **Then:** hylätään, 429, syy "liian monta koodipyyntöä". Kun kello siirretään 15 minuuttia eteenpäin, pyyntö onnistuu.
7. **Given:** — **When:** pyydetään koodi osoitteeseen "ei-sahkoposti". **Then:** hylätään, 400.
8. **Given:** `uusi@edu.xamk.fi` ei ole käyttäjä. **When:** hän kirjautuu oikealla koodilla laitteelta "puhelin". **Then:** käyttäjä syntyy roolilla Opiskelija, sähköposti vahvistettu on nyt, laiteistunto syntyy, ja vastaus kertoo istuntotunnisteen, käyttäjän tunnisteen ja tiedon uudesta käyttäjästä.
9. **Given:** kriteerin 8 käyttäjä. **When:** hän kirjautuu uudella koodilla laitteelta "kannettava". **Then:** uutta käyttäjää ei synny, hänellä on kaksi laiteistuntoa, ja vastaus kertoo, ettei käyttäjä ole uusi.
10. **Given:** voimassa oleva koodi. **When:** kirjaudutaan väärällä koodilla. **Then:** hylätään, 409, syy "koodi ei kelpaa".
11. **Given:** 5 väärää yritystä. **When:** kirjaudutaan oikealla koodilla. **Then:** hylätään, 409, syy "koodi ei kelpaa".
12. **Given:** koodi pyydettiin 09.00. **When:** sillä kirjaudutaan 09.11. **Then:** hylätään, 409, syy "koodi ei kelpaa".
13. **Given:** koodilla on jo kirjauduttu. **When:** sillä kirjaudutaan uudelleen. **Then:** hylätään, 409, syy "koodi ei kelpaa".
14. **Given:** `paa@xamk.fi` on konfiguraation pääkäyttäjälistassa eikä ole vielä käyttäjä. **When:** hän kirjautuu ensimmäisen kerran. **Then:** käyttäjä syntyy roolilla Pääkäyttäjä.
15. **Given:** kriteerin 8 käyttäjä ei ole hyväksynyt ohjeita. **When:** hän varaa PC 1:n 14.00–15.00. **Then:** hylätään, 409, syy "ohjeet pitää hyväksyä ennen varaamista".
16. **Given:** — **When:** käyttäjä asettaa näyttönimeksi "Pelaaja" ja sitten tyhjän nimen. **Then:** ensimmäinen onnistuu; toinen hylätään, 400, ja nimi on yhä "Pelaaja".
17. **Given:** huoneen ohjeversio on 3. **When:** käyttäjä hyväksyy ohjeet ja varaa PC 1:n 14.00–15.00. **Then:** hyväksytty ohjeversio on 3, ja varaus syntyy.
18. **Given:** käyttäjä on hyväksynyt version 3, ja huoneen ohjeversio vaihtuu 4:ksi. **When:** hän varaa. **Then:** hylätään, 409, syy "ohjeet pitää hyväksyä ennen varaamista".
19. **Given:** käyttäjän sähköposti vahvistettiin edellisenä lukuvuonna, ja kello on siirretty 1.8. jälkeen. **When:** hän hakee saatavuuden ja varaa. **Then:** saatavuus vastaa, istunto kelpaa, ja varaus hylätään, 409, syy "sähköposti pitää vahvistaa uudelleen".
20. **Given:** kriteerin 19 tilanne. **When:** hän vahvistaa sähköpostin uudella koodilla samalla istunnolla ja varaa. **Then:** vahvistettu-hetki on nyt, istunto on sama, ja varaus syntyy.
21. **Given:** istuntoa käytettiin viimeksi 179 päivää sitten. **When:** sillä tehdään pyyntö. **Then:** istunto kelpaa, ja viimeksi käytetty on nyt.
22. **Given:** istuntoa käytettiin viimeksi 181 päivää sitten. **When:** sillä tehdään pyyntö. **Then:** hylätään, 401.
23. **Given:** käyttäjällä on istunnot "puhelin" ja "kannettava". **When:** hän kirjautuu ulos puhelimelta. **Then:** puhelimen seuraava pyyntö saa 401, ja kannettava toimii.
24. **Given:** kriteerin 23 alkutilanne. **When:** hän kirjautuu ulos kaikilta. **Then:** molemmat saavat 401.
25. **Given:** käyttäjällä on kaksi istuntoa. **When:** hän katsoo omat laiteistuntonsa. **Then:** vastaus kertoo kummankin kuvauksen, luontihetken ja viimeksi käytetyn, ei istuntotunnisteita.
26. **Given:** 123:lla on istunto ja varaus huomenna. **When:** ylläpitäjä A mitätöi 123:n istunnot. **Then:** 123:n seuraava pyyntö saa 401, ja varaus on yhä voimassa.
27. **Given:** — **When:** opiskelija 456 mitätöi 123:n istunnot. **Then:** hylätään, 403.
28. **Given:** — **When:** kaksi rinnakkaista ensimmäistä kirjautumista samalla osoitteella (kaksi eri koodia peräkkäin, vain uusin voimassa). **Then:** käyttäjiä on täsmälleen yksi.
29. **Given:** kriteerit 1–28 ajettu. **Then:** yhdessäkään vastauksessa ei ole sähköpostiosoitetta, 6-numeroista koodia eikä tiivistettä, ja tietokannassa koodista on vain tiiviste.

Kriteerit 10–13 ajetaan myös Domain-testeinä Kirjautumiskoodin omana sääntönä, ja kriteerit 21–24 Laiteistunnon omana sääntönä. Kriteeri 28 ajetaan infrastruktuuritasolla.

## Ei-tavoitteet

- Ei salasanoja, OAuthia eikä JWT-kirjastoa.
- Ei sähköpostiosoitteen vaihtoa eikä käyttäjän poistoa tai anonymisointia.
- Ei roolin antamista (sääntö 29), eikä sallittujen domainien hallintaa API:n kautta. Ne tulevat tässä konfiguraatiosta.
- Ei ohjeiden muokkausta; ohjeversio asetetaan testissä suoraan.
- Ei viestin ulkoasua eikä kieliversioita. Viestissä on koodi, ei muuta.
- Ei oikeaa SMTP:tä testeissä.

## Tehtävät

Yksi askel per prompti. Jokaisella oma tarkistus.

1. **Domain: Kirjautumiskoodi (`LoginCode`), Laiteistunto (`DeviceSession`) ja Käyttäjän (`User`) luonti; säännöt 14 ja 15.** Nyt-hetki ja rajat parametrina. Tiivistyksen ja lähetyksen rajapinnat (`ICodeHasher`, `IEmailSender`). Valmis kun Domain-testit kriteereille 10–13 ja 21–24 ovat vihreät.
2. **Domain: tallennuksen rajapinnat** käyttäjälle, koodille, istunnolle ja järjestelmäasetuksille: hae käyttäjä sähköpostilla, hae osoitteen viimeisimmät koodit aikavälille, hae istunto tunnisteella, hae käyttäjän istunnot, tallenna. Valmis kun Application kääntyy niitä vasten.
3. **Application: pyydä koodi ja kirjaudu koodilla** (`RequestLoginCode`, `LoginWithCode`; sääntö 27, käyttäjän luonti, konfiguraation pääkäyttäjät) muistitallennuksella ja tallentavalla lähettäjällä. Valmis kun kriteerit 1–14 menevät läpi use case -testinä (kriteeri 6 syynä).
4. **Application: aseta näyttönimi, hyväksy ohjeet ja vahvista sähköposti uudelleen** (`SetDisplayName`, `AcceptGuidelines`). Varaa-use casen sääntö 22 on jo specissä 001, joten tarkista se. Valmis kun kriteerit 15–20 menevät läpi use case -testinä.
5. **Application: istunnot:** tunnista istunto, katso omat istunnot, kirjaudu ulos laitteelta tai kaikilta, ylläpitäjän mitätöinti (`Logout`; säännöt 15, 30). Valmis kun kriteerit 21–27 menevät läpi use case -testinä.
6. **Infrastructure:** tallennus ja sähköpostin uniikki-indeksi, `Sha256CodeHasher` (suola konfiguraatiosta), satunnainen koodi ja istuntotunniste, `SmtpEmailSender`. Valmis kun samat use case -testit menevät läpi tietokantaa vasten, kriteeri 28 menee läpi ja kriteerin 29 tietokantaosa on tarkistettu.
7. **API:** reitit `docs/rajapinta.md`:n mukaan (osio Kirjautuminen ja oma tili), sekä istunnon tunnistus pyynnöstä (`SessionAuthenticationHandler`). Valmis kun kriteerit 1–29 menevät läpi HTTP:llä ja kriteeri 29 on tarkistettu jokaisen vastauksen rungosta.
