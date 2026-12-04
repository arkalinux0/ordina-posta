# Avanzamento

**Fase:** Completato

<!-- 0 Intake · 1 Architettura (checkpoint) · 2 Build, ondata N/M · 3 Review, giro N/3 · 4 Integrazione · Completato -->

## Task

<!-- Una riga per foglia della WBS. La aggiorna solo l'orchestratore, dalle risposte dei builder:
     i builder lavorano in parallelo e non scrivono in .agent-office/.
     Stati: da-fare · in-corso · fatto · bloccato -->

| ID | Task | Stato | File / note |
|----|------|-------|-------------|
| 1.1 | Flusso di esecuzione in SKILL.md | fatto | `SKILL.md`; grep pulito, frontmatter YAML valido |
| 1.2 | Classificazione senza "Da chiedere" né orari fissi | fatto | `references/classificazione.md`; grep pulito (solo «notifiche dei social») |
| 1.3 | Azioni su Gmail senza notifiche né orari fissi, con "Esaminata" | fatto | `references/azioni-gmail.md`; grep di verifica puliti |
| 2.1 | Prove aggiornate e nuove | fatto | `evals/` (17 prove, caselle 10, 11, 16, stati esaminata/riesamina); JSON validi. Mittente `notifiche@` nella casella 15 rinominato `avvisi@` dall'orchestratore per la grep |
| 3.1 | README per autogestione | fatto | `README.md`; `COMPITI.md` e `MIGLIORIE.md` cancellati con git rm |


## Review

<!-- Lascia questa sezione per ultima: l'orchestratore accoda qui il report del reviewer, una sezione per passaggio,
     «Review iniziale» e poi «Giro 1..3» (verifica dopo ogni correzione).
     La tabella dell'ultima sezione elenca tutti i finding ancora aperti.
     Stato di un finding: aperto · corretto (lo segna l'orchestratore quando il builder lo riporta risolto)
     · riaperto (il reviewer l'ha trovato non risolto). Quelli confermati risolti escono dalla tabella. -->

### Review iniziale
Esito: CONVERGE · bloccanti aperti: 0
Verifiche: grep notifiche/orari puliti (ammessi: «notifiche dei social», fatti su `after:`); JSON validi; percorsi esistenti; id 1-17 una volta; frontmatter valido; file cancellati; conteggi delle caselle 10, 11, 16 tornano con le aspettative. Prove non eseguite (miglioria 4 non accettata).

| ID | Gravità | Dove | Problema | Rif. | Stato |
|----|---------|------|----------|------|-------|
| R1 | minore | gestione-email/references/azioni-gmail.md:77 (e architecture.md) | «Non mette etichette, quindi ogni prova esamina tutto» contraddice SKILL.md:26 e la prova 16: in prova si saltano le email che hanno già "Esaminata". Allineare a architecture.md § Etichetta "Esaminata" (Modalità prova, corretta). | architecture § Etichetta "Esaminata" | corretto |
| R2 | minore | gestione-email/SKILL.md:36 | Messaggi di conversazioni ricomparse: con Gmail vero manca «salta i messaggi che hanno già "Esaminata", tranne quando si riesamina tutto». Vedi architecture.md § Etichetta "Esaminata" (R2). | architecture § Esecuzione passo 2 | corretto |
| R3 | minore | gestione-email/SKILL.md:27, :42; references/classificazione.md:61, :80 | In prova `stato.json` non si scrive, ma correzioni e dubbie dicono di mettere `riesamina_tutto: true` senza eccezioni: in prova «di' che lo metteresti». | architecture § Etichetta "Esaminata" (R3) | corretto |
| R4 | minore | gestione-email/references/classificazione.md:61, :79 | Quando l'utente decide una dubbia o corregge verso 3 o 4, mettere anche "Esaminata" (in modalità attiva). | architecture § Etichetta "Esaminata" (R4) | corretto |
| R5 | minore | gestione-email/references/azioni-gmail.md:72, § Verifiche fatte | Non verificati sul collegamento: parametri di visibilità di `create_label`, `-label:esaminata` su etichetta nascosta, nome nella ricerca. Elencarli in § Verifiche fatte come punti aperti da verificare alla prima esecuzione attiva. | architecture § Etichetta "Esaminata" (R5) | corretto |
| R6 | minore | .agent-office/flow.mmd; architecture.md § Verifica | flow.mmd indietro; «id 1-15» in § Verifica. | architecture § Prove | corretto (orchestratore) |

### Giro 1
Esito: CONVERGE · bloccanti aperti: 0
Verifiche: grep puliti (ammessi «notifiche dei social» e i fatti su `after:`); JSON validi; percorsi esistenti; id 1-17; frontmatter valido; nessuna regressione nel diff di eaba4ff. Prove non eseguite (miglioria 4 non accettata).
Confermati risolti: R1, R2, R3, R4, R5, R6. Nessun finding aperto.

### Integrazione
Grep di architecture § Verifica puliti; 17 prove con file esistenti; tutti i JSON validi; SKILL.md con frontmatter valido; nessun dato personale; albero pulito sul branch `agent-office/esecuzione-singola` (nessun push).
