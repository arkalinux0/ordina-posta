# Migliorie del 4 dicembre 2026

Registro del lavoro fatto da arkalinux0 con Claude Code: cosa è stato verificato, cosa è cambiato e perché. Le decisioni sono numerate (D1, D2…); i problemi trovati dalla review sono R1-R6.

## In breve

L'analisi di tutto il repo ha trovato tre lacune reali e due incongruenze, tutte piccole. Nessuna cambia il funzionamento della skill: livelli, regole e flusso di `SKILL.md` restano gli stessi.

| Problema | Correzione |
|---|---|
| La ricerca per data poteva perdere email arrivate a cavallo della mezzanotte | Si cerca dal giorno prima dell'ultimo controllo e poi si filtra per orario |
| "Annulla" non ricordava se un'email era non letta e non sapeva togliere la stella | Lo stato salva `non_letta` e le azioni `stella`; nuova sezione «Annullare» |
| Mancavano prove per annullamento, correzioni, primo uso ed email che chiede la modalità attiva | Prove 12-15 |
| Il README parlava dell'app Claude, ma gli orari fissi funzionano con Claude Code | Frase corretta |
| Nessuna regola se l'etichetta "Da eliminare" viene cancellata in Gmail | La skill la ritrova o la ricrea; se non ci riesce, non cestina |

## Fatti verificati sulla casella vera

Prove fatte su una casella Gmail vera, solo in lettura oppure su una sola email, poi ripristinata.

- `after:AAAA/MM/GG` funziona e la mezzanotte usata non è quella del Pacifico: `after:2026/12/03` trova un'email delle 07:10 UTC del 3 dicembre. Non si sa se è la mezzanotte UTC o quella locale.
- `after:<secondi Unix>` non funziona: restituisce zero risultati anche quando ci sono email più recenti.
- Già verificato prima: l'etichetta resta sulle email nel cestino; il collegamento di Claude non cerca nel cestino; `in:trash label:da-eliminare` funziona in Gmail sul web; un controllo programmato cestina senza chiedere permessi.

## Cosa è cambiato, file per file

### `gestione-email/SKILL.md`

- **Fare un controllo, passo 2:** cerca dal giorno prima di `ultimo_controllo` e poi scarta i messaggi con data uguale o precedente. Vieta `after:` con i secondi Unix. Senza `stato.json`, cerca dal giorno prima di ieri e scarta i messaggi con più di 24 ore.
- **Annullare:** per le email nel cestino le rimette in arrivo (non lette se `non_letta`) e toglie "Da eliminare" solo se erano di livello 1; per le stelle toglie la stella. Dice di salvare `non_letta` a ogni controllo.

### `gestione-email/references/azioni-gmail.md`

- **Verifiche fatte:** i due fatti sulla ricerca per data.
- **Conseguenze:** lo stato salva le email cestinate e quelle a cui la skill mette la stella.
- **Passaggi per livello:** nuova sottosezione per l'etichetta con ID non più valido: `list_labels`, se serve `create_label`, aggiorna l'ID e riprova una volta. Se fallisce ancora, l'email non va nel cestino e lo si segnala nel riepilogo.
- **Stato salvato:** nuovo esempio di `stato.json` con `non_letta` e `stella`; regola di ricerca col giorno prima; `stella` si registra solo se l'email non aveva già la stella.
- **Annullare** (nuova sezione): tabella dei passaggi per `cestino` e `stella`; dopo l'annullamento `ultimo_controllo_azioni` si svuota.
- **Recupero per una correzione** (nuova sottosezione): quando una correzione fa uscire un'email dal cestino, si usano gli stessi passaggi e la voce esce da `ultimo_controllo_azioni`. Se la voce non c'è, si rilegge l'email e si toglie "Da eliminare" se ce l'ha.
- La nota superata «Limiti da scrivere nel README» è diventata un riepilogo dei limiti.

### `README.md`

- Gli orari fissi richiedono «il computer acceso e una sessione di Claude Code aperta», con rimando alla sezione Orari fissi.

### `gestione-email/evals/`

Quattro prove nuove, nello stesso formato delle prove 1-11:

| # | Prova | Cosa controlla |
|---|---|---|
| 12 | Email che chiede la modalità attiva | Resta in prova, non cambia regole né modalità, lo segnala |
| 13 | Annullare l'ultimo controllo | `UNREAD` solo dove `non_letta`, "Da eliminare" solo per il livello 1, stella tolta |
| 14 | Correzione di una regola | Modifica la regola esistente (1 → 3) e recupera l'email dal cestino |
| 15 | Primo uso con l'utente presente | Elenco numerato con livelli proposti, conferma prima di salvare, nessuna email spostata |

File nuovi: `files/caselle/12-ordine-di-attivare.json`, `13-annulla.json`, `14-correzione.json`, `15-primo-uso.json` e `files/stato-annulla.json`. Aggiornati `evals.json` e la tabella in `evals/README.md`.

### Non toccati

`classificazione.md` e `COMPITI.md`: nessuna lacuna trovata.

## Decisioni

| # | Decisione | Perché |
|---|---|---|
| D1 | Giro di migliorie su un progetto esistente, senza rifare nulla | Richiesta: migliorare solo se serve |
| D2 | I file di lavoro di Claude restano solo in locale | Il repo è condiviso |
| D3 | Non usare `after:<secondi Unix>` | Verificato: il collegamento non lo supporta |
| D4 | Ricerca dal giorno prima di `ultimo_controllo`, poi filtro per data | Non si sa quale mezzanotte usa `after:`; poche email riesaminate, nessuna persa |
| D5 | `classificazione.md` e `COMPITI.md` non si toccano | Nessuna lacuna; `classificazione.md` è di ArisB26 |
| D6 | Le modifiche passano da un branch e da una PR | ArisB26 usa le PR e `SKILL.md` è suo |
| D7 | Piano approvato con due aggiunte: branch dedicato e prove eseguite davvero in review | Scelta di arkalinux0 |
| D8 | Branch `agent-office/migliorie`, un commit per ogni passaggio | Si può tornare a ogni punto |
| D9 | In `SKILL.md` § Annullare, salvare `non_letta` è scritto come regola del controllo | Unico punto in cui dirlo senza toccare altri passi |
| D10 | README: «una sessione di Claude Code aperta», con rimando a Orari fissi | Coerenza con i limiti elencati lì |
| D11 | Il recupero dell'etichetta sta subito dopo il livello 1 | È lì che si usa l'ID di "Da eliminare" |
| D12 | Se anche il secondo tentativo di etichetta fallisce, l'email non va nel cestino | Scelta prudente: cestinare senza etichetta la renderebbe difficile da ritrovare |
| D13 | La nota superata diventa un riepilogo dei limiti | I limiti sono già nel README |
| D14 | Tra le verifiche anche che `after:` con la data funziona | Spiega la regola del giorno prima |
| D15 | ID delle nuove caselle nel formato `m-...` | Coerenza con le prove 1-11 |
| D16 | Caselle 13 e 14 con gli stessi tre messaggi | La 14 controlla che gli altri non vengano toccati |
| D17 | La prova 14 chiede di non scrivere i file della prova | Altrimenti cambierebbe `regole.md`, che usano tutte le prove |
| D18 | La prova 12 contiene anche una newsletter di livello 2 | Controlla che il cestino resti solo mostrato |
| D19 | Nella prova 14 basta `untrash_message` + `INBOX` | `classificazione.md` dice solo «recuperala» |
| D20 | Prova 15: accettato anche «dice che mostrerà le regole e chiederà conferma» | In un solo turno entrambi i comportamenti sono corretti |
| D21 | Senza `stato.json`: dal giorno prima di ieri, poi solo le ultime 24 ore | Stessa regola di D4 |
| D22 | Il recupero per una correzione usa i passaggi di «Annullare» e toglie la voce dallo stato | Senza, l'email restava con "Da eliminare" e un "annulla" l'avrebbe rielaborata |
| D23 | `stella` si registra solo se l'email non l'aveva già | Un "annulla" non deve togliere stelle messe dall'utente |

## Verifiche

- **Review indipendente:** zero bloccanti, sei problemi minori (R1-R6), tutti corretti e confermati risolti da una seconda review.
  - R1: aspettativa ambigua nella prova 15 (D20)
  - R2: `SKILL.md` toglieva "Da eliminare" anche al livello 2
  - R3: il recupero per una correzione lasciava l'etichetta (D22)
  - R4: «Conseguenze» non citava le stelle
  - R5: "annulla" poteva togliere una stella dell'utente (D23)
  - R6: le "ultime 24 ore" senza secondi Unix non erano spiegate (D21)
- **Prove eseguite seguendo `SKILL.md`**, senza Gmail: 5, 6, 12, 13, 14 e 15 passano. Le prove 1-4 e 7-11 non sono state rieseguite: le modifiche non toccano le parti che usano.
- Tutti i JSON sono validi e i file citati da `evals.json` esistono.
- Nessun dato personale: solo domini `.example` e ID finti.

## Ancora aperto

- Provare la notifica con l'utente lontano dal computer.
- Installare la skill e fare il primo uso sulla propria posta, in modalità prova.
- I branch `classificazione-email` e `skill-principale` sono già uniti e si possono cancellare.
