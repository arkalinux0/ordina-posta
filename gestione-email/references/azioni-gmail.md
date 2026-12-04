# Azioni su Gmail

Come la skill agisce sulla posta dopo che `classificazione.md` ha deciso il livello di un'email.

## Strumenti del collegamento Gmail

| Azione | Strumento | Note |
|---|---|---|
| Trovare un'etichetta | `list_labels` | **Prima** di crearla: se esiste già, si usa quella (vedi § Trovare o creare le etichette) |
| Creare un'etichetta | `create_label` | Solo se `list_labels` non la trova; poi si usa il suo ID salvato in `stato.json` |
| Mettere un'etichetta | `label_message` | Vuole gli ID delle etichette, non i nomi. Si possono mettere più etichette in una sola chiamata |
| Togliere un'etichetta | `unlabel_message` | Vuole l'ID dell'etichetta, non il nome |
| Cestinare | `trash_message` | Mai `trash_thread`: si agisce sul singolo messaggio |
| Stella | `label_message` con `STARRED` | |
| Ripristinare | `untrash_message` + `label_message` con `INBOX` | `untrash` da solo non la rimette in arrivo |
| Leggere un'email | `get_message` | Solo se oggetto e anteprima non bastano, e prima delle azioni dei livelli 1 e 2 |
| Cercare | `search_threads` | Non vede il cestino, vedi sotto. Restituisce fino a 5 messaggi per conversazione, ciascuno con i suoi `labelIds` |
| Leggere una conversazione | `get_thread` | Solo se `messageCount` è maggiore dei messaggi restituiti da `search_threads` |

**Meno chiamate.** Per sapere se l'utente ha risposto in una conversazione, guarda i `labelIds` dei messaggi già restituiti da `search_threads`: un messaggio con `SENT` vuol dire che ha risposto. Usa `get_thread` solo se la conversazione ha più messaggi di quelli restituiti.

## Verifiche fatte (4 dicembre 2026)

Prove su una sola newsletter promozionale.

- **L'etichetta resta nel cestino: sì.** Dopo `trash_message`, l'email ha sia `Da eliminare` sia `TRASH`.
- **Il collegamento di Claude non cerca nel cestino.** `search_threads` con `in:trash`, `in:anywhere` o `includeTrash: true` restituisce zero risultati anche con 62 email nel cestino. Un'email cestinata si raggiunge solo con il suo ID.
- **Gmail sul web esclude il cestino** dalle ricerche e dalla vista dell'etichetta. Bisogna cercare `in:trash label:da-eliminare`, non solo `label:da-eliminare`.
- [x] **La ricerca `in:trash label:da-eliminare` in Gmail sul web trova l'email: sì** (confermato dall'utente).
- [x] **Ripristino corretto:** dopo `untrash_message` e `label_message` con `INBOX`, l'email è tornata in arrivo, ma risultava letta: `UNREAD` va rimesso a mano (vedi "Stato salvato").
- **`after:` con la data funziona.** `search_threads` con `after:2026/12/03` trova un'email delle 07:10 UTC del 3 dicembre: la mezzanotte usata non è quella del Pacifico. Non si sa se è quella UTC o quella del fuso dell'utente. La skill oggi non lo usa.
- **`after:` con i secondi Unix non funziona.** `search_threads` con `after:1796320800` restituisce zero risultati anche quando ci sono email più recenti. Non va usato.

### Etichetta "Esaminata"

- [x] **`create_label` accetta `labelListVisibility` e `messageListVisibility`: sì.** Con `LABEL_HIDE` e `HIDE` l'etichetta "Esaminata" è stata creata, con ID `Label_2`.
- [x] **`-label:esaminata` esclude le email con l'etichetta nascosta: sì.** Un mittente promozionale aveva 28 email in arrivo; con `-label:esaminata` la ricerca ne trova 27, perché una aveva l'etichetta.
- [x] **Il nome nella ricerca: funzionano sia `label:esaminata` sia `label:Esaminata`.** La skill usa il minuscolo.
- [x] **Aspetto in Gmail sul web** (confermato dall'utente con uno screenshot): "Esaminata" non compare tra le etichette della colonna a sinistra, ma solo aprendo «Altro» («More»); nella lista delle email l'etichetta non si vede accanto all'oggetto; la ricerca `label:esaminata` trova l'email.

Non resta nessun punto da verificare.

### Conseguenze

1. Ogni esecuzione salva le azioni fatte, cioè le email che cestina e quelle a cui mette la stella (vedi "Stato salvato"), così l'utente può chiedere di annullare.
2. L'eliminazione definitiva la fa l'utente da Gmail sul web, con la ricerca qui sopra. La skill gliela ricorda nel report.
3. "Esaminata" si può mettere su tutte le email senza ingombrare Gmail, e al rilancio la ricerca la legge in modo affidabile.

## Etichette

| Etichetta | Visibilità | Su quali email | Quando |
|---|---|---|---|
| "Esaminata" | nascosta (`LABEL_HIDE`, `HIDE`) | **tutte** le email esaminate: livelli 1, 2, 3, 4 e dubbie | Subito dopo aver deciso, insieme alle azioni del livello |
| "Da decidere" | visibile (`LABEL_SHOW`, `SHOW`), così l'utente le vede anche in Gmail | solo le dubbie | Insieme a "Esaminata" |
| "Da eliminare" | visibile | livello 1 | Prima del cestino |

In modalità prova non si mette nessuna di queste tre etichette: il report dice quali metterebbe.

## Passaggi per livello

Prima di ogni azione distruttiva (livelli 1 e 2), la skill rilegge l'email con `get_message` e **salta** se:
- ha già `STARRED`;
- la conversazione contiene un messaggio con `SENT`, cioè l'utente ha risposto (vedi "Meno chiamate");
- il livello non viene da una regola salvata (caso dubbio: si tratta come una dubbia, vedi sotto).

| Livello | Passaggi |
|---|---|
| 1. Inutile | Un solo `label_message` con gli ID di "Da eliminare" ed "Esaminata", poi `trash_message` |
| 2. Poco importante | `label_message` con l'ID di "Esaminata", poi `trash_message` |
| 3. Normale | `label_message` con l'ID di "Esaminata". Nessun'altra azione |
| 4. Importante | `label_message` con `STARRED` e l'ID di "Esaminata". Nessun altro avviso: l'email va in cima al report |
| Dubbia | `label_message` con gli ID di "Esaminata" e "Da decidere". Nessun'altra azione: resta in arrivo e va nel report in "Da decidere" |

Nei livelli 1 e 2 l'ordine conta: prima le etichette, poi il cestino.

Se "Esaminata" non si riesce a mettere nemmeno dopo il recupero (vedi § ID non più valido), l'email resta senza: alla prossima esecuzione verrà esaminata di nuovo. Segnalalo nel report.

In modalità prova non si fa nessuna di queste azioni, etichette comprese: la skill dice solo cosa farebbe.

## Trovare o creare le etichette

Vale per "Da eliminare", "Esaminata" e "Da decidere".

1. Se `stato.json` ha l'ID dell'etichetta, usalo.
2. Se non ce l'ha (prima esecuzione, oppure dopo una reinstallazione), cerca l'etichetta per nome con `list_labels`. Se esiste già, usa quella: **non** crearne un'altra.
3. Solo se manca, creala con `create_label`:
   - "Da eliminare": `displayName` "Da eliminare";
   - "Esaminata": `displayName` "Esaminata", `labelListVisibility` `LABEL_HIDE`, `messageListVisibility` `HIDE`;
   - "Da decidere": `displayName` "Da decidere", `labelListVisibility` `LABEL_SHOW`, `messageListVisibility` `SHOW`.
4. Salva l'ID in `stato.json` (`id_etichetta_da_eliminare`, `id_etichetta_esaminata`, `id_etichetta_da_decidere`). Gli ID servono solo a evitare la ricerca a ogni esecuzione.

In modalità prova non si crea nulla: se l'etichetta non c'è, di' che la cercheresti e, se manca, la creeresti.

### ID non più valido

L'utente può cancellare un'etichetta da Gmail. Allora `label_message` fallisce con l'ID salvato. In questo caso:

1. cerca l'etichetta per nome con `list_labels`;
2. se non c'è, ricreala con `create_label`, con la visibilità della tabella qui sopra;
3. salva il nuovo ID in `stato.json`;
4. riprova `label_message` una volta sola.

Se fallisce di nuovo, segnalalo nel report. Se l'etichetta era "Da eliminare", non cestinare l'email.

## Etichetta "Esaminata"

Serve a non riesaminare le email già viste: al rilancio basta leggere l'etichetta.

- **Quando si mette.** Su tutte le email esaminate, livelli 1, 2, 3, 4 e dubbie, insieme alle azioni del livello (vedi § Passaggi per livello).
- **Ricerca delle email nuove.** L'esecuzione cerca `in:inbox -label:esaminata` con `search_threads`, `pageSize` 50, seguendo `pageToken` fino all'ultima pagina, come in `SKILL.md` § Eseguire.
- **Già esaminate.** Le email con "Esaminata" e senza "Da decidere" non si toccano e non si leggono: si contano soltanto. Il conteggio si fa **all'inizio**, insieme alle altre ricerche e prima di mettere qualsiasi etichetta: la ricerca `in:inbox label:esaminata -label:da-decidere` serve solo per il suo `resultCountEstimate` (N), che si tiene per il report. Il report lo dice dopo «Lasciate in arrivo»: «Già esaminate e saltate: circa N». In fondo, una riga ricorda che «riesamina tutto» le riguarda. Con «riesamina tutto» questa ricerca non si fa.
- **Conversazioni ricomparse.** `search_threads` restituisce conversazioni intere: se una conversazione ricompare per un messaggio nuovo, i suoi messaggi che hanno già "Esaminata" si saltano e non si contano tra gli esaminati, tranne quando si riesamina tutto.
- **Riesamina tutto.** Se `stato.json` ha `"riesamina_tutto": true`, oppure l'utente chiede «riesamina tutto», cerca `in:inbox` ed esamina tutte le email, comprese quelle con "Esaminata" e le dubbie in sospeso. Le etichette già presenti restano; se una dubbia ora ha una regola, applica il livello e togli "Da decidere". A fine esecuzione `riesamina_tutto` torna `false`.
- **Quando si mette `riesamina_tutto: true`.** Dopo che l'utente aggiunge o cambia una regola (correzioni, decisione delle email dubbie, modifica delle regole) e dopo un «annulla». Così una regola nuova vale anche per le email già esaminate, alla prossima esecuzione. In modalità prova non si scrive: di' che lo metteresti.
- **Modalità prova.** Non mette etichette, ma salta le email che hanno già "Esaminata" (messe da esecuzioni attive precedenti), come in modalità attiva. Il report dice quali etichette metterebbe in modalità attiva.
- **Casella da file JSON (prove).** Un messaggio con l'ID di `id_etichetta_esaminata` in `labelIds` conta come già esaminato.

## Etichetta "Da decidere"

Segna le email dubbie. È visibile, così l'utente le trova anche in Gmail.

- **Quando si mette.** Sulle dubbie, insieme a "Esaminata", con un solo `label_message`.
- **Dubbie in sospeso al rilancio.** Oltre alle email nuove, l'esecuzione cerca `in:inbox label:da-decidere`, tutte le pagine. Queste email **non si riesaminano**: si leggono solo mittente e oggetto dai risultati della ricerca (niente `get_message`) e si elencano nel report in "Da decidere", con un livello proposto. Non si contano tra le email esaminate. La ricerca restituisce conversazioni intere: nel report vanno **solo i messaggi che hanno l'ID di "Da decidere" nei loro `labelIds`**, non gli altri messaggi della stessa conversazione.
- **Se nel frattempo c'è una regola.** Se una regola salvata copre una dubbia in sospeso (per mittente o oggetto), applica le azioni del livello e togli "Da decidere" con `unlabel_message`; "Esaminata" resta. Per i livelli 1 e 2 valgono i controlli di § Passaggi per livello.
- **Quando l'utente decide.** Salva la regola (vedi `classificazione.md` § Email dubbie), applica le azioni del livello, togli "Da decidere" con `unlabel_message` e lascia "Esaminata". Poi `riesamina_tutto: true`. Le correzioni di un'email dubbia seguono gli stessi passi.
- **Modalità prova.** Non mette né toglie "Da decidere": dice cosa farebbe. Le dubbie in sospeso si leggono e si elencano come in modalità attiva.
- **Casella da file JSON (prove).** Un messaggio con l'ID di `id_etichetta_da_decidere` in `labelIds` è una dubbia in sospeso.

## Esecuzione interrotta

Se la sessione si chiude a metà, le email già etichettate non vengono riesaminate al rilancio: l'esecuzione riprende da sola dalle altre. Perché anche «annulla» funzioni dopo un'interruzione, `stato.json` si aggiorna ogni 50 email esaminate (vedi § Stato salvato).

## Stato salvato

File `~/.claude/gestione-email/stato.json`, accanto a `regole.md` (vedi `classificazione.md`), mai nel repo:

```json
{
  "ultimo_controllo": "2026-12-04T11:00:00Z",
  "id_etichetta_da_eliminare": "Label_1",
  "id_etichetta_esaminata": "Label_2",
  "id_etichetta_da_decidere": "Label_3",
  "riesamina_tutto": false,
  "ultimo_controllo_azioni": [
    { "id": "18f0000000000abc", "livello": 1, "azione": "cestino", "non_letta": true },
    { "id": "18f0000000000def", "livello": 2, "azione": "cestino", "non_letta": false },
    { "id": "18f0000000000123", "livello": 4, "azione": "stella" }
  ]
}
```

- `ultimo_controllo`: quando è stata l'ultima esecuzione. È **solo informativo**: non serve per la ricerca, che legge le etichette (vedi § Etichetta "Esaminata").
- `id_etichetta_da_eliminare`, `id_etichetta_esaminata`, `id_etichetta_da_decidere`: gli ID delle tre etichette. Se mancano, vedi § Trovare o creare le etichette.
- `riesamina_tutto`: se `true`, la prossima esecuzione esamina anche le email con "Esaminata"; torna `false` solo alla fine di un'esecuzione completa. Se manca, vale `false`.
- `ultimo_controllo_azioni`: le azioni dell'esecuzione in corso o dell'ultima, per "annulla" (vedi sotto). **All'inizio di ogni esecuzione riparte vuota.** Con molte email può essere lunga: va bene. Le etichette "Esaminata" e "Da decidere" non si registrano qui.
- `azione`: `cestino` oppure `stella`.
- `stella` si registra solo se l'email non aveva già `STARRED`: così l'annullamento non toglie una stella messa dall'utente.
- `non_letta`: solo per `cestino`; vero se l'email aveva `UNREAD` prima del cestino. Serve perché, nella prova, dopo il ripristino l'email risultava letta e `UNREAD` è stato rimesso a mano.

**Quando si scrive.** In modalità attiva, `stato.json` si aggiorna **ogni 50 email esaminate** (si aggiungono le nuove azioni a `ultimo_controllo_azioni` e gli ID delle etichette trovate o create) e alla fine dell'esecuzione (con `ultimo_controllo` e `riesamina_tutto: false`). Così, se la sessione si chiude a metà, «annulla» trova comunque le azioni fatte fino all'ultimo salvataggio. In modalità prova non si scrive mai.

## Annullare

Quando l'utente chiede di annullare l'ultima esecuzione, per ogni voce di `ultimo_controllo_azioni`:

| `azione` | Passaggi |
|---|---|
| `cestino` | `untrash_message`, poi `label_message` con `INBOX` (e `UNREAD` se `non_letta`), poi, se livello 1, `unlabel_message` con l'ID di "Da eliminare" |
| `stella` | `unlabel_message` con `STARRED` |

Dopo l'annullamento `ultimo_controllo_azioni` si svuota, così un secondo "annulla" non fa nulla, e si mette `riesamina_tutto: true`.

L'annullamento **non** toglie "Esaminata": le email ripristinate la tengono, e con `riesamina_tutto: true` la prossima esecuzione riesamina comunque tutta la posta in arrivo.

La riga `stella` toglie la stella senza controlli perché la voce esiste solo se la stella l'ha messa la skill (vedi "Stato salvato").

### Recupero per una correzione

Quando una correzione dell'utente (vedi `classificazione.md` § Correzioni) fa recuperare un'email dal cestino:

1. usa gli stessi passaggi della riga `cestino` della tabella qui sopra, compreso `UNREAD` se `non_letta` e, se era di livello 1, `unlabel_message` con l'ID di "Da eliminare". Se l'email non è in `ultimo_controllo_azioni` (viene da un'esecuzione precedente), rileggila con `get_message` e togli "Da eliminare" se ce l'ha;
2. se c'è, togli la sua voce da `ultimo_controllo_azioni`, così un "annulla" successivo non la ripristina una seconda volta.

"Esaminata" resta sull'email recuperata.
