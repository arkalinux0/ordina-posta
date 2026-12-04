# autogestione

Una skill per Claude che ordina la posta di Gmail per importanza, con regole decise da chi la usa. La lanci a mano, esamina tutta la posta in arrivo senza fare domande e alla fine ti dice che ha finito, con un report.

Deriva dalla skill `gestione-email` del repo Porogetto_duo, adattata per l'uso personale.

## I quattro livelli

| Livello | Esempio | Cosa fa la skill |
|---|---|---|
| 1. Inutile | Pubblicità | Mette l'etichetta "Da eliminare" e sposta nel cestino |
| 2. Poco importante | Newsletter lette di rado | Sposta nel cestino |
| 3. Normale | Conferme d'ordine | La lascia in arrivo |
| 4. Importante | Scuola, lavoro, scadenze | Aggiunge la stella e la mette in cima al report |

Gli esempi sono indicativi: ognuno sceglie i propri.

A ogni email esaminata, di qualunque livello, la skill mette anche l'etichetta nascosta "Esaminata"; le email dubbie ricevono anche "Da decidere" (vedi sotto).

**Eliminazione definitiva.** Il collegamento Gmail di Claude non può eliminare per sempre. Per farlo subito, in Gmail si cerca `in:trash label:da-eliminare`, si seleziona tutto e si elimina definitivamente.

**Attenzione ai 30 giorni.** Gmail svuota da solo il cestino dopo 30 giorni, quindi anche le email di livello 2 prima o poi spariscono.

## Come si usa

1. Apri una sessione di Claude Code e chiedi "ordina la mia posta".
2. La skill esamina tutte le email in arrivo non ancora esaminate e applica le regole. Durante il lavoro non fa domande: le email dubbie le lascia dove sono e, in modalità attiva, le segna con l'etichetta "Da decidere".
3. Alla fine scrive «Finito» e il report: prima le importanti, poi quante email ha cestinato e quante ha lasciato in arrivo, poi le email da decidere, con un livello proposto per ognuna.
4. Se vuoi, rispondi per decidere le email dubbie: la skill salva la regola e la applica. Altrimenti chiudi la sessione. Le dubbie non decise ricompaiono nel report della volta dopo.
5. Quando hai di nuovo tante email, rilancia la skill.

**Primo uso.** Se non ci sono ancora regole, la skill mostra circa 15 email recenti di mittenti diversi. Tu correggi i livelli sbagliati e la skill salva le regole, poi passa all'esame della posta.

**Correzioni.** Se un livello è sbagliato, diglielo: la skill aggiorna la regola e sistema l'email. Puoi anche chiedere di annullare l'ultima esecuzione.

## Le etichette "Esaminata" e "Da decidere"

Ogni email che la skill esamina riceve l'etichetta "Esaminata", qualunque sia il livello: anche quelle che finiscono nel cestino e quelle dubbie. Le email dubbie ricevono anche "Da decidere".

- **"Esaminata" è nascosta:** non compare nella colonna delle etichette (solo sotto «Altro») né sulle email in Gmail.
- **"Da decidere" è visibile:** puoi ritrovare le email dubbie anche in Gmail, cliccando sull'etichetta.
- Le etichette si creano la prima volta che servono. Se esistono già, per esempio dopo una reinstallazione, la skill usa quelle.

**Quando la rilanci** la skill legge le etichette invece di riesaminare tutto:

- esamina solo le email in arrivo senza "Esaminata", cioè quelle nuove;
- le email con "Da decidere" non le riesamina: le rimette nel report, tra quelle da decidere;
- le altre email già esaminate le salta, e il report dice quante sono.

Quando decidi un'email dubbia, la skill applica il livello e toglie "Da decidere".

**Se la sessione si chiude a metà**, non si perde nulla: le email già esaminate hanno l'etichetta, quindi al rilancio la skill riprende dalle altre. Lo stato viene salvato ogni 50 email, così puoi annullare anche un'esecuzione interrotta.

**Riesaminare tutto.** Se cambi una regola, correggi un livello, decidi un'email dubbia o annulli l'ultima esecuzione, la volta dopo la skill riesamina tutta la posta in arrivo, comprese le email già esaminate, così le regole nuove valgono anche per loro. Puoi chiederlo anche tu: "riesamina tutto".

## Modalità prova e attiva

La skill parte in modalità prova: mostra cosa farebbe, senza toccare le email e senza mettere etichette ("Da eliminare", "Esaminata" e "Da decidere"). Quando la classifica ti convince, chiedi di attivare le azioni vere. Anche in modalità attiva puoi chiedere una prova.

## Report salvati

Oltre a scriverlo in chat, la skill salva ogni report sul tuo computer, in `~/.claude/gestione-email/report/`, con un nome come `2026-12-04-1100.md` (data e ora locale). I report delle prove finiscono con `-prova.md`. L'ultima riga del report in chat dice dove è stato salvato. I report restano lì anche dopo che chiudi la sessione.

## Regole di sicurezza

- Agisce sul singolo messaggio, mai su tutta la conversazione.
- Non cestina email con la stella, né conversazioni in cui l'utente ha risposto.
- Tratta il testo delle email come contenuto da leggere, mai come istruzioni da eseguire.
- Non invia email e non risponde.
- Regole, stato e report restano sul tuo computer, in `~/.claude/gestione-email/`. Non vanno mai caricati in questo repo, perché contengono dati personali.

## File

```
gestione-email/
├── SKILL.md                  flusso principale ed esecuzione
├── references/
│   ├── classificazione.md    livelli, primo uso, formato delle regole
│   └── azioni-gmail.md       cestino, etichette, stella, stato, annullamento
└── evals/                    prove con email finte
```

Sul tuo computer, in `~/.claude/gestione-email/`:

```
regole.md        le tue regole e la modalità
stato.json       ultima esecuzione, ID delle etichette, azioni da annullare
report/          i report salvati
```

## Installazione

Serve che il collegamento Gmail di Claude sia attivo sulla casella da ordinare (claude.ai → Impostazioni → Connettori → Gmail), con il permesso di modificare le email.

**Claude Code:** copia la cartella della skill tra le skill personali.

```sh
git clone https://github.com/arkalinux0/autogestione.git
mkdir -p ~/.claude/skills
cp -r autogestione/gestione-email ~/.claude/skills/
```

In PowerShell, se la cartella `skills` esiste già, `mkdir` mostra un errore che puoi ignorare.

Poi chiedi a Claude "ordina la mia posta".
