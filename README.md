<img src="Heimevernet.Web/wwwroot/img/kriseklar.svg" alt="KriseKlar-logo" width="80" align="right" />

# KriseKlar

KriseKlar er en ASP.NET Core MVC-applikasjon som kjører i Docker. Hele appen krever innlogging. Brukere logger inn og ser beredskapsressurser og behov fra databasen. Innloggede brukere kan legge til ressurser og endre eller slette sine egne. Admin kan endre og slette alle ressurser og styre hvem som har hvilke roller.

**Gruppe:** 8 · **Emne:** IS-202

| Fullt navn | GitHub-brukernavn |
|---|---|
| Mahan Baghdadi | [MahanBig](https://github.com/MahanBig) |
| Darin Malkari Kurdnor | [Pablo101505](https://github.com/Pablo101505) |
| Lars Palucha | [Larserino1](https://github.com/Larserino1) |
| Marius Skomedal | [mariusskom](https://github.com/mariusskom) |
| Yasin Tumenci | [YasinSkole](https://github.com/YasinSkole) |

---

## Innhold

1. [Drift](#1-drift)
2. [Systemarkitektur](#2-systemarkitektur)
3. [Testing](#3-testing)
4. [Sikkerhet](#4-sikkerhet)
5. [Dokumentasjon i koden](#5-dokumentasjon-i-koden)
6. [Bruk av KI](#6-bruk-av-ki)

---

## 1. Drift

### Forutsetninger
- Docker med Docker Compose, f.eks. Docker Desktop (testet med Docker 29.6.1 og Compose v5.3.0). Docker må være startet.
- Git
- Ledig port 8080 (web-appen) og 3307 (databasen) på maskinen.
- (Bare for enhetstestene eller kjøring fra Visual Studio) .NET SDK 10 eller nyere (10.0.100+). Appen er laget for .NET 10 (LTS), men kan også bygges og kjøres med en nyere SDK/runtime, f.eks. .NET 11.

### Kjøre applikasjonen

Det trengs ikke noe oppsett. Filen `.env` med standardinnstillinger ligger i repoet, så det holder med:

```bash
git clone https://github.com/MahanBig/Semster3
cd Semster3
docker compose up --build
```

Første gang tar det noen minutter, fordi Docker laster ned MariaDB og .NET og bygger appen. Appen er klar når loggen viser `Now listening on: http://[::]:8080`. Åpne da **http://localhost:8080** og logg inn som admin:

| E-post | Passord |
|---|---|
| `admin@heimevernet.local` | `EtSterktPassord1!` |

Ved første oppstart lager appen tabellene, de åtte kategoriene, fem organisasjoner, tre eksempelressurser i Kristiansand, de tre rollene og admin-brukeren. Vil du teste som vanlig bruker, registrerer du en ny bruker på innloggingssiden (den får rollen `Privat`). Admin kan gi den rollen `Offentlig` eller `Admin` på admin-siden.

Vil du kjøre appen i bakgrunnen og få terminalen tilbake, bruk `docker compose up --build -d`.

Kommandoene er de samme på Windows, Mac og Linux.

### Navigere i appen

Alle sider unntatt innlogging og registrering krever at du er logget inn. Etter innlogging har menyen til venstre (hamburgermeny på mobil) disse valgene:

| Menyvalg | Hva du gjør der |
|---|---|
| **Kart** (forsiden) | Ser alle ressurser på kartet og listen «Nærmest deg». +-knappen slår på «Legg til»-modus, og et klikk i kartet registrerer en ny ressurs på det stedet |
| **Ressurser** | Søker og filtrerer (kategori, avstand, sted, tilgjengelig nå), bytter mellom rutenett og kart, åpner en ressurs og legger til, endrer eller sletter sine egne |
| **Behov** | Ser og melder inn behov. På detaljsiden til et behov kan du tildele en av dine ressurser til det, og statusen oppdateres automatisk |
| **Admin** (bare admin) | Gir brukere roller, sletter brukere, og endrer eller sletter alle ressurser og behov |
| **Innstillinger** (klikk på navnet ditt) | Endrer navn, e-post, telefon og passord, laster ned dataene dine og sletter kontoen |

Et typisk løp for å prøve alt: logg inn som admin → se kartet → **Ressurser** → **Ny ressurs** → lagre → endre og slett den → **Behov** → meld inn et behov og tildel en ressurs → **Admin** → gi en nyregistrert bruker rollen `Offentlig`.

Den fullstendige bruksanvisningen med skjermbilder for både admin og vanlig bruker ligger i [`docs/bruksanvisning/BRUKSANVISNING.md`](docs/bruksanvisning/BRUKSANVISNING.md).

**Begynne helt på nytt** (tom database med bare eksempeldataene):

```bash
docker compose down -v
docker compose up --build
```

I Visual Studio: sett **docker-compose** som startup-prosjekt og trykk **Docker Compose** på start-knappen. Det krever komponenten **Container development tools** (Visual Studio Installer → Modify → Individual components). Loggene til containerne finnes i Docker Desktop (klikk på containeren → Logs).

**Feilsøking med breakpoints:** Start containerne med `docker compose up -d`, sett **Heimevernet.Web** som startup-prosjekt og kjør profilen **http**. Da kjører web-appen direkte i Visual Studio på `http://localhost:5203` og bruker MariaDB-containeren via port 3307 (tilkoblingsstrengen står i `Properties/launchSettings.json`). Profilen kjører i `Development` og bruker root-passordet `heimevernet-dev`. Har du satt et annet `MARIADB_ROOT_PASSWORD` i `.env`, må du endre det i `launchSettings.json` også.

**På en server med egne innstillinger** (f.eks. en annen port): legg dem i `docker-compose.override.yml`, som Compose leser automatisk, og skriv filnavnet i `.git/info/exclude`. Da kolliderer de aldri med `git pull` eller bytte av branch.

### Stoppe og rydde opp

```bash
docker compose down          # stopper containerne
docker compose down -v       # stopper og sletter volumer (database og innloggingsnøkler)
```

### Feilsøking ved oppstart

| Problem | Løsning |
|---|---|
| `Cannot connect to the Docker daemon` / `error during connect` | Docker kjører ikke. Start Docker Desktop og vent til det står at Docker kjører |
| `port is already allocated` (8080 eller 3307) | Et annet program bruker porten. Stopp det, eller endre porten til venstre for `:` i `docker-compose.yml` (f.eks. `"8081:8080"`) og åpne den nye adressen |
| Admin-innloggingen virker ikke | Admin-brukeren lages bare første gang. Er databasen fra en eldre kjøring med et annet passord, start helt på nytt med `docker compose down -v` og `docker compose up --build` |
| Appen stopper med en melding om gammel database | Databasen er fra en eldre versjon av tabellene. Kjør `docker compose down -v` og start på nytt |

### Konfigurasjon

| Innstilling | Sted | Beskrivelse |
|---|---|---|
| `ASPNETCORE_ENVIRONMENT` | `.env`, som `docker-compose.yml` sender videre | `Production` er standard. Sett `Development` lokalt for detaljerte feilsider |
| `ConnectionStrings__heimevernetdb` | `docker-compose.yml` / `launchSettings.json` | Tilkobling til MariaDB: `Server=mariadb` inne i Docker, `localhost:3307` når web-appen kjører i Visual Studio |
| `DataProtection__KeysPath` | `docker-compose.yml` | Mappe for innloggingsnøklene (volumet `dataprotection-keys`), så brukere forblir innlogget etter omstart |
| `ADMIN_PASSWORD` | `.env` | Passord til første admin-bruker, standard `EtSterktPassord1!` |
| `ADMIN_EMAIL` | `.env` | E-post til første admin-bruker, standard `admin@heimevernet.local` |
| `Beredskap__Varsel__Tittel` og `Beredskap__Varsel__Tekst` | `.env` (`VARSEL_TITTEL`, `VARSEL_TEKST`), som `docker-compose.yml` sender videre | Krisevarsel øverst på alle sider. Vises bare når tittelen har en verdi, og i dag bare for admin. Står tomt som standard |
| `MARIADB_ROOT_PASSWORD` | `.env` | Root-passord til MariaDB, standard `heimevernet-dev` (bare lokal utvikling) |

`.env` ligger med vilje i Git, så appen kan startes rett etter `git clone`. Den har bare standardverdier for lokal kjøring og sensur, ingen ekte hemmeligheter. Skal appen kjøres på en ekte server, må passordene i `.env` byttes, og filen bør da tas ut av Git (se [Kjente begrensninger](#kjente-begrensninger)). Endrer du `ADMIN_PASSWORD` etter at admin-brukeren er laget, gjelder det nye passordet først etter `docker compose down -v`, fordi admin-brukeren bare lages når den ikke finnes.

### Innlogging, brukere og roller

Appen bruker ASP.NET Core Identity. Brukere og roller lagres i MariaDB (tabellene `AspNetUsers`, `AspNetRoles`, `AspNetUserRoles`) via egne Dapper-klasser: `DataAccess/Identity/DapperUserStore.cs` og `DapperRoleStore.cs`.

- Brukere og roller er klassene `ApplicationUser` og `ApplicationRole` (`Models/Entities/`). De arver fra Identity og har i tillegg feltene fra ER-diagrammet: navn, samtykke og opprettet på brukeren, og beskrivelse, tilgangsnivå og «krever godkjenning» på rollen.
- Det finnes tre roller (`Models/AppRoles.cs`), som lages automatisk ved oppstart. Hver bruker har én av dem:

  | Rolle | Ser ressurser | Legger til | Endrer og sletter | Admin-siden |
  |---|---|---|---|---|
  | `Privat` (privatperson) | Bare sine egne | Ja | Sine egne | Nei |
  | `Offentlig` (kommune, etat, beredskap) | Alle | Ja | Sine egne | Nei |
  | `Admin` | Alle | Ja | Alle | Ja |

- Nye brukere registrerer seg på `/Account/Register` med navn, e-post, passord, telefon (valgfritt) og samtykke, og blir `Privat`. En admin gir `Offentlig` eller `Admin` på admin-siden.
- `Offentlig` og `Admin` krever godkjenning: koblingen i `AspNetUserRoles` teller ikke før `VerifiedAt` har en verdi. Når en admin gir rollen, lagres hvem som godkjente og når. Den første admin-brukeren godkjennes av oppstarten.
- En `Privat`-bruker som prøver å åpne en annens ressurs (eller bildet til den), får 404, så det ikke avsløres at den finnes.
- Når admin endrer rollen til noen, gjelder det etter maks ett minutt uten ny innlogging (`SecurityStampValidatorOptions` i `Program.cs`).
- **Admin-siden** (`/UserAdmin`) har tre deler: brukerne med nedtrekksliste for rolle og sletting (med bekreftelse), alle ressursene og alle behovene med Endre og Slett. Admin kan ikke fjerne sin egen admin-rolle eller slette seg selv.
- **Innstillinger** (`/Settings`, eller klikk på navnet i menyen): endre navn, e-post (som også er brukernavnet) og telefon, bytte passord, se rollen sin og antall ressurser og behov, laste ned alle dataene sine som JSON (innsynsrett), og slette kontoen etter å ha skrevet passordet. Id-en hentes alltid fra innloggingen, aldri fra skjemaet, så ingen kan endre en annen bruker.
- En admin-bruker lages ved første oppstart med e-post og passord fra `.env`. Passordet må ha minst 8 tegn, stor og liten bokstav, et tall og et spesialtegn. Er det for svakt, starter appen uten admin-bruker og skriver en feilmelding i loggen.

| Side | Krever |
|---|---|
| Logg inn, Registrer deg, «Ingen tilgang», feilsiden | Ingenting |
| Alle andre sider: forside med kart, Ressurser, ressursdetaljer, Behov | Innlogging |
| Endre og slette ressurs (`/ResourceHandler/Edit/{id}`, `/ResourceHandler/Delete/{id}`) | Innlogging, og at du la inn ressursen selv, eller rollen `Admin` |
| Endre og slette behov (`/Need/Edit/{id}`, `/Need/Delete/{id}`) | Innlogging, og at du meldte inn behovet selv, eller rollen `Admin` |
| Tildele en ressurs til et behov (`/Need/Details/{id}`) | At du eier ressursen, eller rollen `Admin` |
| Innstillinger (`/Settings`) | Innlogging. Gjelder bare deg selv |
| Admin (`/UserAdmin`) | Rollen `Admin` |

Den som ikke er logget inn, sendes automatisk til innloggingssiden og kommer tilbake til siden de prøvde å åpne etter innlogging. Dette styres av en `FallbackPolicy` i `Program.cs`: alle sider krever innlogging hvis de ikke har `[AllowAnonymous]`. Da kan vi ikke glemme å beskytte en ny side.

Hvem som har lagt inn en ressurs eller et behov lagres i kolonnen `UserId` (fremmednøkkel til `AspNetUsers.Id`). Regelen for hvem som får endre og slette står på ett sted, i `Authorization/ResourcePermissions.cs`, og brukes både av controlleren (som stopper forespørselen) og av viewet (som skjuler knappene). Ressursene fra eksempeldataene har ingen eier, så bare admin kan endre dem.

### Database og tabeller

Tabellene lages av `Heimevernet.Web/DataAccess/Sql/Schema.sql`, som kjøres hver gang appen starter (`CREATE TABLE IF NOT EXISTS`). Skal en tabell endres senere, må det skrives en `ALTER TABLE` i tillegg. Tabellene følger ER-diagrammet, men med Identity sine tabeller for bruker og rolle og engelske tabellnavn.

Har du en database fra før kategori, lokasjon og behov kom inn, stopper appen ved oppstart med en melding om det. Slett den gamle databasen med `docker compose down -v` og start på nytt.

| Tabell (ER-diagrammet) | Innhold |
|---|---|
| `AspNetUsers` (Bruker) | Brukere: e-post, passord-hash, telefon, navn, samtykke, opprettet |
| `AspNetRoles` (Rolle) | Roller: navn, beskrivelse, tilgangsnivå, om rollen krever godkjenning |
| `AspNetUserRoles` (BrukerRolle) | Hvem som har hvilken rolle, og hvem som godkjente den og når |
| `Resources` (Ressurs) | Ressurser: navn, beskrivelse, antall, status, kategori, lokasjon, eier og valgfri kontaktinfo |
| `ResourceImages` | Bildet til en ressurs (høyst ett). Egen tabell, så de store bildedataene bare leses når bildet vises |
| `Needs` (Behov) | Behov: tittel, beskrivelse, antall, prioritet, status, frist, kategori, lokasjon, organisasjon, hvem som meldte det inn |
| `Allocations` (Tildeling) | Hvilke ressurser som er gitt til hvilke behov, og hvor mange |
| `Categories` (Kategori) | De åtte kategoriene (Mat, Vann, ..., Annet). Legges inn av `Schema.sql` |
| `Locations` (Lokasjon) og `PostalCodes` (Poststed) | Adressen til en ressurs eller et behov, og postnummer med poststed |
| `Organizations` (Organisasjon) | Organisasjoner et behov kan meldes inn på vegne av (nedtrekkslisten i behovsskjemaet). Fem legges inn av `Schema.sql` (Kristiansand kommune, Sivilforsvaret, Heimevernet, Røde Kors, Norsk Folkehjelp) |

### Normalisering

Databasen er laget for å følge **tredje normalform (3NF)**: hver opplysning lagres ett sted, og hver kolonne beskriver bare nøkkelen i sin egen tabell.

- **1NF:** Alle kolonner har én verdi. Det er ingen lister i én kolonne (f.eks. «roller: Admin, Privat»). Flere verdier lagres som flere rader i en egen tabell.
- **2NF:** I tabellene med sammensatt nøkkel avhenger de andre kolonnene av hele nøkkelen. I `Allocations (NeedId, ResourceId)` gjelder `Quantity` og `AllocatedAt` akkurat den tildelingen. `VerifiedBy` og `VerifiedAt` i `AspNetUserRoles (UserId, RoleId)` gjelder akkurat den rollen for den brukeren.
- **3NF:** Ingen kolonne avhenger av en annen kolonne enn nøkkelen:
  - Poststedet avhenger av postnummeret, ikke av adressen. Derfor ligger det i `PostalCodes`, og `Locations` har bare postnummeret.
  - Kategorinavnet ligger i `Categories`, og ressurser og behov har bare `CategoryId`.
  - Navn, e-post og telefon til eieren ligger bare i `AspNetUsers`. Ressurser og behov har `UserId`, så endrer brukeren e-post i innstillingene, stemmer det overalt med en gang.
  - `ContactName`, `ContactPhone` og `ContactEmail` i `Resources` er ikke en kopi av eieren. De beskriver hvem man kontakter om akkurat den ressursen (f.eks. en vaktmester), og avhenger derfor bare av ressursens nøkkel. Er de tomme, vises eierens telefon fra `AspNetUsers`.
  - Rollene og hva de betyr ligger i `AspNetRoles`, ikke på brukeren.

**Mange-til-mange-relasjoner** er laget med en koblingstabell med sammensatt primærnøkkel og to fremmednøkler. Den sammensatte nøkkelen hindrer duplikater, og `ON DELETE CASCADE` fjerner koblingene når en av sidene slettes:

| Koblingstabell | Kobler | Ekstra kolonner |
|---|---|---|
| `AspNetUserRoles` | Brukere ↔ roller | Hvem som godkjente rollen og når |
| `Allocations` | Behov ↔ ressurser | Antall og tidspunkt |

**Bevisste unntak:**
- `ResourceImages` er en 1:0..1-tabell (nøkkelen er `ResourceId`) av hensyn til ytelse, ikke normalisering. Bildene leses bare når de vises.
- `Status` og `Priority` er `ENUM` i stedet for egne oppslagstabeller. Verdiene er faste og styrer logikken i koden (`Models/StatusValues.cs`), så en egen tabell ville ikke gitt noe.
- Ressurser og behov peker til en egen rad i `Locations`, selv om to ressurser kan ligge på samme adresse. Da kan én flyttes uten at den andre flytter med.

```mermaid
erDiagram
    AspNetUsers ||--o{ AspNetUserRoles : har
    AspNetRoles ||--o{ AspNetUserRoles : gis
    AspNetUsers |o--o{ Resources : eier
    AspNetUsers |o--o{ Needs : "melder inn"
    Categories ||--o{ Resources : kategori
    Categories ||--o{ Needs : kategori
    Locations |o--o{ Resources : ligger
    Locations |o--o{ Needs : ligger
    PostalCodes |o--o{ Locations : poststed
    Resources ||--o| ResourceImages : bilde
    Needs ||--o{ Allocations : får
    Resources ||--o{ Allocations : "gis til"
    Organizations |o--o{ Needs : "på vegne av"
```

Statusene oppdateres automatisk når ressurser tildeles (`DataAccess/DapperAllocationRepository.cs`): et behov er `åpen` uten tildelinger, `under_behandling` når noe er tildelt, og `dekket` når summen av tildelt antall når antallet som trengs. En ressurs er `i_bruk` så lenge den er tildelt et behov.

---

## 2. Systemarkitektur

### Oversikt

```mermaid
flowchart LR
    B[Nettleser] -->|HTTP GET/POST 8080| C[Controller]
    C --> VM[ViewModel]
    VM --> V[View / Razor]
    V -->|HTML, CSS, JS| B
    C --> R[Repository / Identity-stores]
    R -->|Dapper + SQL| D[(MariaDB)]
    B -->|Kartfliser| K[OpenStreetMap]
```

### Lag og ansvar

| Lag | Ansvar | Filer/mapper |
|---|---|---|
| Controller | Tar imot GET/POST, validerer, sjekker innlogging/roller, velger view | `Controllers/` |
| ViewModel | Data og valideringsregler mellom controller og view | `Models/ViewModels/` |
| Entity | Én rad i en databasetabell | `Models/Entities/` |
| Data access | SQL med Dapper, repositories og Identity-stores, tabelloppsett | `DataAccess/` |
| View | Razor-sider, responsivt design med Bootstrap | `Views/` |
| Statiske filer | CSS, JavaScript, Bootstrap, jQuery, Leaflet | `wwwroot/` |

Controllerne kjenner bare grensesnittene (`IResourceRepository`, `INeedRepository` osv.). De ekte Dapper-klassene registreres i `Program.cs` med dependency injection, og testene bruker falske versjoner.

### Dataflyt

**Ressurser:** `/ResourceHandler` lister ressursene fra databasen, `/Resource/Index/{id}` viser én ressurs. Innloggede brukere legger til nye på `/ResourceHandler/Create`, og eier eller admin endrer (`Edit`) og sletter (`Delete`, med en bekreftelsesside først). Etter hver lagring sendes brukeren videre med Post/Redirect/Get og en kort bekreftelse.

**Kart, avstand og filtre:**
- Hver ressurs kan ha et punkt på kartet. Det lagres i `Locations.Latitude` og `Locations.Longitude` sammen med adressen (`DataAccess/LocationWriter.cs`).
- Punktet velges i et lite kart i skjemaet (klikk, dra markøren eller «Bruk min posisjon»). På forsiden slår +-knappen på «Legg til»-modus. Bare da setter et klikk i kartet en pinne, så ingen legger til en ressurs på feil sted ved et uhell. «Registrer ressurs her» går til «Ny ressurs» med punktet ferdig valgt (`/ResourceHandler/Create?lat=…&lng=…`). «Avbryt» eller Escape avslutter modusen.
- Forsiden viser ressursene som markører i kategorifargen og listen «Nærmest deg», sortert etter avstand. Kartene starter i Kristiansand, flyttes dit brukeren er hvis posisjonen deles, og holder seg innenfor Norge.
- `/ResourceHandler` følger designet «Ressurser nær deg»: rutenett eller kart, søk, og filtre for avstand (1–25 km), kategori (med antall), sted, «Tilgjengelige nå» og sortering.
- Avstanden regnes ut i nettleseren (`wwwroot/js/site.js`) fra posisjonen nettleseren gir. Posisjonen sendes aldri til serveren og lagres bare i fanen (`sessionStorage`). Sier brukeren nei, virker alt unntatt avstand.
- Når et punkt velges, fylles adresse, postnummer og poststed inn automatisk fra koordinatene (oppslag mot Nominatim fra OpenStreetMap i nettleseren). Det brukeren har skrevet selv, overskrives ikke. Åpnes en ressurs med punkt men uten adresse i Endre, slås adressen opp. Da blir ressursene søkbare på adresse og sted.
- En ressurs kan ha ett bilde (JPEG, PNG eller WebP, maks 5 MB). Det vises på kortene, i listen og på detaljsiden, og serveres fra `/Resource/Image/{id}` med samme tilgangsregel som ressursen.
- Appen bruker fast kultur (`UseRequestLocalization` i `Program.cs`), så koordinater alltid skrives og leses med punktum, også på en norsk Windows-maskin.

### Teknologivalg

| Teknologi | Begrunnelse |
|---|---|
| ASP.NET Core MVC (.NET 10) | Krav i oppgaven |
| Docker og Docker Compose | Likt kjøremiljø på alle maskiner, én kommando starter alt |
| Leaflet 1.9.4 + OpenStreetMap | Fra forelesning. Gratis kart uten API-nøkkel |
| Bootstrap 5 + eget designsystem (`wwwroot/css/site.css`) | Responsivt design. Farger, komponenter og sideoppsett følger designet «Beredskapskart». Navnet og logoen er KriseKlar (`wwwroot/img/kriseklar.svg`) |
| Atkinson Hyperlegible (Google Fonts) | Skrift laget for god lesbarhet, valgt i designet |
| MariaDB | Fra forelesning |
| Dapper + MySqlConnector | Vi skriver SQL-en selv og ser nøyaktig hva som sendes til databasen. Dapper gjør radene om til C#-objekter |
| ASP.NET Core Identity | Ferdig og sikker håndtering av passord-hashing, innlogging, låsing av konto og roller |

### Docker

- `Heimevernet.Web/Dockerfile`: multi-stage build. Steg 1 bruker .NET SDK-imaget til å hente pakker og publisere appen. Steg 2 kopierer bare resultatet inn i det mindre ASP.NET runtime-imaget og starter appen på port 8080 som en vanlig bruker (ikke root).
- `docker-compose.yml`: to tjenester.
  - `mariadb` (imaget `mariadb:lts`): databasen. Dataene lagres i volumet `mariadb-data`, så de overlever omstart. En healthcheck sier fra når databasen er klar. Port 3307 er åpen bare for maskinen selv (`127.0.0.1`), for kjøring fra Visual Studio.
  - `heimevernet-web`: bygges fra Dockerfile, publiseres på `http://localhost:8080`, kjører i `Production` som standard, får tilkoblingsstrengen og admin-innstillingene som miljøvariabler, og starter først når `mariadb` er klar (`depends_on: service_healthy`). Innloggingsnøklene lagres i volumet `dataprotection-keys`.
- Inne i Docker-nettverket når web-containeren databasen med vertsnavnet `mariadb`, altså navnet på tjenesten.

---

## 3. Testing

### Automatiske tester

`Heimevernet.Web.UnitTests` har tester for controllerne, Dapper-repositoriene, seederne, Identity-stores, tilgangsregelen for ressurser (`ResourcePermissionsTests`, `ResourceEditDeleteTests`), reglene for skjemafeltene (`InputValidationTests`), Content-Security-Policy (`ContentSecurityPolicyTests`) og rate limiting på innlogging (`RateLimitingTests`). Databasetestene kjører den samme SQL-en mot en midlertidig SQLite-database i minnet (`SqliteTestDatabase.cs`), så det trengs ingen MariaDB-server. GitHub Actions kjører testene og bygger Docker-imaget ved hver push og pull request til `main`.

```bash
dotnet test --project ./Heimevernet.Web.UnitTests/Heimevernet.Web.UnitTests.csproj
```

### System- og sikkerhetstest

`tests/system/system-og-sikkerhetstest.ps1` tester hele løsningen slik den kjører i Docker: nettleser → web-container → MariaDB. Skriptet later som det er fire nettlesere samtidig (utlogget, admin og to vanlige brukere, Ola og Kari) og sjekker både at funksjonene virker og at sikkerhetstiltakene i [kapittel 4](#4-sikkerhet) faktisk stopper angrep. Resultatet skrives til skjermen og til `tests/system/resultat.md`.

```powershell
docker compose up --build -d
pwsh -File tests/system/system-og-sikkerhetstest.ps1
```

Skriptet trenger PowerShell 7 (`pwsh`). Det følger med på nyere Windows, og på Mac og Linux kan det installeres (f.eks. `brew install --cask powershell` på Mac). Selve appen trenger det ikke.

Testscenarioer:

| Område | Hva testes |
|---|---|
| Systemtest | Sidene åpnes, ressurser fra databasen vises, registrering og innlogging, rollene (Privat ser bare sine egne, Offentlig ser alle, admin gir roller og sletter brukere), bilde og kategorien Annet, innstillinger (endre navn, telefon og passord, laste ned data), legge til / endre / slette ressurs (krav 3), punkt på kartet lagres og vises, «Legg til ressurs her» fyller inn punktet, filtrene finnes på ressurssiden, validering av skjema, data overlever omstart av containeren |
| Tilgangskontroll | Privat får 404 på andres ressurser og bilder, utlogget sendes til innlogging fra alle sider (også forsiden og ressurslisten), mens innloggingssiden, CSS og logo er åpne, vanlig bruker får «Ingen tilgang» på admin-sider, Kari får ikke endre eller slette Olas ressurs, verken via knappene eller ved å sende POST direkte |
| CSRF | POST uten anti-forgery-token gir 400 Bad Request, også for å endre rolle og profil |
| Filopplasting | En tekstfil som later som den er PNG, blir avvist |
| XSS | `<script>` i en beskrivelse vises som tekst og kjøres ikke |
| SQL-injeksjon | `'); DROP TABLE Resources; --` lagres som vanlig tekst, tabellen finnes fortsatt |
| Åpen redirect | `ReturnUrl=https://evil.example.com` ved innlogging blir ignorert |
| Passord og konto | Svakt passord avvises, samme e-post kan ikke brukes to ganger, samme feilmelding for ukjent e-post og feil passord, kontoen låses etter 5 feil passord |
| Inputregler | Ugyldig e-post og telefon i kontaktinfoen til en ressurs avvises, og navn med tall avvises |
| Headere og cookie | Sikkerhets-headerne er med på alle svar, og innloggings-cookien er `HttpOnly` |

**Resultat:** se [Testresultater](#testresultater) under.

### Brukervennlighetstest

Planen og resultatskjemaet ligger i [`docs/brukervennlighetstest.md`](docs/brukervennlighetstest.md).

- **Mål:** Finne ut om personer uten opplæring klarer de viktigste oppgavene, hvor lang tid de bruker, og hva som er vanskelig.
- **Metode:** 3–5 testpersoner som ikke har laget appen, på PC og mobil. Én leder testen og leser opp oppgavene, én tar tiden og skriver notater. Testpersonen tenker høyt og får ikke hjelp.
- **Oppgaver:** Åtte oppgaver som dekker hele appen: registrere seg, finne en ressurs på kartet, lese detaljene, legge inn en ressurs med punkt på kartet, endre den, melde inn et behov, slette ressursen og logge ut.
- **Måling:** Om oppgaven ble løst uten hjelp (✅ / ⚠️ / ❌), tid per oppgave, og SUS-poeng (System Usability Scale, 0–100, der over 68 er over gjennomsnittet) fra spørreskjemaet etterpå.

**Resultat:** [fylles inn av gruppen: antall testpersoner, gjennomsnittlig SUS-poeng, hvilke oppgaver som gikk greit, hva som var vanskelig og hva vi endret.]

### Manuelle tester

| # | Test | Forventet resultat | Resultat |
| --- | --- | --- | --- |
| 1 | Kjør `docker compose up --build` og sjekk Docker Desktop | Containerne heimevernet-web og mariadb kjører | Bestått |
| 2 | Logg inn og åpne Ressurser | En liste med ressurser fra databasen vises | Bestått |
| 3 | Klikk på en ressurs | Detaljsiden for ressursen vises | Bestått |
| 4 | Åpne en hvilken som helst side uten å være logget inn | Sendes til innloggingssiden. Etter innlogging kommer man tilbake til siden | Bestått |
| 5 | Registrer en ny bruker | Logges inn automatisk med rollen Privat | Bestått |
| 6 | Logg inn som Privat-bruker og åpne /UserAdmin | Siden «Ingen tilgang» vises | Bestått |
| 7 | Logg inn som admin, åpne Admin → Brukere og roller og gi en bruker Admin-rollen | Rollen vises i tabellen og lagres i AspNetUserRoles | Bestått |
| 8 | Som innlogget bruker: Ressurser → Ny ressurs, fyll ut og lagre | Detaljsiden viser den nye ressursen med «Ressursen ble lagret» og «Lagt inn av …» | Bestått |
| 9 | Start web-containeren på nytt (`docker compose restart heimevernet-web`) | Ressurser og brukere er der fortsatt, og man er fortsatt logget inn | Bestått |
| 10 | Åpne din egen ressurs, trykk Endre, bytt beskrivelse og lagre | Detaljsiden viser den nye beskrivelsen og «Endringene ble lagret» | Bestått |
| 11 | Trykk Slett på din egen ressurs, bekreft | Sendes til listen med «Ressursen … ble slettet», ressursen er borte | Bestått |
| 12 | Logg inn som en annen bruker og åpne ressursen fra test 10 | Knappene Endre og Slett vises ikke. `/ResourceHandler/Edit/{id}` gir «Ingen tilgang» | Bestått |
| 13 | Bruk appen på mobil (eller smal nettleser) | Menyen, kartet og skjemaene tilpasser seg skjermen | Bestått |

### Testresultater

Enhetstestene og system- og sikkerhetstesten er sist kjørt 30. november 2026, mot en helt ny kopi av repoet med tom database og `.env` slik den ligger i Git, i `Production`-modus (`docker compose up --build -d`). De manuelle testene er fra 5. november.

| Test | Antall | Bestått |
|---|---|---|
| Enhetstester (`dotnet test`) | 138 | 138 ✅ |
| Systemtest (`tests/system/system-og-sikkerhetstest.ps1`) | 52 | 52 ✅ |
| Sikkerhetstest (samme skript) | 35 | 35 ✅ |
| Manuelle tester (tabellen over) | 13 | 13 ✅ |
| Brukervennlighetstest ([`docs/brukervennlighetstest.md`](docs/brukervennlighetstest.md)) | [fylles inn] | [fylles inn] |

Hele listen med hver enkelt sjekk står i [`tests/system/resultat.md`](tests/system/resultat.md).

**Funn underveis:** Første kjøring (3. november) ga 54 av 55. Sjekken for låsing av konto feilet, men databasen viste at kontoen faktisk ble låst (`LockoutEnd` var satt). Feilen var i testen: Razor HTML-koder «å» i feilmeldingen som `&#xE5;`, så teksten «låst» ble ikke funnet. Testen ble rettet til å se etter «Kontoen er midlertidig».

**Funn 14. november:**
- Etter de nye inputreglene feilet 3 sjekker. Appen avviste det den skulle, men testen så etter den gamle feilmeldingen for e-post («Ugyldig e-postadresse») og brukte et navn med tall («Per Endret 48213»), som navneregelen avviser med vilje. Testen ble oppdatert, og fikk 2 nye sjekker for inputreglene.
- Med rate limiting på 20 forsøk per minutt feilet sjekken «Admin sletter en bruker» med 429: testen gjør selv 21 innloggings- og registreringsforsøk på under ett minutt. Grensen ble satt til 30.

---

## 4. Sikkerhet

Tiltakene under er testet automatisk i `tests/system/system-og-sikkerhetstest.ps1` og i enhetstestene (se [kapittel 3](#3-testing)).

| Trussel | Tiltak | Hvor i koden |
|---|---|---|
| Passord på avveie | Passord lagres aldri i klartekst. Identity lagrer en saltet hash (PBKDF2). Krav: minst 8 tegn, stor og liten bokstav, tall og spesialtegn | `Program.cs` (`AddIdentity`), `DataAccess/Identity/DapperUserStore.cs` |
| Gjetting av passord (brute force) | Kontoen låses i 5 minutter etter 5 feil passord | `Program.cs` (`Lockout`), `Controllers/AccountController.cs` (`lockoutOnFailure: true`) |
| Automatiske angrep og masseregistrering | Rate limiting: maks 30 innloggings- og registreringsforsøk per IP-adresse per minutt, ellers `429 Too Many Requests`. Låsingen beskytter én konto, rate limiting hele appen (f.eks. ett passord prøvd mot mange kontoer) | `Security/RateLimits.cs`, `Program.cs` (`AddRateLimiter`, `UseRateLimiter`), `Controllers/AccountController.cs` (`[EnableRateLimiting]`) |
| Finne ut hvilke e-poster som finnes | Samme feilmelding for ukjent e-post og feil passord | `Controllers/AccountController.cs` |
| Uautorisert tilgang | Alle sider krever innlogging (`FallbackPolicy`), bortsett fra de som er merket `[AllowAnonymous]` (logg inn, registrer, feilside). `[Authorize]` på sider som krever innlogging og `[Authorize(Roles = Admin)]` på admin-sider. For endring og sletting sjekker controlleren i tillegg at brukeren eier ressursen eller er admin, både på GET og POST, så det hjelper ikke å skrive adressen selv eller sende en POST direkte | `Program.cs`, `Controllers/ResourceHandlerController.cs`, `Authorization/ResourcePermissions.cs`, `Controllers/UserAdminController.cs` |
| Overposting (sende med felt man ikke skal kunne endre) | Eier, status på behov og `CanModify` har `[BindNever]`, så de kan ikke sendes inn fra et skjema. Eieren (`UserId`) settes alltid fra innlogget bruker på serveren, og `UPDATE`-setningene endrer aldri `UserId`. Kategori og organisasjon fra skjemaet slås opp i databasen før lagring | `Models/ViewModels/Resource/ResourceViewModel.cs`, `DataAccess/DapperResourceRepository.cs` |
| SQL-injeksjon | All SQL bruker parametere (`@Name`) via Dapper. Brukerens tekst settes aldri rett inn i SQL-strengen | `DataAccess/` |
| Cross-site scripting (XSS) | Razor HTML-koder alt som skrives ut (`@Model.Name`), og `site.js` bruker `textContent` for tekst fra brukere. Skulle et script likevel komme inn, stopper Content-Security-Policy det: bare våre egne filer og inline-scripts med riktig nonce (ny for hver forespørsel) får kjøre | `Views/`, `wwwroot/js/site.js`, `Security/ContentSecurityPolicy.cs` |
| Cross-site request forgery (CSRF) | Alle skjema har en anti-forgery-token, og alle POST-actions har `[ValidateAntiForgeryToken]` | `Controllers/` |
| Åpen redirect | `ReturnUrl` etter innlogging brukes bare hvis den peker til vår egen side (`Url.IsLocalUrl`) | `Controllers/AccountController.cs` |
| Stjålet innloggings-cookie | Cookien er `HttpOnly` (JavaScript kan ikke lese den) og krypteres med Data Protection. Nøklene lagres i et eget volum. Over https får både innloggings- og anti-forgery-cookien `secure`-flagget | `Program.cs`, `docker-compose.yml` |
| Clickjacking og andre nettleserangrep | Sikkerhets-headere på alle svar: `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy` (posisjon bare for egen side, kamera og mikrofon av) og `Content-Security-Policy` (med `frame-ancestors 'none'`). Headeren `Server: Kestrel` er fjernet | `Program.cs`, `Security/ContentSecurityPolicy.cs` |
| Falske proxy-headere | Bak en tunnel leser appen `X-Forwarded-For`/`X-Forwarded-Proto` (`UseForwardedHeaders`, først i kjeden), men stoler bare på dem fra maskinen selv (127.0.0.1 og Docker-nettverket 172.16.0.0/12) | `Program.cs` |
| Åpen databaseport | MariaDB-porten er bundet til `127.0.0.1:3307`, så bare maskinen selv når databasen | `docker-compose.yml` |
| Farlige filer som «bilder» | Opplastede bilder sjekkes på serveren ut fra de første bytene i filen (JPEG, PNG, WebP), ikke filnavnet eller typen nettleseren oppgir. Maks 5 MB, og forespørsler over grensen avvises før de leses inn (`RequestSizeLimit`). Bildet serveres med typen serveren fant og `nosniff` | `Models/ImageUpload.cs`, `Controllers/ResourceHandlerController.cs` |
| Ugyldige data | Felles regler i `Models/InputRules.cs`: telefon (8–15 siffer), e-post, navn og poststed uten tall, navn maks 50 tegn, 4-sifret postnummer, antall 1–100 000, frist ikke i fortiden for nye behov. Brukes med `[RegularExpression]`, `[StringLength]` og `[Range]`, og sjekkes både i nettleseren og på serveren (`ModelState.IsValid`) | `Models/InputRules.cs`, `Models/ViewModels/` |
| Hemmeligheter i koden | Admin-passordet og root-passordet til databasen står ikke i koden, men i `.env`. Filen ligger med vilje i Git med standardverdier, så sensor kan starte appen uten oppsett (se [Kjente begrensninger](#kjente-begrensninger)) | `.env`, `docker-compose.yml` |
| Container blir tatt over | Web-containeren kjører som en vanlig bruker, ikke root (`USER $APP_UID`). Runtime-imaget har ikke SDK-en | `Heimevernet.Web/Dockerfile` |
| Feilmeldinger som avslører kode | `Production` er standard i Docker, og da vises en generell feilside (`UseExceptionHandler`), ikke stack trace. `Development` må slås på bevisst i `.env` | `Program.cs`, `docker-compose.yml` |

### Kjente begrensninger

- Appen selv har ikke sertifikat. For HTTPS må den ligge bak en tunnel eller proxy (f.eks. Cloudflare Tunnel eller nginx) som kjører på samme maskin. Brukes den direkte over http (f.eks. `http://10.0.0.81:8081`), går passord og cookie ukryptert.
- `.env` med admin-passordet og root-passordet til databasen ligger i Git, så alle som ser repoet kjenner standardpassordene. Det er gjort med vilje for at appen skal være enkel å starte for sensur. På en ekte server må passordene byttes til sterke verdier, og `.env` bør legges i `.gitignore` igjen.
- Appen logger inn i databasen som `root`. Bedre: en egen databasebruker med bare de rettighetene appen trenger.
- Content-Security-Policy tillater fortsatt inline-stiler (`style="..."`) fordi viewene bruker dem til kategorifargene. Scripts er derimot låst med nonce.
- Telleren for rate limiting ligger i minnet. Den nullstilles ved omstart, og kjøres flere kopier av appen, teller hver for seg.
- Skriften lastes fra Google Fonts og kartflisene fra openstreetmap.org, så besøkendes IP-adresse sendes dit.
- Det er ingen e-postbekreftelse ved registrering, så hvem som helst kan lage en bruker og legge inn ressurser.
- En slettet eller ukjent ressurs gir HTTP 404 med en tom side (ingen egen «Siden finnes ikke»-side).
- Finnes et postnummer fra før, brukes poststedet som står i databasen, selv om brukeren skrev noe annet (f.eks. «Kristiansand» i stedet for «Kristiansand S»).
- Systemtesten lager 3 testbrukere og 2 testressurser hver gang den kjøres. Kjør den bare mot en lokal database.

---

## 5. Dokumentasjon i koden

- Koden er kommentert på norsk der det skjer noe som ikke er åpenbart: hvorfor vi bruker parametere i SQL (SQL injection), anti-forgery-tokens (CSRF), optimistisk låsing med `ConcurrencyStamp` og hvorfor innloggingsnøklene lagres i et volum.
- `Schema.sql` beskriver hver tabell og de viktigste kolonnene.
- `Program.cs` forklarer rekkefølgen på oppstart (tabeller → eksempeldata → roller og admin) og på middleware: `UseForwardedHeaders` først (så alt etterpå ser ekte https og IP), `UseRateLimiter` etter `UseRouting` (må vite hvilken action), og `UseAuthentication` før `UseAuthorization`.
- `Models/InputRules.cs`, `Security/ContentSecurityPolicy.cs` og `Security/RateLimits.cs` forklarer hver regel og hvorfor den finnes.
- `docs/review-report.md` er en gjennomgang av koden med kjente svakheter, og hvilke som er fikset.
- `docker-compose.yml` og `Dockerfile` forklarer hvert steg.

---

## 6. Bruk av KI

### Verktøy

| Verktøy | Hvem brukte det | Hva vi brukte det til |
|---|---|---|
| Claude (claude.ai og Claude Code-appen, med tilgang til prosjektmappen) | Mahan | Forklaring av prosjektet, Identity og roller, overgang fra EF til Dapper, Docker Compose, feilsøking, frontend fra designet, krav 3, sikkerhetstester, gjennomgang av koden, sikkerhetstiltak og klargjøring for publisering |
| Claude Design | Mahan | Designet «Beredskapskart» (farger, skrift, sideoppsett) |
| *TODO: andre verktøy (ChatGPT, Copilot …)* | *TODO* | *TODO* |

### Bruk i hver fase

| Fase | Hva KI gjorde | Hva vi gjorde selv |
|---|---|---|
| Idé og planlegging | Gikk gjennom kravene i oppgaven og laget en liste over hva som manglet (krav 3, 8, 9 og 12) | Valgte hva vi skulle prioritere |
| Design | Claude Design laget designet «Beredskapskart». Claude gjorde det om til Razor-sider og CSS | Valgte design og sjekket det på PC og mobil |
| Koding | Skrev overgangen fra Entity Framework til Dapper (repositoriene, Identity-stores og `Schema.sql`), Docker Compose-oppsettet, lagring av kartposisjoner, og legge til / endre / slette ressurser med eierskap. Senere: .NET 10 LTS med roll-forward, kart og admin-side som virker på alle skjermstørrelser, felles inputregler (`InputRules.cs`), Content-Security-Policy med nonce, rate limiting og oppsett for publisering bak en tunnel | Kjørte koden, gikk gjennom den og forklarte den med egne ord før den ble lagt inn |
| Testing | Skrev enhetstester og system- og sikkerhetstesten, og malen for brukervennlighetstesten | Kjørte testene og gjennomførte brukervennlighetstesten |
| Feilsøking | Fant årsaken til feil, f.eks. at containeren krasjet med kode 139 (for svakt admin-passord), at Visual Studio og terminalen brukte hver sin database (ulikt prosjektnavn i Compose) og at kartet ble smalt (Leaflet måtte få beskjed om ny størrelse). Senere: at `Permissions-Policy: geolocation=()` blokkerte «Bruk min posisjon» for vår egen side, og at kartet ikke fylte skjermen (`calc(100vh - 48px)`) | Beskrev problemet og testet løsningen |
| Dokumentasjon | Hjalp med struktur og innhold i README | Skrev om og fylte inn det som gjelder gruppen |

### Eksempler på prompts

| Prompt (forkortet) | Formål | Resultat |
|---|---|---|
| «Kan du hjelpe meg med å forklare meg alt i denne mappen og teknologier og hvordan ting er satt sammen» | Forstå prosjektet | Gjennomgang av lagene (controller, viewmodel, repository, database) og Docker |
| «Kan du med identity framework legge til login, brukere og roller og lagre dette i mariadb» | Innlogging og roller | Identity med rollene Admin og Bruker, lagret i MariaDB |
| «Kan vi bytte til dapper istedenfor EF» | Skrive SQL-en selv | Repositorier og Identity-stores med Dapper og `Schema.sql` |
| «Container exited unexpectedly with exit code 139» | Feilsøking | Fant at admin-passordet manglet spesialtegn. Appen logger nå en feilmelding i stedet for å krasje |
| «Is it possible to fully switch to a docker compose instead of aspire?» | Enklere drift | Aspire byttet ut med `docker-compose.yml` |
| «Kan du sjekke gjennom disse kravene» (lenke til oppgaven) | Se hva som manglet | Liste over krav som var oppfylt, delvis oppfylt og manglet |

### Refleksjon
- Hva fungerte godt med KI: Når vi satt fast med problemer var det et bra verktøy for å forstå problemet og å hjelpe oss med problemet
- Hva fungerte dårlig eller måtte rettes: Når et problem oppsto så var vi litt kjappe til å bare få hjelp av Claude. Testene som KI skrev fant også feil i testene selv (f.eks. at Razor gjør «å» om til `&#xE5;`), så resultatet måtte alltid sjekkes
- Hvordan vi kontrollerte at KI-generert kode var riktig: Vi kjørte enhetstestene og system- og sikkerhetstesten, testet manuelt i nettleseren og gikk gjennom koden
- Hva vi ville gjort annerledes: Vi ble generelt ganske fornøyd med vår prossess med oppgaven
- *TODO (gruppen): Hva lærte vi selv, og hva ville vi ikke klart uten KI?*
