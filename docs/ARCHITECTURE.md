# Architettura

## Panoramica

```
[Browser desktop / PWA su iPhone e Android]
        │  fetch (JSON)
        ▼
[Google Apps Script Web App]  ──►  [Google Sheet "Cartellino DB"]
```

- Il frontend è statico (GitHub Pages) e contiene **tutta la logica di calcolo**.
- Apps Script è un sottile strato CRUD: legge/scrive righe, valida il token, non calcola.
- I dati del periodo visualizzato vengono caricati in blocco e tenuti in memoria; i calcoli
  avvengono nel browser.

## Struttura cartelle

```
/
├── index.html
├── manifest.webmanifest
├── sw.js                     # service worker (cache shell)
├── css/
│   ├── tokens.css            # colori, spaziature, tipografia (variabili CSS, tema chiaro/scuro)
│   └── app.css
├── js/
│   ├── main.js               # bootstrap, router a hash (#/oggi, #/calendario, ...)
│   ├── config.js             # URL Web App (pubblico)
│   ├── config.local.js       # token API — NON versionato
│   ├── api.js                # unico punto di accesso al backend
│   ├── store.js              # stato in memoria + eventi di aggiornamento
│   ├── shortcuts.js          # gestione tastiera e help "?"
│   ├── core/                 # funzioni PURE, testate
│   │   ├── time.js           # minuti ↔ HH:mm, date YYYY-MM-DD, ora legale
│   │   ├── holidays.js       # festività italiane + Pasqua
│   │   ├── worked.js         # R1, R2
│   │   ├── balance.js        # R3, R5
│   │   └── overtime.js       # R4
│   └── views/                # una vista per schermata, rendering DOM
│       ├── dashboard.js
│       ├── calendar.js
│       ├── counters.js
│       └── settings.js
├── tests/                    # node --test
├── apps-script/
│   ├── Code.gs               # doGet / doPost, routing delle azioni
│   ├── Repo.gs               # accesso ai fogli
│   └── appsscript.json
└── docs/
```

## Modello dati (Google Sheet)

Un foglio per entità, prima riga = intestazioni. Ogni riga ha `id` (UUID generato dal client)
e `updatedAt` (ISO).

| Foglio | Colonne |
|---|---|
| `Timbrature` | id, data, ora, tipo (IN/OUT/PAUSA_IN/PAUSA_OUT), nota, updatedAt |
| `Turni` | id, nome, inizio, fine, pausaMin, teoricheMin, colore, attivo |
| `Pianificazione` | data, turnoId, nota |
| `Giustificativi` | id, data, tipo, giornataIntera (bool), minuti, nota, updatedAt |
| `Impostazioni` | chiave, valore, descrizione |
| `SaldiIniziali` | contatore, valore, dataRiferimento |

Convenzioni: date `YYYY-MM-DD` e orari `HH:mm` salvati **come testo** (formato colonna "Testo
normale") per evitare conversioni automatiche di Sheets.

## API (Apps Script)

Unico endpoint, azione nel corpo:

```
POST {WEB_APP_URL}
Content-Type: text/plain        // evita il preflight CORS
{ "token": "...", "action": "list", "entity": "Timbrature", "from": "2026-12-01", "to": "2026-12-31" }
```

Azioni: `list`, `upsert`, `delete`, `getSettings`, `saveSettings`.
Risposta: `{ "ok": true, "data": ... }` oppure `{ "ok": false, "error": "messaggio" }`.

Sicurezza: Web App pubblicata "chiunque" + token condiviso verificato in `doPost`
(token in Script Properties). Adeguato per uso personale; non per dati di terzi.

## PWA e mobile

- `manifest.webmanifest` con `display: standalone`, icone 192/512, `shortcuts`
- Meta tag iOS (`apple-mobile-web-app-capable`, `apple-touch-icon`) per l'aggiunta alla Home da Safari
- Service worker: cache della shell (HTML/CSS/JS), dati sempre dalla rete
- Rispetto delle safe area (`env(safe-area-inset-*)`) per notch e barra home

## Test

`node --test tests/` — solo `js/core/`, nessuna dipendenza esterna. Ogni regola di DOMAIN.md
(R1–R6) e ogni caso limite elencato ha almeno un test.
