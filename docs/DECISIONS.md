# Decisioni

Formato: data — decisione — motivo. Aggiungere in fondo; se una decisione viene superata,
segnarla come tale invece di cancellarla.

## Prese

- 2026-12-19 — ~~Backend Google Apps Script + un unico Google Sheet~~ — **superata** dalla decisione
  sull'accesso Google sotto.
- 2026-12-19 — Frontend statico su GitHub Pages, JS vanilla senza build — stack già noto, costo zero.
- 2026-12-19 — Calcoli tutti nel frontend in funzioni pure — testabili con Node.
- 2026-12-19 — Tempo in minuti interi, date/orari come stringhe — niente errori di arrotondamento e fuso.
- 2026-12-19 — Nessun calcolo in euro — l'app conta ore e fasce, non conosce la busta paga.
- 2026-12-19 — **App multi-utente con accesso Google; dati di ciascuno in un Foglio Google nel proprio
  Drive, creato dall'app; scope `drive.file`; nessun backend** — privacy (noi non vediamo dati),
  nessun server da mantenere, un solo codice aggiornato per tutti, permesso Google più limitato.
- 2026-12-19 — Foglio Google e non file `.xlsx` — le API scrivono solo su Fogli Google; l'utente
  può scaricare in Excel da Sheets.
- 2026-12-19 — **Parametri contrattuali precompilati da un catalogo JSON nostro, modificabili** —
  non esiste un'API pubblica gratuita dei CCNL; il catalogo è versionato nel repo e ogni valore
  modificato dall'utente è protetto dagli aggiornamenti.
- 2026-12-19 — Contratti iniziali: Metalmeccanici industria, Telecomunicazioni,
  Pelli e cuoio piccola industria (+ Personalizzato).
- 2026-12-19 — Festività da Nager.Date con calcolo locale di riserva — dati aggiornati senza
  modificare il codice.
- 2026-12-19 — Patrono da `data/patroni.json` con i principali comuni italiani, modificabile.

## Aperte

- [ ] Prototipo login Google su Safari iOS / PWA installata: funziona il rinnovo del token?
- [ ] Compilare e verificare i 3 contratti del catalogo (fonti ufficiali, `verificatoIl`)
- [ ] Pelli e cuoio piccola industria: quale contratto esattamente (parti firmatarie)?
- [ ] Quali comuni in `patroni.json` (proposta: capoluoghi di provincia)
- [ ] Nome definitivo dell'app (provvisorio: Cartellino)
- [ ] Privacy policy e pagina informativa (richieste dalla schermata di consenso Google)
- [ ] Coda offline già nell'MVP o dopo?
