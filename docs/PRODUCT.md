# Prodotto

## Visione

Un "cartellino" personale sempre in tasca: in un colpo d'occhio so quante ore ho fatto oggi e
questa settimana, a che ora posso uscire, quanto straordinario ho accumulato e quante ferie/permessi
mi restano. Inserire un dato deve richiedere meno tempo che scriverlo su un foglietto.

## Utente

Un solo utente (il proprietario), lavoratore dipendente con orario a turni o giornaliero.
Uso tipico: smartphone all'entrata/uscita, desktop per revisione, correzioni e pianificazione.
Multi-utente è fuori scope (vedi DECISIONS.md).

## Funzionalità

### MVP

1. **Timbrature** — entrata, uscita, inizio/fine pausa. Bottone "Timbra ora" con orario
   proposto e correggibile. Modifica/eliminazione di timbrature passate.
2. **Turni e orario teorico** — modelli di turno (es. Mattina 06–14, Pomeriggio 14–22, Giornaliero
   09–18 con 1 h pausa) assegnati ai giorni. Il turno definisce le ore teoriche del giorno.
3. **Giustificativi** — ferie, ROL/permessi, ex festività, malattia, permessi vari: a giornata
   intera o a ore.
4. **Conteggi** — per giorno/settimana/mese: ore lavorate, ore teoriche, differenza, straordinario
   (con fasce e maggiorazioni), saldo banca ore, residui ferie/ROL.
5. **Cruscotto (home)** — vedi sotto.
6. **Calendario mensile** — vista a griglia con turno, ore e giustificativi per giorno.
7. **Impostazioni** — parametri contrattuali, modelli di turno, saldi iniziali.

### Dopo l'MVP

- Esportazione mese in PDF/CSV (confronto con la busta paga)
- Grafici storici (straordinario per mese, andamento saldo)
- Coda offline: timbrature salvate in locale e sincronizzate al ritorno della rete
- Promemoria (es. "non hai timbrato l'uscita")
- Pianificazione turni ricorrenti (rotazioni a ciclo)
- Importazione dello storico da Excel/CSV aziendale

## Cruscotto — cosa mostra

In ordine di priorità, dall'alto:

1. **Oggi**: stato (in servizio / in pausa / fuori), ore lavorate finora, **ora di uscita prevista**
   per completare il teorico, bottone grande "Timbra".
2. **Settimana**: lavorato vs teorico, con barra di progresso.
3. **Contatori**: saldo banca ore, straordinario del mese, residuo ferie, residuo ROL.
4. **Prossimi turni**: i prossimi 3–5 giorni.

## Principi UX

- **Un tocco per l'azione principale.** Aprire l'app e timbrare = 1 tocco (+ conferma facoltativa).
- **Mai ricalcolare a mano.** Ogni numero mostrato ha un dettaglio che spiega come è stato ottenuto.
- **Correggere è facile.** Qualsiasi dato si modifica dal punto in cui è visualizzato.
- **Feedback immediato.** Salvataggio ottimistico con indicatore di sincronizzazione; errori chiari.
- **Leggibile in un colpo d'occhio**: numeri grandi, pochi colori con significato fisso
  (verde = a credito, rosso = a debito, ambra = straordinario).
- Tema chiaro/scuro secondo il sistema.

## Scorciatoie

### Desktop (tastiera)

| Tasto | Azione |
|---|---|
| `T` | Timbra (entrata/uscita in base allo stato) |
| `P` | Inizio/fine pausa |
| `N` | Nuovo giustificativo |
| `←` / `→` | Giorno/settimana/mese precedente/successivo nella vista corrente |
| `O` | Torna a oggi |
| `1` `2` `3` `4` | Cruscotto / Calendario / Contatori / Impostazioni |
| `?` | Mostra elenco scorciatoie |
| `Esc` | Chiudi dialog |

Le scorciatoie sono disattive quando il focus è in un campo di testo.

### Mobile

- Bottone flottante "Timbra" sempre visibile
- Swipe orizzontale per cambiare giorno/mese
- Long press su un giorno del calendario → aggiungi giustificativo
- Icone rapide dalla PWA installata (manifest `shortcuts`, dove supportato): "Timbra", "Oggi"
