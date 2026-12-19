# Cartellino — cruscotto del lavoratore

Web app per gestire turni, timbrature, permessi, ferie e straordinari, con conteggi automatici
(saldo ore, residui, straordinario). Multi-utente: ognuno accede con il proprio account Google e
i suoi dati stanno **solo in un Foglio Google nel suo Drive**. Si usa da browser su desktop e da
smartphone (iPhone/Android), installabile come PWA.

Lingua: **italiano** per UI, commenti, commit e documentazione. Codice (nomi di variabili,
funzioni, file) in inglese.

## Documenti di contesto — leggili prima di lavorare su un'area

- @docs/PRODUCT.md — visione, funzionalità, configurazione iniziale, principi UX, scorciatoie
- @docs/DOMAIN.md — glossario, parametri contrattuali e **regole di calcolo**
- @docs/ARCHITECTURE.md — stack, accesso Google, modello dati, catalogo JSON, struttura cartelle
- @docs/DECISIONS.md — decisioni prese e domande aperte

Se una richiesta contraddice questi documenti, fermati e chiedi; se la decisione viene presa,
aggiorna il documento relativo nella stessa modifica.

## Stack

- Frontend: HTML + CSS + JavaScript vanilla (ES modules), **nessun build step**, hosting su GitHub Pages
- Accesso: Google Identity Services (OAuth nel browser), scope **solo `drive.file`**
- Dati utente: Google Sheets API v4 e Drive API v3 chiamate con `fetch` dal browser — **nessun backend**
- Dati di riferimento: catalogo JSON in `data/` (contratti, patroni, modelli di turno, tipi di assenza)
- Festività: API Nager.Date con calcolo locale come riserva
- Grafici: Chart.js da CDN
- PWA: `manifest.webmanifest` + service worker

Non introdurre framework, bundler, backend o dipendenze npm lato frontend senza chiedere.

## Comandi

- Avvio locale: `npx serve . -l 5500` dalla root (l'origine `http://localhost:5500` deve essere
  autorizzata nel client OAuth di Google Cloud)
- Test: `node --test tests/`
- Validazione catalogo: `node tools/validate-catalog.mjs`
- Deploy: push su `main` → GitHub Pages. Il push lo fa l'utente: non eseguirlo da solo.

## Regole di lavoro

1. **I calcoli vivono solo in `js/core/`**: funzioni pure, senza DOM né rete, con test in `tests/`.
   Ogni nuova regola di calcolo arriva con almeno un test e un esempio in DOMAIN.md.
2. **Tempo = minuti interi.** Mai ore decimali nei calcoli; la conversione `7,5 h ↔ 7:30` avviene solo
   in visualizzazione. Date come stringhe `YYYY-MM-DD`, orari come `HH:mm`, fuso Europe/Rome.
   Evita `new Date()` per l'aritmetica degli orari (problemi di fuso e ora legale).
3. **Nessun valore contrattuale nel codice.** Ore, ferie, ROL, maggiorazioni arrivano dal profilo
   dell'utente, precompilato dal catalogo `data/ccnl/` e modificabile.
4. **Il catalogo non sovrascrive mai un valore modificato dall'utente.** Ogni parametro del profilo
   ha un'origine (`catalogo` o `utente`): vedi DOMAIN.md → Parametri.
5. **Privacy:** i dati dell'utente vanno solo tra il suo browser e il suo Drive. Niente analytics,
   niente log remoti, niente invio di dati a terzi. Nager.Date riceve solo anno e paese.
6. **Mobile first.** Ogni schermata funziona a 375 px, target tocco ≥ 44 px. Timbrare = 1 tocco.
7. **Scorciatoie da tastiera** su desktop per ogni azione frequente, elencate in PRODUCT.md e visibili con `?`.
8. Formati italiani in UI: date `gg/mm/aaaa`, ore `7:30` (mai `7.5`), virgola decimale.
9. I file in `data/` contengono fonte e data di verifica: non inventare valori contrattuali.
   Se un dato non è verificabile, lascialo `null` e segnalalo.
10. Modifiche piccole e verificabili. Prima di toccare più di 3 file, proponi un piano.
