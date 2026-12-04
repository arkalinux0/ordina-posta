# WBS — autogestione: esecuzione singola

**Obiettivo:** la skill si lancia a mano in una sessione, esamina tutta la posta in arrivo non ancora esaminata senza fare domande, poi dice «Finito» con un report (in chat e su file); niente notifiche e niente orari fissi.

Tutte le foglie seguono `architecture.md` (§ Cosa si toglie, § Contratti, § Etichetta "Esaminata", § Report salvato su file). Ogni foglia possiede solo i suoi file.

## 1. Skill

- **1.1 Flusso di esecuzione in SKILL.md**
  - dipende da: —
  - output: `gestione-email/SKILL.md`
  - fatto quando: `description` del frontmatter senza «avvisa» e senza «programmare i controlli», e dice che si lancia a mano e lavora su tutta la posta in arrivo (anche «riesamina tutto» tra le richieste che la attivano); § Fare un controllo sostituita da § Eseguire come nel contratto, con la ricerca `in:inbox -label:esaminata` e l'eccezione per riesaminare tutto; § Riepilogo sostituita da § Report con il modello del contratto, la riga «Già esaminate e saltate» e il salvataggio su file; tolti «non inviare notifiche», «controllo a orari fissi», "Da chiedere" e ogni regola di ricerca incrementale; § Modalità prova e attiva dice che in prova non si mettono etichette (nemmeno "Esaminata") e che il report su file si scrive con `-prova.md` (tranne con casella da file JSON); § Annullare aggiunge `riesamina_tutto: true`.
- **1.2 Classificazione senza "Da chiedere" né orari fissi**
  - dipende da: —
  - output: `gestione-email/references/classificazione.md`
  - fatto quando: l'esempio di `regole.md` non ha più la sezione "Da chiedere" né il punto che la descrive; § Email dubbie come nel contratto (e dopo la decisione dell'utente si mette `riesamina_tutto: true`); § Primo uso come nel contratto; § Correzioni aggiunge un passo: dopo aver cambiato o aggiunto una regola, metti `riesamina_tutto: true` in `stato.json` (vedi `azioni-gmail.md`); livelli, regole, eccezioni ed email protette invariati.
- **1.3 Azioni su Gmail senza notifiche né orari fissi, con "Esaminata"**
  - dipende da: —
  - output: `gestione-email/references/azioni-gmail.md`
  - fatto quando: tabella dei livelli come nel contratto (livello 4 senza notifica; livelli 3 e 4 con "Esaminata"); sezioni «Notifiche» e «Controllo a orari fissi» tolte; nuova sezione per l'etichetta "Esaminata" come in architecture.md (creazione nascosta, quando si mette, ricerca, `riesamina_tutto`, ID non valido); § Stato salvato con il nuovo `stato.json` (`ultimo_controllo` solo informativo, `id_etichetta_esaminata`, `riesamina_tutto`), senza regole di ricerca dal giorno prima; § Annullare mette `riesamina_tutto: true` e non toglie "Esaminata"; recupero per una correzione, etichetta "Da eliminare" con ID non valido e § Verifiche fatte restano (si possono tenere i fatti su `after:`; si tolgono i punti sul controllo programmato e sulla notifica).

## 2. Prove

- **2.1 Prove aggiornate e nuove**
  - dipende da: —
  - output: `gestione-email/evals/evals.json`, `gestione-email/evals/README.md`, `gestione-email/evals/files/regole.md`, `gestione-email/evals/files/stato-esaminata.json`, `gestione-email/evals/files/stato-riesamina.json`, `gestione-email/evals/files/caselle/10-tante-email.json`, `11-report-prova.json`, `16-gia-esaminate.json`; cancella `gestione-email/evals/files/caselle/10-primo-uso-programmato.json` e `11-dubbia-programmato.json`
  - fatto quando: prove 3, 9, 10, 11 e nuove 16, 17 come in architecture.md § Prove; `regole.md` delle prove senza "Da chiedere"; nessuna prova parla di notifiche, orari fissi o "Da chiedere"; i controlli JSON, percorsi e id (ora 1-17) di architecture.md § Verifica passano.

## 3. Documenti del repo

- **3.1 README per autogestione**
  - dipende da: —
  - output: `README.md`; cancella `COMPITI.md` e `MIGLIORIE.md`
  - fatto quando: README come in architecture.md § Documenti del repo, che spiega anche l'etichetta nascosta "Esaminata" con «riesamina tutto» e dove si trovano i report salvati; nessun riferimento a orari fissi, notifiche, `COMPITI.md`, `MIGLIORIE.md` o al clone di Porogetto_duo per l'installazione.

## Ondate di build

1. 1.1 · 1.2 · 1.3 · 2.1 · 3.1
