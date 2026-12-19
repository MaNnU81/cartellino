# Dominio e regole di calcolo

Questo è il documento di riferimento per ogni numero mostrato dall'app. Se un calcolo nel codice
non corrisponde a una regola qui, il bug è nel codice — oppure la regola va aggiornata qui per prima.

Tutti i parametri tra `{graffe}` sono configurabili nel foglio `Impostazioni`.

## Glossario

| Termine | Significato |
|---|---|
| **Timbratura** | Evento con data, ora e tipo: `IN`, `OUT`, `PAUSA_IN`, `PAUSA_OUT` |
| **Turno** | Modello di orario con inizio, fine, pausa prevista e ore teoriche (es. "Mattina 06:00–14:00") |
| **Ore teoriche** | Minuti che si dovrebbero lavorare in un giorno secondo il turno assegnato |
| **Ore lavorate** | Minuti effettivi calcolati dalle timbrature, al netto delle pause |
| **Giustificativo** | Assenza retribuita o non retribuita: ferie, ROL, ex festività, malattia, permesso, ecc. |
| **ROL** | Riduzione Orario di Lavoro: permessi retribuiti che maturano mensilmente |
| **Ex festività** | Permessi retribuiti per le festività soppresse, maturano annualmente |
| **Straordinario** | Minuti oltre la soglia, classificati per fascia (diurno, notturno, festivo) |
| **Banca ore** | Saldo cumulativo di minuti a credito/debito; vi confluiscono anche le ore di straordinario (R4) |
| **Saldo giornaliero** | Lavorate + giustificate − teoriche |

## Regole

### R1 — Ore lavorate di un giorno

Somma degli intervalli `IN → OUT` meno gli intervalli `PAUSA_IN → PAUSA_OUT`.

- Se le pause timbrate sono inferiori a `{pausaMinima}` e il giorno supera `{sogliaPausaObbligatoria}`,
  si sottrae comunque `{pausaMinima}`.
- Arrotondamento: entrata arrotondata per eccesso e uscita per difetto a `{arrotondamentoMinuti}`
  (0 = nessun arrotondamento). Valore aziendale: **15**.
- Nessuna tolleranza in entrata: con turno alle 09:00, una timbratura alle 09:04 vale 09:15.

**Esempio:** IN 08:52, PAUSA 13:00–13:30, OUT 17:41, arrotondamento 0 → 8 h 49 − 0 h 30 = **8:19**.

**Esempio con arrotondamento 15:** stesse timbrature → IN 09:00, OUT 17:30 → 8 h 30 − 0 h 30 = **8:00**.

### R2 — Turni a cavallo della mezzanotte

Una timbratura `OUT` con orario minore della `IN` dello stesso turno appartiene al giorno successivo.
Le ore vengono attribuite al **giorno di inizio turno**.

**Esempio:** turno Notte IN 22:00 (lun), OUT 06:00 (mar) → 8:00 attribuite a lunedì.

### R3 — Saldo giornaliero

`saldo = lavorate + giustificate − teoriche`

- Giorno senza turno assegnato (riposo): teoriche = 0, tutto il lavorato è potenziale straordinario.
- Ferie/permessi a giornata intera giustificano esattamente le ore teoriche del giorno.

### R4 — Straordinario

Prima versione (da validare):

1. Soglia **giornaliera**: minuti lavorati oltre le teoriche, solo se superiori a `{minimoStraordinario}`
   (es. 15 min). Sotto soglia confluiscono nella banca ore o si ignorano secondo `{gestioneResidui}`.
2. Classificazione per fascia, minuto per minuto:
   - **Notturno**: tra `{inizioNotte}` e `{fineNotte}` (es. 22:00–06:00)
   - **Festivo**: domeniche e festività nazionali + patrono `{santoPatrono}`
   - **Diurno feriale**: il resto
3. Maggiorazioni `{maggiorazioneDiurno}`, `{maggiorazioneNotturno}`, `{maggiorazioneFestivo}`,
   `{maggiorazioneFestivoNotturno}` — mostrate come informazione, l'app non calcola importi in euro
   (vedi DECISIONS.md).
4. Destinazione: le **ore** di straordinario vanno in banca ore, la sola **maggiorazione** è pagata in
   busta paga. Le ore sono già comprese nel saldo giornaliero (R3): non vanno sommate una seconda volta.
5. Lo straordinario conta sempre, senza autorizzazione.
6. Il lavoro festivo o domenicale non fa maturare riposo compensativo.

**Esempio:** teoriche 8:00, lavorate 9:30 in un giorno feriale diurno → straordinario diurno **1:30**,
banca ore **+1:30**, maggiorazione `{maggiorazioneDiurno}` mostrata su 1:30.

### R5 — Maturazione e residui

- Ferie: `{ferieAnnueGiorni}` / 12 maturate a fine mese.
- ROL: `{rolAnnuiOre}` / 12 maturate a fine mese.
- Ex festività: `{exFestivitaOre}` a inizio anno.
- `residuo = saldoIniziale + maturato − goduto` (saldo iniziale inserito a mano, es. da busta paga).

### R6 — Festività

Calendario festività italiane calcolato (incluse Pasqua e Pasquetta) + santo patrono configurabile.
Le festività non hanno ore teoriche.

## Casi limite da coprire con test

- Timbratura `OUT` mancante (giorno "aperto") → evidenziato, escluso dai totali finché non corretto
- Doppia `IN` consecutiva
- Cambio ora legale/solare durante un turno notturno (23:00–07:00 l'ultima domenica di ottobre = 9 h reali)
- Permesso a ore dentro una giornata lavorata (es. esco 2 h prima con ROL)
- Straordinario a cavallo tra fascia diurna e notturna
- Festività che cade in un giorno di riposo
- Fine mese / fine anno per maturazione e azzeramenti

## Da chiarire (input dell'utente)

- CCNL di riferimento e valori reali dei parametri (tranne `{arrotondamentoMinuti}`, già definito),
  compreso `{gestioneResidui}`: i minuti sotto la soglia di straordinario vanno in banca ore o si ignorano?
