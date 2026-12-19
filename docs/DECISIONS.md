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

## Aperte

- [ ] CCNL e valori reali dei parametri (vedi DOMAIN.md → "Da chiarire")
- [ ] Nome definitivo dell'app (provvisorio: Cartellino)
- [ ] Coda offline già nell'MVP o dopo?
- [ ] Importazione storico (es. da Excel/CSV aziendale)?
