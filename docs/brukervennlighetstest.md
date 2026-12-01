# Brukervennlighetstest – KriseKlar

Plan og resultatskjema for brukervennlighetstesten. Resultatene fylles inn av gruppen etter at testen er gjennomført. Felt merket **[fylles inn]** er ikke utfylt ennå.

## Mål

Finne ut om personer uten opplæring klarer de viktigste oppgavene i KriseKlar, hvor lang tid de bruker, og hva de synes er vanskelig. Funnene brukes til å forbedre appen.

Vi måler tre ting:

| Mål | Hvordan vi måler det |
|---|---|
| **Effektivitet** (klarer de det?) | Andel oppgaver løst uten hjelp (✅ / ⚠️ / ❌ per oppgave) |
| **Tidsbruk** | Sekunder per oppgave, målt med stoppeklokke fra oppgaven er lest opp til den er løst |
| **Tilfredshet** | SUS-poeng (System Usability Scale, 0–100) fra spørreskjemaet etter testen |

## Metode

1. **Testpersoner:** 3–5 personer som ikke har vært med på å lage løsningen. Prøv å få med noen som ikke er vant med data, og noen som bruker mobil.
2. **Utstyr:** Appen kjører med `docker compose up --build` på http://localhost:8080 (se README). Test både på PC og mobil hvis dere kan.
3. **Forberedelse:** Logg inn som admin og sjekk at eksempelressursene vises. Testpersonen starter på innloggingssiden, ikke innlogget.
4. **Roller:** Én leder testen og leser opp oppgavene, én skriver notater og tar tiden. Ikke hjelp testpersonen. Be dem tenke høyt («si hva du ser etter og hva du tror skjer»).
5. **Tid:** Ca. 15 minutter per person.
6. **Etterpå:** Testpersonen fyller ut spørreskjemaet (SUS) under. Spør til slutt: «Hva var vanskeligst?» og «Hva ville du forandret?»

Si dette før dere starter: *«Det er løsningen vi tester, ikke deg. Du kan ikke gjøre noe feil.»*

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

## Resultater per oppgave

Skriv ✅ (klarte det uten hjelp), ⚠️ (klarte det med nøling eller omveier) eller ❌ (ga opp eller trengte hjelp), og tiden i sekunder.

| Oppgave | Person 1 | Person 2 | Person 3 | Person 4 | Person 5 |
|---|---|---|---|---|---|
| Bakgrunn (alder, PC/mobil, datavant?) | [fylles inn] | [fylles inn] | [fylles inn] | | |
| 1 Lag bruker | [fylles inn] | [fylles inn] | [fylles inn] | | |
| 2 Finn drikkevann | [fylles inn] | [fylles inn] | [fylles inn] | | |
| 3 Finn adresse | [fylles inn] | [fylles inn] | [fylles inn] | | |
| 4 Legg inn ressurs | [fylles inn] | [fylles inn] | [fylles inn] | | |
| 5 Endre ressurs | [fylles inn] | [fylles inn] | [fylles inn] | | |
| 6 Meld inn behov | [fylles inn] | [fylles inn] | [fylles inn] | | |
| 7 Slett ressurs | [fylles inn] | [fylles inn] | [fylles inn] | | |
| 8 Logg ut | [fylles inn] | [fylles inn] | [fylles inn] | | |

## Spørreskjema (System Usability Scale, SUS)

Testpersonen krysser av 1 (helt uenig) til 5 (helt enig).

| # | Påstand | P1 | P2 | P3 | P4 | P5 |
|---|---|---|---|---|---|---|
| 1 | Jeg tror jeg vil bruke denne løsningen ofte. | | | | | |
| 2 | Løsningen var unødvendig komplisert. | | | | | |
| 3 | Løsningen var lett å bruke. | | | | | |
| 4 | Jeg tror jeg ville trengt hjelp fra en tekniker for å bruke løsningen. | | | | | |
| 5 | De ulike funksjonene hang godt sammen. | | | | | |
| 6 | Det var for mye som ikke stemte overens i løsningen. | | | | | |
| 7 | Jeg tror de fleste vil lære seg løsningen veldig raskt. | | | | | |
| 8 | Løsningen var tungvint å bruke. | | | | | |
| 9 | Jeg følte meg trygg da jeg brukte løsningen. | | | | | |
| 10 | Jeg måtte lære mye før jeg kom i gang. | | | | | |
| | **SUS-poeng (0–100)** | [fylles inn] | [fylles inn] | [fylles inn] | | |

**Slik regner dere SUS-poeng:** For oddetallspåstandene (1, 3, 5, 7, 9): svar − 1. For partallspåstandene (2, 4, 6, 8, 10): 5 − svar. Legg sammen de ti tallene og gang med 2,5. Over 68 regnes som over gjennomsnittet.

## Funn og tiltak

| Funn (hva skjedde?) | Hvor mange fikk problemet? | Alvorlighet (lav/middels/høy) | Tiltak vi gjorde |
|---|---|---|---|
| [fylles inn] | | | |

## Oppsummering

[fylles inn: 3–5 setninger om gjennomsnittlig SUS-poeng, hvilke oppgaver som gikk greit, hva som var vanskelig, og hva dere endret etter testen.]
