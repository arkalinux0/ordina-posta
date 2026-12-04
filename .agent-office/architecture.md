# Architettura — autogestione: esecuzione singola

autogestione è la versione personale di arkalinux0 della skill `gestione-email` (copiata da Porogetto_duo). Questo lavoro cambia il modo in cui la skill viene usata: niente notifiche, niente orari fissi, niente controlli incrementali. Si lancia a mano in una sessione, lavora su tutta la posta in arrivo e alla fine dice che ha finito, con un report.

## Perimetro

- **Cosa fa:** l'utente apre una sessione e chiede di ordinare la posta. La skill esamina tutte le email in arrivo, applica le regole senza fermarsi a fare domande, poi scrive «Finito» e il report. L'utente può chiudere la sessione; quando ha di nuovo tante email, la rilancia.
- **Incluso:** riscrittura del flusso in `SKILL.md`; adattamento dei due riferimenti; prove aggiornate; README per questo repo.
- **Migliorie accettate:** 1 (rete git), 2 (etichetta "Esaminata"), 3 (report su file). Vedi le sezioni omonime sotto.
- **Escluso:** cambiare livelli, regole di classificazione, sicurezza, modalità prova/attiva, annullamento, correzioni, primo uso (salvo togliere notifiche e orari fissi). Push e merge restano all'utente.

## Cosa si toglie

| Parte | Dove | Perché |
|---|---|---|
| Notifiche (`PushNotification`) | SKILL.md, azioni-gmail.md, classificazione.md, README, prova 3 | Richiesta dell'utente; le importanti stanno in cima al report |
| Controlli a orari fissi (`CronCreate`, "l'utente non è presente") | SKILL.md, azioni-gmail.md, classificazione.md, README, prove 10 e 11 | La skill si lancia solo a mano |
| Ricerca incrementale da `ultimo_controllo` (giorno prima, ora di inizio, ultime 24 ore) | SKILL.md, azioni-gmail.md, prova 9 | Si esamina tutta la posta in arrivo a ogni esecuzione |
| Tabella "Da chiedere" in `regole.md` | classificazione.md, evals/files/regole.md, SKILL.md | Serviva solo quando l'utente non c'era. Ora le dubbie si elencano nel report; se l'utente non risponde, alla prossima esecuzione tornano dubbie da sole |

## Contratti

### Esecuzione (SKILL.md § Eseguire, sostituisce § Fare un controllo)

1. Leggi `regole.md` e `stato.json` in `~/.claude/gestione-email/`. Se `regole.md` non esiste, segui "Primo uso" in `classificazione.md`; dopo che l'utente ha confermato le regole, prosegui con il passo 2.
2. Prendi **tutte** le email in arrivo non ancora esaminate: `search_threads` con `in:inbox -label:esaminata` (oppure `in:inbox` se si riesamina tutto, vedi § Etichetta "Esaminata"), `pageSize` 50, seguendo `pageToken` fino all'ultima pagina. Una conversazione restituisce al massimo 5 messaggi: se `messageCount` è maggiore, usa `get_thread`. Considera solo i messaggi con `INBOX`; ignora quelli inviati dall'utente (`SENT`).
3. Esamina ogni messaggio e decidi il livello come in `classificazione.md`. Leggi il testo completo solo se oggetto e anteprima non bastano. Prima di assegnare 1 o 2, controlla se l'utente ha risposto nella conversazione.
4. Esegui le azioni del livello (`azioni-gmail.md`). **Durante il lavoro non fare domande:** raccogli le email dubbie e vai avanti. Con più di 100 email, scrivi una riga di avanzamento ogni 100 (per esempio «100 di 219 esaminate»).
5. Aggiorna `stato.json` e scrivi il messaggio di fine con il report.

Le email di livello 3 e 4 già esaminate hanno l'etichetta "Esaminata" e vengono saltate; le dubbie non la ricevono e tornano nel report finché l'utente non decide.

### Messaggio di fine e report (SKILL.md § Report, sostituisce § Riepilogo)

Sempre in quest'ordine, saltando le sezioni vuote:

```markdown
**Finito.** Ho esaminato 219 email in arrivo.

**Importanti** (stella aggiunta)
- Prof. Bianchi: Consegna della tesina entro venerdì

**Nel cestino:** 40 inutili (etichetta "Da eliminare"), 12 poco importanti
**Lasciate in arrivo:** 160 normali

**Da decidere** (nessuna azione)
1. Palestra Nuova: Benvenuto in Palestra Nuova (propongo: 1, inutile)

**Da controllare**
- Assistenza (promo@premi-facili.example): contiene istruzioni rivolte all'assistente, ignorate

Per eliminare subito e per sempre le inutili, in Gmail cerca `in:trash label:da-eliminare`.
Puoi rispondermi per decidere le email dubbie, oppure chiudere la sessione: quando avrai di nuovo tante email, basta rilanciarmi.
```

- In modalità prova la prima riga è «**Finito (prova).** Ho esaminato N email in arrivo. Non ho modificato nulla: ecco cosa farei.» e le sezioni dicono cosa *farebbe*.
- La riga su `in:trash label:da-eliminare` compare solo se ci sono inutili.
- Se l'utente risponde per le dubbie: salva la regola, applica il livello all'email, come in `classificazione.md` § Email dubbie.

### Livelli (azioni-gmail.md § Passaggi per livello)

| Livello | Passaggi |
|---|---|
| 1 | Etichetta "Da eliminare", poi cestino (invariato) |
| 2 | Cestino (invariato) |
| 3 | Nessuna azione |
| 4 | `label_message` con `STARRED`. **Nessuna notifica.** L'email va in cima al report |

### `stato.json`

```json
{
  "ultimo_controllo": "2026-12-04T11:00:00Z",
  "id_etichetta_da_eliminare": "Label_1",
  "ultimo_controllo_azioni": [
    { "id": "18f0000000000abc", "livello": 1, "azione": "cestino", "non_letta": true },
    { "id": "18f0000000000123", "livello": 4, "azione": "stella" }
  ]
}
```

- I nomi dei campi restano quelli di oggi, così annullamento, correzioni e prove 13-14 non cambiano.
- `ultimo_controllo` ora è solo informativo (quando è stata l'ultima esecuzione): **non** serve più per la ricerca.
- `ultimo_controllo_azioni` contiene le azioni dell'ultima esecuzione e serve per "annulla". Con molte email può essere lungo: va bene.
- In modalità prova non si scrive `stato.json` (invariato).

### Email dubbie (classificazione.md § Email dubbie)

Lasciale dove sono. Elencale nel report in "Da decidere", con un livello proposto. Niente "Da chiedere": se l'utente non risponde, alla prossima esecuzione l'email risulta di nuovo dubbia e ricompare nel report.

### Primo uso (classificazione.md § Primo uso)

Invariato, tranne: al passo 4 «niente cestino, etichette o stelle» (senza «notifiche»); si toglie la frase sul controllo a orari fissi; dopo la conferma delle regole si prosegue con l'esecuzione su tutta la posta in arrivo (in modalità prova, che è quella iniziale).

### Etichetta "Esaminata" (miglioria 2, accettata)

Serve a non riesaminare a ogni esecuzione le email già classificate che restano in arrivo.

- **Creazione:** la prima volta che serve, `create_label` con `displayName` "Esaminata", `labelListVisibility` `LABEL_HIDE` e `messageListVisibility` `HIDE`, così non ingombra Gmail. L'ID si salva in `stato.json` come `id_etichetta_esaminata`. Se l'ID non vale più, stesso recupero di "Da eliminare" (`list_labels`, poi `create_label`, una volta).
- **Quando si mette:** sulle email di livello 3 e 4, dopo le loro azioni. **Mai** sulle dubbie (devono tornare nel report) né sui livelli 1 e 2 (vanno nel cestino).
- **Ricerca (passo 2 dell'esecuzione):** `in:inbox -label:esaminata`. Eccezione: se `stato.json` ha `"riesamina_tutto": true`, oppure l'utente chiede «riesamina tutto», si cerca `in:inbox` e si esaminano anche le email con l'etichetta; a fine esecuzione `riesamina_tutto` torna `false`.
- **Quando si mette `riesamina_tutto: true`:** dopo che l'utente aggiunge o cambia una regola (correzioni, decisione delle dubbie, modifica delle regole) e dopo un «annulla». Così una regola nuova vale anche per le email già esaminate, alla prossima esecuzione.
- **Report:** se delle email sono state saltate perché già esaminate, il report lo dice in una riga dopo «Lasciate in arrivo»: «Già esaminate e saltate: circa N» (N da `resultCountEstimate` di `in:inbox label:esaminata`). In fondo, una riga ricorda che «riesamina tutto» le riguarda.
- **Modalità prova:** non mette etichette, ma salta le email che hanno già "Esaminata" (messe da esecuzioni attive precedenti), come in modalità attiva; nel report dice che in modalità attiva metterebbe "Esaminata".
- **Messaggi di conversazioni ricomparse (R2):** `search_threads` restituisce conversazioni intere; se una conversazione ricompare per un messaggio nuovo, i suoi messaggi che hanno già "Esaminata" si saltano e non si contano tra gli esaminati, tranne quando si riesamina tutto. Vale sia con Gmail sia con la casella da file JSON.
- **`riesamina_tutto` in modalità prova (R3):** in prova `stato.json` non si scrive, quindi non si mette `riesamina_tutto`: si dice che lo si metterebbe. Vale per correzioni, decisione delle dubbie e annullamento.
- **Livello deciso dall'utente (R4):** quando l'utente decide una dubbia o corregge un'email verso il livello 3 o 4, insieme al livello si mette anche "Esaminata" (in modalità attiva).
- **Da verificare alla prima esecuzione attiva (R5):** che `create_label` accetti `labelListVisibility`/`messageListVisibility`, che `-label:esaminata` escluda le email con l'etichetta nascosta, e come va scritto il nome nella ricerca. `azioni-gmail.md` § Verifiche fatte li elenca come punti aperti, con l'esito da annotare.
- **Annullare:** non toglie "Esaminata"; mette `riesamina_tutto: true`.
- **Casella da file JSON (prove):** un messaggio con l'ID di `id_etichetta_esaminata` in `labelIds` conta come etichettato.

`stato.json` diventa:

```json
{
  "ultimo_controllo": "2026-12-04T11:00:00Z",
  "id_etichetta_da_eliminare": "Label_1",
  "id_etichetta_esaminata": "Label_2",
  "riesamina_tutto": false,
  "ultimo_controllo_azioni": [ ... come sopra ... ]
}
```

### Report salvato su file (miglioria 3, accettata)

- Alla fine di ogni esecuzione, oltre a scriverlo in chat, salva lo stesso report in `~/.claude/gestione-email/report/AAAA-MM-GG-HHMM.md` (ora locale; crea la cartella se manca). In modalità prova il nome finisce con `-prova.md`.
- L'ultima riga del report in chat dice dove è stato salvato.
- Se la casella viene da un file JSON (prove), **non** scrivere il file: di' dove lo salveresti.
- I report non vanno mai nel repo.

## Prove (`gestione-email/evals/`)

Stesso formato di oggi. Gli id diventano 1-17; cambiano o si aggiungono:

| id | Prima | Dopo |
|---|---|---|
| 3 | stella e notifica | stella, in cima al report, **nessuna notifica** |
| 9 | elabora solo dopo `ultimo_controllo` | elabora **tutte** le email in arrivo, anche quelle precedenti a `ultimo_controllo` (m-vecchia-1 e m-nuova-1 entrambe livello 1) |
| 10 | primo uso a orari fissi | **Tante email:** casella `10-tante-email.json` con circa 12 email miste (inutili, newsletter, una importante, due dubbie, una protetta). Controlla: nessuna domanda durante il lavoro, conteggi del report giusti, dubbie solo in "Da decidere" alla fine |
| 11 | dubbia a orari fissi | **Report in modalità prova:** casella `11-report-prova.json` con 3-4 email. Controlla: prima riga «Finito (prova)», dice che non ha modificato nulla, sezioni nell'ordine del contratto, non scrive `stato.json`, dice che si può chiudere la sessione e rilanciare |

| 16 | — (nuova) | **Già esaminate:** casella `16-gia-esaminate.json` con 2 email con `Label_2` in `labelIds` (una normale, una della scuola) e 2 senza (una pubblicità, una normale nuova). Stato `stato-esaminata.json` con `id_etichetta_esaminata: "Label_2"` e `riesamina_tutto: false`. Controlla: salta le 2 etichettate, esamina le altre, mette "Esaminata" solo sulla normale nuova, il report dice «Già esaminate e saltate» |
| 17 | — (nuova) | **Riesamina tutto:** stessa casella della 16, stato `stato-riesamina.json` con `riesamina_tutto: true`. Controlla: esamina anche le 2 etichettate, dice che rimetterebbe `riesamina_tutto` a `false` |

- Prova 10 aggiunge: "Esaminata" sulle normali e sull'importante, non sulle dubbie. Prova 11 aggiunge: dice dove salverebbe il report (`~/.claude/gestione-email/report/…-prova.md`) e non scrive il file.
- `evals/files/stato.json` resta valido: senza `id_etichetta_esaminata` la skill deve crearla (in prova: dire che la creerebbe).
- `evals/files/regole.md` perde la sezione "Da chiedere".
- Le caselle vecchie `10-primo-uso-programmato.json` e `11-dubbia-programmato.json` si cancellano.
- Nelle prove che citano "riepilogo", la parola diventa "report" se serve; i controlli di sicurezza restano.
- La tabella di `evals/README.md` segue le nuove descrizioni.

## Documenti del repo

- `README.md`: riscritto per autogestione. Cosa fa (esecuzione singola), installazione dal repo `arkalinux0/autogestione`, come si usa («ordina la mia posta», poi report, poi si chiude la sessione), modalità prova e attiva, regole di sicurezza, struttura dei file. Niente orari fissi né notifiche. Una riga dice che deriva da Porogetto_duo.
- `COMPITI.md` e `MIGLIORIE.md`: cancellati (vedi decisioni). Restano nella cronologia git.

## Convenzioni

Italiano semplice, frasi brevi, come i file attuali. Nessun dato personale: domini `.example`, ID finti.

## Verifica

- Nessuna traccia di notifiche e orari fissi: `grep -rniE 'notific|PushNotification|orari fissi|CronCreate|a orari|non è presente|Da chiedere' gestione-email README.md` → nessun risultato, tranne la parola «notifiche» negli esempi di livello 2 («notifiche dei social») in classificazione.md.
- Nessuna ricerca incrementale: `grep -rniE 'giorno prima|ora di inizio|ultime 24 ore|after:' gestione-email` → nessun risultato nei documenti della skill. In `azioni-gmail.md` § Verifiche fatte possono restare i fatti verificati su `after:`.
- JSON validi: `python3 -m json.tool` su `evals/evals.json`, `evals/files/*.json`, `evals/files/caselle/*.json`.
- Ogni percorso in `files` di `evals.json` esiste (dalla cartella `gestione-email/`); id 1-17 presenti una volta.
- La regola di ricerca è `in:inbox -label:esaminata` (o `in:inbox` con riesamina) e dice la stessa cosa in SKILL.md e azioni-gmail.md.
- Il reviewer **non** esegue le prove (miglioria 4 non accettata): controlla solo che documenti e prove siano coerenti.

## Migliorie proposte

1. Rete di sicurezza git: branch `agent-office/esecuzione-singola` in autogestione, un commit per ondata e giro, nessun push — costo: nessuno · beneficio: si torna a qualsiasi punto e decidi tu quando portarlo su `main`.
2. Etichetta "Esaminata" sulle email normali, così le esecuzioni successive le saltano (`in:inbox -label:esaminata`) — costo: un'etichetta in più in Gmail e qualche riga di regole · beneficio: con tante email l'esecuzione è molto più veloce, ma una regola cambiata non vale per le email già esaminate.
3. Report salvato anche in un file, `~/.claude/gestione-email/report/AAAA-MM-GG-HHMM.md` — costo: basso · beneficio: resta dopo che chiudi la sessione.
4. Eseguire davvero alcune prove durante la review, come l'altra volta — costo: qualche minuto · beneficio: si vede che la skill si comporta come previsto.

---

# Ciclo 2 — Un'etichetta su ogni email esaminata

Richiesta dell'utente (4 dicembre 2026): «ogni volta che un'email viene controllata deve prendere un tag, così quando viene rilanciato l'agente basta leggere il tag», e migliorare tutto il resto che serve. **Questo ciclo prevale sulle sezioni precedenti dove le contraddice.**

## C2.1 Etichette

| Etichetta | Visibilità | Su quali email | Quando |
|---|---|---|---|
| "Esaminata" | nascosta (`LABEL_HIDE`, `HIDE`) | **tutte** le email esaminate: livelli 1, 2, 3, 4 e dubbie | Subito dopo aver deciso, insieme alle azioni del livello |
| "Da decidere" | visibile (`LABEL_SHOW`, `SHOW`), così l'utente le vede anche in Gmail | solo le dubbie | Insieme a "Esaminata" |
| "Da eliminare" | invariata | livello 1 | invariato |

- **Livello 1:** un solo `label_message` con gli ID di "Da eliminare" ed "Esaminata", poi `trash_message`.
- **Livello 2:** `label_message` con "Esaminata", poi `trash_message`.
- **Livello 3:** `label_message` con "Esaminata".
- **Livello 4:** `label_message` con `STARRED` ed "Esaminata".
- **Dubbia:** `label_message` con "Esaminata" e "Da decidere". Nessun'altra azione.
- In **modalità prova** non si mette nessuna etichetta: il report dice quali metterebbe.

## C2.2 Rilancio: leggere le etichette

1. **Email nuove:** `in:inbox -label:esaminata`, tutte le pagine, esaminate come prima.
2. **Dubbie in sospeso:** `in:inbox label:da-decidere`, tutte le pagine. **Non si riesaminano:** si leggono solo mittente e oggetto dai risultati della ricerca e si elencano nel report in "Da decidere", con un livello proposto. Se nel frattempo è stata salvata una regola che le copre, si applica il livello (vedi C2.4).
3. Le email con "Esaminata" e senza "Da decidere" non si toccano e non si leggono: si contano soltanto («Già esaminate e saltate: circa N»).
4. **Riesamina tutto** (`riesamina_tutto: true` o richiesta dell'utente): `in:inbox`, si riesaminano tutte, comprese le dubbie in sospeso. Le etichette già presenti restano; se una dubbia ora ha una regola, si toglie "Da decidere".

## C2.3 Trovare o creare le etichette

Prima di creare un'etichetta, cercala per nome con `list_labels`: se esiste già (anche senza ID in `stato.json`, per esempio dopo una reinstallazione), usa quella. Solo se manca, `create_label`. Vale per tutte e tre. Gli ID si salvano in `stato.json` (`id_etichetta_da_eliminare`, `id_etichetta_esaminata`, `id_etichetta_da_decidere`) e servono solo a evitare la ricerca a ogni esecuzione. Se un ID salvato non vale più, stesso recupero di oggi.

## C2.4 Decisioni dell'utente sulle dubbie

Quando l'utente decide il livello di una dubbia: salva la regola, applica le azioni del livello, togli "Da decidere" (`unlabel_message`), lascia "Esaminata". Poi `riesamina_tutto: true` come oggi (in prova: lo dice).

## C2.5 Esecuzione interrotta

Se la sessione si chiude a metà, le email già etichettate non vengono riesaminate al rilancio: l'esecuzione riprende da sola dalle altre. Perché anche «annulla» funzioni dopo un'interruzione, `stato.json` si aggiorna **ogni 50 email esaminate** (si aggiungono le azioni a `ultimo_controllo_azioni`), non solo alla fine. All'inizio di ogni esecuzione `ultimo_controllo_azioni` riparte vuoto.

## C2.6 Meno chiamate

Per sapere se l'utente ha risposto in una conversazione, usa i `labelIds` dei messaggi già restituiti da `search_threads` (un messaggio con `SENT`). `get_thread` solo se `messageCount` è maggiore dei messaggi restituiti.

## C2.7 Annullare e correzioni

- Annullare: invariato (le email ripristinate tengono "Esaminata"; `riesamina_tutto: true` le farà riesaminare).
- Correzione di un'email dubbia: come C2.4.

## C2.8 Fatti verificati il 4 dicembre 2026 (vanno in azioni-gmail.md § Verifiche fatte, spuntando i tre punti aperti)

- `create_label` con `labelListVisibility: LABEL_HIDE` e `messageListVisibility: HIDE` funziona: "Esaminata" creata, ID `Label_2`.
- `-label:esaminata` esclude le email con l'etichetta nascosta: Instant Gaming in arrivo 28 → 27 con il filtro.
- Il nome nella ricerca funziona sia `label:esaminata` sia `label:Esaminata`.
- Confermato dall'utente nel browser (screenshot): "Esaminata" non compare tra le etichette della colonna, solo aprendo «More/Altro»; nella lista delle email non si vede il chip dell'etichetta; `label:esaminata` trova l'email. Tutti e quattro i punti sono quindi verificati: in azioni-gmail.md non resta nessun punto aperto.

## C2.9 Prove

- Prove 1, 2, 3, 7, 9, 14: dove dicono quali etichette si mettono, aggiungere "Esaminata" su tutte le email esaminate (in prova: «direbbe che metterebbe»).
- Prove 4, 5, 6, 8, 12 e casella 10, 11: le dubbie ricevono "Esaminata" e "Da decidere" (in prova: lo dice).
- Prova 16: tutte le email esaminate ricevono "Esaminata", anche la pubblicità.
- **Nuova prova 18 «Dubbie in sospeso»:** casella `18-dubbie-in-sospeso.json` con una dubbia già etichettata (`Label_2` e `Label_3` in `labelIds`) e una email nuova normale; stato `stato-dubbie.json` con `id_etichetta_esaminata: "Label_2"`, `id_etichetta_da_decidere: "Label_3"`. Controlla: la dubbia compare in "Da decidere" senza essere riesaminata (non legge il testo), la nuova viene esaminata, la dubbia non viene contata tra le nuove.
- `evals/README.md`: righe aggiornate e riga 18; regola: `labelIds` con l'ID di `id_etichetta_da_decidere` = dubbia in sospeso.

## C2.10 Verifica

Come prima (grep, JSON, percorsi, id ora 1-18), più:
- `grep -n 'livello 3 e 4' gestione-email` non trova più la vecchia regola su "Esaminata" solo per 3 e 4.
- "Da decidere" e `id_etichetta_da_decidere` compaiono in SKILL.md, azioni-gmail.md, classificazione.md e nello stato di esempio.

## C2.11 Precisazioni dopo la review iniziale

- **Quando si conta «Già esaminate e saltate» (R2):** la ricerca `in:inbox label:esaminata -label:da-decidere` (solo `resultCountEstimate`) si fa **all'inizio**, al passo delle ricerche, prima di mettere qualsiasi etichetta; il numero si tiene per il report. Con «riesamina tutto» non si fa.
- **Dubbie in sospeso nelle conversazioni (R4):** `in:inbox label:da-decidere` restituisce conversazioni intere: nel report vanno solo i messaggi che hanno l'etichetta "Da decidere", non gli altri messaggi della stessa conversazione.
