---
title: Registro attività e cronologia
description: Guarda ogni modifica inviata alla tua attrezzatura, chi o cosa l'ha chiesta e se ha funzionato, e leggi la cronologia della vasca intorno a una data.
section: Cora Mobile
reviewed: 2026-12-22
order: 32
group: Records
twin: max-activity
---

Il Registro attività elenca i tentativi di cambiare qualcosa sulla tua attrezzatura: accensione e spegnimento delle prese, cicli di alimentazione, dosaggi, impostazioni di pompe e luci, programmazioni e tutto quello che ha fatto una scena o un'automazione. Ogni riga mostra cosa l'ha chiesto e cosa è successo dopo, comprese le richieste che non hanno funzionato. Quando c'è un valore, una testa o una porta, la riga li mostra.

I comandi Hydor compaiono nel Registro attività, sul telefono e su Cora Max, come righe **Pompa di movimento**: per esempio *Spenta*, *Impostato su Morbido 35-45%*, *Programmazione avviata*, *Programmazione modificata*, *In pausa per l'alimentazione (10 min)*, *Alimentazione terminata*. Ogni riga dice anche cosa li ha richiesti.

Le azioni sulle luci GNC compaiono anche nel Registro attività, sul telefono e su Cora Max: avviare o fermare un temporale (con la sua durata) e avviare o terminare i colori manuali. Ogni riga dice anche cosa le ha richieste, per esempio tu, un'automazione o Cora a voce.
Anche le azioni della plafoniera ATI Straton X compaiono nel Registro attività, sotto **ATI**, sul telefono e sul Cora Max. Ogni riga dice anche cosa le ha richieste.


Vai in **Impostazioni** e tocca il riquadro **Registro attività**, oppure apri la dashboard e tocca **Registro attività** sotto **Altro per questa vasca → Controllo**. Dalla dashboard si apre su quella vasca. Scegli cosa mostrare con le etichette in alto: **Tutto**, **Casa** o una delle tue vasche (vedi [Tutto, Casa e vasche](#scopes)).

Un rabbocco a tempo di un ReefATO+ compare come **Rabbocco a tempo**. Se Cora Max non è riuscito a confermare che una testa DŌS si sia fermata dopo un dosaggio manuale, il dettaglio della riga lo dice e ti chiede di aprire Apex Fusion e rimettere la testa su Auto.

![Il Registro attività in Cora Mobile](img/mobile-activity.webp "La legenda degli esiti in alto, poi ogni azione con il suo esito, l'origine e il percorso.")

## Tutto, Casa e vasche {#scopes}

Per vedere cosa ha fatto una scena o un’automazione, apri il **Registro attività** e tocca **Casa** (o **Tutto**).

- **Un’etichetta di vasca** elenca cosa è successo su quella vasca.
- **Casa** elenca le azioni che non appartengono a nessuna vasca. Una scena o un’automazione che non tocca nessuna vasca, o ne tocca più di una, registra qui la sua riga **Scena**.
- **Tutto** mostra insieme ogni vasca e Casa, dal più recente. La didascalia di ogni riga comincia con il nome della vasca, oppure **Casa**.

Se non hai nessuna vasca, Casa è l’unico elenco e le etichette non vengono mostrate.


## Cambi fatti fuori da Cora {#outside-changes}

Una parte dell'attrezzatura si può commutare anche sul dispositivo stesso o nell'app del produttore. Per le prese Neptune Apex e le pompe Red Sea ReefRun, Cora registra anche questo, come **Modificato sul dispositivo**. Una presa Apex conta quando viene messa a mano su On o Off. Quello che il programma Apex fa in Auto non viene registrato.
Lo stesso vale per le prese Meross.

Vengono registrati solo accensioni e spegnimenti, non velocità o modalità. Cora si accorge del cambio alla lettura successiva, quindi l'orario sulla riga può essere in ritardo di qualche minuto. Vengono registrate anche le pompe Jecod. Sono lette meno spesso, ogni 30 minuti se non lo cambi, quindi la loro riga può arrivare con questo ritardo. Non viene registrato nulla per una commutazione fatta mentre Cora non leggeva il dispositivo, per esempio mentre il Cora Max era spento. Quando Cora non riesce a capire chi l'ha commutato, la riga non la scrive.

## Cosa significano gli esiti {#outcomes}

Ogni riga ha un esito. La stessa legenda è in alto nella schermata, sotto **COSA SIGNIFICANO GLI ESITI**.

| Esito | Significato |
|---|---|
| **Confermato** | Il dispositivo ha detto di averlo fatto |
| **Non confermato** | È stato inviato, ma non è tornata nessuna risposta. Potrebbe essere arrivato al dispositivo oppure no |
| **Rifiutato** | È stato respinto e non è stato eseguito. Leggi la riga per sapere perché |
| **Nessun cambiamento** | L'attrezzatura era già in quello stato, quindi non è stato inviato niente |

Un rifiuto è diverso dagli altri. *Nessun dispositivo ha risposto in tempo* significa che la richiesta potrebbe essere stata eseguita comunque. Controlla l'attrezzatura prima di riprovare.

Un comando che in silenzio non ha fatto nulla è proprio quello che vuoi trovare qui, per questo le richieste fallite e quelle senza cambiamento vengono tenute insieme a quelle riuscite.

## Cosa l'ha causato {#causes}

Ogni riga indica la sua origine:

| Origine | Significato |
|---|---|
| **Questa app** | L'hai toccato in Cora Mobile |
| **Voce in questa app** | L'hai chiesto a voce, da questo telefono |
| **Toccato su un Cora** | Qualcuno ha usato lo schermo di un Cora Max. La riga dice quale |
| **Voce su un Cora Max** | Qualcuno ha parlato a un Cora Max |
| **Cora Assistant** | Hai chiesto a Cora Assistant di farlo in una chat |
| **Regola di automazione** | L'ha fatto un'[automazione o una scena](/help/mobile-automation). L’esecuzione di una scena o di un’automazione compare come una sola riga **Scena**, *Scena eseguita*, con il suo nome |
| **Inviato da Cora Cloud** | È arrivato dal tuo account passando per Cora Cloud |
| **Modificato sul dispositivo** | Commutato fuori da Cora. Vedi [Cambi fatti fuori da Cora](#outside-changes) |
| **Fonte sconosciuta** | Registrato prima che Cora potesse capire da dove arrivava |

## Che strada ha fatto {#route}

Ogni riga ha anche un'etichetta con il percorso. Quando qualcosa va storto, il modo in cui la richiesta è arrivata all'attrezzatura spesso spiega il perché.

| Etichetta | Significato |
|---|---|
| **LAN** | Inviato sulla tua rete, direttamente all'attrezzatura |
| **TRAMITE CLOUD** | Inviato attraverso il tuo account, per attrezzatura che Cora non raggiunge direttamente |
| **PERCORSO ?** | Registrato prima che si tenesse traccia dei percorsi, quindi il percorso è sconosciuto |

Se hai più di un Cora Max, la riga dice anche quale ha eseguito la richiesta.

## La cronologia della vasca {#tank-timeline}

Il Registro attività riguarda l'attrezzatura. La cronologia della vasca, che sullo schermo si chiama **Storia della vasca**, riguarda la vasca. Mette in ordine di data voci di diario, manutenzione, cambi nella popolazione, test dell'acqua e avvisi, con le tappe importanti lungo il percorso.

Per aprirla, vai nel [diario](/help/mobile-journal) e tocca l'icona **Cronologia della vasca** in alto. Usa le etichette in alto per mostrare solo **Diario**, **Manutenzione**, **Popolazione**, **Test dell'acqua** o **Avvisi**, oppure **Tutte**. **Carica storia precedente** va più indietro nel tempo. Anche da qui puoi aggiungere una **Nuova voce** o dettarne una.

Usa il Registro attività quando vuoi sapere *"cosa ha fatto questa cosa?"* Usa la cronologia quando vuoi sapere *"cosa succedeva intorno a questa data?"*

:::note Usa la cronologia insieme al diario
La cronologia raccoglie quello che ha registrato Cora. Il diario contiene quello che hai fatto tu e perché. Leggili fianco a fianco per vedere cause ed effetti intorno a una data.
:::

### Cosa è successo in [la tua vasca] {#tank-story}

Questa scheda è in cima alla cronologia. Copre gli ultimi 32 giorni: la curva di un valore dell'acqua, come alcalinità o calcio, e ciò che è stato registrato in quei giorni, come voci di diario, comandi agli apparecchi, animali, dosaggio e manutenzione. La vicinanza nel tempo non prova la causa.

Su Cora Max apri il **Diario** e tocca **Cosa è successo in [la tua vasca]** in alto.

