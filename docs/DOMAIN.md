# Dominio e regole di calcolo

Questo è il documento di riferimento per ogni numero mostrato dall'app. Se un calcolo nel codice
non corrisponde a una regola qui, il bug è nel codice — oppure la regola va aggiornata qui per prima.

I valori tra `{graffe}` sono **parametri del profilo utente** (vedi sotto): mai scritti nel codice.

## Glossario

| Termine | Significato |
|---|---|
| **Timbratura** | Evento con data, ora e tipo: `IN`, `OUT`, `PAUSA_IN`, `PAUSA_OUT` |
| **Turno** | Modello di orario con inizio, fine, pausa prevista e ore teoriche |
| **Ore teoriche** | Minuti che si dovrebbero lavorare in un giorno secondo il turno assegnato |
| **Ore lavorate** | Minuti effettivi calcolati dalle timbrature, al netto delle pause |
| **Assenza** | Ferie, ROL, ex festività, malattia, permesso, ecc. — retribuita o no |
| **ROL** | Riduzione Orario di Lavoro: permessi retribuiti che maturano nel corso dell'anno |
| **Ex festività** | Permessi retribuiti per le festività soppresse nel 1977 |
| **Straordinario** | Minuti oltre la soglia, classificati per fascia (diurno, notturno, festivo) |
| **Banca ore** | Saldo cumulativo di minuti a credito/debito, se previsto |
| **Saldo giornaliero** | Lavorate + giustificate − teoriche |
| **Catalogo** | Dati di riferimento in `data/` mantenuti da noi (contratti, patroni, turni, assenze) |
| **Profilo** | Parametri dell'utente salvati nel suo foglio, precompilati dal catalogo |

## Parametri del profilo

### Elenco

| Parametro | Unità | Esempio |
|---|---|---|
| `oreSettimanali` | minuti | 2400 (40 h) |
| `giorniLavorativi` | elenco giorni | lun–ven |
| `ferieAnnue` | minuti | 9600 (4 settimane × 40 h) |
| `rolAnnui` | minuti | |
| `exFestivitaAnnue` | minuti | |
| `maturazione` | `mensile` / `annuale` per ciascun istituto | |
| `pausaMinima`, `sogliaPausaObbligatoria` | minuti | 30, 360 |
| `arrotondamentoMinuti` | minuti | 0 |
| `minimoStraordinario` | minuti | 15 |
| `inizioNotte`, `fineNotte` | `HH:mm` | 22:00, 06:00 |
| `maggiorazioni` | % per fascia: diurno, notturno, festivo, festivo notturno | |
| `bancaOre` | bool | |
| `patrono` | `MM-DD` + nome comune | 06-24 (Genova) |

### Origine e aggiornamenti dal catalogo

Ogni parametro del profilo è salvato con:

- `valore`
- `origine`: `catalogo` | `utente`
- `catalogoVersione`: versione del contratto da cui è stato preso (se `origine = catalogo`)

Regole:

- **P1** — Alla scelta del contratto, i parametri vengono copiati dal catalogo con `origine = catalogo`.
  Le varianti scelte (es. "oltre 200 dipendenti") si applicano sopra i valori base, nell'ordine in cui
  sono elencate nel file del contratto.
- **P2** — Quando l'utente modifica un valore, `origine` diventa `utente`. Un pulsante "Ripristina
  valore del contratto" lo riporta a `catalogo`.
- **P3** — Se la versione del contratto nel catalogo è più recente di quella del profilo, l'app mostra
  l'elenco delle differenze **solo per i parametri con `origine = catalogo`** e chiede conferma.
  I parametri con `origine = utente` non vengono mai toccati.
- **P4** — I saldi iniziali (residui alla data della busta paga) sono sempre `origine = utente`.

### Festività

- **F1** — Festività nazionali da Nager.Date (`/api/v3/PublicHolidays/{anno}/IT`), salvate in cache
  locale per anno. Se l'API non risponde, calcolo locale (date fisse + Pasqua e Pasquetta).
- **F2** — Festa patronale dal profilo (`patrono`), proposta dal catalogo `data/patroni.json`
  in base al comune scelto, modificabile.
- **F3** — Le festività hanno ore teoriche = 0. Una festività che cade di domenica o in un giorno
  non lavorativo non genera altro (eventuali trattamenti economici sono fuori scope).

## Regole di calcolo

### R1 — Ore lavorate di un giorno

Somma degli intervalli `IN → OUT` meno gli intervalli `PAUSA_IN → PAUSA_OUT`.

- Se le pause timbrate sono inferiori a `{pausaMinima}` e il giorno supera `{sogliaPausaObbligatoria}`,
  si sottrae comunque `{pausaMinima}`.
- Arrotondamento: entrata per eccesso e uscita per difetto a `{arrotondamentoMinuti}` (0 = nessuno).

**Esempio:** IN 08:52, PAUSA 13:00–13:30, OUT 17:41, arrotondamento 0 → 8 h 49 − 0 h 30 = **8:19**.

### R2 — Turni a cavallo della mezzanotte

Una `OUT` con orario minore della `IN` dello stesso turno appartiene al giorno successivo.
Le ore sono attribuite al **giorno di inizio turno**.

**Esempio:** turno Notte IN 22:00 (lun), OUT 06:00 (mar) → 8:00 attribuite a lunedì.

### R3 — Saldo giornaliero

`saldo = lavorate + giustificate − teoriche`

- Giorno non lavorativo o festivo: teoriche = 0, tutto il lavorato è potenziale straordinario.
- Assenze a giornata intera giustificano esattamente le ore teoriche del giorno.

### R4 — Straordinario

1. Soglia **giornaliera**: minuti oltre le teoriche, contati solo se ≥ `{minimoStraordinario}`.
   Sotto soglia: in banca ore se `{bancaOre}`, altrimenti ignorati (ma mostrati nel dettaglio).
2. Classificazione per fascia, minuto per minuto:
   - **Notturno**: tra `{inizioNotte}` e `{fineNotte}`
   - **Festivo**: domeniche, festività (F1) e patrono (F2)
   - **Diurno feriale**: il resto
3. Le `{maggiorazioni}` sono mostrate come informazione; **l'app non calcola importi in euro**.

### R5 — Maturazione e residui

- Ogni istituto (ferie, ROL, ex festività) matura secondo `{maturazione}`:
  `mensile` = annuo / 12 a fine mese; `annuale` = tutto al 1° gennaio.
- `residuo = saldoIniziale + maturato dalla data del saldo − goduto dalla data del saldo`.

## Casi limite da coprire con test

- Timbratura `OUT` mancante (giorno "aperto") → evidenziato, escluso dai totali finché non corretto
- Doppia `IN` consecutiva
- Cambio ora legale/solare durante un turno notturno (23:00–07:00 l'ultima domenica di ottobre = 9 h reali)
- Permesso a ore dentro una giornata lavorata (es. esco 2 h prima con ROL)
- Straordinario a cavallo tra fascia diurna e notturna
- Festività in giorno non lavorativo; patrono che coincide con una festività nazionale
- Fine mese / fine anno per maturazione
- Contratto con variante applicata + parametro modificato dall'utente + aggiornamento catalogo (P1–P3)
- Nager.Date non raggiungibile → calcolo locale (F1)
