# Cartellino — cruscotto personale del lavoratore

Web app personale per gestire turni, timbrature, permessi, ferie e straordinari, con conteggi
automatici (saldo ore, residui, straordinario). Si usa da browser su desktop e da smartphone
(iPhone/Android), installabile come PWA sulla schermata Home.

Lingua: **italiano** per UI, commenti, commit e documentazione. Codice (nomi di variabili,
funzioni, file) in inglese.

## Documenti di contesto — leggili prima di lavorare su un'area

- @docs/PRODUCT.md — visione, funzionalità (MVP / dopo), principi UX, scorciatoie
- @docs/DOMAIN.md — glossario e **regole di calcolo** (la parte più delicata)
- @docs/ARCHITECTURE.md — stack, struttura cartelle, modello dati su Google Sheets, API
- @docs/DECISIONS.md — decisioni prese e domande aperte

Se una richiesta contraddice questi documenti, fermati e chiedi; se la decisione viene presa,
aggiorna il documento relativo nella stessa modifica.

## Stack (stesso delle app precedenti)

- Frontend: HTML + CSS + JavaScript vanilla (ES modules), **nessun build step**, hosting su GitHub Pages
- Backend: Google Apps Script pubblicato come Web App (`doGet` / `doPost`)
- Database: un Google Sheet, un foglio (tab) per entità
- Grafici: Chart.js da CDN
- PWA: `manifest.webmanifest` + service worker per installazione e cache della shell

Non introdurre framework, bundler o dipendenze npm lato frontend senza chiedere.

## Comandi

- Avvio locale: `npx serve .` (oppure estensione Live Server di VS Code) dalla root
- Test dei calcoli: `node --test tests/`
- Deploy frontend: push su `main` → GitHub Pages
- Deploy backend: con `clasp push` dalla cartella `apps-script/`, poi nuova versione del deployment
  (oppure copia manuale nell'editor Apps Script). Il deploy lo fa l'utente: non eseguirlo da solo.

## Regole di lavoro

1. **I calcoli vivono solo in `js/core/`**: funzioni pure, senza DOM né rete, con test in `tests/`.
   Ogni nuova regola di calcolo arriva con almeno un test e un esempio in DOMAIN.md.
2. **Tempo = minuti interi.** Mai ore decimali nei calcoli; la conversione `7,5 h ↔ 7:30` avviene solo
   in visualizzazione. Date come stringhe `YYYY-MM-DD`, orari come `HH:mm`, fuso Europe/Rome.
   Evita `new Date()` per l'aritmetica degli orari (problemi di fuso e ora legale).
3. **Mobile first.** Ogni schermata deve funzionare a 375 px di larghezza, con target tocco ≥ 44 px.
   L'azione più frequente (timbra entrata/uscita) deve stare a un tocco dall'apertura.
4. **Scorciatoie da tastiera** su desktop per ogni azione frequente, documentate in PRODUCT.md
   e visibili con `?`.
5. Formati italiani in UI: date `gg/mm/aaaa`, giorni della settimana in italiano, ore `7:30`
   (mai `7.5`), separatore decimale virgola.
6. Valori contrattuali (ore giornaliere, maggiorazioni, maturazione ferie/ROL) **mai hardcoded**:
   arrivano dal foglio `Impostazioni`.
7. Modifiche piccole e verificabili. Prima di toccare più di 3 file, proponi un piano.
8. Non committare segreti: il token API sta in `js/config.local.js` (in `.gitignore`).
