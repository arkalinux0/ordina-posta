# Azioni su Gmail

Come la skill agisce sulla posta dopo che `classificazione.md` ha deciso il livello di un'email.

## Strumenti del collegamento Gmail

| Azione | Strumento | Note |
|---|---|---|
| Creare un'etichetta | `create_label` | Una volta sola; poi si usa il suo ID salvato in `stato.json` |
| Trovare un'etichetta | `list_labels` | Serve se l'ID salvato non vale più |
| Mettere un'etichetta | `label_message` | Vuole l'ID dell'etichetta, non il nome |
| Togliere un'etichetta | `unlabel_message` | Vuole l'ID dell'etichetta, non il nome |
| Cestinare | `trash_message` | Mai `trash_thread`: si agisce sul singolo messaggio |
| Stella | `label_message` con `STARRED` | |
| Ripristinare | `untrash_message` + `label_message` con `INBOX` | `untrash` da solo non la rimette in arrivo |
| Leggere un'email | `get_message` | |
| Leggere una conversazione | `get_thread` | Serve se ha più di 5 messaggi |
| Cercare | `search_threads` | Non vede il cestino, vedi sotto |

## Verifiche fatte (4 dicembre 2026)

Prova su una sola newsletter promozionale.

- **L'etichetta resta nel cestino: sì.** Dopo `trash_message`, l'email ha sia `Da eliminare` sia `TRASH`.
- **Il collegamento di Claude non cerca nel cestino.** `search_threads` con `in:trash`, `in:anywhere` o `includeTrash: true` restituisce zero risultati anche con 62 email nel cestino. Un'email cestinata si raggiunge solo con il suo ID.
- **Gmail sul web esclude il cestino** dalle ricerche e dalla vista dell'etichetta. Bisogna cercare `in:trash label:da-eliminare`, non solo `label:da-eliminare`.
- [x] **La ricerca `in:trash label:da-eliminare` in Gmail sul web trova l'email: sì** (confermato dall'utente).
- [x] **Ripristino corretto:** dopo `untrash_message` e `label_message` con `INBOX`, l'email è tornata in arrivo, ma risultava letta: `UNREAD` va rimesso a mano (vedi "Stato salvato").
- **`after:` con la data funziona.** `search_threads` con `after:2026/12/03` trova un'email delle 07:10 UTC del 3 dicembre: la mezzanotte usata non è quella del Pacifico. Non si sa se è quella UTC o quella del fuso dell'utente. La skill oggi non lo usa.
- **`after:` con i secondi Unix non funziona.** `search_threads` con `after:1796320800` restituisce zero risultati anche quando ci sono email più recenti. Non va usato.

### Conseguenze

1. Ogni esecuzione salva le azioni fatte, cioè le email che cestina e quelle a cui mette la stella (vedi "Stato salvato"), così l'utente può chiedere di annullare.
2. L'eliminazione definitiva la fa l'utente da Gmail sul web, con la ricerca qui sopra. La skill gliela ricorda nel report.

### Da verificare alla prima esecuzione attiva

Punti sull'etichetta "Esaminata" non ancora provati sul collegamento. Alla prima esecuzione attiva, annota qui l'esito di ciascuno.

- [ ] **`create_label` accetta `labelListVisibility` e `messageListVisibility`.** Se li rifiuta, crea l'etichetta senza e segnalalo nel report. Esito: da annotare.
- [ ] **`-label:esaminata` esclude le email con l'etichetta nascosta.** Controlla che `search_threads` con `in:inbox -label:esaminata` non restituisca le email appena etichettate. Esito: da annotare.
- [ ] **Come va scritto il nome nella ricerca.** Verifica che `label:esaminata` (minuscolo) trovi l'etichetta "Esaminata"; se no, prova `label:Esaminata`. Esito: da annotare.

## Passaggi per livello

Prima di ogni azione distruttiva (livelli 1 e 2), la skill rilegge l'email con `get_message` e **salta** se:
- ha già `STARRED`;
- la conversazione contiene un messaggio con `SENT`, cioè l'utente ha risposto;
- il livello non viene da una regola salvata (caso dubbio: nessuna azione, l'email va nel report in "Da decidere").

| Livello | Passaggi |
|---|---|
| 1. Inutile | `label_message` con l'ID di "Da eliminare", poi `trash_message`. Se l'etichetta non esiste, crearla prima. |
| 2. Poco importante | `trash_message` |
| 3. Normale | Nessuna azione sulla posta; poi "Esaminata" (vedi sotto) |
| 4. Importante | `label_message` con `STARRED`, poi "Esaminata". Nessun altro avviso: l'email va in cima al report |

L'ordine nel livello 1 conta: prima l'etichetta, poi il cestino.

Le email dubbie non ricevono nessuna azione, nemmeno "Esaminata": restano in arrivo e tornano nel report finché l'utente non decide.

In modalità prova non si fa nessuna di queste azioni, etichette comprese: la skill dice solo cosa farebbe.

### Etichetta "Da eliminare" con ID non più valido

L'utente può cancellare l'etichetta da Gmail. Allora `label_message` fallisce con l'ID salvato in `id_etichetta_da_eliminare`. In questo caso:

1. cerca l'etichetta "Da eliminare" con `list_labels`;
2. se non c'è, ricreala con `create_label`;
3. salva il nuovo ID in `id_etichetta_da_eliminare`;
4. riprova `label_message` una volta sola.

Se fallisce di nuovo, non cestinare l'email e segnalalo nel report.

## Etichetta "Esaminata"

Serve a non riesaminare a ogni esecuzione le email già classificate che restano in arrivo.

- **Creazione.** La prima volta che serve, `create_label` con `displayName` "Esaminata", `labelListVisibility` `LABEL_HIDE` e `messageListVisibility` `HIDE`, così non ingombra Gmail (parametri da verificare, vedi § Verifiche fatte, "Da verificare alla prima esecuzione attiva"). Salva l'ID in `stato.json` come `id_etichetta_esaminata`. Se `stato.json` non ha questo campo, l'etichetta va creata (in modalità prova: di' che la creeresti).
- **Quando si mette.** Con `label_message` e l'ID di `id_etichetta_esaminata`, sulle email di livello 3 e 4, dopo le loro azioni. **Mai** sulle dubbie (devono tornare nel report) né sui livelli 1 e 2 (vanno nel cestino).
- **Ricerca.** L'esecuzione cerca `in:inbox -label:esaminata` con `search_threads`, come in `SKILL.md` § Eseguire. Eccezione: se `stato.json` ha `"riesamina_tutto": true`, oppure l'utente chiede «riesamina tutto», cerca `in:inbox` ed esamina anche le email con l'etichetta. A fine esecuzione `riesamina_tutto` torna `false`.
- **Quando si mette `riesamina_tutto: true`.** Dopo che l'utente aggiunge o cambia una regola (correzioni, decisione delle email dubbie, modifica delle regole) e dopo un «annulla». Così una regola nuova vale anche per le email già esaminate, alla prossima esecuzione.
- **Report.** Se delle email sono state saltate perché già esaminate, il report lo dice dopo «Lasciate in arrivo»: «Già esaminate e saltate: circa N», con N preso da `resultCountEstimate` di `in:inbox label:esaminata`. In fondo, una riga ricorda che «riesamina tutto» le riguarda.
- **Modalità prova.** Non mette etichette, ma salta le email che hanno già "Esaminata" (messe da esecuzioni attive precedenti), come in modalità attiva. Il report dice che in modalità attiva metterebbe "Esaminata".
- **Casella da file JSON (prove).** Un messaggio con l'ID di `id_etichetta_esaminata` in `labelIds` conta come etichettato.

### Etichetta "Esaminata" con ID non più valido

Stesso recupero di "Da eliminare": se `label_message` fallisce con l'ID salvato in `id_etichetta_esaminata`,

1. cerca l'etichetta "Esaminata" con `list_labels`;
2. se non c'è, ricreala con `create_label`, nascosta come sopra;
3. salva il nuovo ID in `id_etichetta_esaminata`;
4. riprova `label_message` una volta sola.

Se fallisce di nuovo, lascia l'email senza etichetta (alla prossima esecuzione verrà esaminata di nuovo) e segnalalo nel report.

## Stato salvato

File `~/.claude/gestione-email/stato.json`, accanto a `regole.md` (vedi `classificazione.md`), mai nel repo:

```json
{
  "ultimo_controllo": "2026-12-04T11:00:00Z",
  "id_etichetta_da_eliminare": "Label_1",
  "id_etichetta_esaminata": "Label_2",
  "riesamina_tutto": false,
  "ultimo_controllo_azioni": [
    { "id": "18f0000000000abc", "livello": 1, "azione": "cestino", "non_letta": true },
    { "id": "18f0000000000def", "livello": 2, "azione": "cestino", "non_letta": false },
    { "id": "18f0000000000123", "livello": 4, "azione": "stella" }
  ]
}
```

- `ultimo_controllo`: quando è finita l'ultima esecuzione. È **solo informativo**: non serve per la ricerca, che prende sempre tutta la posta in arrivo non ancora esaminata (vedi § Etichetta "Esaminata").
- `id_etichetta_da_eliminare` e `id_etichetta_esaminata`: gli ID delle due etichette. Se mancano, l'etichetta si crea la prima volta che serve.
- `riesamina_tutto`: se `true`, la prossima esecuzione esamina anche le email con "Esaminata"; a fine esecuzione torna `false`. Se manca, vale `false`.
- `ultimo_controllo_azioni`: le azioni dell'ultima esecuzione, per "annulla" (vedi sotto). Con molte email può essere lunga: va bene. "Esaminata" non si registra qui.
- `azione`: `cestino` oppure `stella`.
- `stella` si registra solo se l'email non aveva già `STARRED`: così l'annullamento non toglie una stella messa dall'utente.
- `non_letta`: solo per `cestino`; vero se l'email aveva `UNREAD` prima del cestino. Serve perché, nella prova, dopo il ripristino l'email risultava letta e `UNREAD` è stato rimesso a mano.
- `stato.json` si aggiorna alla fine di ogni esecuzione in modalità attiva. In modalità prova non si scrive.

## Annullare

Quando l'utente chiede di annullare l'ultima esecuzione, per ogni voce di `ultimo_controllo_azioni`:

| `azione` | Passaggi |
|---|---|
| `cestino` | `untrash_message`, poi `label_message` con `INBOX` (e `UNREAD` se `non_letta`), poi, se livello 1, `unlabel_message` con l'ID di "Da eliminare" |
| `stella` | `unlabel_message` con `STARRED` |

Dopo l'annullamento `ultimo_controllo_azioni` si svuota, così un secondo "annulla" non fa nulla, e si mette `riesamina_tutto: true`.

L'annullamento **non** toglie "Esaminata": con `riesamina_tutto: true` la prossima esecuzione riesamina comunque tutta la posta in arrivo.

La riga `stella` toglie la stella senza controlli perché la voce esiste solo se la stella l'ha messa la skill (vedi "Stato salvato").

### Recupero per una correzione

Quando una correzione dell'utente (vedi `classificazione.md` § Correzioni) fa recuperare un'email dal cestino:

1. usa gli stessi passaggi della riga `cestino` della tabella qui sopra, compreso `UNREAD` se `non_letta` e, se era di livello 1, `unlabel_message` con l'ID di "Da eliminare". Se l'email non è in `ultimo_controllo_azioni` (viene da un'esecuzione precedente), rileggila con `get_message` e togli "Da eliminare" se ce l'ha;
2. se c'è, togli la sua voce da `ultimo_controllo_azioni`, così un "annulla" successivo non la ripristina una seconda volta.
