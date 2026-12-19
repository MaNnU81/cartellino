# Architettura

## Panoramica

```
                 ┌──────────────────────────────┐
                 │ GitHub Pages                 │
                 │  app (HTML/CSS/JS)           │
                 │  data/  catalogo JSON        │
                 └──────────────┬───────────────┘
                                │ carica app + catalogo
                                ▼
 [Browser desktop / PWA iPhone e Android]
        │                    │                         │
        │ OAuth (GIS)        │ Sheets + Drive API      │ festività (solo anno + paese)
        ▼                    ▼                         ▼
 [Google Identity]   [Foglio "Cartellino" nel     [Nager.Date]
                      Drive dell'utente]
```

- **Nessun backend nostro.** L'app statica parla direttamente con le API Google usando il token
  dell'utente. Noi non vediamo né conserviamo dati.
- **Tutta la logica di calcolo è nel browser**, in funzioni pure testate (`js/core/`).
- Il catalogo è versionato nel repo: aggiornarlo = commit + push.

## Accesso Google

- Google Identity Services, *token model* (`google.accounts.oauth2.initTokenClient`).
- Scope: **`https://www.googleapis.com/auth/drive.file`** soltanto — l'app vede solo i file che ha
  creato lei, non il resto del Drive dell'utente.
- Token di accesso solo in memoria (dura ~1 h); rinnovo con richiesta silenziosa e, se fallisce,
  pulsante "Accedi di nuovo". Nessun token salvato in localStorage.
- Configurazione in Google Cloud Console: progetto, schermata di consenso (nome app, privacy policy),
  client OAuth "Applicazione web" con origini `http://localhost:5500` e `https://<utente>.github.io`.
- **Da verificare per primo con un prototipo:** login e rinnovo token da Safari iOS e da PWA
  installata sulla Home (popup e cambio di contesto).

### Il foglio dell'utente

- Al primo accesso l'app crea un Foglio Google "Cartellino" con i tab sotto, e lo marca con
  `appProperties: { cartellino: "db", schema: "<versione>" }` (Drive API).
- Su un nuovo dispositivo l'app lo ritrova cercando in Drive per `appProperties` (con `drive.file`
  vede i file creati da lei). L'id del foglio è tenuto anche in localStorage come scorciatoia.
- Se l'utente cancella il foglio, l'app propone di crearne uno nuovo.
- **Migrazioni di schema:** la versione di schema è nelle `appProperties`; all'avvio, se è vecchia,
  l'app aggiunge tab/colonne mancanti senza toccare i dati.

## Modello dati (tab del foglio)

Prima riga = intestazioni. Date `YYYY-MM-DD` e orari `HH:mm` scritti come **testo**
(`valueInputOption=RAW`) per evitare conversioni automatiche di Sheets.

| Tab | Colonne |
|---|---|
| `Timbrature` | id, data, ora, tipo (IN/OUT/PAUSA_IN/PAUSA_OUT), nota, updatedAt |
| `Turni` | id, nome, inizio, fine, pausaMin, teoricheMin, colore, origine, attivo |
| `Pianificazione` | data, turnoId, nota |
| `Assenze` | id, data, tipoId, giornataIntera, minuti, nota, updatedAt |
| `TipiAssenza` | id, nome, retribuita, scalaDa (ferie/rol/exfest/nessuno), origine, attivo |
| `Profilo` | chiave, valore (JSON), origine (catalogo/utente), catalogoVersione |
| `SaldiIniziali` | contatore, minuti, dataRiferimento |
| `Meta` | chiave, valore (es. ccnlId, varianti scelte, versione schema) |

`id` = UUID generato dal client; `updatedAt` ISO.
Lettura: `spreadsheets.values.batchGet` sui range del periodo; scrittura: `values.update` / `append`
/ `batchUpdate` per le eliminazioni.

## Catalogo (`data/`)

Pubblicato con l'app, letto con `fetch`, mai modificato dal client.

```
data/
├── ccnl/
│   ├── index.json                         # elenco contratti: id, nome, versione
│   ├── metalmeccanici-industria.json
│   ├── telecomunicazioni.json
│   └── pelli-cuoio-piccola-industria.json
├── patroni.json                           # comune, provincia, santo, MM-DD
├── turni-modello.json                     # modelli di orario proposti
└── tipi-assenza.json                      # ferie, ROL, ex fest., malattia, L.104, donazione sangue, ...
```

### Formato di un contratto

```json
{
  "id": "metalmeccanici-industria",
  "nome": "Metalmeccanici industria",
  "versione": "2027.1",
  "validoDal": "2024-06-01",
  "validoAl": null,
  "fonti": [{ "titolo": "Testo CCNL ...", "url": "https://..." }],
  "verificatoIl": "2027-01-10",
  "parametri": {
    "oreSettimanali": 2400,
    "ferieAnnue": 9600,
    "rolAnnui": null,
    "exFestivitaAnnue": null,
    "maturazione": { "ferie": "mensile", "rol": "mensile", "exFestivita": "annuale" },
    "inizioNotte": "22:00",
    "fineNotte": "06:00",
    "maggiorazioni": { "diurno": null, "notturno": null, "festivo": null, "festivoNotturno": null }
  },
  "varianti": [
    {
      "gruppo": "dimensione",
      "id": "oltre-200",
      "etichetta": "Azienda con più di 200 dipendenti",
      "parametri": { "rolAnnui": null }
    },
    {
      "gruppo": "anzianita",
      "id": "oltre-10-anni",
      "etichetta": "Anzianità oltre 10 anni",
      "parametri": { "ferieAnnue": null }
    }
  ],
  "note": "Valori da verificare sul testo ufficiale prima di pubblicare."
}
```

- Valori in **minuti**, come nel resto dell'app. `null` = non verificato: l'utente deve inserirlo.
- Varianti: al massimo una per `gruppo`; si applicano sopra `parametri` nell'ordine del file.
- `tools/validate-catalog.mjs` controlla struttura, unità e presenza di fonte e `verificatoIl`.

## Festività

`js/core/holidays.js`: funzione pura che calcola le festività nazionali (riserva) +
`js/services/holidays-api.js` che interroga Nager.Date e mette in cache per anno in localStorage.
L'unione con il patrono del profilo avviene in `js/core/`.

## Struttura cartelle

```
/
├── index.html
├── manifest.webmanifest
├── sw.js
├── css/
│   ├── tokens.css            # colori, spaziature, tipografia, tema chiaro/scuro
│   └── app.css
├── js/
│   ├── main.js               # bootstrap, router a hash (#/oggi, #/calendario, ...)
│   ├── config.js             # client ID OAuth (pubblico, non segreto)
│   ├── auth.js               # Google Identity Services, token in memoria
│   ├── services/
│   │   ├── sheets.js         # unico punto di accesso a Sheets/Drive
│   │   ├── catalog.js        # caricamento data/
│   │   └── holidays-api.js
│   ├── store.js              # stato in memoria + eventi
│   ├── shortcuts.js
│   ├── core/                 # funzioni PURE, testate
│   │   ├── time.js
│   │   ├── holidays.js
│   │   ├── profile.js        # applicazione catalogo + varianti, origine, diff aggiornamenti (P1–P4)
│   │   ├── worked.js         # R1, R2
│   │   ├── balance.js        # R3, R5
│   │   └── overtime.js       # R4
│   └── views/
│       ├── onboarding.js
│       ├── dashboard.js
│       ├── calendar.js
│       ├── counters.js
│       └── settings.js
├── data/                     # catalogo (vedi sopra)
├── tools/
│   └── validate-catalog.mjs
├── tests/
└── docs/
```

## PWA e mobile

- `manifest.webmanifest` con `display: standalone`, icone 192/512, `shortcuts`
- Meta tag iOS (`apple-mobile-web-app-capable`, `apple-touch-icon`) per l'aggiunta alla Home da Safari
- Service worker: cache di shell e catalogo; dati utente sempre dalle API Google
- Safe area (`env(safe-area-inset-*)`) per notch e barra home

## Test

`node --test tests/` — `js/core/` e validazione del catalogo. Ogni regola di DOMAIN.md
(R1–R5, P1–P4, F1–F3) e ogni caso limite ha almeno un test.
