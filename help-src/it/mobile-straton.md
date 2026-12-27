---
title: Plafoniere ATI Straton X
description: Aggiungi una ATI Straton X a Cora, guarda programmazione e sei canali, avvia Attenua, Foto o Pesci, imposta i colori, salva le programmazioni e comandala a voce.
section: Cora Mobile
reviewed: 2026-12-22
order: 20
group: Equipment
twin: max-device-control
---

La ATI Straton X è una plafoniera per acquari marini che funziona solo via Bluetooth. Cora la legge e la comanda tramite il Cora Max della vasca, quindi serve un Cora Max vicino alla plafoniera. Parti da **Dispositivi → Aggiungi dispositivo → ATI**.

## Cosa ti serve {#what-you-need}

- Un Cora Max nella vasca, vicino alla plafoniera. Il Cora Max legge la plafoniera via Bluetooth e le invia i tuoi comandi. Senza, la riga **ATI** mostra **Richiede Cora Max** e resta in grigio.
- Il telefono vicino alla plafoniera mentre la aggiungi, con il Bluetooth attivo e il permesso Bluetooth per Cora.
- L'app ATI Reef Pilot chiusa su ogni telefono (vedi sotto).

## Aggiungere una plafoniera {#adding-a-light}

1. Chiudi prima l'app ATI Reef Pilot. La plafoniera compare solo finché nient'altro è connesso a lei.
2. Vai in **Dispositivi → Aggiungi dispositivo → ATI**.
3. Il telefono trova la plafoniera dal suo nome. Sceglila.
4. Scegli la vasca e dai un nome alla plafoniera.

Una plafoniera appartiene a una vasca. Cora non associa la plafoniera, non la reimposta, non ne aggiorna il firmware e non cambia le sue impostazioni Wi-Fi.

Puoi aggiungere più plafoniere in una volta. Cora chiede un nome solo quando ne aggiungi una.

## La pagina della plafoniera {#the-lights-page}

Sul telefono la plafoniera ha una pagina tutta sua con le stesse azioni del Cora Max. Mostra:

- La programmazione di oggi come grafico e i sei canali: **UV**, **Blu 1**, **Blu 2**, **Bianco 1**, **Bianco 2** e **Rosso**.
- Lo stato: online o no, quando il Cora Max l'ha letta l'ultima volta, il modello, il firmware e il **MAC**, e le temperature di **LED 1**, **LED 2** e del **Controller**.
- Il cursore **Luminosità**.
- **Modifica programmazione** e **Programmazioni**.
- **Attenua**, **Foto**, **Pesci** e **Colori**.
- **PAR** e watt stimati (vedi [Luminosità, PAR e watt](#brightness-par-watts)).

Sul Cora Max la plafoniera compare nella pagina Lights insieme alle plafoniere Radion e GNC. Vedi [Controllare le apparecchiature dal Cora Max](/help/max-device-control#ati-straton-x).

## Modalità e colori {#modes-and-colours}

**Attenua**, **Foto** e **Pesci** sono modalità a tempo. Il valore predefinito è 15 minuti e alla fine la plafoniera torna alla sua programmazione. **Colori** imposta a mano i sei canali per 15 minuti.

Quando tocchi **Attenua**, **Foto** o **Pesci**, Cora chiede quanto deve durare: 1, 5, 15, 30 o 60 minuti. **Attenua** usa il **livello di attenuazione** delle impostazioni della plafoniera, e **Foto** e **Pesci** usano i colori impostati lì.

## Programmazioni {#schedules}

Cora mostra l'ultima programmazione che ha inviato. Cora Max può anche leggere la programmazione che la plafoniera esegue davvero (vedi [Luce lunare, Stagioni e altro](#moonlight-seasons-more)).

- **Modifica programmazione** cambia la programmazione che la plafoniera esegue.
- **Programmazioni** elenca quelle integrate: **Cora**, **SPS**, **LPS**, **Mixed**, **Deep Sea**, **Shallow Reef** e **Toms Korallen**. Puoi anche salvare la programmazione attuale con un nome.
- Prima di ogni modifica della programmazione, Cora salva la programmazione precedente in **Prima di ogni modifica** dentro **Programmazioni** (le ultime 20 vengono conservate), così puoi tornare a quella. Una modifica di luminosità si annulla con **Annulla**.
- Una programmazione salvata si può rinominare o eliminare. Cora chiede conferma prima di eliminarne una.
- Una programmazione salvata si può usare su tutte le plafoniere ATI della vasca.

## Strumenti dell'editor della programmazione {#editor-tools}

L'editor della programmazione ha questi strumenti, per tutte le marche di plafoniere:

- **Sposta** anticipa o ritarda la programmazione a passi di 15 minuti.
- **Fine** allunga o accorcia la fine del plateau a passi di 15 minuti.
- **Carica da un'altra plafoniera** copia nell'editor la programmazione di un'altra plafoniera. Funziona anche tra marche diverse: Cora abbina i canali al meglio.
- **Da un codice di condivisione** e, sul telefono, **Da un file** sono altre due fonti in **Carica da un'altra plafoniera**. Riempiono l'editor allo stesso modo, con la stessa corrispondenza dei canali.

## Condividere una programmazione {#share-a-schedule}

Puoi condividere la programmazione di una plafoniera con un altro acquariofilo, per qualsiasi marca di plafoniera.

- **Condividi** (sulla programmazione attuale di una plafoniera e su una programmazione salvata) crea un codice di condivisione come `CORA-7K2M-9QXD`. Invia il codice all'altra persona. Un codice funziona per un anno. Puoi vedere i tuoi codici e revocarne uno in qualsiasi momento, e un codice revocato smette di funzionare subito.
- Sul telefono, **Esporta file** salva la stessa programmazione come file che puoi inviare in chat o per e-mail.
- L'altra persona apre **Carica da un'altra plafoniera** nell'editor della programmazione e sceglie **Da un codice di condivisione** (digita il codice) o, sul telefono, **Da un file**. Cora legge anche il file di programmazione esportato da ATI Reef Pilot. Cora abbina i canali al meglio, e sulla plafoniera non cambia nulla finché la persona non tocca **Salva**.
- Una condivisione contiene solo la programmazione: il nome, la marca della plafoniera, i nomi dei canali e i punti (fino a 48 punti e 16 canali). Non contiene dati della vasca né dati personali. Puoi creare 20 codici al giorno.

## Tutte le plafoniere ATI {#all-ati-lights}

Quando la vasca ha più plafoniere ATI, tocca la riga del gruppo **ATI** in **Dispositivi**, oppure il riquadro **Tutte le luci ATI** nella dashboard, per aprire la pagina **Tutte le luci ATI**. Ha le stesse azioni della pagina di una singola plafoniera. In alto, il chip **Tutta la vasca** e un chip per ogni plafoniera ti permettono di lavorare su tutte le plafoniere insieme o su una sola.

## Luminosità, PAR e watt {#brightness-par-watts}

**Luminosità** è il canale più luminoso della programmazione, come cursore nella pagina della plafoniera. Spostandolo, Cora scala l'intera programmazione in modo che il suo canale più luminoso diventi il valore impostato. I punti che hai modificato restano, vengono solo scalati. Dopo una modifica, **Annulla** nel messaggio in basso rimette la luminosità precedente.

Il PAR (alle profondità che scegli, vedi [Luce lunare, Stagioni e altro](#moonlight-seasons-more)) e i watt mostrati sono stime calcolate dai livelli dei canali. La plafoniera non li misura.

## Luce lunare, Stagioni e altro {#moonlight-seasons-more}

Usano le funzioni proprie della plafoniera, quindi ciò che puoi fare dipende dal suo firmware.

- **Luce lunare.** Di notte la plafoniera mostra la luna per il tuo reef: fase, sorgere e tramonto. Attiva **Luce lunare** nelle impostazioni della plafoniera e scegli il livello massimo, da 0,2 a 0,5 %, lo stesso intervallo di Reef Pilot. L'impostazione vale per tutta la vasca. Cora Max la scrive su ogni plafoniera che la supporta e la riscrive se una plafoniera si reimposta.
- **Stagioni.** La durata del giorno segue una località di reef. Scegli uno dei nove reef (per esempio la Grande Barriera Corallina o il Mar Rosso) oppure inserisci le tue coordinate. Anche questa è un'impostazione per tutta la vasca.
- **PAR per profondità.** Inserisci l'altezza della vasca e la distanza dalla lampada all'acqua, poi scegli fino a quattro profondità. Cora stima il PAR a ogni profondità per i colori che la plafoniera mostra in questo momento, per lampada, e lo valuta per coralli SPS, LPS o misti. È una stima dai dati di riferimento di ATI, non una misura.
- **Spettro.** Un grafico dell'emissione della plafoniera per lunghezza d'onda con i colori attuali, con le bande usate dai coralli.
- **Anteprima del giorno.** Riproduce l'intera giornata sulla plafoniera in 20-60 secondi, poi la plafoniera torna alla sua programmazione.
- **Verifica della programmazione.** Cora Max legge la programmazione che la plafoniera esegue davvero e ti dice se è uguale a quella inviata da Cora. Se la plafoniera esegue un'altra programmazione, per esempio perché l'hai cambiata in ATI Reef Pilot, Cora Max la prende (vedi [Modifiche fatte fuori da Cora](#changes-outside-cora)). Entro 10 minuti da un salvataggio fatto da Cora non lo fa, e allora puoi tenere la programmazione della plafoniera come programmazione di Cora, oppure ripristinare quella di Cora. Cora salva prima la programmazione precedente. Reef Buddy usa la programmazione propria della plafoniera quando è più recente di quella di Cora.
- **Voce.** Cora Assistant può attivare o disattivare **Luce lunare** e **Stagioni** e leggere la luna, il PAR e se la plafoniera esegue la programmazione di Cora. A voce la luce lunare arriva allo 0,5 %. Per una luna più luminosa usa l'app.

**Firmware.** Una plafoniera con firmware più vecchio continua a funzionare come prima. **Luce lunare** e **Stagioni** richiedono il firmware 1.4 o successivo della plafoniera. Cora le mostra come non disponibili su una plafoniera più vecchia, con il messaggio "Serve il firmware 1.4 o successivo della plafoniera (aggiorna in ATI Reef Pilot)". Cora non aggiorna mai il firmware: usa ATI Reef Pilot.

## Modifiche fatte fuori da Cora {#changes-outside-cora}

Se cambi la programmazione di una plafoniera fuori da Cora, per esempio in ATI Reef Pilot, Cora Max vede che la plafoniera esegue una programmazione diversa dalla copia di Cora e prende quella della plafoniera come programmazione di Cora. Non invia nulla alla plafoniera. La tua programmazione precedente resta in **Programmazioni** e [Registro attività](/help/mobile-activity) riporta "La programmazione della luce è stata modificata fuori da Cora". Cora Max non lo fa entro 10 minuti da un salvataggio fatto da Cora, perché le plafoniere potrebbero ancora passarsi quella programmazione. Il telefono mostra la programmazione che Cora Max ha preso.

Tre cose ci sono solo su Cora Max: un avviso nella pagina della plafoniera ("Modificato fuori da Cora 09:07: Cora ora mostra il programma della plafoniera. Il precedente è in Programmi."), **Salva come programma** nell'editor della programmazione e un interruttore **Luce lunare** che mostra ciò che le plafoniere eseguono finché Cora non ha un'impostazione della luce lunare per la vasca. Vedi [Controllare l'attrezzatura da Cora Max](/help/max-device-control#ati-straton-x).

## Mappa della luce e gruppi di luci {#light-map-and-groups}

**Mappa della luce** (un cubo) nella pagina di una plafoniera apre la mappa di tutta la vasca. Puoi anche mettere le plafoniere ATI in un gruppo di luci, da sole o insieme a luci di altre marche. Vedi [Gruppi di luci, mappa della luce e disposizione](/help/mobile-lights).


## La scheda Luce lunare {#moonlight-sheet}

Una scheda **Luce lunare** elenca tutte le plafoniere della vasca, con il controllo adatto a ogni marca:

- **ATI Straton X** (firmware 1.4 o successivo): attiva o disattiva la **Luce lunare** e scegli il livello massimo, come in [Luce lunare, Stagioni e altro](#moonlight-seasons-more).
- **Radion**: la scheda mostra l'impostazione lunare della plafoniera e la modifica dove Cora può farlo in sicurezza. Altrimenti mostra solo lo stato.
- **GNC**: se la luna segue la fase lunare è un'impostazione del programma GNC, quindi la scheda la mostra in sola lettura con un link all'editor del programma.
- **Stagioni** è disponibile solo per ATI Straton X. Le altre plafoniere mostrano "Non disponibile per questa plafoniera".

## Impostazioni e avvisi {#settings-and-alerts}

**Impostazioni** nel menu a tre puntini della pagina della plafoniera apre le **Impostazioni plafoniera**:

- **Modalità**: il **livello di attenuazione** (dal 5 al 100 %, 30 % all'inizio) e i colori della **modalità foto** e della **modalità pesci**. **Ripristina predefiniti** riporta i colori di Cora. Le impostazioni di **Attenua**, **Foto** e **Pesci** sono condivise da tutte le plafoniere ATI della vasca.
- **Lettura**: ogni quanto il Cora Max legge la plafoniera (5, 15, 30 o 60 minuti).
- **Avvisi**, tutti attivi all'inizio:
  - **La plafoniera smette di rispondere**. Vedi [Avvisi e soglie](/help/mobile-alerts#stopped-reporting).
  - **Avviso di sovratemperatura**: quando **LED 1**, **LED 2** o il controller arrivano a 60 °C.
  - **Orologio sfasato di oltre 5 min**: puoi impostare i minuti da 1 a 60.
- **Rinomina** e **Rimuovi dispositivo** sono nel menu a tre puntini della pagina, e la vasca si cambia in **Impostazioni plafoniera**. Se rimuovi la plafoniera, le sue programmazioni salvate e le impostazioni restano con la vasca. Aggiungi di nuovo la plafoniera alla stessa vasca e tornano. Spostarla in un'altra vasca copia lì le sue programmazioni salvate, le impostazioni e il nome.

**Imposta orologio** si trova nella pagina della plafoniera. Imposta l'orologio della plafoniera, e la pagina mostra il fuso orario della plafoniera. Il fuso orario viene inviato solo se è diverso da quello della vasca.

Una regola o una scena può impostare l'orologio della plafoniera sull'ora e sul fuso propri del Cora Max con il passo **ATI: imposta l'orologio** (**Imposta l'orologio** sul telefono). Anche i problemi del dispositivo **ATI Straton troppo caldo** e **Orologio dell'ATI Straton sbagliato** possono avviare una regola. Come la scheda Dispositivi giudica una plafoniera che si è fatta silenziosa è spiegato in [Dispositivi Bluetooth](/help/mobile-devices#devices-bluetooth).

## Automazioni, voce e Registro attività {#automations-voice-activity}

- **Automazioni.** Le automazioni del telefono e le scene del Cora Max possono avviare **Attenua**, **Foto** o **Pesci** da 1 a 60 minuti, terminarlo, passare a una programmazione integrata o salvata, o impostare la luminosità come % della programmazione. Vedi [Automazioni](/help/mobile-automation).
- **Luce lunare e stagioni.** Una regola o una scena può anche accendere o spegnere Luce lunare e Stagioni.
- **Voce.** Cora Assistant può leggere la plafoniera. Dopo la tua conferma può avviare o fermare una modalità, passare a una programmazione integrata o impostare la luminosità.
- **Orologio a voce.** Cora Assistant può anche impostare l'orologio della plafoniera sull'ora del Cora Max, dopo la tua conferma.
- **Registro attività.** Le azioni compaiono nel [Registro attività](/help/mobile-activity) sotto **ATI**.

## Risoluzione dei problemi {#troubleshooting}

Se la plafoniera non risponde:

- Assicurati che l'app Reef Pilot sia chiusa su ogni telefono.
- Assicurati che la plafoniera sia alimentata.
- Assicurati che il Cora Max sia nel raggio Bluetooth della plafoniera.
- Se la plafoniera non compare mentre la aggiungi, chiudi Reef Pilot e cerca di nuovo.

La stessa plafoniera sullo schermo a muro è descritta in [Controllare le apparecchiature dal Cora Max](/help/max-device-control#ati-straton-x).
