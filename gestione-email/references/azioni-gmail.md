# Azioni su Gmail

Come la skill agisce sulla posta dopo che `classificazione.md` ha deciso il livello di un'email.

## Strumenti del collegamento Gmail

| Azione | Strumento | Note |
|---|---|---|
| Creare l'etichetta | `create_label` | Una volta sola; poi si usa il suo ID da `list_labels` |
| Mettere un'etichetta | `label_message` | Vuole l'ID dell'etichetta, non il nome |
| Cestinare | `trash_message` | Mai `trash_thread`: si agisce sul singolo messaggio |
| Stella | `label_message` con `STARRED` | |
| Ripristinare | `untrash_message` + `label_message` con `INBOX` | `untrash` da solo non la rimette in arrivo |
| Leggere un'email | `get_message` | |
| Cercare | `search_threads` | Non vede il cestino, vedi sotto |

## Verifiche fatte (4 dicembre 2026)

Prova su una sola newsletter promozionale.

- **L'etichetta resta nel cestino: sì.** Dopo `trash_message`, l'email ha sia `Da eliminare` sia `TRASH`.
- **Il collegamento di Claude non cerca nel cestino.** `search_threads` con `in:trash`, `in:anywhere` o `includeTrash: true` restituisce zero risultati anche con 62 email nel cestino. Un'email cestinata si raggiunge solo con il suo ID.
- **Gmail sul web esclude il cestino** dalle ricerche e dalla vista dell'etichetta. Bisogna cercare `in:trash label:da-eliminare`, non solo `label:da-eliminare`.
- [x] **La ricerca `in:trash label:da-eliminare` in Gmail sul web trova l'email: sì** (confermato dall'utente).
- **`after:` con la data funziona.** `search_threads` con `after:2026/12/03` trova un'email delle 07:10 UTC del 3 dicembre: la mezzanotte usata non è quella del Pacifico. Non si sa se è quella UTC o quella del fuso dell'utente.
- **`after:` con i secondi Unix non funziona.** `search_threads` con `after:1796320800` restituisce zero risultati anche quando ci sono email più recenti. Non va usato.

### Conseguenze

1. Ogni controllo salva le azioni fatte, cioè le email che cestina e quelle a cui mette la stella (vedi "Stato salvato"), così l'utente può chiedere di annullare.
2. L'eliminazione definitiva la fa l'utente da Gmail sul web, con la ricerca qui sopra. La skill gliela ricorda nel riepilogo.

## Passaggi per livello

Prima di ogni azione distruttiva (livelli 1 e 2), la skill rilegge l'email con `get_message` e **salta** se:
- ha già `STARRED`;
- la conversazione contiene un messaggio con `SENT`, cioè l'utente ha risposto;
- il livello non viene da una regola salvata (caso dubbio: si chiede all'utente).

| Livello | Passaggi |
|---|---|
| 1. Inutile | `label_message` con l'ID di "Da eliminare", poi `trash_message`. Se l'etichetta non esiste, crearla prima. |
| 2. Poco importante | `trash_message` |
| 3. Normale | Nessuna azione |
| 4. Importante | `label_message` con `STARRED`, poi notifica |

L'ordine nel livello 1 conta: prima l'etichetta, poi il cestino.

### Etichetta "Da eliminare" con ID non più valido

L'utente può cancellare l'etichetta da Gmail. Allora `label_message` fallisce con l'ID salvato in `id_etichetta_da_eliminare`. In questo caso:

1. cerca l'etichetta "Da eliminare" con `list_labels`;
2. se non c'è, ricreala con `create_label`;
3. salva il nuovo ID in `id_etichetta_da_eliminare`;
4. riprova `label_message` una volta sola.

Se fallisce di nuovo, non cestinare l'email e segnalalo nel riepilogo.

## Notifiche

In Claude Code si usa `PushNotification`, che manda una notifica sul desktop e sul telefono se Remote Control è collegato. Non parte se l'utente sta già guardando il terminale.

Se la notifica non parte, l'email importante compare comunque in cima al riepilogo, quindi non si perde.

- [ ] Da provare con l'utente lontano dal computer.

## Stato salvato

File `~/.claude/gestione-email/stato.json`, accanto a `regole.md` (vedi `classificazione.md`), mai nel repo:

```json
{
  "ultimo_controllo": "2026-12-04T11:00:00Z",
  "id_etichetta_da_eliminare": "Label_1",
  "ultimo_controllo_azioni": [
    { "id": "18f0000000000abc", "livello": 1, "azione": "cestino", "non_letta": true },
    { "id": "18f0000000000def", "livello": 2, "azione": "cestino", "non_letta": false },
    { "id": "18f0000000000123", "livello": 4, "azione": "stella" }
  ]
}
```

- `azione`: `cestino` oppure `stella`.
- `stella` si registra solo se l'email non aveva già `STARRED`: così l'annullamento non toglie una stella messa dall'utente.
- `non_letta`: solo per `cestino`; vero se l'email aveva `UNREAD` prima del cestino. Serve perché, nella prova, dopo il ripristino l'email risultava letta e `UNREAD` è stato rimesso a mano.
- **Ricerca delle email nuove.** Il controllo cerca `in:inbox after:G`, dove G è **il giorno prima** della data di `ultimo_controllo` (formato `AAAA/MM/GG`). Il giorno in più copre la differenza tra mezzanotte UTC e mezzanotte locale. Poi tieni solo i messaggi successivi a `ultimo_controllo` e non successivi all'ora di inizio del controllo, come in `SKILL.md`. Non usare `after:` con i secondi Unix: il collegamento non lo supporta (vedi "Verifiche fatte").
- `ultimo_controllo` si aggiorna solo alla fine di un controllo riuscito, con l'ora di inizio. Se il controllo si interrompe, il successivo riprende dallo stesso punto e non perde email.
- `ultimo_controllo_azioni` serve per "annulla" (vedi sotto).

## Annullare

Quando l'utente chiede di annullare l'ultimo controllo, per ogni voce di `ultimo_controllo_azioni`:

| `azione` | Passaggi |
|---|---|
| `cestino` | `untrash_message`, poi `label_message` con `INBOX` (e `UNREAD` se `non_letta`), poi, se livello 1, `unlabel_message` con l'ID di "Da eliminare" |
| `stella` | `unlabel_message` con `STARRED` |

Dopo l'annullamento `ultimo_controllo_azioni` si svuota, così un secondo "annulla" non fa nulla.

La riga `stella` toglie la stella senza controlli perché la voce esiste solo se la stella l'ha messa la skill (vedi "Stato salvato").

### Recupero per una correzione

Quando una correzione dell'utente (vedi `classificazione.md` § Correzioni) fa recuperare un'email dal cestino:

1. usa gli stessi passaggi della riga `cestino` della tabella qui sopra, compreso `UNREAD` se `non_letta` e, se era di livello 1, `unlabel_message` con l'ID di "Da eliminare". Se l'email non è in `ultimo_controllo_azioni` (viene da un controllo precedente), rileggila con `get_message` e togli "Da eliminare" se ce l'ha;
2. se c'è, togli la sua voce da `ultimo_controllo_azioni`, così un "annulla" successivo non la ripristina una seconda volta.

## Controllo a orari fissi

### Verifica (4 dicembre 2026, ore 13:01)

Prova in Claude Code: un controllo programmato di una volta sola (`CronCreate`) sulla stessa newsletter di prova.

- [x] **Etichetta e cestino: funzionano senza richieste di permesso.** `label_message`, `trash_message`, `untrash_message` e `unlabel_message` sono partiti da soli.
- [x] **Ripristino corretto:** l'email è tornata in arrivo, non letta e senza etichetta.
- [ ] **Notifica: non provata davvero.** `PushNotification` non è partita perché il terminale era attivo: Claude Code la salta quando l'utente sta già guardando. Va riprovata con l'utente lontano dal computer.

### Come impostarlo in Claude Code

```
CronCreate  cron "3 8 * * *"   prompt "Esegui un controllo di gestione-email a orari fissi: l'utente non è presente"
CronCreate  cron "3 18 * * *"  prompt "Esegui un controllo di gestione-email a orari fissi: l'utente non è presente"
```

Limiti (riepilogo; sono spiegati anche nel README):
- i controlli vivono solo nella sessione aperta: se si chiude Claude Code, spariscono e vanno ricreati;
- quelli ricorrenti scadono dopo 30 giorni;
- partono solo quando la sessione è libera, con qualche minuto di ritardo possibile;
- i permessi dipendono dalla modalità di Claude Code: nella prova era attiva la modalità automatica. Con la modalità normale bisogna autorizzare prima gli strumenti Gmail, altrimenti il controllo si ferma alla prima azione.
