---
title: Programmare l'attrezzatura
description: Crea nell'editor una programmazione giornaliera per una pompa Jecod, copiala da altre pompe o su altre pompe, salvala e condividila e controlla che la pompa l'abbia ricevuta.
section: Cora Mobile
reviewed: 2026-12-23
order: 14
group: Equipment
---

Usa questa pagina per dare a una pompa Jecod una **programmazione giornaliera**: una serie di fasce, ognuna con la sua intensità, che si ripete ogni giorno. Aprila da **Dispositivi** → tocca la pompa.

Le luci e le pompe di altre marche tengono le loro programmazioni nelle loro pagine: [EcoTech](/help/mobile-ecotech), [Hydor](/help/mobile-hydor), e ReefDose di Red Sea in [Controllare la tua attrezzatura](/help/mobile-device-control#red-sea).

![La pagina di una pompa Jecod in Cora Mobile con la sua programmazione](img/mobile-schedules.webp "Modalità alimentazione e Modalità manuale, cosa fa la pompa in questo momento, poi la sua programmazione con il grafico della giornata.")

## Manuale o Programmazione {#same-all-day-or-schedule}

La pagina della pompa ha due pulsanti in alto, **Modalità alimentazione** (*10 min*) e **Modalità manuale** (*scegli onda e velocità*). Sotto c’è la scheda **In questo momento**: l’interruttore, un anello della velocità, cosa è in funzione, fino a quando, cosa viene dopo e **Imposta velocità**. Poi viene la scheda **Programmazione**: uno stato come **In funzione**, un pulsante per aggiornare, **Programmazioni** e **Modifica programmazione**, il grafico della giornata e un riquadro per ogni blocco.

Una pompa funziona in una di due modalità:

- **Manuale** funziona sempre alla stessa intensità.
- **Programmazione** segue una programmazione giornaliera fatta di fasce.

Per cambiare, tocca **Modalità manuale** e scegli **Manuale** o **Programmazione** in cima al pannello. Quella in corso è segnata con *· in corso*. I comandi di onda e velocità sono sotto **Manuale**. Mentre è in corso il manuale, la scheda Programmazione dice **Modalità manuale · programmazione in pausa**, e lì **Torna alla programmazione** ti riporta alla programmazione.

Mentre la programmazione è in corso, l’anello mostra la velocità del suo blocco più forte, e il testo accanto il blocco in funzione ora. In manuale l’anello mostra la velocità della pompa.

**Imposta velocità** cambia tutta la programmazione, anche mentre è in corso il manuale. Imposti la velocità del blocco più forte, e gli altri blocchi vengono scalati nella stessa proporzione, entro i limiti della pompa. Tocca **Applica** e Cora scrive la nuova programmazione nella pompa.

Cora invia la tua scelta direttamente alla pompa quando il telefono è sulla sua rete. Se non lo è, passa dal Cora Max vicino alla vasca. Una pompa Bluetooth deve essere a portata. Finché non lo è, la tua scelta cambia solo quello che vedi sullo schermo.

Una pausa per l'alimentazione toglie la pompa dalla sua programmazione per un po', e sul telefono la programmazione riprende solo finché la pagina della pompa resta aperta. Vedi [Pausa per l'alimentazione](/help/mobile-device-control#jecod-feeding).

## L'editor della programmazione

Per cambiare la programmazione di una pompa Jecod (Jebao), apri la sua pagina e tocca **Modifica programmazione** sulla scheda Programmazione. Toccando il riquadro di un blocco apri l’editor su quel blocco.

L’editor ha queste parti.

In alto ci sono il pulsante di chiusura, **Annulla**, **Ripeti** e il menu ⋮.

Il grafico mostra tutta la giornata da 0 a 24 ore. L’altezza di un blocco è la sua intensità, e puoi trascinarne i bordi.

Sotto c’è il blocco scelto. Passa a quello precedente o successivo, aggiungine uno o eliminalo, e imposta inizio e fine. Più sotto scegli la sua onda e le impostazioni.

Tocca **Applica** in basso per inviare la programmazione alla pompa. Cora scrive l’intera giornata in una volta. Se non ci riesce, l’editor dice perché e tiene le tue modifiche. Se chiudi l’editor prima, Cora chiede *Scartare queste modifiche?*

Il menu ⋮ ha **Copia da un'altra pompa**, **Anti-sync da**, **Copia su altre pompe**, **Carica…** e **Salva con nome…**.


Una pompa Hydor Koralia Wi-Fi usa lo stesso editor, con piani all'ora o alla mezz'ora che si ripetono ogni giorno. La pompa riceve solo comandi, quindi la sua pagina mostra la programmazione che Cora ha inviato per ultima, non quello che la pompa riporta. Vedi [Pompe Hydor](/help/mobile-hydor#schedule).

:::warning Applica scrive la programmazione sul dispositivo
Quando tocchi **Applica** nell’editor o in **Imposta velocità**, Cora invia la programmazione all’attrezzatura, che la segue con il suo orologio. Continua a funzionare che Cora riesca a raggiungerla oppure no.
:::

## Copiare una programmazione tra le pompe {#copying-a-program-between-pumps}

Se hai più pompe che devono comportarsi allo stesso modo, crea una programmazione e copiala. Puoi copiare in entrambe le direzioni, e non viene inviato nulla finché non tocchi **Applica**.

- **Copia da…** (sotto **Programmazioni**; nel menu ⋮ dell’editor è **Copia da un'altra pompa**) prende la programmazione di un'altra pompa di movimento su una qualsiasi delle tue vasche: una pompa Jecod o Hydor. Ogni fascia riceve la modalità più vicina che ha questa pompa, le velocità restano entro quelle che può usare, e **Cosa cambia su questa pompa** elenca ogni modifica. **Carica nell’editor** mette la copia nell'editor di questa pompa, dove puoi sistemarla e poi toccare **Applica**. Una pompa di cui Cora non ha ancora letto la programmazione è disattivata, con il motivo.
- **Copia programmazione su…** dà la giornata di questa pompa ad altre pompe di qualsiasi tua vasca (Jecod o Hydor), ognuna elencata come *Vasca · Pompa*. Spunta le pompe e tocca **Rivedi**. Non viene ancora inviato nulla. **Rivedi le copie** elenca ogni pompa con il suo stato, **Non salvato**, **Salvato sulla pompa** o **Non riuscito** con il motivo, e quante modifiche riceve. **Apri editor** apre l'editor di quella pompa sulla giornata copiata, con il suo **Applica**, che la invia solo a quella pompa. Se un salvataggio non riesce, la bozza resta così puoi riprovare. Se esci mentre alcune pompe non sono salvate, Cora chiede prima *Scartare le copie non salvate?*

## Conservare e condividere una programmazione

Quando hai una programmazione che ti piace, non devi ricrearla.

- **Salva programmazione come…** la conserva con un nome. **Programmazioni salvate…** la riprende in seguito: **Carica nell’editor** la apre nell'editor, e **Applica** la invia. Nel menu ⋮ dell’editor queste due voci sono **Salva con nome…** e **Carica…**.
- **Condividi questa programmazione** la trasforma in un codice breve. **Incolla un codice di programmazione…** carica nell'editor un codice che ti ha mandato qualcuno, e non viene inviato nulla finché non tocchi **Applica**. È una funzione di Cora Mobile. Il codice contiene solo la programmazione. Non dà a nessuno accesso al tuo account.

## Lontano dalla rete della pompa

Quando il telefono non è sulla rete della pompa, Cora Mobile passa dal Cora Max vicino alla vasca. Alcune cose funzionano in modo diverso.

- Nel pannello **Modalità manuale**, **Manuale** e **Programmazione** cambiano la modalità della pompa attraverso quel Cora Max.
- Una modifica alla programmazione che invii passa solo se quel Cora Max ha raggiunto la pompa nell'ultima ora. Se no, la programmazione te lo segnala, e da dove sei non puoi modificarla.
- **Copia programmazione su…**, **Salva programmazione come…**, **Programmazioni salvate…**, **Condividi questa programmazione**, **Incolla un codice di programmazione…** e **Copia da…** richiedono il telefono sulla rete della pompa. Finché non lo è, sono disattivati e il menu ti spiega perché.

Senza un Cora Max nella vasca, puoi cambiare una pompa solo mentre il telefono è sulla sua rete. Di più in [Collegare la tua attrezzatura](/help/mobile-connections#local-only).

Una pompa Bluetooth si raggiunge solo da un telefono vicino. Mettiti a portata per cambiarne la modalità, modificarne la programmazione o usare una di quelle voci del menu.

## Applicare una programmazione

Puoi dare a una pompa una programmazione salvata in un solo passaggio, senza ricreare le fasce. Apri la pompa, tocca **Programmazioni** sulla scheda **Programmazione** e scegli **Programmazioni salvate…**. L'elenco contiene tutte le programmazioni salvate su questa vasca, compresi quelli creati su un'altra pompa. Scegline uno e tocca **Carica nell’editor**. Controllala nell'editor, poi tocca **Applica**. Sostituisce l'intera giornata della pompa.

## Controllare che sia arrivato

Dopo aver applicato la programmazione, la pagina del dispositivo mostra la programmazione che la pompa sta seguendo. Se non corrisponde a quella che hai salvato, la modifica non è arrivata. Controlla che il dispositivo sia raggiungibile e riprova.
