---
title: Plafoniere e pompe dosometriche EcoTech
description: Collega a Cora via Bluetooth le plafoniere EcoTech Radion e le pompe dosometriche Versa, e scopri cosa puoi farci.
section: Cora Mobile
reviewed: 2026-12-23
order: 18
group: Equipment
---

Usa questa pagina per collegare a Cora le plafoniere EcoTech Radion e le pompe dosometriche Versa e per comandarli. Parti da **Dispositivi → Aggiungi dispositivo → Mobius (EcoTech)**. 

## Cosa ti serve {#what-you-need}

- Un Cora Max nella vasca. Fa la lettura e invia i tuoi comandi all'attrezzatura via Bluetooth. Senza, la riga **Mobius (EcoTech)** mostra **Richiede Cora Max** e resta disattivata.
- Il Bluetooth del telefono acceso, con il permesso Bluetooth per Cora. Cora lo chiede quando avvii la ricerca.
- Attrezzatura accesa e a portata del Cora Max.

## Collegarla {#linking-it}

1. Vai in **Dispositivi → Aggiungi dispositivo → Mobius (EcoTech)**.
2. Cora cerca plafoniere, pompe e pompe dosometriche nelle vicinanze. Le plafoniere già collegate all'app Mobius di EcoTech potrebbero non comparire.
3. L'attrezzatura sulla stessa rete Bluetooth viene raggruppata come un'unica **Vasca Mobius**. Tocca **Collega a…** e scegli la vasca Cora a cui appartiene.
4. Dai un nome al gruppo quando Cora te lo chiede, e il collegamento è fatto.

Un dispositivo segnato **Solo lettura** mostra le sue letture, ma Cora non può ancora comandarlo. Il controllo per quel modello arriva dopo che è stato provato.

Se sulla stessa rete Bluetooth ci sono anche plafoniere di un'altra vasca, e le due vasche sono lette da Cora Max diversi, Cora mostra **Letto da un solo Cora Max**. A quel punto un solo Cora Max legge tutta la rete per entrambe le vasche.


Se non si trova niente, controlla che il Bluetooth sia acceso e l'attrezzatura alimentata, poi tocca **Scansiona di nuovo**.

### Cerca ora {#look-for-it-now}

Nella pagina di una Radion o di una Versa, e nella scheda EcoTech sul telefono, **Cerca ora** chiede al Cora Max di cercare subito il dispositivo. Cora dice *Cora Max sta cercando Pompa reef. Di solito ci vogliono circa 30 secondi.* Poi arriva una di tre risposte:

- *Cora Max ha trovato Pompa reef e lo ha letto.*
- *Cora Max sente Pompa reef ma non è riuscita a leggerlo. Riprova tra 5 minuti.*
- *Cora Max non sente Pompa reef in questo momento. Il dispositivo potrebbe essere fuori portata, scollegato o connesso all'app Mobius.* Tocca **Riavvia il Bluetooth di Cora Max e cerca di nuovo** per riavviare il Bluetooth di quel Cora Max e cercare ancora. Questo interrompe per un attimo ogni collegamento Bluetooth di quel Cora Max.

La pagina di un dispositivo tiene il suo collegamento Bluetooth finché lo schermo è acceso, lo lascia quando si attenua e si ricollega quando lo tocchi. Un'automazione può anche eseguire un passo di ricerca immediata, e Cora Assistant può riavviare il Bluetooth di un Cora Max se dici di sì. Un semplice «cercalo» si limita a leggere.

## Plafoniere Radion {#radion}

![La pagina di una Radion in Cora Mobile](img/mobile-radion.webp "Lo stato, le plafoniere su questa rete (tutte o una sola), poi l'intensità e ogni canale di colore.")

La pagina della plafoniera ha un editor della programmazione e scene rapide (**Programmazione**, **Temporale**, **Nuvole**, **Colori**, **Alimentazione**, **Spento**). Puoi anche impostare l'acclimatazione, la ventola, il ciclo lunare e l'orologio.

Dove Cora scrive la programmazione, la pagina mostra **Programmazione gestita da Cora**. Vedi [Programmazioni gestite da Cora](/help/mobile-ecotech#managed-by-cora).

Nell'editor della programmazione, **Anteprima giornata** riproduce la giornata in accelerato così la vedi senza aspettare. **Interrompi anteprima** rimette le plafoniere come prima. **Annulla** e **Ripeti** scorrono le tue modifiche. L'anello **Luminosità** alza o abbassa insieme tutti i colori accesi dell'intera programmazione e lascia com'è la luce lunare. **100%** è la programmazione com'era quando hai trascinato l'anello per la prima volta, e dopo qualsiasi altra modifica la programmazione com'è in quel momento diventa il nuovo 100%. Nulla arriva alla plafoniera finché non salvi, e un trascinamento dell'anello vale un passo di **Annulla**.

Cora legge le plafoniere a intervalli regolari. In **Impostazioni Radion** (**Impostazioni** nel menu a tre puntini della pagina della plafoniera), sotto **Lettura**, **Leggi le plafoniere ogni** imposta quanto spesso. Leggere più di rado è più delicato per le plafoniere. Aprire la pagina e ogni comando leggono comunque subito le plafoniere.

**Impostazioni Radion** ha anche:

- **Imposta orologio**, per impostare l'orologio della plafoniera.
- **Acclimatazione**, per i coralli nuovi: tutta la programmazione sale gradualmente nei giorni che imposti. Se la attivi, riparte dal livello più basso.
- **Avvisi**: **La plafoniera smette di rispondere**, **Guasto: calore, ventola o LED**, **Orologio sfasato di 5 min** e **Temperatura dei LED**. Attiva quelli che vuoi.

**Attenua** imposta dal telefono un'attenuazione a tempo di tutta la rete. Scegli 1, 5, 15, 30 o 60 minuti. Il Cora Max accanto alle plafoniere le attenua e rimette la luminosità allo scadere del tempo. **Ferma Attenua** la termina prima.

Una regola o una scena può accendere o spegnere la luce lunare di una Radion con il passo **Radion: luce lunare accesa o spenta**, e Cora Assistant può farlo dopo il tuo sì.

Su Cora Max l'editor della programmazione Radion ha **Ripeti** accanto ad **Annulla** e lo stesso anello **Luminosità**.

**Mappa della luce** (un cubo) in una pagina Radion apre la mappa di tutta la vasca. Anche una rete Radion può essere una voce di un gruppo di luci. Vedi [Gruppi di luci, mappa della luce e disposizione](/help/mobile-lights).


## Pompe dosometriche Versa {#versa}

La pagina di un Versa mostra il contenitore, le dosi e i limiti. Puoi impostare la dimensione del contenitore, toccare **Segna come riempito**, usare **Dosa ora**, mettere in **Pausa** il dosaggio fino a mezzanotte e modificare la programmazione. Cora tiene una cronologia delle dosi per ogni testa. **Avvisi** nel menu a tre puntini della pagina imposta gli avvisi di rifornimento in giorni rimasti o in quanto è pieno il contenitore, come descritto in [Materiali di consumo](/help/mobile-consumables).

La sezione **Consumo** nella scheda **Dispositivo** di un Versa funziona come quella di un ReefDose: **Usa la pompa dosometrica per il consumo** è un solo interruttore per tutta l'unità, anche per un VX-4, e ogni testina ha il proprio prodotto **Conta come**. Reef Buddy conta il volume giornaliero della programmazione che la testina esegue, non quanto ha già dosato oggi. Vedi [Consumo](/help/mobile-dosing#consumption).

Sulla dashboard, una base Versa con più di una testa, come una VX-4, può essere un solo riquadro che mostra ogni testa, come un riquadro ReefDose. Vedi [Riquadri delle pompe dosometriche](/help/mobile-widgets#doser-tiles).

Due passi nelle regole, nelle scene e nell'Assistente si occupano del contenitore. **Versa: contenitore riempito** porta la quantità rimasta al contenitore pieno e non dosa nulla, quindi usalo il giorno in cui riempi. **Versa: imposta la capacità del contenitore** (**Capacità del contenitore (mL)**) porta capacità e quantità rimasta allo stesso numero. Anche una Versa ha una **Dose giornaliera massima**, all'inizio 500 mL al giorno, come descritto in [Comandare la tua attrezzatura](/help/mobile-device-control#reefdose).

Nell'editor di programmazione della Versa ogni blocco ha **Recupero**. Porta a termine la dose del blocco se viene interrotta. Un blocco con **Recupero** attivo mostra nell'elenco l'etichetta **Recupero**, e **Recupero su ogni blocco**, sopra l'elenco, lo attiva o lo disattiva per tutti i blocchi insieme.

**Copia programmazione su…**, nel menu della barra in alto dell'editor di programmazione: scegli una o più altre testine della stessa base, conferma, e Cora scrive questa programmazione su di esse. Ogni testina tiene il proprio additivo. Non viene inviato nulla finché non confermi.

Una testina Versa ha anche:

- **Colore:** nella scheda **Dispositivo** della testina, **Cambia** apre un elenco di colori; **Colore dell'additivo** torna al colore proprio dell'additivo. Il colore è quello della testina in Cora e nell'app EcoTech.
- **Pausa durante l'alimentazione**: quando sulla vasca è in corso un'alimentazione, la Cora Max della vasca mette in pausa questa testina e la riavvia quando l'alimentazione finisce.
- **Promemoria del tubo:** **Ricordamelo ogni** 30, 60, 90 (predefinito), 120 o 180 giorni; **Tubo cambiato oggi** registra il cambio. La pagina mostra quando il tubo è stato cambiato l'ultima volta e quando scade il prossimo cambio. Il promemoria è anche un'attività in **Manutenzione**, quindi ricevi la sua notifica come ogni promemoria di manutenzione.

:::warning Non ancora provato su hardware reale
I comandi alle pompe dosometriche Versa non sono ancora stati provati su hardware reale. La lettura funziona. Le prime volte che cambi qualcosa controlla direttamente l'attrezzatura, e dicci cosa vedi da [Segnalare un problema](/help/mobile-support).
:::

### Programmazioni gestite da Cora {#managed-by-cora}

Le pagine di Radion e Versa mostrano **Programmazione gestita da Cora** dove Cora scrive la programmazione; toccala per aprire i dettagli. L'app EcoTech tiene una propria copia più vecchia della programmazione e mostra quella, non ciò che il dispositivo esegue. Nell'app EcoTech:

- Non premere **Save** nella schermata della programmazione.
- Non usare **Settings → Troubleshoot → Verify Settings → Resolve**. Entrambi riscrivono la vecchia copia sopra la programmazione di Cora.
- **Verify Settings** seguito da **Cancel** è sicuro.
- Non usare mai **Remove from tank** lì: riporta il dispositivo alle impostazioni di fabbrica.

## Avvisi {#alerts}

Cora considera silenzioso un dispositivo EcoTech dopo tre letture mancate rispetto al suo intervallo di lettura. Una rete con sole plafoniere viene letta ogni 30 minuti per impostazione predefinita, quindi ci vogliono almeno 90 minuti. Vedi [Avvisi e soglie](/help/mobile-alerts). Le plafoniere Radion hanno anche i loro avvisi in **Impostazioni Radion**, descritti sopra.

Come la scheda Dispositivi giudica un dispositivo Bluetooth che si è fatto silenzioso è spiegato in [Dispositivi Bluetooth](/help/mobile-devices#devices-bluetooth).

## Su Cora Max {#on-cora-max}

La stessa attrezzatura ha le sue pagine sullo schermo a parete. Di più in [Controllare l'attrezzatura da Cora Max](/help/max-device-control).
