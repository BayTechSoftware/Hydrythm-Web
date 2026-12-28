---
title: Controllare la tua attrezzatura
description: Apri la pagina di un dispositivo per vederne lo stato in tempo reale e comandare prese, pompe, teste di dosaggio e tester, marca per marca.
section: Cora Mobile
reviewed: 2026-12-27
order: 13
group: Equipment
twin: max-device-control
---

Usa la pagina di un dispositivo per vederne lo stato in tempo reale e cambiare quello che sta facendo. Aprila da **Dispositivi** → tocca il dispositivo, oppure tocca il suo riquadro sulla dashboard.

![La pagina di un ReefATO+ in Cora Mobile](img/mobile-device-detail.webp "Lo stato, le letture di oggi e il livello dell'acqua, poi perdite, rabbocchi e pompa.")

Ogni pagina dispositivo è organizzata allo stesso modo. Nome e dettagli sono in alto, poi una fila di letture in tempo reale, gli stati che il dispositivo riporta e i suoi comandi. Il menu a tre puntini in alto a destra ha **Rinomina**, **Avvisi**, **Impostazioni** e **Rimuovi dispositivo**, e mostra solo ciò che il dispositivo supporta. **Avvisi** imposta le soglie di avviso di quel dispositivo, come descritto in [Materiali di consumo](/help/mobile-consumables). La vasca a cui appartiene e la sua connessione sono in **Impostazioni**. Come aggiungere un dispositivo all'inizio è spiegato in [Collegare la tua attrezzatura](/help/mobile-connections).

Vai alla tua attrezzatura: [Neptune Apex](#neptune-apex) · [Trident](#trident) · [DŌS](#dos) · [Red Sea](#red-sea) · [ReefDose](#reefdose) · [ReefRun](#reefrun) · [ReefMat](#reefmat) · [ReefATO+](#reefato) · [Avvisi della pompa dosometrica](#doser-alerts) · [Jecod](#jecod) · [AquaWiz](#aquawiz)

:::warning Questi comandi agiscono sull'attrezzatura in funzione
Non c'è anteprima e non c'è annulla. Alcuni comandi ti chiedono prima di confermare.
:::

## Cosa succede quando invii un comando {#what-happens-when-you-send-a-command}

Un comando non va sempre a buon fine. Cora ti dice quale di quattro cose è successa:

| Esito | Significato |
|---|---|
| **Confermato** | L'attrezzatura ha accettato la modifica e ha riportato il suo nuovo stato |
| **Non confermato** | Il comando è partito, ma non è tornata nessuna risposta. **Vuol dire "non lo sappiamo". Non vuol dire che abbia funzionato.** Controlla lo stato del dispositivo stesso |
| **Rifiutato** | Qualcosa l'ha respinto (una regola di sicurezza, un blocco o l'attrezzatura stessa), oppure nessun dispositivo Cora l'ha preso in tempo. È stato annullato e non è stato eseguito niente |
| **Nessun cambiamento** | L'attrezzatura era già impostata come hai chiesto |

Ogni esito viene registrato nel [Registro attività](/help/mobile-activity), insieme a cosa l'ha causato.

Senza un Cora Max nella vasca, l'attrezzatura Neptune Apex, Red Sea e Jecod funziona solo in locale: il telefono deve essere sulla stessa rete (o a portata Bluetooth) per inviare un comando. Con un Cora Max nella vasca, Cora Mobile lo invia tramite quel Cora Max, anche quando sei fuori casa.

## In corso {#running-now}

Finché qualcosa è in corso, nell'intestazione della dashboard compare una pillola **In corso**: una modalità alimentazione, una scena a tempo o un dosaggio. Toccala per aprire un foglio con una riga per ogni attività in corso e il suo orologio. Dove Cora sa fermare quel tipo di attività, la riga ha un pulsante **Ferma**. Dopo averlo toccato diventa **Fermato**, oppure **Non confermato** in arancione se il dispositivo non ha confermato. Un'alimentazione avviata fuori da Cora non mostra la pillola.

## Neptune Apex {#neptune-apex}

![La pagina di un Apex in Cora Mobile, con lo stato, i moduli Trident e Mappatura parametri](img/mobile-apex.webp "La pagina dell'Apex: Stato, Moduli e Mappatura parametri.")

La pagina dell'Apex mostra lo stato del controller, poi **Moduli** e **Mappatura parametri**. Il suo menu a tre puntini ha **Rinomina**, **Impostazioni** e **Rimuovi dispositivo**.

- **Moduli** elenca ogni Trident e DŌS installato. Toccane uno per aprire la sua pagina.
- **Mappatura parametri** è dove scegli cosa alimenta ogni sonda. Le sonde arrivano in Cora come fonti, e puoi metterle su una dashboard. Vedi [Mappatura parametri e sonde](/help/mobile-probes).
- **Vasche**, in **Impostazioni** nel menu, mostra quali vasche serve l'Apex. Tocca **Modifica** per cambiarle.
- Le **prese** passano tra **Auto**, **Off** e **On** da un widget **Presa** sulla dashboard. Auto restituisce il controllo alla programmazione del tuo Apex. Vedi [Guida ai widget](/help/mobile-widgets#outlet).
- **Spenta per N min.** Nel foglio di una presa, **Spegni per 30 min** spegne subito la presa, e Cora la riaccende allo scadere del tempo. Scegli 1, 5, 10, 15, 20, 30, 45, 60, 90 o 120 minuti con **Più breve** e **Più lungo**. Cora dice *Spenta. Cora la riaccende tra 30 min.* Se non è riuscita a impostare il timer, o se nessun Cora Max online può riaccendere la presa, lo dice, e la riaccendi tu. Il pulsante non è offerto quando la presa è già spenta, e ogni comando successivo alla presa annulla il timer.

Il tuo Apex continua a seguire la sua programmazione. Cora cambia una presa solo quando glielo chiedi.

## Trident {#trident}

La pagina del Trident mostra lo stato attuale del test e i livelli di reagente e acqua di scarico. Da qui puoi avviare un test.

Puoi anche impostare un avviso per i test rimanenti e per il flacone dei rifiuti, così Cora ti avvisa prima che finisca il reagente o che il flacone si riempia. Vedi [Materiali di consumo](/help/mobile-consumables).

## DŌS {#dos}

![La pagina di un DŌS che dice che il DŌS non risponde sull'AquaBus, con l'ultima autonomia, la dose di oggi e il piano giornaliero](img/mobile-dos.webp "Un DŌS fuori dall'AquaBus: la pagina mostra gli ultimi valori noti e una scheda Richiede attenzione.")

Un DŌS QD funziona esattamente come un DŌS, e tutto quello che c'è qui vale per entrambi. Quando un Cora Max legge il tuo Apex, le teste di dosaggio compaiono nella pagina del DŌS. Non compaiono mai nell'elenco delle prese.

Ogni testa di dosaggio mostra cosa sta dosando, la sua programmazione, quanto ha dosato oggi e quanto resta nel contenitore. Mostra anche l'**autonomia**, cioè quanti giorni durerà al ritmo attuale.

Se il DŌS smette di rispondere sull'AquaBus, la sua pagina mostra **Fuori bus** e una scheda **Richiede attenzione**. I valori sulla pagina sono allora gli ultimi riportati, non quello che sta facendo adesso. Controlla il cavo AquaBus del modulo e l'Apex.

Per ogni testa puoi:

- **Sospendi** e **Riprendi** la sua programmazione
- **Riempi**, per dire a Cora che il contenitore è di nuovo pieno o impostare quanto ne contiene (**Volume totale** è la dimensione del contenitore, **Volume rimanente** è quanto c'è adesso, e **Pieno** imposta l'uno uguale all'altro)
- **Dosa ora**, per una dose misurata a mano

:::note Modifica le programmazioni in Apex Fusion
Cora mostra la programmazione e tiene traccia di quanto è stato dosato, ma non cambia la programmazione. Programmazione, velocità di dosaggio e numero di dosi si modificano nell'app Apex Fusion. Sospendere, riempire e dosare a mano funzionano qui.
:::

:::note Misura una testa prima di dosare a mano
Cora non dosa a mano da una testa finché la testa non è stata misurata. **Misura per dosare** e **Rimisura** sono sul Cora Max che dosa per la vasca. Cora fa funzionare la testa per venti secondi, tu misuri quanto è uscito e Cora calcola la velocità reale della testa. Una misura vale per ogni Cora Max e per Cora Mobile. Misura ogni testa una volta, e di nuovo dopo aver cambiato il tubo.
:::

:::warning Un DŌS continua a dosare quando il contenitore è vuoto
L'unità non ha un sensore di livello e non si ferma da sola. Imposta un avviso di rifornimento per ogni testa in **Avvisi** nel menu a tre puntini della pagina del DŌS, così Cora ti avvisa prima che il contenitore resti a secco. Vedi [Avvisi della pompa dosometrica](#doser-alerts).
:::

La sezione **Consumo** nella pagina di un DŌS funziona come quella di un ReefDose: **Usa la pompa dosometrica per il consumo** è un solo interruttore per tutto il DŌS, e ogni testina ha il proprio prodotto **Conta come**. Reef Buddy conta il volume giornaliero programmato per la testina, non quanto ha già dosato oggi. Una testina con la programmazione spenta, o che usi per il rabbocco, i cambi d'acqua o il cibo, non viene contata. Vedi [Consumo](/help/mobile-dosing#consumption).

### Se una testa potrebbe ancora dosare {#dos-held-head}

Dopo un dosaggio manuale, Cora Max ferma la testa e controlla che si sia fermata. Se non riesce a confermarlo, un banner rosso lo dice: *Cora non è riuscito a confermare che Iodio si sia fermata dopo un dosaggio manuale, quindi potrebbe ancora dosare. Apri subito Apex Fusion e rimetti la testa su Auto. Cora continua a provare a fermarla.* Ricevi anche una sola notifica critica, *Iodio: potrebbe ancora dosare*. Apri Apex Fusion e rimetti la testa su Auto. Quando non è più su Manual On, cancella l'avviso con il pulsante del banner e conferma **Cancellare l'avviso per Iodio?** Cora smette allora di provare, e all'Apex non viene inviato nulla. Sul telefono la richiesta passa dal Cora Max della vasca: *Hai chiesto a Cora Max di cancellare l'avviso. Qui scompare quando Cora Max lo ha fatto.*

Fuori dalla rete dell'Apex, anche **Riempi** e **Pausa** o **Riprendi** passano dal Cora Max della vasca, e Cora rilegge il risultato. Accanto vedi *Cora Max ha risposto l'ultima volta alle 14:05.* Se è vecchio, aggiunge *Potrebbe non rispondere in questo momento, quindi una modifica inviata ora potrebbe restare in attesa o essere annullata.*

### A cosa serve ogni testa {#dos-head-use}

Dai a ogni testa un **tipo di uso** così Cora sa cosa fa e ne parla correttamente. Le scelte sono **Integratore**, **Cambio d'acqua: nuova acqua salata in entrata**, **Cambio d'acqua: acqua vecchia in uscita**, **Kalkwasser**, **Reattore di calcio**, **Alimento**, **Rabbocco** e **Altro**. Impostalo in **Usata per** nelle impostazioni della testa.

I due tipi di uso del cambio d'acqua vanno in **coppia**. Imposta la **Testa abbinata** di una testa sulla testa che sposta l'acqua nel verso opposto, e Cora tratta le due come un'unica coppia per il cambio d'acqua.

Un contenitore può arrivare a 1.000 L, per ogni tipo di uso. L'Apex da solo conta solo fino a 150 L, quindi oltre quel valore Cora segue il contenitore da sé in base a quanto dosa la testa. Inserisci il **Volume totale** quando lo configuri. Cora inoltre ogni tanto azzera il contatore interno dell'Apex, e il Registro attività lo mostra come *Contatore interno dell'Apex reimpostato a 150 L*.

Ogni testa, tranne quelle Integratore e Cibo, ha anche un limite **Dose massima manuale**, così un errore di battitura non può trasformare una dose manuale in qualcosa di molto più grande di quello che volevi. Le teste Integratore e Cibo mantengono invece un piccolo limite fisso. Una volta impostato quel limite, la testa può avere anche un **Limite giornaliero per automazioni e Assistente**, che sostituisce il valore predefinito di 10 mL al giorno.

## Red Sea ReefBeat {#red-sea}

Ogni unità Red Sea ha una pagina adatta a quello che fa:

| Unità | La pagina mostra | Puoi |
|---|---|---|
| [ReefDose](#reefdose) | Ogni testa, il suo contenitore e quanto ha dosato | Dosare, cambiare la dose giornaliera |
| [ReefRun](#reefrun) | Velocità e stato delle pompe di risalita e dello schiumatoio | Cambiare la velocità, accendere o spegnere una pompa |
| [ReefMat](#reefmat) | Il rotolo rimanente, in giorni e metri | Far avanzare il tappetino, impostare **Impostazioni ReefMat**, registrare un rotolo nuovo |
| [ReefATO+](#reefato) | Livello del serbatoio e attività di rabbocco | Impostare un avviso per il serbatoio |



Quando sei lontano dalla rete dell'unità, Cora Mobile invia i comandi Red Sea tramite un Cora Max nella vasca. Se nessun Cora Max può farlo, la pagina lo dice e non viene inviato niente.

## ReefDose {#reefdose}

![La pagina di un ReefDose 4 in Cora Mobile](img/mobile-reefdose.webp "Lo stato, le teste e il totale di oggi, Usa la pompa dosometrica per i consumi, poi ogni testa di dosaggio.")

Per ogni testa puoi impostare **Dose al giorno** e **Rimanente nella bottiglia**, usare **Dosa ora** e **Attiva programmazione**. Gli avvisi di rifornimento si impostano per testa con **Avvisi** nel menu a tre puntini, come descritto in [Avvisi della pompa dosometrica](#doser-alerts). Quando una testa ha un prodotto in **Conta come**, **Apri la scheda del prodotto** sulla testa porta alla pagina di quel prodotto.

Ogni testa ha una **Dose giornaliera massima**, all'inizio 300 mL al giorno. Limita quanto possono dosare in un giorno le automazioni, l'Assistente, la voce e la dose giornaliera che imposti. Tocca il riquadro **Dose giornaliera massima**, inserisci i mL al giorno (più di 0, fino a 10.000) e salva, oppure tocca **Usa il valore predefinito**. Oltre il limite Cora dice *40 mL superano la dose giornaliera massima di 30 mL di questa testa. Alza prima la dose giornaliera massima nelle impostazioni di questa testa.* Gli altri dosatori condividono questa impostazione. Un Versa parte da 500 mL. Un Neptune DŌS mantiene il proprio **Limite giornaliero per automazioni e Assistente**, all'inizio 10 mL.

La sezione **Dosaggio** mostra le **Prossime dosi**, quanto ha dosato oggi ogni testa (**Dosato oggi finora**) e **Dosato per testa** negli **Ultimi 7 giorni** o in **Totale**. Cora legge questi dati mentre un Cora Max o il tuo telefono è sulla rete di casa.


## ReefRun {#reefrun}

ReefRun comanda le pompe di risalita e dello schiumatoio. Non è una pompa di movimento. Puoi cambiare la velocità di una pompa, accenderla o spegnerla e regolare le impostazioni dello schiumatoio.


## ReefMat {#reefmat}

La pagina del ReefMat mostra quanto rotolo resta, in giorni e metri. Tocca **Avanza ora** per far avanzare il tappetino a mano. Cora chiede prima **Avanzare il tappetino ora?** Puoi anche impostare un avviso di rifornimento per il rotolo.

Apri **Impostazioni** nel menu a tre puntini e tocca **Impostazioni ReefMat**:

- **Avanzamento programmato** attiva un avanzamento a orari fissi, separato dal sensore di avanzamento automatico già presente nella pagina. Attivalo e imposta ogni quanto, e di quanto ogni avanzamento sposta il tappetino.
- **Modello ReefMat** e **Posizione motore** (**Sinistra** o **Destra**) dicono a Cora quale unità e quale orientamento hai.

Dopo aver caricato un rotolo nuovo, dillo a Cora con **Nuovo rotolo**: il suo spessore, e il diametro esterno se lo conosci. **Avanza ora** fa solo avanzare il tappetino che hai già caricato.

## ReefATO+ {#reefato}

La pagina del ReefATO+ mostra il livello del serbatoio e i rabbocchi recenti. Imposta un avviso per il serbatoio con **Avvisi** nel menu a tre puntini. Cora stima quanti giorni restano al serbatoio dal consumo recente di rabbocco, e puoi chiederlo anche all'Assistente.

### Rabbocco a tempo {#reefato-timed}

Accanto a **Avvia rabbocco** e **Ferma rabbocco** c'è un rabbocco a tempo. Scegli da 1 a 60 secondi (all'inizio 10) e tocca **Rabbocca per 10 secondi**. Cora chiede **Avviare un rabbocco a tempo?**: *L'acqua osmotica scorre nella vasca per 10 secondi, poi Cora Max ferma la pompa.* Poi dice *Rabbocco per 10 secondi. Cora Max ferma la pompa allo scadere del tempo.* Un rabbocco a tempo passa sempre dal Cora Max della vasca e da Internet, quindi ne serve uno online. Se non ce n'è, Cora dice *Il rabbocco a tempo passa da Internet e Cora non è riuscita a raggiungerlo. Non è stato avviato nulla.* Mentre uno è in corso, un secondo dice *Su questo ReefATO+ è già in corso un rabbocco a tempo. Non è stato avviato nulla di nuovo.* L'attività mostra **Rabbocco a tempo**.

La pagina elenca anche ogni lettura che l'unità riporta, e ognuna si può usare in una regola. La lettura grezza della perdita si chiama **Valore grezzo del sensore perdite ATO** e non viene trattata come un sensore di perdite.

## Quando un'unità Red Sea si ferma da sola {#red-sea-stops}

Un'unità può fermarsi da sola. Una pompa ReefRun lo fa quando si riempie la coppetta dello schiumatoio, per esempio. Quando succede, la pagina dice perché e propone la soluzione:

| Unità | La pagina dice | Tocca |
|---|---|---|
| ReefRun | Quale pompa si è fermata e perché, per esempio *Coppetta piena. Vuotala, poi riprendi.* | **Riprendi** |
| ReefRun o ReefMat | **Arresto di emergenza** | **Elimina emergenza** |
| ReefMat | **Tappetino inceppato**, **Errore di installazione** o **Errore di configurazione** | **Riprendi** |
| ReefMat | *Carica un nuovo rotolo, poi confermalo nell'app di Red Sea.* | **Ho già caricato un nuovo rotolo** |
| ReefMat | **Il sensore richiede pulizia** | **Sensore pulito** |
| ReefDose | **Malfunzionamento della testa**, con il nome della testa | **Ripristina** |
| ReefATO+ | **Elimina guasto** | **Riprendi** |

Alcuni di questi ti chiedono prima di confermare. Lontano dalla rete dell'unità passano da un Cora Max nella vasca, come descritto in [Red Sea ReefBeat](#red-sea).

## Avvisi della pompa dosometrica {#doser-alerts}

Un DŌS e un ReefDose tengono i loro avvisi nella loro pagina. La scheda **Regole** di [Soglie di avviso](/help/mobile-alerts) ha una riga per pompa dosometrica che la apre, e anche il pulsante **Apri pompa dosometrica** di un avviso della pompa dosometrica ti porta qui.

Nella pagina di un DŌS, tocca **Avvisi** nel menu a tre puntini. Il pannello elenca ogni testa, e per ognuna puoi impostare:

- *[testa] · giorni rimanenti*, per esempio *Iodio · giorni rimanenti*: ricevi un avviso sotto questo numero di giorni di scorta
- *[testa] · rimanente*: ricevi un avviso sotto questa quantità rimasta nel contenitore
- **Spazio rimanente nel contenitore dei rifiuti**, per una testa che toglie l'acqua vecchia: ricevi un avviso quando il contenitore dei rifiuti si sta riempiendo
- **Avvisi di dose mancata**: un interruttore che ti avvisa quando la testa salta una dose programmata

Ogni soglia ha il suo interruttore, così puoi spegnerne una e tenerne il valore. Tocca **Salva** quando hai finito.

Nella pagina di un ReefDose, tocca **Avvisi** nel menu a tre puntini. Ogni testa ha la sua soglia di giorni rimanenti e il suo interruttore.

I valori predefiniti e gli altri materiali di consumo sono in [Materiali di consumo](/help/mobile-consumables).

## Pompe Jecod / Jebao {#jecod}

La pagina della pompa mostra lo schema d'onda attuale (modalità) e l'intensità, e puoi cambiarli entrambi. Ogni pagina di pompa di movimento in Cora Mobile (Jecod e Hydor) ha la stessa struttura: lo stato nella riga del titolo, accanto al nome della pompa, poi la scheda in alto con l'interruttore e **Alimentazione**, poi un selettore con **Manuale** e **Programmazione** e una scheda per ciascuno. Il selettore segna quello in corso con *· in corso*, e la pagina si apre su di esso.

Ogni modifica alla programmazione passa dall'editor della programmazione, e non viene inviato nulla finché non tocchi **Applica** lì. Creare una programmazione giornaliera, e copiarla da altre pompe o su altre pompe, salvarla o condividerla, è spiegato in [Programmare l'attrezzatura](/help/mobile-schedules).

Se la pompa fa parte di un gruppo, la pagina mostra il suo ruolo, come **Guida il gruppo**, **Segue: in sincrono** o **Segue: alternata**.

### Pausa per l'alimentazione {#jecod-feeding}

Avvia una pausa per l'alimentazione da **Alimentazione** nella pagina della pompa: tocca **5**, **10**, **15** o **30** min. Alcune pompe terminano la pausa da sole, e la pagina dice *La pompa termina questa fase da sola.*

:::warning Tieni aperta la pagina della pompa durante una pausa per l'alimentazione
Alcune pompe non terminano da sole un'alimentazione, e la pagina lo dice. Per queste, e per qualsiasi pompa con una programmazione, Cora Mobile ripristina lo schema d'onda e la programmazione solo finché la pagina della pompa resta aperta. Se lasci la pagina, la pompa resta ferma in modalità alimentazione, o resta fuori dalla sua programmazione, finché non la cambi di nuovo o tocchi **Programmazione**.
:::

Se la tua casa ha un Cora Max, è lui a concludere l'alimentazione e a riportare la pompa al suo programma allo scadere del tempo, anche con Cora Mobile chiuso. L'avviso qui sopra vale quindi solo quando non c'è un Cora Max.

Una pompa Bluetooth deve essere a portata del telefono per avviare un'alimentazione, e una pompa di rete deve essere sulla tua rete.

### Controlli guasti {#jecod-fault-checks}

**Controlli guasti** imposta ogni quanto Cora rilegge la pompa per poterti avvisare di un guasto, come una pompa bloccata o una che gira a secco. Se lo spegni, quegli avvisi si fermano per quella pompa. I controlli guasti richiedono un Cora Max nella vasca. La tua scelta viene salvata e i controlli partono quando ne aggiungi uno. **Usa questo per ogni pompa su questa vasca** copia l'impostazione su tutte.

### Far andare in opposizione a un'altra pompa {#jecod-anti-sync}

Nell'editor del programma, **Anti-sync da** carica la giornata di un'altra pompa Jecod della stessa vasca nell'editor di questa pompa, con ogni velocità invertita: il 30 % di là diventa 70 % qui. I periodi di arresto e di alimentazione restano come sono. Scegli l'altra pompa in **In opposizione a quale pompa?** A questa pompa non viene inviato nulla finché non tocchi **Applica**. Se nessun'altra pompa Jecod della vasca ha un programma, Cora dice *Nessun'altra pompa Jecod di questa vasca ha un programma da invertire.*

Una pompa dosometrica Jecod apre una pagina che mostra il piano di ogni testina, in sola lettura, e una sezione **Consumo**: **Usa la pompa dosometrica per il consumo** è un solo interruttore per la pompa, e ogni testina ha il proprio prodotto **Conta come**. Reef Buddy conta il volume giornaliero della programmazione di una testina finché il suo programma è attivo e dosa ogni giorno. Vedi [Consumo](/help/mobile-dosing#consumption).

## AquaWiz {#aquawiz}

La scheda AquaWiz mostra le tue letture di alcalinità, e il pH se la tua unità lo riporta. Cora non può comandare un AquaWiz, quindi cambia le sue impostazioni nell'app AquaWiz.

Sotto **Controller** nella pagina del dispositivo, Cora mostra ciò che il controller riporta, ogni riga solo se la riporta:

- il KH obiettivo;
- quanto integratore di alcalinità resta, con il livello di avviso impostato sul controller (per esempio *basso a 100 mL*);
- quanti mL servono per 1 dKH (per esempio *48 mL per dose di dKH*);
- la dose massima per misurazione (*Fino a 20 mL per misurazione*);
- la versione del firmware.

Sotto le letture la scheda dice quando è stata misurata l'ultima (per esempio *Misurato 14:00*) e da dove viene: **Ogni ora dal tuo Cora Max** oppure **Dal cloud AquaWiz, ogni 12 ore**. Mostra anche la **variazione del pH**. Aprire la pagina chiede una lettura fresca, e **Leggi ora** la chiede di nuovo, al massimo una volta ogni 15 minuti. Se una lettura non è cambiata è normale: l'unità misura solo ogni tanto.

La scheda mostra anche pompa e sonda del pH, e Cora ti avvisa quando la pompa segnala un guasto, oppure la sonda del pH si è guastata o sta per finire la sua vita. Vale per ogni AquaWiz, con o senza Cora Max. Quando un Cora Max legge l'unità ogni ora, la scheda mostra anche il livello del water box, e Cora ti avvisa quando resta basso o alto per oltre un'ora.

Se la tua unità segue il suo contenitore, Cora ti avvisa quando l'integratore sta finendo, al livello di avviso impostato sul controller. Puoi comunque cambiarlo dalla sua regola in [Soglie di avviso](/help/mobile-alerts), e la tua modifica resta.

Una regola o una scena può chiedere una lettura fresca con il passo **Leggi l'AquaWiz ora**. Legge al massimo una volta ogni 15 minuti per AquaWiz, e una regola eseguita prima salta la lettura.


## EcoTech, GNC, ATI, Inkbird, Hydor e telecamere {#ecotech-inkbird-cameras}

Hanno le loro pagine:

- Luci EcoTech Radion e pompe dosometriche Versa: [Plafoniere e pompe dosometriche EcoTech](/help/mobile-ecotech)
- Plafoniere GNC (BluRay X): [Plafoniere GNC](/help/mobile-gnc)
- Plafoniere ATI Straton X: [Plafoniere ATI Straton X](/help/mobile-straton)
- Pompe di movimento Hydor Koralia Wi-Fi: [Pompe Hydor Koralia Wi-Fi](/help/mobile-hydor)
- I monitor dell'aria della stanza Inkbird riportano solo letture, quindi non c'è niente da comandare: [Collegare la tua attrezzatura](/help/mobile-connections#inkbird-room-air-monitor)
- Telecamere e Controllo schiumatoio: [Telecamere e Controllo schiumatoio](/help/mobile-cameras)


## Cosa succede dopo che hai cambiato qualcosa {#what-happens-after-you-change-something}

Ogni modifica viene registrata nel [Registro attività](/help/mobile-activity), con la superficie da cui è arrivata. Se un dispositivo non accetta una modifica, anche questo viene registrato lì.
