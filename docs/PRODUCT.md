# Prodotto

## Visione

Un "cartellino" personale sempre in tasca: in un colpo d'occhio so quante ore ho fatto oggi e
questa settimana, a che ora posso uscire, quanto straordinario ho accumulato e quante ferie/permessi
mi restano. Inserire un dato deve richiedere meno tempo che scriverlo su un foglietto.

## Utenti

Qualsiasi lavoratore dipendente con orario giornaliero o a turni. Ognuno accede con il proprio
account Google; non ci sono account gestiti da noi e nessun dato passa da un nostro server.
Uso tipico: smartphone all'entrata/uscita, desktop per revisione, correzioni e pianificazione.

## Primo accesso — configurazione guidata

Obiettivo: arrivare al cruscotto in meno di 2 minuti, con valori sensati già compilati.
Ogni passo si può saltare ("Lo imposto dopo") e tutto è modificabile in seguito da Impostazioni.

1. **Accedi con Google** → l'app crea il foglio "Cartellino" nel Drive dell'utente
   (o ritrova quello esistente se l'utente aveva già usato l'app su un altro dispositivo).
2. **Il tuo contratto** → scelta dal catalogo (Metalmeccanici industria, Telecomunicazioni,
   Pelli e cuoio piccola industria, Personalizzato) + varianti (es. dimensione azienda, anzianità,
   turnista). I parametri si precompilano e sono mostrati in una schermata di riepilogo modificabile.
3. **Il tuo orario** → modello dal catalogo (es. Giornaliero 9–18, 3 turni 6–14–22, Part-time 4 h)
   oppure personalizzato. Giorni lavorativi della settimana.
4. **Dove lavori** → comune dalla lista dei patroni (precompila la festa patronale) o data manuale.
5. **I tuoi saldi** → residuo ferie, ROL, ex festività, banca ore **alla data** dell'ultima busta paga.
   Sempre inserimento manuale, con un aiuto che mostra dove trovarli in busta paga.

## Funzionalità

### MVP

1. **Accesso e configurazione guidata** (sopra)
2. **Timbrature** — entrata, uscita, inizio/fine pausa. Bottone "Timbra ora" con orario
   proposto e correggibile. Modifica/eliminazione di timbrature passate.
3. **Turni e orario teorico** — modelli di turno assegnati ai giorni; il turno definisce le ore teoriche.
4. **Assenze** — ferie, ROL, ex festività, malattia e altri tipi dal catalogo (estendibile):
   a giornata intera o a ore.
5. **Conteggi** — per giorno/settimana/mese: ore lavorate, teoriche, differenza, straordinario
   per fascia, saldo banca ore, residui ferie/ROL/ex festività.
6. **Cruscotto (home)** — vedi sotto.
7. **Calendario mensile** — griglia con turno, ore e assenze per giorno; festività evidenziate.
8. **Impostazioni** — parametri contrattuali (con indicazione "dal catalogo" / "modificato da te"),
   modelli di turno, tipi di assenza, saldi iniziali, link per aprire il proprio foglio in Google Sheets.
9. **Avviso aggiornamento contratto** — se la versione del catalogo cambia, l'app mostra le differenze
   e chiede se applicarle (solo ai valori non modificati dall'utente).

### Dopo l'MVP

- Esportazione mese in PDF/CSV (confronto con la busta paga)
- Grafici storici (straordinario per mese, andamento saldi)
- Coda offline: timbrature salvate in locale e sincronizzate al ritorno della rete
- Promemoria (es. "non hai timbrato l'uscita")
- Rotazioni turni a ciclo
- Altri contratti nel catalogo; segnalazione errori nel catalogo da parte degli utenti

## Cruscotto — cosa mostra

In ordine di priorità, dall'alto:

1. **Oggi**: stato (in servizio / in pausa / fuori), ore lavorate finora, **ora di uscita prevista**
   per completare il teorico, bottone grande "Timbra".
2. **Settimana**: lavorato vs teorico, con barra di progresso.
3. **Contatori**: saldo banca ore, straordinario del mese, residuo ferie, ROL, ex festività.
4. **Prossimi turni e festività**: i prossimi 3–5 giorni.

## Principi UX

- **Un tocco per l'azione principale.** Aprire l'app e timbrare = 1 tocco (+ conferma facoltativa).
- **Precompilato ma tuo.** Ogni valore suggerito è visibilmente modificabile e si vede da dove viene.
- **Mai ricalcolare a mano.** Ogni numero ha un dettaglio che spiega come è stato ottenuto.
- **Correggere è facile.** Qualsiasi dato si modifica dal punto in cui è visualizzato.
- **Feedback immediato.** Salvataggio ottimistico con indicatore di sincronizzazione; errori chiari.
- **Leggibile in un colpo d'occhio**: numeri grandi, colori con significato fisso
  (verde = a credito, rosso = a debito, ambra = straordinario).
- Tema chiaro/scuro secondo il sistema.

## Scorciatoie

### Desktop (tastiera)

| Tasto | Azione |
|---|---|
| `T` | Timbra (entrata/uscita in base allo stato) |
| `P` | Inizio/fine pausa |
| `N` | Nuova assenza |
| `←` / `→` | Periodo precedente/successivo nella vista corrente |
| `O` | Torna a oggi |
| `1` `2` `3` `4` | Cruscotto / Calendario / Contatori / Impostazioni |
| `?` | Mostra elenco scorciatoie |
| `Esc` | Chiudi dialog |

Le scorciatoie sono disattive quando il focus è in un campo di testo.

### Mobile

- Bottone flottante "Timbra" sempre visibile
- Swipe orizzontale per cambiare giorno/mese
- Long press su un giorno del calendario → aggiungi assenza
- Icone rapide dalla PWA installata (manifest `shortcuts`, dove supportato): "Timbra", "Oggi"
