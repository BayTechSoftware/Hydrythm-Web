---
title: Pompe Hydor Koralia Wi-Fi
description: Aggiungi a Cora una pompa Hydor Koralia Wi-Fi, imposta flusso o programmazione, mettila in pausa per l'alimentazione e comandala con automazioni e voce.
section: Cora Mobile
reviewed: 2026-12-23
order: 21
group: Equipment
twin: max-device-control
---

Usa questa pagina per aggiungere a Cora una pompa di movimento Hydor Koralia Wi-Fi e farla funzionare: un flusso per tutta la giornata, una programmazione giornaliera o una pausa per l'alimentazione. Parti da **Dispositivi → Aggiungi dispositivo → Hydor**.

## Cosa ti serve {#what-you-need}

- Un Cora Max nella vasca, sulla stessa rete Wi-Fi della pompa. Il telefono non parla mai direttamente con la pompa. Ogni comando va a quel Cora Max, che lo invia alla pompa tramite il Wi-Fi di casa. Senza un Cora Max, la riga **Hydor** mostra **Richiede Cora Max** ed è disattivata.
- La pompa già configurata nell'app Hydor e sul tuo Wi-Fi.
- L'email e la password del tuo account Hydor, oppure il nome o l'indirizzo MAC della pompa dall'app Hydor.

## Come Cora comunica con la pompa {#how-cora-talks-to-the-pump}

Le pompe Koralia Wi-Fi ricevono solo comandi. Non comunicano le loro impostazioni né la loro programmazione. Per questo la pagina della pompa mostra ciò che Cora le ha inviato per ultimo, non ciò che la pompa dice di fare. Il pulsante **(i)** nella pagina spiega la stessa cosa.

Una programmazione impostata in Cora non compare nemmeno nell'app Hydor. Se salvi una programmazione nell'app Hydor, sostituisce quello di Cora sulla pompa, e Cora non vede questa modifica.

Il Cora Max sul Wi-Fi della pompa invia i comandi. In una vasca il cui dispositivo principale non è un Cora Max, il Cora Max attivo della vasca con l'ID più basso svolge il lavoro Hydor, quindi continua a funzionare. Un secondo Cora Max della vasca che non è su quel Wi-Fi può comunque controllarla: da un altro Cora Max o dall'app, i comandi passano da Cora Cloud al Cora Max sul Wi-Fi della pompa. Voce e automazioni seguono lo stesso percorso.

Sotto le schede c'è una nota: *Questa pompa riceve solo comandi e non invia risposte. Quindi l'app Hydor non mostrerà una programmazione impostata qui.* Il pulsante **(i)**, *Come Cora comunica con questa pompa*, ne spiega il motivo.

## Aggiungere una pompa {#adding-a-pump}

1. Vai in **Dispositivi → Aggiungi dispositivo → Hydor**. Si apre la schermata **Aggiungi pompa Hydor**.
2. Accedi con l'email e la password che usi nell'app Hydor e tocca **Connetti**. Cora usa la tua password Hydor una sola volta per leggere le tue pompe e non la salva mai. Se hai creato il tuo account Hydor in un altro modo e non hai una password, impostane una con **Password dimenticata** nell'app Hydor, oppure tocca **Inserisci l'indirizzo manualmente**.
3. Il Cora Max cerca pompe Hydor nella sua rete Wi-Fi. Ci vogliono alcuni secondi. Una pompa che il Cora Max non vede in questo momento è segnata **Non visto sul Wi-Fi**. Puoi comunque aggiungerla, ma controlla che sia accesa e sullo stesso Wi-Fi.
4. Tocca **Aggiungi** sulla tua pompa. In **Aggiungi questa pompa**, dalle un **Nome**, scegli la **Vasca** e tocca **Aggiungi pompa**.

Hydor conserva i nomi delle pompe nel proprio cloud, quindi il nome che le dai qui vale solo in Cora. Una pompa appartiene a una sola vasca alla volta.

Se la tua pompa non è nell'elenco, apri l'app Hydor, tocca **Sync** nel suo menu, poi tocca **Riprova**.

**Inserire l'indirizzo manualmente.** Scrivi in **Indirizzo della pompa** il nome della pompa che mostra l'app Hydor (assomiglia a *Aqamai_KPM_a6:e5:7c:37:40:4d*) o l'indirizzo MAC della pompa. Se Cora non riesce a capire il modello da quello, scegli **Hydor Koralia Wi-Fi S** o **M** sotto **Modello**, poi tocca **Aggiungi**.

## La pagina della pompa {#the-pumps-page}

Apri la pompa dalla scheda **Dispositivi**. In alto vedi se è **Online** o **Offline** e cosa ha fatto Cora per ultimo, per esempio **Impostato da Cora alle 08:53**, **Esegue il programma salvato** o **Alimentazione fino alle 12:30**. Una pompa nuova dice **Non ancora impostato da Cora**.

La pagina è organizzata come ogni pagina di pompa di movimento in Cora Mobile. La scheda in alto ha l'interruttore di accensione, l'impostazione attuale, come *Onda · 20-80%*, e **Alimentazione**. Se l'ultimo comando non è arrivato alla pompa, qui vedi il motivo.

Sotto, scegli tra **Manuale** e **Programmazione**, e ognuno ha la sua scheda. Il lato in esecuzione riporta **in esecuzione**. Scegliere **Programmazione** avvia la programmazione salvata della pompa. Scegliere **Manuale** torna all'ultima impostazione per tutto il giorno.

### Manuale {#same-all-day}

Tocca una modalità per usarla tutto il giorno: **Onda**, **Morbido**, **Costante**, **Casuale** o **Notte**. Poi imposta:

- **Flusso**, da 0 a 100%.
- **Flusso basso**, il flusso inferiore a cui scende uno schema **Onda**, **Morbido** o **Casuale**.
- **Periodo dell'onda**, da 0,25 a 2,5 secondi, solo per **Onda**.

Un cursore invia il nuovo valore quando lo rilasci.

Cora salva **Manuale** sulla pompa come programma a un solo piano, e fa lo stesso quando spegni la pompa. Un comando dal vivo da solo regge solo circa 10-20 minuti prima che la pompa torni al suo programma salvato, perciò è il salvataggio a farlo restare. La tua programmazione resta salvata in Cora e **Programmazione** la rimette.

Se la pompa potrebbe eseguire una programmazione impostata nell'app Hydor, che Cora non può leggere, la prima volta che la spegni o imposti **Manuale** da qui Cora chiede: *Sostituire la programmazione dell'app Hydor?* Tocca **Continua** per sostituirla o **Annulla** per tenerla. Voce e automazioni non chiedono: procedono.

### Pausa per l'alimentazione {#feeding}

Sotto **Alimentazione**, tocca **5**, **10**, **15** o **30** minuti. La pompa si ferma per la pausa e la pagina fa il conto alla rovescia (*Alimentazione · ancora 4:32*). Tocca **Termina alimentazione** per finire prima. Una pompa Hydor da sola mantiene uno stop solo per circa 10-20 minuti, quindi il Cora Max continua a inviarlo per tutta l'alimentazione, e la pompa resta ferma per tutta la pausa. Quando la pausa finisce, il Cora Max rimette ciò che la pompa stava facendo, quindi non devi tenere aperta la pagina.

### Programmazione {#schedule}

Una programmazione è un insieme di piani che si ripete ogni giorno. Ogni piano ha un orario di inizio e di fine, una modalità e il suo flusso. I piani iniziano e finiscono all'ora esatta o alla mezza, fino a 48 in una giornata. Un piano può durare durante la notte.

Ogni modifica passa dall'editor della programmazione. **Modifica**, toccare un piano e **Aggiungi alla programmazione** aprono tutti l'editor, con quel piano o uno nuovo pronto da modificare. Non viene inviato nulla alla pompa finché non tocchi **Applica**, che invia l'intera giornata in una volta (*Programma salvato e in esecuzione.*). Se la pompa potrebbe eseguire una programmazione impostata nell'app Hydor, Cora chiede in quel momento *Sostituire la programmazione dell'app Hydor?* Se chiudi l'editor prima di salvare, Cora chiede prima. Le parti della giornata senza piano sono mostrate sotto il grafico e la pompa resta a riposo in quei momenti. Un nuovo piano che si sovrappone a uno esistente sostituisce quelle mezz'ore.

Il menu della programmazione ha:

- **Copia programmazione su…**: seleziona altre pompe della vasca (Hydor, Jecod) e tocca **Rivedi**. Ogni pompa si apre nel suo editor con la giornata copiata e si salva per conto suo. Vedi [Programmare l'attrezzatura](/help/mobile-schedules#copying-a-program-between-pumps).
- **Copia da…**: prendi la programmazione di un'altra pompa di movimento su una qualsiasi delle tue vasche. Ogni piano riceve la modalità Hydor più vicina, gli orari passano alle mezz'ore, e la copia si apre nell'editor con un elenco di cosa è cambiato.
- **Salva programmazione come…**: conserva questa giornata con un nome, fino a 60 caratteri.
- **Programmazioni salvate…**: scegli una programmazione salvata e tocca **Carica nell’editor**. Sostituisce l'intera giornata della pompa quando la salvi. Le programmazioni salvate appartengono alla vasca, quindi qualsiasi pompa Hydor su di essa può usarli.
- **Condividi questa programmazione** e **Incolla un codice di programmazione…**: anche un codice incollato si apre nell'editor, e non viene inviato nulla finché non tocchi **Applica**.

### Rinominare e rimuovere {#renaming-and-removing}

Il menu a tre puntini in alto a destra ha **Rinomina**, **Impostazioni** e **Rimuovi dispositivo**. Rimuovere una pompa fa smettere a Cora di controllarla. La pompa continua a fare quello che stava facendo in quel momento e sulla pompa non viene ripristinato nulla.

## Sulla dashboard {#on-the-dashboard}

Puoi aggiungere un riquadro Hydor sul telefono e su Cora Max. Sul telefono tocca **Aggiungi riquadro** nell'editor della dashboard, scegli **Pompa di movimento** (*Qualsiasi pompa di movimento o gyre di questa vasca*) e poi la pompa. Su Cora Max aggiungi un riquadro **Pompa di movimento** nel suo editor e scegli la pompa. Il riquadro mostra il flusso e cosa sta eseguendo la pompa, e toccarlo apre la pagina della pompa. Di più in [Controllare l'attrezzatura da Cora Max](/help/max-device-control#hydor).

## Automazioni {#automations}

In **Impostazioni → Automazioni**, aggiungi l'azione **Controlla una pompa di movimento Hydor**. Compare sulle vasche con una pompa Hydor e funziona con qualsiasi attivatore.

Scegli la **Pompa**, poi l'**Azione**:

- **Imposta una modalità**: scegli la **Modalità**, poi il **Flusso** e, per Onda, Morbido o Casuale, il **Flusso basso**. Onda ha anche il **Periodo dell'onda**.
- **Spegni**.
- **Esegui il programma salvato**.
- **Termina la pausa di alimentazione**.
- **Pausa per l'alimentazione**: 5, 10, 15 o 30 minuti.

Nell'elenco delle pompe ogni pompa mostra il nome che le hai dato in Cora, altrimenti il modello e gli ultimi quattro caratteri dell'indirizzo MAC, per esempio *Hydor Koralia Wi-Fi M 404d*. L'indirizzo MAC è nella sezione **Connessione**, in **Impostazioni** nel menu a tre puntini della pagina della pompa. Nell'elenco delle automazioni un passaggio Hydor è descritto a parole, per esempio *Spegni la pompa Hydor* o *Metti in pausa la pompa Hydor per 10 min*. Di più sulle regole in [Automazioni e scene](/help/mobile-automation).

## Voce e Cora Assistant {#voice}

Puoi chiedere a Cora di impostare una modalità e un flusso, spegnere la pompa, eseguire il suo programma salvato o avviare o terminare una pausa per l'alimentazione, per esempio *"Imposta l'Hydor su onda al 70 per cento."* Cora ti dice cosa sta per cambiare e aspetta il tuo sì. Se la vasca ha più di una pompa Hydor, chiede quale. Cora dice che il comando è stato inviato, perché la pompa non può confermare di eseguirlo. Voce e automazioni non possono modificare un programma. Di più in [Fare domande a Cora](/help/mobile-assistant). Cora può anche spegnere la pompa per 1-120 minuti e riaccenderla da sola.

## Cosa funziona lontano da casa {#away-from-home}

Tutto nella pagina funziona da ovunque, perché ogni comando passa dal Cora Max a casa. Quel Cora Max deve essere acceso, online e sullo stesso Wi-Fi della pompa. Un comando che il Cora Max non ha preso entro 45 secondi viene scartato. Nulla viene inviato in ritardo, quindi riprova.

## Avvisi {#alerts}

Il Cora Max controlla ogni pompa ogni 30 minuti per impostazione predefinita, come una pompa Jecod; puoi cambiarlo per ogni pompa in **Controllo connessione** (5 o 15 minuti, 30 minuti, 1, 3 o 6 ore, o Disattivato). Il Cora Max controlla la pompa anche una volta quando apri la sua pagina, e il pulsante di aggiornamento la controlla subito. Una pompa che manca un controllo viene semplicemente ricontrollata all’intervallo successivo. Dopo tre controlli mancati (90 minuti con l’impostazione predefinita) la pagina mostra la pompa come **Offline** e ricevi *ha smesso di inviare dati*, e *invia di nuovo dati* quando torna. Una pompa che non ha mai risposto non lo fa scattare. Di più in [Avvisi e soglie](/help/mobile-alerts#stopped-reporting).

## Nel Registro attività {#activity}

I comandi Hydor compaiono nel Registro attività, sul telefono e su Cora Max, come righe **Pompa di movimento**: per esempio *Spenta*, *Impostato su Morbido 35-45%*, *Programmazione avviata*, *Programmazione modificata*, *In pausa per l'alimentazione (10 min)*, *Alimentazione terminata*. Ogni riga dice anche cosa li ha richiesti.

## Risoluzione dei problemi {#troubleshooting}

- *Cora Max non ha risposto. Controlla che sia acceso e online.* Il Cora Max sulla vasca non ha preso il comando. Controlla che sia acceso e connesso.
- *La pompa non ha risposto. Controlla che sia connessa al Wi-Fi.* Il comando è arrivato al Cora Max, ma la pompa non ha risposto. Controlla che la pompa sia alimentata e sullo stesso Wi-Fi del Cora Max.
- *Cora non è riuscita a inviarlo alla pompa.* Riprova. Se continua, controlla la pompa nell'app Hydor.
- *Hydor non ha accettato questa email e questa password.* Usa l'accesso dell'app Hydor, oppure inserisci l'indirizzo manualmente.
- *Questa pompa è già collegata a una vasca.* Rimuovila prima dall'altra vasca.
- La pompa non fa quello che mostra Cora. Qualcuno potrebbe aver salvato una programmazione nell'app Hydor, che sostituisce quello di Cora. Scegli di nuovo **Programmazione** o un'impostazione in Cora per inviarla.

La stessa pompa sullo schermo a parete è spiegata in [Controllare l'attrezzatura da Cora Max](/help/max-device-control#hydor).
