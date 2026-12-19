---
description: Implementa una funzionalità seguendo il flusso del progetto
argument-hint: <descrizione della funzionalità>
---

Funzionalità richiesta: $ARGUMENTS

1. Rileggi le parti pertinenti di docs/PRODUCT.md, docs/DOMAIN.md e docs/ARCHITECTURE.md.
2. Se la richiesta tocca una regola di calcolo non descritta o ambigua in DOMAIN.md, fermati
   e fammi le domande necessarie prima di scrivere codice.
3. Proponi un piano breve: file toccati, nuove funzioni in `js/core/`, test, impatto sul foglio Sheets.
4. Dopo il mio ok: prima i test in `tests/`, poi la logica in `js/core/`, poi la vista.
5. Esegui `node --test tests/` e mostrami l'esito.
6. Verifica che la vista funzioni a 375 px e che le nuove azioni abbiano una scorciatoia.
7. Aggiorna la documentazione toccata (PRODUCT, DOMAIN, DECISIONS) e proponi il messaggio di commit in italiano.
