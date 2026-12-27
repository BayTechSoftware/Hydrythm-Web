---
title: Plafoniere GNC
description: Aggiungi una plafoniera GNC (BluRay X) a Cora, guarda uscita, temperature e programmazione, avvia un temporale o imposta i colori, anche con automazioni e voce.
section: Cora Mobile
reviewed: 2026-12-22
order: 19
group: Equipment
twin: max-device-control
---

Usa questa pagina per aggiungere una plafoniera GNC a Cora (il modello è la **BluRay X**), leggere cosa sta facendo e avviare un temporale o impostare i colori a mano. Parti da **Dispositivi → Aggiungi dispositivo → GNC**.

## Cosa ti serve {#what-you-need}

- Un Cora Max nella vasca, vicino alla plafoniera. Il Cora Max legge la plafoniera via Bluetooth e le invia i tuoi comandi. Senza, la riga **GNC** mostra **Richiede Cora Max** ed è disattivata.
- Il telefono vicino alla plafoniera mentre la aggiungi, con il Bluetooth acceso e il permesso Bluetooth per Cora. La prima ricerca la fa il telefono.
- Per vedere e modificare la programmazione e i programmi della plafoniera, il tuo account GNC (quello che usi nell'app GNC Neeos). Questa parte è facoltativa.

## Aggiungere una plafoniera {#adding-a-light}

1. Vai in **Dispositivi → Aggiungi dispositivo → GNC**.
2. Il telefono cerca le plafoniere nelle vicinanze via Bluetooth, come fa per una Radion. Ogni plafoniera trovata mostra il suo nome e la potenza del segnale. Se non compare niente, vedrai *Nessuna plafoniera GNC trovata. Avvicinati e cerca di nuovo.* Tocca **Scansiona di nuovo**.
3. Scegli la tua plafoniera e tocca **Collega a…**, poi scegli la vasca nel foglio che si apre.
4. Poi arriva il passaggio dell'account GNC. Se hai già collegato un account, puoi toccare **Usa** con la sua email, oppure **Accedi con un altro account GNC**. Oppure tocca **Continua senza account GNC**: usi solo il Bluetooth, e la plafoniera funziona comunque tramite il Cora Max.
5. Dai un nome in **Dai un nome alla plafoniera** (il nome è facoltativo) e tocca **Aggiungi**.

Una plafoniera appartiene a una sola vasca. Aggiungerla a un'altra vasca la toglie dalla prima. Aggiungere una plafoniera non scrive nulla sulla plafoniera stessa.

Prima che la plafoniera venga salvata, Cora può controllare quanto è occupato il Bluetooth del Cora Max. Vedi [Capacità Bluetooth](/help/mobile-devices#bluetooth-capacity).

## Collegare il tuo account GNC {#linking-your-gnc-account}

Collegare il tuo account GNC permette a Cora di mostrare il programma della plafoniera e il nome del programma, anche quando nessun Cora Max è vicino. Lo fai nel passaggio dell'account quando aggiungi una plafoniera, oppure dopo con **Collega account GNC** nella pagina della plafoniera.

1. Accedi con l'email e la password che usi nell'app GNC Neeos, poi tocca **Connetti**.
2. Sotto *Scegli a quale vasca appartiene ogni plafoniera.*, scegli una **Vasca** per ogni plafoniera dell'account.
3. Decidi su **Resta connesso**. All'inizio è attivo. Se è attivo, Cora conserva la tua password GNC, cifrata, e accede di nuovo da sola. Se è disattivo, Cora conserva solo un accesso temporaneo e ti manda una notifica quando devi accedere di nuovo.
4. Tocca **Collega a Cora**.

Cora controlla il tuo account GNC ogni 15 minuti. Se GNC smette di accettare l'accesso, ricevi una notifica **Riconnetti GNC** e la sezione **Account GNC** della plafoniera dice **Accesso necessario**. Tocca **Ricollega** per accedere di nuovo.

**Scollega account** nella pagina della plafoniera fa smettere a Cora di leggere la programmazione di quella plafoniera da GNC e le fa dimenticare l'accesso salvato.

## La pagina della plafoniera {#the-lights-page}

Apri la plafoniera dalla scheda **Dispositivi**, oppure tocca il suo riquadro nella dashboard (vedi [Nella dashboard](#on-the-dashboard)). Dall'alto, la pagina mostra:

- **Stato**: il modello, il firmware e quando Cora ha sentito l'ultima volta la plafoniera.
- **Comandi**: **Temporale** e **Colori** (sotto). Compaiono solo quando un Cora Max legge la plafoniera.
- **Programmazione**: il programma che la plafoniera esegue e un grafico della sua giornata, con accanto **Modifica programmazione** e **Programmi** (vedi [Programmi](#programs)). Senza un account GNC collegato dice *Collega il tuo account GNC per modificare i programmi.* e mostra **Collega account GNC**.
- **Emissione attuale della plafoniera**: cosa sta facendo ora ciascuno dei sette canali, più la potenza stimata della plafoniera in watt, calcolata dai suoi 140 W nominali. Per GNC non c'è alcun valore PAR.
- **Temperatura**: **LED 1**, **LED 2** e **Controller**, con un avviso quando la plafoniera scalda troppo.
- **Effetti**: **Probabilità di nuvole**, **La luna segue la fase lunare**, la **Luna** di oggi e, quando è attiva, la **Modalità manuale**.
- **Connessione**: lo stato **Wi-Fi** e **Cloud GNC** della plafoniera e quando è stata vista l'ultima volta.
- **Account GNC**: **Collegato**, **Accesso necessario**, **Aggiornamento necessario** o **Non collegato**.
- **Rimuovi dispositivo**, nel menu a tre puntini della pagina. È l'unico posto dove rimuovere una plafoniera, sia per il telefono sia per Cora Max: il Cora Max smette di leggerla e lo storico resta.

## Nella dashboard {#on-the-dashboard}

Una plafoniera GNC può stare nella dashboard del telefono come riquadro. Nell'editor della dashboard tocca **Aggiungi riquadro**, scegli **Luce** (*Qualsiasi luce di questa vasca*) e poi la plafoniera per nome. Toccando il riquadro si apre la pagina della plafoniera GNC. Di più in [Riferimento dei widget](/help/mobile-widgets). Con due o più plafoniere GNC nella vasca, l'editor offre anche un riquadro **Tutte le luci GNC** che apre la pagina **Tutte le luci GNC** (vedi [Tutte le plafoniere GNC](#all-gnc-lights)).

## Tutte le plafoniere GNC {#all-gnc-lights}

Quando la vasca ha più plafoniere GNC, tocca la riga del gruppo **GNC** in **Dispositivi**, oppure il riquadro **Tutte le luci GNC** nella dashboard, per aprire la pagina **Tutte le luci GNC**. Ha le stesse azioni della pagina di una singola plafoniera. In alto, il chip **Tutta la vasca** e un chip per ogni plafoniera ti permettono di lavorare su tutte le plafoniere insieme o su una sola. Con **Tutta la vasca** selezionato, l'anello **Luminosità**, **Modifica programmazione** e **Usa questo programma** valgono per ogni plafoniera selezionata, perché le plafoniere di una stessa vasca GNC condividono un programma.

## Luminosità e modalità {#brightness-and-modes}

**Luminosità** è un anello nella pagina della plafoniera, come l'anello di intensità di una Radion. È il canale più luminoso del programma, come su una plafoniera ATI: l'anello scala l'intero programma in modo che il suo canale più luminoso diventi il valore impostato. **100 %** è il tuo programma così com'è. Trascinalo e la plafoniera segue subito, tramite il Cora Max accanto. Un attimo dopo che hai lasciato, Cora scrive il programma scalato nel tuo account GNC e la plafoniera lo esegue. Cora dice *Luminosità impostata al 60 %* e offre **Annulla**. Serve che il tuo account GNC sia collegato. Senza, l'anello te lo dice. Con **Tutta la vasca** selezionato vale per ogni plafoniera selezionata.

La **Cronologia luminosità** nelle **Impostazioni plafoniera** (**Impostazioni** nel menu a tre puntini) elenca ogni modifica. **Ripristina** rimette la plafoniera com'era in quel momento. Prima di ogni modifica del programma, Cora conserva anche una copia del programma precedente. La trovi in **Prima di ogni modifica** dentro **Programmi**; tocca **Ripristina** per tornare a quella.

**Attenua**, **Foto** e **Pesci** sono modalità. Sceglietene una e quanto deve durare (1, 5, 15, 30 o 60 minuti). Poi la plafoniera torna al suo programma, circa 5 secondi dopo **Ferma Attenua** (o Foto, o Pesci) se la termini prima. In **Impostazioni della plafoniera → Modalità**, **Livello di attenuazione** imposta quanto si abbassa la luce. Foto e Pesci impostano ciascuna una quota di ogni colore. **Salva** tiene i tuoi valori e **Ripristina predefiniti** riporta quelli standard. Le impostazioni di **Attenua**, **Foto** e **Pesci** sono condivise da tutte le plafoniere GNC della vasca.

Luminosità e modalità aspettano mentre un temporale o un'altra modalità è in corso: *Attendi la fine del temporale o della modalità*.

## Temporale e Colori {#storm-and-colours}

Si trovano su Cora Max e sul telefono. Dal telefono i comandi vanno al Cora Max accanto alla plafoniera, quindi funzionano anche lontano da casa, purché quel Cora Max sia acceso e online.

**Temporale** chiede *Quanto deve durare il temporale?* Scegli 1, 5, 15, 30 o 60 minuti. Mentre è in corso, la pagina mostra quando finisce. Subito dopo averne avviato uno, il pulsante fa il conto alla rovescia **Ferma tra 10 s**, poi diventa **Ferma temporale**. Dopo uno stop, la plafoniera torna al suo programma in circa 10 secondi.

**Colori** apre sette barre: UV 405, UV 420, Blu, Bianco, Rosso, Luna bianca e Luna blu. Trascina una barra e la plafoniera la segue. I colori manuali durano al massimo 30 minuti, con un conto alla rovescia (*Ritorno alla programmazione tra 29:41*). Tocca **Torna alla programmazione** per finire prima. Anche chiudere il foglio o uscire da Cora Mobile li termina. Non puoi impostare i colori durante un temporale: Colori si riapre quando il temporale finisce.

Se un comando non può passare, Cora ne dice il motivo, per esempio *Un Cora Max vicino a questa plafoniera GNC deve essere online per inviarlo.* o *Cora Max non è riuscito a raggiungere la plafoniera GNC via Bluetooth. Riprova.*

## Programmi {#programs}

Con il tuo account GNC collegato, leggi e modifichi i programmi della plafoniera dalla parte **Programmazione** della sua pagina. Senza un account collegato, tocca prima **Collega account GNC** (*Collega il tuo account GNC per modificare i programmi.*). La plafoniera applica una modifica entro pochi minuti (*Salvato. La plafoniera lo applicherà entro pochi minuti.*).

- **Modifica programmazione** apre l'editor del programma che la plafoniera esegue ora. Cambia i punti sul grafico, poi tocca **Salva programma**. Un modello GNC non viene mai modificato: salvando si crea una tua copia (al nome viene aggiunto " (Cora)") che viene data alla plafoniera.
- **Programmi** apre l'elenco dei programmi del tuo account GNC. Quello che la plafoniera esegue è segnato **In uso**, i modelli di GNC sono segnati **Modello GNC** e ogni riga mostra la sua descrizione e quanti punti ha. Tocca una riga per **Usa questo programma**, **Modifica programma**, **Duplica** o **Elimina programma**. Un modello si può solo duplicare (*Duplicalo e modifica la copia.*), e il programma in uso non si può eliminare finché non ne usi un altro. **Elimina programma** chiede conferma, mentre **Duplica** chiede un nome e una descrizione facoltativa per la copia.
- **Nuovo programma**, il pulsante in fondo all'elenco, avvia un nuovo programma nell'editor.
- Il menu in alto a destra ha **Ripristina il predefinito GNC**, che dopo la tua conferma riporta la programmazione della plafoniera alle impostazioni di fabbrica GNC.

In fondo all'editor, **Impostazioni del programma** contiene: **Nome del programma** (da 1 a 60 caratteri), **Descrizione (facoltativa)** (fino a 1000 caratteri), **Probabilità di nuvole**, **Luce lunare** (con **Luna blu** e **Luna bianca**) e **La luna segue la fase lunare**, che richiede la luce lunare accesa. Un programma ha da 3 a 48 punti. L'editor ha lo stesso anello **Luminosità** della Radion (vedi [EcoTech](/help/mobile-ecotech#radion)). Se GNC non accetta una modifica, Cora lo dice e non cambia nulla. L'editor ha anche **Sposta**, **Fine** e **Carica da un'altra plafoniera** (vedi [Strumenti dell'editor della programmazione](/help/mobile-straton#editor-tools)).

## Mappa della luce e gruppi di luci {#light-map-and-groups}

**Mappa della luce** (un cubo) nella pagina della plafoniera apre la mappa di tutta la vasca. Sulla mappa il PAR è una stima ricavata dalla programmazione della luce, come per le altre marche. Una plafoniera GNC può anche far parte di un gruppo di luci, con altre plafoniere GNC o con luci di altre marche. Vedi [Gruppi di luci, mappa della luce e disposizione](/help/mobile-lights).

## Avvisi {#alerts}

- **Avviso di sovratemperatura**, un interruttore nella pagina della plafoniera, è attivo all'inizio. Ti avvisa quando la plafoniera segnala surriscaldamento o raggiunge 60 °C, e di nuovo quando torna a posto. La pagina stessa mostra un avviso da 57 °C e uno critico da 60 °C.
- Una plafoniera risulta online finché Cora ha avuto sue notizie entro il più lungo tra 60 minuti e tre intervalli di lettura (circa 90 minuti con l'intervallo abituale di 30 minuti). Se tace più a lungo, ricevi un avviso *ha smesso di inviare dati*. Una plafoniera conta come attiva se l'ha sentita o il Cora Max o il tuo account GNC collegato. Controlla l'alimentazione, la portata Bluetooth e che il Cora Max sia acceso. Di più in [Avvisi e soglie](/help/mobile-alerts#stopped-reporting).

L'interruttore **La plafoniera smette di rispondere** nella pagina della plafoniera è attivo all'inizio. Se lo spegni, Cora non invia più l'avviso *ha smesso di inviare dati* per quella plafoniera e cancella quello aperto. **Modifica effetti** sotto **Effetti** apre le impostazioni del programma, come la luce lunare e il seguire la fase lunare.

## Automazioni, voce e Registro attività {#automations-voice-activity}

- **Automazioni.** Sul telefono, l'azione **Controlla un dispositivo EcoTech, GNC o ATI** elenca le tue plafoniere GNC. Una plafoniera GNC ha due passaggi: **Avvia un temporale** (con **Durata del temporale**, da 1 a 60 minuti) e **Ferma il temporale**. Le scene di Cora Max hanno gli stessi due passaggi sotto **Controlla una plafoniera GNC**. Vedi [Automazioni](/help/mobile-automation).
- **Voce.** Chiedi a Cora Assistant o a Cora Max: *"Avvia un temporale sulla plafoniera della vasca per 10 minuti."* oppure *"Ferma il temporale."* Cora chiede il tuo sì prima di eseguire. Serve Cora Max 0.28.192 o più recente, o una versione recente di Cora Mobile. I colori e i programmi non si possono impostare a voce.
- **Registro attività.** Gli avvii e gli stop dei temporali e i colori manuali compaiono nel [Registro attività](/help/mobile-activity), sul telefono e su Cora Max.
- **Altre regole.** Il problema del dispositivo **Luce GNC troppo calda** può avviare una regola. Come la scheda Dispositivi giudica una plafoniera che si è fatta silenziosa è spiegato in [Dispositivi Bluetooth](/help/mobile-devices#devices-bluetooth).

## Cosa funziona lontano da casa {#away-from-home}

- Con il tuo account GNC collegato: il programma, il nome del programma, se GNC vede la plafoniera, gli avvisi di temperatura e la modifica dei programmi.
- Con un Cora Max accanto alla plafoniera online: **Temporale**, **Colori**, e i temporali avviati da un'automazione o a voce.
- Sempre in sola lettura: l'uscita in tempo reale, gli effetti e lo stato del Wi-Fi.

Cambiare il Wi-Fi della plafoniera da Cora Mobile non è possibile, quindi lì non c'è nessun pulsante. Usa l'app GNC Neeos. Cora Max mostra **Cambia Wi-Fi** nelle impostazioni della luce, ma è disattivato finché non è stato testato.

## Risoluzione dei problemi {#troubleshooting}

- **Nessuna plafoniera trovata.** Avvicinati alla plafoniera, controlla che il Bluetooth sia acceso e che Cora abbia il permesso, poi tocca **Scansiona di nuovo**.
- **Niente Temporale o Colori nella pagina.** Nessun Cora Max legge ancora la plafoniera. Avvicina un Cora Max alla plafoniera e controlla che sia acceso.
- *Nessun Cora Max legge ancora questa plafoniera GNC. Posiziona un Cora Max vicino e riprova. Non è stato inviato nulla.* Stessa soluzione.
- *Troppe modifiche in poco tempo, quindi questa non è stata inviata. Riprova tra un attimo.* Aspetta un momento e riprova.
- *GNC non ha accettato questa email e questa password.* Usa l'accesso dell'app GNC Neeos. Se la pagina dice *Attiva il tuo account GNC nell'app Neeos, poi ricollegati.*, fallo prima.

La stessa plafoniera sullo schermo a parete è spiegata in [Controllare l'attrezzatura da Cora Max](/help/max-device-control#gnc).
