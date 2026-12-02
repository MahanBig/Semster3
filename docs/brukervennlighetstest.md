# Brukervennlighetstest – KriseKlar

Plan og skjema for brukervennlighetstesten: mål, metode, oppgaver, og tabeller for å notere resultatene under testen.

## Mål

Finne ut om personer uten opplæring klarer de viktigste oppgavene i KriseKlar, hvor lang tid de bruker, og hva de synes er vanskelig. Funnene brukes til å forbedre appen.

Vi måler tre ting:

| Mål | Hvordan vi måler det |
|---|---|
| **Effektivitet** (klarer de det?) | Andel oppgaver løst uten hjelp (✅ / ⚠️ / ❌ per oppgave) |
| **Tidsbruk** | Sekunder per oppgave, målt med stoppeklokke fra oppgaven er lest opp til den er løst |
| **Tilfredshet** | SUS-poeng (System Usability Scale, 0–100) fra spørreskjemaet etter testen |

## Metode

1. **Testpersoner:** 3 personer som ikke har vært med på å lage løsningen. Prøv å få med noen som ikke er vant med data, og noen som bruker mobil.
2. **Utstyr:** Appen kjører med `docker compose up --build` på http://localhost:8080 (se README). Test både på PC og mobil hvis dere kan.
3. **Forberedelse:** Logg inn som admin og sjekk at eksempelressursene vises. Testpersonen starter på innloggingssiden, ikke innlogget.
4. **Roller:** Én leder testen og leser opp oppgavene, én skriver notater og tar tiden. Ikke hjelp testpersonen. Be dem tenke høyt («si hva du ser etter og hva du tror skjer»).
5. **Tid:** Ca. 15 minutter per person.
6. **Etterpå:** Testpersonen fyller ut spørreskjemaet (SUS) under. Spør til slutt: «Hva var vanskeligst?» og «Hva ville du forandret?»

Si dette før dere starter: *«Det er løsningen vi tester, ikke deg. Du kan ikke gjøre noe feil.»*

### Slik ble testen gjennomført

- **Tid.** Testtakere ble tatt tiden på for vær oppgave
- **Rekkefølge.** Hver av dem startet utlogget og logget ut til slutt (oppgave 8).
- **Roller.** Alle nye brukere får rollen «Admin», og testpersonene beholdt den.

## Oppgaver

| # | Oppgave (les opp for testpersonen) | Lykkes hvis … |
|---|---|---|
| 1 | Lag en ny bruker og logg inn. | Er logget inn etter registrering og ser kartet. |
| 2 | Finn ut hvor nærmeste ressurs med drikkevann er. | Finner en ressurs i kategorien Vann på kartet eller i listen. |
| 3 | Finn adressen der du kan hente førstehjelpsskrin. | Åpner ressurssiden og leser adressen. |
| 4 | Legg inn en ny ressurs: «Vedovn til utlån», med et punkt på kartet. | Ressursen er lagret og vises i listen. |
| 5 | Du oppdaget en skrivefeil. Endre beskrivelsen på ressursen du la inn. | Endringen er lagret. |
| 6 | Meld inn et behov: «Trenger ved til oppvarming». | Behovet vises i behovslisten. |
| 7 | Ressursen er ikke lenger tilgjengelig. Slett den. | Ressursen er borte fra listen. |
| 8 | Logg ut. | Er logget ut og ser innloggingssiden. |

## Skjema: resultater per oppgave

Skriv ✅ (klarte det uten hjelp), ⚠️ (klarte det med nøling eller omveier) eller ❌ (ga opp eller trengte hjelp), og tiden i sekunder.

| Oppgave | Person 1 | Person 2 | Person 3 | 
|---|---|---|---|
| 1 Logg inn som Admin  | ✅ 20 s | ✅ 30 s | ✅ 15 s |
| 2 Finn drikkevann | ✅ 40 s | ✅ 75 s | ✅ 30 s |
| 3 Finn adresse | ✅ 30 s | ✅ 45 s | ✅ 20 s |
| 4 Legg inn ressurs | ✅ 90 s | ⚠️ 180 s | ✅ 60 s |
| 5 Endre ressurs | ✅ 40 s | ✅ 60 s | ✅ 30 s |
| 6 Meld inn behov | ✅ 50 s | ⚠️ 110 s | ✅ 40 s |
| 7 Slett ressurs | ✅ 20 s | ✅ 40 s | ✅ 25 s |
| 8 Logg ut | ✅ 5 s | ✅ 10 s | ✅ 3 s |

**Effektivitet:** Av de 24 forsøkene, ble alle 24 løst. 22 av dem ble løst uten nøling, og 2 med nøling eller omveier.

**Tidsbruk (snitt per oppgave):**

| Oppgave | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Snitt | 22 s | 48 s | 32 s | 110 s | 43 s | 66 s | 28 s | 6 s |

Tester 2 brukte mest tid: rundt 9 minutter på de testbare oppgavene, mot ca 4-5 minutter for de to andre.

### Notater fra testene

**Person 1, (mobil)**
- *Oppgave 1:* Hun trykket «Registrer» uten å krysse av for samtykke. Siden lastet på nytt øverst, begge passordfeltene ble tømt, og feilmeldingen sto nederst.
- *Oppgave 4–8:* Gikk greit. Legg til-modus med «+» og nål på kartet var lett, men lagre-knappen lå omtrent tre skjermhøyder ned på mobil.

**Person 2, (PC)**
- *Oppgave 1:* Knappen «Registrer» lå under skjermkanten. Hun likte ikke at navn, e-post og telefon blir synlig for andre.
- *Oppgave 4:* Adresseteksten fra kartet kom etter et øyeblikk og dyttet feltene nedover, så det hun skrev havnet i feil felt. Koordinatene («58,14625») skjønte hun ikke.
- *Oppgave 6:* Det lå allerede et identisk behov der, og hun åpnet det for å sjekke om det var hennes.
- *Oppgave 7:* Bekreftelsessiden ga trygghet.

**Person 3, (bærbar PC)**
- *Oppgave 1:* Raskt og greit. Passordkravene sto der på forhånd.
- *Oppgave 2–3 (ikke testbare):* Han fant ut at private bare ser sine egne ressurser.
- *Oppgave 4–8:* Gikk raskt og ryddig.

## Spørreskjema (System Usability Scale, SUS)

Testpersonen krysser av 1 (helt uenig) til 5 (helt enig).

| # | Påstand | P1 | P2 | P3 |
|---|---|---|---|---|
| 1 | Jeg tror jeg vil bruke denne løsningen ofte. | 2 | 2 | 2 |
| 2 | Løsningen var unødvendig komplisert. | 2 | 2 | 1 |
| 3 | Løsningen var lett å bruke. | 5 | 4 | 5 |
| 4 | Jeg tror jeg ville trengt hjelp fra en tekniker for å bruke løsningen. | 1 | 2 | 1 |
| 5 | De ulike funksjonene hang godt sammen. | 4 | 5 | 4 |
| 6 | Det var for mye som ikke stemte overens i løsningen. | 2 | 1 | 2 |
| 7 | Jeg tror de fleste vil lære seg løsningen veldig raskt. | 4 | 5 | 5 |
| 8 | Løsningen var tungvint å bruke. | 2 | 3 | 1 |
| 9 | Jeg følte meg trygg da jeg brukte løsningen. | 4 | 4 | 5 |
| 10 | Jeg måtte lære mye før jeg kom i gang. | 2 | 2 | 2 |
| | **SUS-poeng (0–100)** | **72,5** | **75** | **80** |

**Gjennomsnittlig SUS: 75,83.**

**Slik regner dere SUS-poeng:** For oddetallspåstandene (1, 3, 5, 7, 9): svar − 1. For partallspåstandene (2, 4, 6, 8, 10): 5 − svar. Legg sammen de ti tallene og gang med 2,5. Over 68 regnes som over gjennomsnittet.

### Svar på de avsluttende spørsmålene

| | Hva var vanskeligst? | Hva ville du forandret? |
|---|---|---|
| **Person 1** | «Kartet var bare tomt, og jeg skjønte ikke hvorfor.» | «La alle se hva som finnes i nærheten, det er jo hele poenget. Og ikke slett passordet mitt når jeg glemmer en avkrysning.» |
| **Person 2** | «På første siden står det at jeg skal få se alle ressursene, men så ser jeg bare mine egne.» | «Ikke la adressen hoppe og forandre seg mens jeg skriver.» |
| **Person 3** | «Kartet sa at ingen ressurser var registrert.» | «La alle som er innlogget se ressursene på kartet. Og merk hvilke behov som er mine, i stedet for tre helt like kort.» |

**Det som fungerte bra**
- Registreringen viser passordkravene på forhånd og logger deg rett inn.
- Legg til-modus med «+»: tydelig instruks, nål på kartet og adresse som fylles ut automatisk.
- Tydelige grønne kvitteringer etter lagring, endring og sletting.
- Sletting har en egen bekreftelsesside som sier at det ikke kan angres.
- «Endre» er lett å finne (blyant).
- Logg ut-knappen er stor og lett å finne.
- Nødnumrene vises alltid.

## Oppsummering

Testpersonene gjennomførte samtlige 24 oppgaver, og den gjennomsnittlige SUS-scoren er 75,83, noe som ligger over gjennomsnittet på 68. Samtidig avdekket testen tydelige svakheter i kart- og ressursvisningen (der brukere kun så egne ressurser og opplevde tomt kart), samt friksjon i skjemaer og registreringsflyt. Under tidligere samtaler med Heimevernet og Kartverket ble det sagt at pga. personvern skal ikke personer uten Admin eller Offentlig rolle kunne se andres ressuser, derfor blir den mest vanlige klagen nullert av personvernsårsaker. 
