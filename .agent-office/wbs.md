# WBS — autogestione, ciclo 2: un'etichetta su ogni email esaminata

**Obiettivo:** ogni email esaminata riceve "Esaminata" (le dubbie anche "Da decidere"); al rilancio la skill legge le etichette invece di riesaminare. Più: ricerca delle etichette prima di crearle, stato salvato ogni 50 email, meno chiamate.

Le foglie seguono `architecture.md` § Ciclo 2 (C2.1-C2.10), che prevale sulle sezioni precedenti. Ogni foglia possiede solo i suoi file.

## 1. Skill

- **1.1 SKILL.md**
  - dipende da: —
  - output: `gestione-email/SKILL.md`
  - fatto quando: § Eseguire segue C2.1, C2.2, C2.5, C2.6 (due ricerche: nuove e dubbie in sospeso; "Esaminata" su tutte; stato ogni 50 email); § Report: "Da decidere" include le dubbie in sospeso lette dall'etichetta, «Già esaminate e saltate» conta quelle con "Esaminata" senza "Da decidere"; il paragrafo su `riesamina_tutto` e § Annullare coerenti con C2.4 e C2.7; § Modalità prova dice che non mette nessuna delle tre etichette.
- **1.2 classificazione.md**
  - dipende da: —
  - output: `gestione-email/references/classificazione.md`
  - fatto quando: § Email dubbie e § Correzioni seguono C2.1 e C2.4 ("Esaminata" + "Da decidere" sulle dubbie; alla decisione si toglie "Da decidere"); niente più «non mettere "Esaminata" sulle dubbie».
- **1.3 azioni-gmail.md**
  - dipende da: —
  - output: `gestione-email/references/azioni-gmail.md`
  - fatto quando: tabella dei livelli come C2.1; sezione per "Da decidere" (visibile); § Etichetta "Esaminata" su tutti i livelli; nuova regola C2.3 (cercare con `list_labels` prima di creare) per tutte e tre; § Stato salvato con `id_etichetta_da_decidere` e aggiornamento ogni 50 email (C2.5); C2.6 nella tabella strumenti o dove si parla di risposte; § Verifiche fatte con i fatti di C2.8 (compreso il controllo nel browser) e i tre punti spuntati.

## 2. Prove

- **2.1 Prove**
  - dipende da: —
  - output: `gestione-email/evals/evals.json`, `gestione-email/evals/README.md`, `gestione-email/evals/files/stato-dubbie.json`, `gestione-email/evals/files/caselle/18-dubbie-in-sospeso.json`
  - fatto quando: C2.9 applicato; id 1-18; controlli di C2.10 passano.

## 3. Documenti

- **3.1 README**
  - dipende da: —
  - output: `README.md`
  - fatto quando: la sezione sulle etichette spiega "Esaminata" su tutte, "Da decidere" visibile per le dubbie, il rilancio che legge le etichette e la ripresa dopo un'interruzione.

## Ondate di build

1. 1.1 · 1.3 · 2.1 · (1.2 + 3.1)
