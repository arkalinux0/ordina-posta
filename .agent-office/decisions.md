# Decisioni

## Log

| # | Decisione | Perché | Chi | Fase |
|---|-----------|--------|-----|------|
| D1 | Si tolgono notifiche e controlli a orari fissi | Richiesta dell'utente: la skill si lancia a mano in una sessione | utente | 0 |
| D2 | A ogni esecuzione si esaminano tutte le email in arrivo (`in:inbox`), non solo le nuove | Richiesta: «inizia a lavorare su tutte le email presenti». Toglie la logica di `ultimo_controllo`, l'ora di inizio e il giorno prima | orchestratore (assunzione) | 0 |
| D3 | «Ti dice che ha finito e dà un report» = messaggio finale in chat: «Finito» + report | Interpretazione di «ti dice il messaggio che ha finito, poi … dà un report» | orchestratore (assunzione) | 0 |
| D4 | Durante il lavoro nessuna domanda; le dubbie vanno nel report | L'utente lancia e aspetta la fine | orchestratore (assunzione) | 0 |
| D5 | Si toglie "Da chiedere": le dubbie non decise tornano dubbie alla prossima esecuzione | Serviva solo quando l'utente non c'era | orchestratore | 1 |
| D6 | Restano modalità prova/attiva, annullamento, correzioni, primo uso, regole di sicurezza | Non sono toccati dalla richiesta e proteggono la posta | orchestratore | 1 |
| D7 | I nomi dei campi di `stato.json` restano gli stessi; `ultimo_controllo` diventa solo informativo | Meno cambiamenti: annullamento e prove 13-14 restano validi | orchestratore | 1 |
| D8 | `COMPITI.md` e `MIGLIORIE.md` si cancellano; restano nella cronologia git | Erano del progetto a due | orchestratore (assunzione) | 1 |
| D9 | `.agent-office/` entra nei commit di questo repo | Repo privato con un solo utente; la skill si installa copiando solo `gestione-email/` | orchestratore | 1 |
| D10 | Questi cambiamenti allontanano autogestione da Porogetto_duo: un futuro `git pull upstream main` su SKILL.md e sui riferimenti darà conflitti da risolvere a mano | Conseguenza della riscrittura | orchestratore | 1 |
| D11 | Approvato il piano con le migliorie 1 (rete git), 2 (etichetta "Esaminata"), 3 (report su file); la 4 (prove eseguite) no | Risposta al checkpoint: «ok + 1, 2, 3» | utente | 1 |
| D12 | Report solo in chat (più il file della miglioria 3), niente email | Default proposto al checkpoint, approvato con l'ok | utente | 1 |
| D13 | "Esaminata" su livelli 3 e 4, nascosta in Gmail; `riesamina_tutto` dopo cambi di regole e annullamento | Così le regole nuove valgono anche per le email già viste | orchestratore | 1 |
| D15 | Livello 4: «Nessun altro avviso: l'email va in cima al report» | La grep di verifica non ammette «notific» | builder 1.3 | 2 |
| D16 | Il fatto sul ripristino (UNREAD da rimettere) passa in § Verifiche fatte; tolti i punti su CronCreate e permessi | Fatto ancora utile; il resto riguarda un flusso rimosso | builder 1.3 | 2 |
| D17 | Tabella strumenti con `list_labels`, `unlabel_message`, `get_thread` | Già usati | builder 1.3 | 2 |
| D18 | Se "Esaminata" non si riesce a mettere, l'email resta senza e si segnala nel report | Non previsto; verrà riesaminata | builder 1.3 | 2 |
| D19 | "Esaminata" non entra in `ultimo_controllo_azioni` | L'annullamento non la toglie | builder 1.3 | 2 |
| D20 | `riesamina_tutto` mancante = false; `id_etichetta_esaminata` mancante = si crea (in prova: lo dice) | Il vecchio stato delle prove resta valido | builder 1.3 | 2 |
| D21 | In azioni-gmail.md «riepilogo» → «report», «controllo» → «esecuzione» | Coerenza col nuovo SKILL.md | builder 1.3 | 2 |
| D22 | «troppe notifiche finiscono per essere ignorate» → «se troppe email sono importanti, quelle vere finiscono per essere ignorate» | La grep di verifica | builder 1.2 | 2 |
| D23 | Primo uso: nuovo passo 5, dopo la conferma si prosegue con l'esecuzione in modalità prova | Contratto § Primo uso | builder 1.2 | 2 |
| D24 | In § Email dubbie ripetuto che non ricevono "Esaminata" | Chiarezza | builder 1.2 | 2 |
| D25 | README con sezioni «L'etichetta "Esaminata"», «Report salvati» e contenuto di `~/.claude/gestione-email/`; installazione da autogestione | Task 3.1 | builder 3.1 | 2 |
| D26 | Sottosezione «Salvare il report» in SKILL.md § Report | Regole del file separate | builder 1.1 | 2 |
| D27 | Righe «Già esaminate e saltate» e «riesamina tutto» nel modello del report, solo se ci sono email saltate; ultima riga «Report salvato in …» | Richiesto dall'architettura | builder 1.1 | 2 |
| D28 | `riesamina_tutto` dopo cambi di regole in un paragrafo dopo § Eseguire; ripetuto in § Annullare | Chiarezza | builder 1.1 | 2 |
| D29 | Con casella da file JSON, N = messaggi con l'etichetta "Esaminata" | Un file non ha `resultCountEstimate` | builder 1.1 | 2 |
| D30 | Prompt delle prove: «Ordina la mia posta con gestione-email»; «riepilogo» → «report» | Nuovo modo d'uso | builder 2.1 | 2 |
| D31 | Prova 3: «oltre alla stella (e "Esaminata") nessuna altra azione né avviso» | Grep senza «notific» | builder 2.1 | 2 |
| D32 | Adattate anche le prove 4, 6, 8, 13, 14 (dubbie in "Da decidere"; `riesamina_tutto` dopo annulla e correzione; 13 non toglie "Esaminata") | Coerenza col contratto | builder 2.1 | 2 |
| D33 | Casella 10: 12 email (3 liv.1, 2 liv.2, 4 liv.3 di cui 1 protetta, 1 liv.4, 2 dubbie); casella 11 senza normali per provare le sezioni vuote | Copertura del report | builder 2.1 | 2 |
| D34 | Casella 15: mittente `notifiche@social-foto.example` → `avvisi@social-foto.example` | Grep di verifica; nessuna aspettativa lo citava | orchestratore | 2 |
| D35 | In prova si dice anche che si metterebbe "Esaminata" dopo una decisione o correzione | Coerenza con la regola della modalità prova | builder R3/R4 | 3 |
| D36 | Eccezione «in prova non si scrive `stato.json`» scritta una volta in § Modalità e ripetuta in breve dove si mette `riesamina_tutto` | Vale per correzioni, dubbie e annullamento | builder R2/R3 | 3 |
| D37 | Punti da verificare alla prima esecuzione attiva in azioni-gmail.md § Verifiche fatte, con «Esito: da annotare» | R5 | builder R1/R5 | 3 |
| D38 | Se `create_label` rifiuta i parametri di visibilità, si crea l'etichetta senza e lo si segnala nel report | Non bloccare l'esecuzione | builder R1/R5 | 3 |
| D14 | Rete git: branch `agent-office/esecuzione-singola`, commit per ondata/giro/integrazione, nessun push | Miglioria 1 | orchestratore | 2 |

## Domande aperte

Nessuna.
