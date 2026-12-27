---
title: Dispositivi e salute dei dispositivi
description: Leggi la pagina Dispositivi, dalla riga di salute e dai filtri fino a sezioni e righe, rinomina un dispositivo, aggiungi attrezzatura e sistema una vasca ferma.
section: Cora Max
reviewed: 2026-12-22
order: 7
group: Equipment
twin: mobile-devices
---

**Impostazioni → Dispositivi** su Cora Max elenca l'attrezzatura che vede e come sta ogni dispositivo. L'icona dei dispositivi nella barra in alto apre lo stesso elenco, filtrato sulla vasca sullo schermo.

## L'elenco dei dispositivi {#the-device-list}

![L'elenco dei dispositivi su Cora Max, diviso in sezioni](img/max-devices.webp "La riga di salute, i filtri Vasca, Marca e Mostra, poi una scheda chiusa per ogni tipo di dispositivo.")

Cora Max vede la stessa attrezzatura del tuo telefono, perché leggono entrambi lo stesso account. L'elenco è diviso in sezioni in base a ciò che fa un dispositivo, e ogni sezione parte chiusa.

### La riga di salute {#devices-health-line}

Sotto il titolo una riga riassume la tua attrezzatura: **18 dispositivi · Tutto funziona** in verde, oppure **18 dispositivi · 2 da controllare** in arancione. Diventa rossa quando c'è di mezzo acqua o un guasto. Tocca la parte che parla di attenzione e **Mostra** passa a **Da controllare**. La riga conta solo i dispositivi, e quelli inattivi da un po' non vengono contati. Resta nascosta mentre l'elenco si carica e quando non hai dispositivi.

### Filtri {#devices-filters}

Tre selettori stanno sotto la riga di salute. Cora Max non ricorda le tue scelte.

- **Vasca**: **Tutte le vasche**, oppure una vasca. Compare solo se hai più di una vasca.
- **Marca**: **Tutte le marche**, oppure una marca. Tutto ciò che produce Cora conta come una sola marca, **Cora**, e nel menu sta per prima, poi le altre marche dalla A alla Z. Compare solo se hai più di una marca.
- **Mostra**: **Tutti** oppure **Da controllare**.

### Sezioni {#devices-sections}

Una sezione compare solo se hai un dispositivo di quel tipo. L'ordine è sempre questo:

| Sezione | Cosa contiene |
|---|---|
| **Hub e controller** | Cora Max e Neptune Apex |
| **Alimentazione e prese** | Prese che puoi comandare |
| **Sensori** | Sonde e sensori che danno una lettura, come temperatura, pH, salinità o TDS, più i monitor dell'aria Inkbird |
| **Pompe e movimento** | Pompe di movimento e pompe di risalita, come Jecod e ReefRun, più le pompe Hydor |
| **Luci** | Ogni luce che Cora comanda |
| **Dosaggio** | ReefDose, DŌS e mangiatoie Jecod, più i dosatori Versa |
| **Rabbocco (ATO)** | ReefATO+ |
| **Tester** | AquaWiz e Trident |
| **Telecamere** | Le tue telecamere |

Ogni sezione è una scheda con un'icona, il nome, un conteggio, una nota di stato a destra e una freccia. Tocca la scheda per aprirla. Una scheda chiusa mostra una riga di anteprima con i nomi dei dispositivi, i primi tre e poi **+5** per gli altri, per esempio *Pompa di risalita, Schiumatoio, Riscaldatore +5*.

Una sezione con acqua rilevata o un guasto si apre da sola e resta aperta finché non la chiudi. Con **Da controllare** attivo, ogni sezione con un problema è aperta.

La nota di stato dice **Tutto ok** in verde quando almeno un dispositivo risulta funzionante. Altrimenti elenca i problemi, il più grave per primo, al massimo due e poi **+2**: **Acqua rilevata** oppure **2 perdite**, **1 guasto**, **3 offline**, **1 batteria scarica**. Accanto compare, attenuato, **1 inattivo**.

All'interno di una sezione viene prima un dispositivo con acqua o un guasto, poi quelli che richiedono attenzione, poi gli altri dalla A alla Z. Un dispositivo offline da più di una settimana va in fondo ed è attenuato.

### La riga di un dispositivo {#device-rows}

Una riga mostra l'icona del dispositivo con un piccolo indicatore di stato nell'angolo: verde se risponde, arancione se richiede attenzione, rosso se è offline o in allarme, grigio se Cora non può ancora saperlo. Poi vengono il nome (fino a due righe), una riga in parole semplici, un badge della vasca quando serve e una freccia. Le righe non hanno matita né interruttore.

La riga dice cosa legge il dispositivo o cosa sta facendo, per esempio *Temperatura 25,1 °C*, *Asciutto*, *Acqua rilevata*, *Batteria 15 %* oppure *Online*. Le letture usano parole semplici: **Temp. aria**, **Temperatura**, **Umidità**, **CO₂**, **TDS**, **pH**, **ORP**, **Salinità**, **Sensore perdite**. Le righe non mostrano codici modello né numeri di serie. Un dispositivo che si è fatto silenzioso dice **Ultimo contatto 3 h fa**, e dopo una settimana **Offline dal 21 lug**.


La sezione **Hub e controller** elenca sempre questo Cora Max come **Questo Cora Max**. Una riga Neptune Apex compare solo se ne hai davvero uno.

### A quale vasca appartiene un dispositivo {#devices-tank-badge}

Con **Tutte le vasche**, ogni dispositivo fisico è elencato una sola volta, anche se serve più vasche. Il suo badge le nomina tutte: **RS**, poi **RS · WB100**, poi **RS +2** oltre le due. Due dispositivi identici sono numerati in tutta la casa, per esempio Cora Max 1 e Cora Max 2.

Un dispositivo che non appartiene a nessuna vasca mostra **Nessuna vasca**. Resta nell'elenco con ogni filtro di vasca, così puoi trovarlo e collegarlo.

### Dispositivi inattivi {#devices-inactive}

Un dispositivo offline da più di 7 giorni è inattivo. È attenuato, sta in fondo alla sua sezione, dice **Offline dal 21 lug** e non conta come bisognoso di attenzione. La sezione mostra invece, attenuato, **1 inattivo**. Un sensore di perdite che ha segnalato acqua o un guasto continua a contare.

### Cosa richiede attenzione {#devices-needs-attention}

Un dispositivo richiede attenzione quando segnala una perdita o un guasto, quando è offline o quando la batteria è scarica. Un dispositivo che Cora non può controllare non conta mai come a posto, e nemmeno come un problema.

### Dispositivi Bluetooth {#devices-bluetooth}

Un Cora Max legge i dispositivi EcoTech, GNC, ATI Straton e Inkbird via Bluetooth a intervalli, quindi non vengono giudicati come un dispositivo sempre connesso. Dopo due letture mancate più 5 minuti (circa 65 minuti con la lettura abituale ogni 30 minuti) la riga diventa arancione e dice **Nessun dato da 1 h**. Non conta ancora come bisognoso di attenzione. Dopo 6 ore è offline: rosso, contato, e dice **Offline dal 14:20** (oggi) oppure **Offline dal 21 lug**. Un dosatore Versa è più severo. È in ritardo dopo una lettura mancata più 5 minuti (circa 35 minuti) e offline dopo 2 ore. Quando ogni Cora Max che legge il dispositivo è a sua volta offline, la riga è grigia, dice **Sconosciuto, Cora Max è offline** e non viene contata. La riga di quel Cora Max dice cosa non va.

### Aprire un dispositivo {#device-sheet}

Tocca una riga per aprire la scheda del dispositivo. Mostra lo stato del dispositivo, la vasca o le vasche a cui appartiene (oppure **Non collegato a una vasca**), i suoi comandi e **Rinomina**. Un dispositivo che Cora Max raggiunge solo tramite un gateway dice **tramite** e il nome del gateway. **Apri** compare per i dispositivi che hanno una pagina propria. Cosa può fare ogni pagina è spiegato in [Comandare l'attrezzatura da Cora Max](/help/max-device-control).

La scheda ha anche una riga che dice se puoi comandare il dispositivo da lontano, tramite il Cora Max della vasca: **Controllo da remoto: pronto**, oppure **Controllo da remoto: non disponibile** con un motivo. I motivi sono *nessun dispositivo Cora di questa vasca lo sta eseguendo ora* e *il dispositivo Cora che lo esegue non si fa sentire da un po'*.

Se l'elenco dice **Alcuni dispositivi sono ancora in caricamento: questo elenco potrebbe essere incompleto.**, dagli un momento.



### Rinominare un dispositivo {#renaming-a-device}

Tocca la riga del dispositivo, poi **Rinomina** nella sua scheda, e scrivi il nuovo nome. La pagina del dispositivo ha **Rinomina** nel suo menu a tre puntini, che fa la stessa cosa. Lascia il nome vuoto per tornare al nome proprio del dispositivo. Il nome è condiviso con il tuo telefono, quindi cambia anche lì.

### Aggiungere e rimuovere dispositivi {#adding-and-removing-devices}

I dispositivi si aggiungono qui o dal telefono. Dal telefono si continua a spostare o scollegare un dispositivo già su una vasca, e ad aggiungere i dispositivi per cui questa schermata ti rimanda al telefono. Cora Max mostra e comanda ogni dispositivo. **Aggiungi dispositivo**, in alto in questa schermata, apre prima **Prodotti Cora**, e il suo ultimo riquadro, **Altre marche**, elenca tutte le altre marche. Ogni marca si aggiunge qui come descritto di seguito. Per le plafoniere ATI Straton X, tocca **ATI**, tieni la plafoniera nel raggio Bluetooth di questo Cora Max e chiudi Reef Pilot, poi scegli le plafoniere trovate e la vasca. Da quel momento Cora Max le legge e le comanda. Una plafoniera già collegata a una vasca si sposta dal telefono. Le plafoniere GNC funzionano allo stesso modo: tocca **GNC**, poi scegli le plafoniere trovate e la vasca. Se hai già collegato un account GNC, Cora Max te lo propone poi per le nuove plafoniere, senza password. Per collegare un altro account GNC, tocca **Accedi a un altro account GNC** e inserisci la sua email e la password. **Continua senza account GNC** lascia la plafoniera solo in Bluetooth. Anche le pompe Hydor Koralia Wi-Fi: tocca **Hydor** e accedi con email e password del tuo account Hydor. Questo Cora Max legge le tue pompe da Hydor, usa la password una sola volta e non conserva nulla, poi le cerca sulla sua Wi-Fi: una pompa che non vede mostra **Non visto sul Wi-Fi**. Scegli le pompe e la vasca. Se manca una pompa, apri l’app Hydor, tocca Sync nel suo menu, poi riprova. Un account Hydor senza password e una pompa già su una vasca si gestiscono da Cora Mobile sul telefono. Cora non è affiliata a Hydor. Anche i controller KH AquaWiz si aggiungono qui: tocca **AquaWiz**, accedi con nome utente e password del tuo account AquaWiz, poi scegli i controller e la vasca. Cora usa la password una sola volta e tiene solo il nome utente. Un controller già su una vasca si sposta dal telefono. Cora non è affiliata a AquaWiz. Anche i monitor dell’aria Inkbird: tocca **Inkbird**, poi scegli i monitor trovati e la vasca. Un monitor che dice **Avvicinalo a questo Cora Max e cerca di nuovo** non ha ancora comunicato la propria identità. Un monitor già collegato a una vasca si sposta dal telefono. Anche le plafoniere EcoTech Radion e i dosatori Versa: tocca **Mobius (EcoTech)**, poi scegli i dispositivi trovati, raggruppati per rete, e la vasca. Un dispositivo che non compare (alcuni non si annunciano mai) si aggiunge da Cora Mobile sul telefono, come uno già collegato a una vasca. Anche le pompe e le pompe di movimento Jecod in Wi-Fi si aggiungono qui: tocca **Jecod**, poi **Cerca**. Cora Max le cerca sulla sua rete di casa. Se ne manca una, cerca di nuovo: l'elenco tiene ciò che ha già trovato. Scegli le pompe e la vasca. Anche una pompa solo Bluetooth si aggiunge qui: tienila vicino a questo Cora Max e tocca **Cerca via Bluetooth**. Cora Max la legge una volta via Bluetooth prima di aggiungerla. Cora non è affiliata a Jecod né a Jebao. Anche i dispositivi Red Sea ReefBeat si aggiungono qui: tocca **Red Sea**, poi **Cerca**. Cora Max li cerca sulla sua rete di casa, quindi devono essere sulla stessa Wi-Fi. Scegli i dispositivi trovati e la vasca. Un dispositivo già collegato a una vasca si sposta dal telefono. Cora non è affiliata a Red Sea. Anche un Neptune Apex si aggiunge qui: tocca **Neptune Apex**, digita il suo indirizzo o tocca **Cerca** e sceglilo, inserisci il suo accesso web e tocca **Avanti**. Cora Max prova l’accesso una volta prima di aggiungere qualcosa, poi scegli la vasca. Una vasca che ha già un controller si cambia da Cora Mobile sul telefono. Cora non è affiliata a Neptune Systems. Anche le telecamere: tocca **Telecamera**, scegli Wyze, Tapo o **Altra telecamera (RTSP)**, digita un nome, l’indirizzo dello stream e l’accesso della telecamera, e tocca **Avanti**. Cora Max controlla che la telecamera risponda, poi scegli la vasca. A una vasca che ha già quattro telecamere ne aggiungi altre da Cora Mobile sul telefono. Cora non è affiliata a Wyze, TP-Link o Sonoff. Se non ci sono ancora dispositivi, questa schermata dice **Tocca Aggiungi dispositivo per aggiungerne uno.** Di più in [Aggiungere, modificare e rimuovere dispositivi](/help/mobile-devices).

## Cora Max principale: quale dispositivo parla con la tua attrezzatura {#primary-cora-max}

Il **Cora Max principale** è il Cora Max (o un altro dispositivo Cora) che legge il controller e il resto dell'attrezzatura di una vasca per tutto l'account. A ogni vasca basta un solo dispositivo che lo faccia. Tutti gli altri schermi mostrano quello che legge.

Per vederlo o cambiarlo, apri **Impostazioni → [la tua vasca] → Cora Max principale**. Hai due opzioni.

- **Qualsiasi attivo (automatico)** vuol dire che ogni dispositivo Cora online che può raggiungere l'attrezzatura di questa vasca si divide il lavoro, e vince l'ultima scrittura. Usalo a meno che tu non abbia un motivo per fissare un dispositivo.
- Fissa un dispositivo, così solo quel dispositivo legge l'attrezzatura. Se va offline, nessun altro Cora Max prende il suo posto. Solo Cora Mobile, aperta sullo stesso Wi-Fi, legge l'attrezzatura finché non ne fissi un altro o torni a **Qualsiasi attivo (automatico)**.

Le pompe Hydor, le istantanee delle telecamere, il Controllo schiumatoio e il controllo delle telecamere funzionano in modo diverso. In una vasca il cui dispositivo principale non è un Cora Max, il Cora Max attivo della vasca con l'ID più basso svolge questo lavoro, quindi continuano a funzionare.

Lo imposti una volta per la vasca, e vale per ogni schermo Cora. Puoi cambiarlo da qualsiasi Cora Max che mostra la vasca, oppure da Cora Mobile (**Rendi Cora Max principale** nella pagina del Cora Max). Di più in [Più di un dispositivo Cora](/help/mobile-multi-device).

:::note Cora Max principale e dispositivo di risposta sono due impostazioni separate
Il Cora Max principale decide quale dispositivo **legge la tua attrezzatura**. Il **Dispositivo di risposta** in Cora Mobile decide quale **risponde a "Hey Cora"**. Se hai più di un Cora Max, puoi impostarli separatamente. Di più in [Parlare con Cora](/help/max-voice).
:::

## Se le letture di una vasca si fermano {#if-a-tanks-readings-stop}

Se le letture di una vasca si fermano mentre un'altra vasca sullo stesso schermo continua ad aggiornarsi, parti da qui.

1. Apri **Impostazioni → [quella vasca] → Cora Max principale**. Controlla che sia assegnato un dispositivo e che sia online.
2. Se un altro Cora Max di questa vasca mostra **Cora principale offline** nella sua barra in alto, il principale ha perso la connessione. Cosa significa l'etichetta di stato è spiegato in [La schermata principale di Cora Max](/help/max-tour#what-the-status-pill-means).
3. **Impostazioni → Questo schermo → Wi-Fi e aggiornamenti → Polling dispositivi** mostra ogni quanto questo Cora Max legge i tuoi dispositivi. Qui puoi solo vederlo. Si imposta da Cora Mobile.
4. Controlla **Impostazioni → Questo schermo → Stato**. Mostra per ogni vasca lo stato del polling, l'ora dell'ultima lettura e l'ultima scrittura nel cloud, senza cambiare niente.

Se non basta, dai un'occhiata a [Risoluzione dei problemi](/help/troubleshooting).

## Gestire un Cora Max dal telefono {#managing-a-cora-max-from-your-phone}

Apri la scheda **Dispositivi** sul telefono e tocca il Cora Max. La scheda in alto mostra la variante, il firmware e l'ultimo contatto. Da lì puoi rinominarlo e, quando c'è una nuova versione, toccare **Aggiorna a v…** per installarla subito. La scheda **PIN di ripristino** si trova subito sotto.

![La pagina di un Cora Max in Cora Mobile, con Blocco bambini, Polling dispositivi, Fuso orario e Vasche assegnate](img/max-from-phone.webp "Le impostazioni di un singolo Cora Max sul telefono: Blocco bambini, Polling dispositivi e Fuso orario, poi le sue vasche.")

Queste impostazioni riguardano solo **quel singolo schermo**, come se le avessi cambiate dallo schermo a parete:

| Sezione | Impostazioni |
|---|---|
| **Schermo** | **Luminosità**, **Attenua dopo** |
| **Audio e voce** | **Suono degli avvisi** accende o spegne il suono degli avvisi su quello schermo, e **Volume degli avvisi** imposta quanto è forte. Gli avvisi compaiono comunque sullo schermo, e la cronologia degli avvisi e le notifiche push non cambiano |
| **Blocco bambini** | **Blocco bambini** blocca il touchscreen di quello schermo e gli impedisce di comandare l'attrezzatura a voce |
| **Rete e aggiornamenti** | **Polling dispositivi** (ogni quanto legge la tua attrezzatura) e **Fuso orario** (usato per l'attenuazione notturna e la fascia degli aggiornamenti) |

In **Vasche**, ogni vasca che questo Cora Max mostra ha una scheda con **Layout dashboard**, **Modifica vasca** e il suo dispositivo di polling. **Aggiungi vasca** e l'icona di rimozione cambiano quali vasche mostra, e queste modifiche valgono per tutto l'account. Puoi farle solo dal telefono. I passaggi sono in [Configurare Cora Max](/help/max-setup#changing-which-tanks-it-shows). Quale dispositivo è il Cora Max principale di una vasca si può cambiare sia dal telefono sia da Cora Max.

In **Ripristino**, **Ripristina display** riporta lo schermo alla sua schermata di associazione. Resta sul tuo Wi-Fi, quindi puoi associarlo di nuovo via Bluetooth, e i dati della vasca vengono conservati. **Rimuovi dispositivo**, nel menu a tre puntini della pagina, lo toglie dal tuo account. Le letture della vasca vengono conservate, e puoi associarlo di nuovo più avanti.
