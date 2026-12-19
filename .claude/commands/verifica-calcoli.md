---
description: Controlla che i calcoli rispettino DOMAIN.md
argument-hint: [regola o caso, es. R4 o "turno notturno"]
---

Ambito: $ARGUMENTS (se vuoto, tutte le regole).

1. Per ogni regola di docs/DOMAIN.md nell'ambito, trova la funzione in `js/core/` che la implementa.
2. Controlla che l'esempio scritto nel documento abbia un test che lo riproduce esattamente.
3. Controlla che ogni caso limite elencato abbia un test.
4. Esegui `node --test tests/`.
5. Riporta una tabella: regola → funzione → test presenti → mancanti/discordanti.
   Non modificare codice: proponi i test mancanti e aspetta il mio ok.
