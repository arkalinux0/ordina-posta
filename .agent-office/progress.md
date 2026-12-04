# Avanzamento

**Fase:** Completato (ciclo 2)

Il ciclo 1 (esecuzione singola) è completato: storia nel commit 7775170.

## Task

| ID | Task | Stato | File / note |
|----|------|-------|-------------|
| 1.1 | SKILL.md | fatto | § Eseguire in 7 passi (etichette, salvataggio ogni 50); grep puliti |
| 1.2 | classificazione.md | fatto | dubbie con "Esaminata"+"Da decidere", decisione in 4 passi |
| 1.3 | azioni-gmail.md | fatto | § Etichette, § Trovare o creare le etichette, recupero unico per le tre; verifiche spuntate. La nota del builder su SKILL.md era superata: SKILL.md è già allineato (controllato) |
| 2.1 | Prove | fatto | 18 prove, nuova 18 con stato-dubbie.json; JSON validi, grep puliti. Prova 18 senza controllo su «Già esaminate» (ora risolto da D50) |
| 3.1 | README | fatto | sezione «Le etichette "Esaminata" e "Da decidere"» |

## Review

### Review iniziale (ciclo 2)
Esito: NON CONVERGE · bloccanti aperti: 1
Verifiche: grep puliti; JSON validi; id 1-18; percorsi esistenti; `id_etichetta_da_decidere` presente ovunque; ricerche uguali in SKILL.md e azioni-gmail.md; albero pulito. Prove non eseguite.

| ID | Gravità | Dove | Problema | Rif. | Stato |
|----|---------|------|----------|------|-------|
| R1 | bloccante | gestione-email/evals/evals.json:165-166 (prova 10) | «livello 2 … (solo cestino)» contraddice C2.1 e il controllo alla riga 172; riga 165 «(etichetta Label_1, poi cestino)» → «Label_1 ed "Esaminata" in un solo label_message, poi cestino», come nelle prove 1, 9, 16. Livello 2: «"Esaminata", poi cestino». | C2.1, C2.9 | corretto |
| R2 | minore | gestione-email/SKILL.md:88, references/azioni-gmail.md:111 | Il conteggio «Già esaminate e saltate» va fatto all'inizio, prima di mettere etichette (C2.11). | C2.11 | corretto |
| R3 | minore | README.md:11-13 | Tabella dei livelli: livello 3 «Non fa nulla» e livelli 1-2 senza "Esaminata": aggiungere che ogni email esaminata riceve anche l'etichetta nascosta "Esaminata" (dubbie anche "Da decidere"). | C2.1 | corretto |
| R4 | minore | gestione-email/SKILL.md:39, references/azioni-gmail.md:123 | Dubbie in sospeso: nel report solo i messaggi con "Da decidere", non gli altri della conversazione (C2.11). | C2.11 | corretto |

### Giro 1 (ciclo 2)
Esito: CONVERGE · bloccanti aperti: 0
Confermati risolti: R1, R2, R3, R4. Nessun finding aperto; nessuna regressione.

### Integrazione (ciclo 2)
Grep puliti (ammessa «notifiche dei social»); 18 prove con file esistenti; JSON validi; frontmatter valido; nessun dato personale. Branch portato su `main` con fast-forward e push, su richiesta dell'utente («fai pure» per il ciclo precedente, stessa modalità).
