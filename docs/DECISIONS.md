# Decisioni

Formato: data — decisione — motivo. Aggiungere in fondo, non riscrivere le voci precedenti.

## Prese

- 2026-12-19 — Stack GitHub Pages + Apps Script + Google Sheets, JS vanilla senza build —
  già usato in Fantamondiale e Ricognizione di debito, costo zero, nessun server da mantenere.
- 2026-12-19 — Calcoli tutti nel frontend in funzioni pure — testabili con Node, backend minimo.
- 2026-12-19 — Tempo gestito in minuti interi, date/orari come stringhe — evita errori di
  arrotondamento e di fuso orario.
- 2026-12-19 — Singolo utente — uso personale; il multi-utente richiederebbe auth vera.
- 2026-12-19 — Nessun calcolo in euro — l'app conta ore e fasce; gli importi dipendono dalla
  busta paga e da voci che l'app non conosce.
- 2026-12-19 — Banca ore mista: le ore di straordinario vanno in banca ore, la maggiorazione è pagata
  in busta paga — regola aziendale (DOMAIN.md, R4).
- 2026-12-19 — Straordinario conteggiato sempre, senza gestire autorizzazioni — in azienda non serve.
- 2026-12-19 — Arrotondamento a 15 minuti (entrata per eccesso, uscita per difetto), nessuna tolleranza
  in entrata — regola aziendale (DOMAIN.md, R1).
- 2026-12-19 — Nessun riposo compensativo per lavoro festivo — non spetta.
- 2026-12-19 — Coda offline dopo l'MVP — prima versione più semplice.
- 2026-12-19 — Importazione storico (Excel/CSV) dopo l'MVP — si parte dai saldi iniziali inseriti a mano.

## Aperte

- [ ] CCNL e valori reali dei parametri (vedi DOMAIN.md → "Da chiarire")
- [ ] Nome definitivo dell'app (provvisorio: Cartellino)
- [x] Coda offline già nell'MVP o dopo? → dopo
- [x] Importazione storico (es. da Excel/CSV aziendale)? → sì, dopo l'MVP
