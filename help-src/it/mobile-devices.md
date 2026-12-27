---
title: Aggiungere, modificare e rimuovere dispositivi
description: Guarda ogni dispositivo per ciò che fa, filtra per vasca, marca o problemi, controlla come sta, aggiungi l'attrezzatura, assegnala, rinominala e rimuovila.
section: Cora Mobile
reviewed: 2026-11-29
order: 11
group: Equipment
twin: max-devices
---

La scheda **Dispositivi** è il posto dove aggiungi, assegni, rinomini, controlli e rimuovi ogni attrezzatura. È divisa in sezioni in base a ciò che fa un dispositivo, e ogni sezione parte chiusa.

![La scheda Dispositivi](img/mobile-devices.webp "La riga di salute, i filtri Vasca, Marca e Mostra, poi una scheda chiusa per ogni tipo di dispositivo.")

## La pagina Dispositivi {#the-devices-page}

### La riga di salute {#devices-health-line}

Sotto il titolo una riga riassume la tua attrezzatura: **18 dispositivi · Tutto funziona** in verde, oppure **18 dispositivi · 2 da controllare** in arancione. Diventa rossa quando c'è di mezzo acqua o un guasto. Tocca la parte che parla di attenzione e **Mostra** passa a **Da controllare**. La riga conta solo i dispositivi, e quelli inattivi da un po' non vengono contati. Resta nascosta mentre l'elenco si carica e quando non hai dispositivi.

### Filtri {#devices-filters}

Tre selettori stanno sotto la riga di salute. Con un testo grande vanno su una seconda riga.

- **Vasca**: **Tutti**, oppure una vasca. Compare solo se hai più di una vasca.
- **Marca**: **Tutte le marche**, oppure una marca. Tutto ciò che produce Cora conta come una sola marca, **Cora**, e nel menu sta per prima, poi le altre marche dalla A alla Z. Compare solo se hai più di una marca.
- **Mostra**: **Tutti** oppure **Da controllare**.

Il telefono ricorda le tue scelte finché Cora Mobile resta aperta.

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

Una riga mostra l'icona del dispositivo con un piccolo indicatore di stato nell'angolo, il nome (fino a due righe), una riga in parole semplici, un badge della vasca quando serve e una freccia. Toccala per aprire la pagina del dispositivo.

La riga dice cosa legge il dispositivo o cosa sta facendo, per esempio *Temperatura 25,1 °C*, *Asciutto*, *Acqua rilevata*, *Batteria 15 %* oppure *Online*. Le letture usano parole semplici: **Temp. aria**, **Temperatura**, **Umidità**, **CO₂**, **TDS**, **pH**, **ORP**, **Salinità**, **Sensore perdite**. Le righe non mostrano codici modello né numeri di serie. Un dispositivo che si è fatto silenzioso dice **Ultimo contatto 3 h fa**, e dopo una settimana **Offline dal 21 lug**.


La sezione **Hub e controller** elenca sempre il Cora Max della vasca come **Questo Cora Max**. Una riga Neptune Apex compare solo se ne hai davvero uno.

### A quale vasca appartiene un dispositivo {#devices-tank-badge}

Con **Tutti** le vasche, ogni dispositivo fisico è elencato una sola volta, anche se serve più vasche. Il suo badge le nomina tutte: **RS**, poi **RS · WB100**, poi **RS +2** oltre le due. Due dispositivi identici sono numerati in tutta la casa, per esempio Cora Max 1 e Cora Max 2.

Un dispositivo che non appartiene a nessuna vasca mostra **Nessuna vasca**. Resta nell'elenco con ogni filtro di vasca, così puoi trovarlo e assegnarlo.

### Dispositivi inattivi {#devices-inactive}

Un dispositivo offline da più di 7 giorni è inattivo. È attenuato, sta in fondo alla sua sezione, dice **Offline dal 21 lug** e non conta come bisognoso di attenzione. La sezione mostra invece, attenuato, **1 inattivo**. Un sensore di perdite che ha segnalato acqua o un guasto continua a contare.

### Cosa richiede attenzione {#devices-needs-attention}

Un dispositivo richiede attenzione quando segnala una perdita o un guasto, quando è offline o quando la batteria è scarica. Un dispositivo che Cora non può controllare non conta mai come a posto, e nemmeno come un problema.

### Dispositivi Bluetooth {#devices-bluetooth}

Un Cora Max legge i dispositivi EcoTech, GNC, ATI Straton e Inkbird via Bluetooth a intervalli, quindi non vengono giudicati come un dispositivo sempre connesso. Dopo due letture mancate più 5 minuti (circa 65 minuti con la lettura abituale ogni 30 minuti) la riga diventa arancione e dice **Nessun dato da 1 h**. Non conta ancora come bisognoso di attenzione. Dopo 6 ore è offline: rosso, contato, e dice **Offline dal 14:20** (oggi) oppure **Offline dal 21 lug**. Un dosatore Versa è più severo. È in ritardo dopo una lettura mancata più 5 minuti (circa 35 minuti) e offline dopo 2 ore. Quando ogni Cora Max che legge il dispositivo è a sua volta offline, la riga è grigia, dice **Sconosciuto, Cora Max è offline** e non viene contata. La riga di quel Cora Max dice cosa non va.

### Comandare un dispositivo da lontano {#remote-control}

La pagina di un dispositivo dice se puoi comandarlo da lontano, tramite il Cora Max della vasca: **Controllo da remoto: pronto**, oppure **Controllo da remoto: non disponibile** con un motivo. I motivi sono *nessun dispositivo Cora di questa vasca lo sta eseguendo ora* e *il dispositivo Cora che lo esegue non si fa sentire da un po'*. Altri dettagli in [Più di un dispositivo Cora](/help/mobile-multi-device).


## Aggiungere attrezzatura {#adding-equipment}

1. Nella scheda **Dispositivi**, tocca **+** (**Aggiungi dispositivo**) in alto. Quando non c'è ancora niente in elenco, la pagina ha anche un pulsante **Aggiungi dispositivo**.
2. Scegli **Prodotti Cora** per i dispositivi di Cora, oppure **Altre marche** per tutto il resto: **Neptune Apex**, **Red Sea**, **Jecod** o **AquaWiz**. In **Altre marche** ci sono anche **Mobius (EcoTech)**, **GNC**, **ATI**, **Inkbird**, **Hydor**, **Meross** e **Telecamera**.
3. Segui i passaggi della marca. A seconda della marca si tratta di una ricerca in rete, un indirizzo IP, un accesso o una chiave dispositivo. [Collegare la tua attrezzatura](/help/mobile-connections) ha i passaggi per ogni marca.
4. Scegli la vasca a cui appartiene.

![L'elenco delle marche in Aggiungi dispositivo](img/mobile-add-device-brands.webp "Scegli la marca del dispositivo che stai aggiungendo.")


Una riga che richiede un Cora Max nella vasca (EcoTech, GNC, ATI, Inkbird, Hydor e Telecamera) è disattivata e dice **Richiede Cora Max** finché la vasca non ne ha uno.

:::note Senza un Cora Max, alcune attrezzature sono solo locali
L'attrezzatura Neptune Apex, Red Sea e Jecod si raggiunge tramite la rete di casa o il Bluetooth. Senza un Cora Max, la schermata di aggiunta dice *Senza Cora Max, questa integrazione funziona solo localmente nell'app Mobile.* Il telefono la legge e la comanda solo mentre è sulla stessa rete (o a portata Bluetooth). Lontano da casa vedi le ultime letture che il telefono ha salvato e non puoi comandarla. Un Cora Max nella vasca la legge giorno e notte e le passa i tuoi comandi. Di più in [Collegare la tua attrezzatura](/help/mobile-connections#local-only).
:::

Quando aggiungi attrezzatura dalla tua rete, il telefono deve essere sulla stessa rete dell'attrezzatura.

### Capacità Bluetooth {#bluetooth-capacity}

Un Cora Max condivide il suo Bluetooth tra tutta l'attrezzatura che legge, quindi può tenere il passo solo fino a un certo punto. Quando aggiungi una rete EcoTech, una luce GNC, una luce ATI, un monitor Inkbird, o una pompa Jecod che si collega via Bluetooth, Cora controlla prima quanto è occupato il Cora Max della vasca. Di solito non vedi nulla. Altrimenti compare uno di due messaggi:

- **Il Bluetooth si sta affollando**: *Questo Cora Max è vicino al limite Bluetooth. Più dispositivi potrebbero aggiornarsi meno spesso. Aggiungi un secondo Cora Max se prevedi di aggiungerne altri.* Tocca **Continua** per aggiungere comunque il dispositivo, oppure **Annulla**.
- **Limite Bluetooth raggiunto**: *Questo Cora Max ha raggiunto il limite Bluetooth. Aggiungi un secondo Cora Max per questi dispositivi.* Il dispositivo non viene aggiunto. Tocca **OK**.

Cora controlla il Cora Max principale della vasca o, se non ne è scelto uno, il Cora Max con più spazio. Di più in [Più di un dispositivo Cora](/help/mobile-multi-device#primary-cora-max).

## Associare un Cora Max {#pairing-a-cora-max}

![La schermata di aggiunta del tuo Cora in Cora Mobile, durante la ricerca dei dispositivi](img/mobile-add-device.webp "Aggiungi dispositivo, poi Cora. Cora Mobile cerca sul tuo Wi-Fi e via Bluetooth, con Inserisci l'indirizzo IP manualmente sotto.")

**Cora** è il modo per associare un nuovo Cora Max. Trova le unità già sul tuo Wi-Fi, o quelle vicine via Bluetooth. Se non trova il tuo, usa **Inserisci l'indirizzo IP manualmente** nella stessa schermata. La procedura completa è in [Configurare Cora Max](/help/max-setup).

## La pagina di un dispositivo {#a-devices-page}

Tocca un dispositivo qualsiasi nell'elenco per aprirne la pagina. I suoi comandi sono nella pagina. Un menu a tre puntini in alto a destra ha **Rinomina**, **Avvisi**, **Impostazioni** e **Rimuovi dispositivo**, e mostra solo ciò che il dispositivo supporta.

- **Stato** mostra il suo stato, **Modello** e **Firmware** e, quando il dispositivo non funziona normalmente, quando Cora l'ha sentito l'ultima volta (**Ultimo contatto**). Il numero di serie e gli altri identificativi (ID del dispositivo, ID hardware, indirizzo MAC) restano nascosti finché non tocchi **Mostra dettagli**. Tocca **Nascondi dettagli** per richiuderli.
- **Vasche**, in **Impostazioni** nel menu, mostra a quale vasca (o a quali vasche) è assegnato, oppure **Nessuna vasca assegnata**. Tocca **Modifica** per riassegnarlo.
- **Connessione**, sempre in **Impostazioni**, è dove modifichi il suo indirizzo IP, l'accesso o la chiave dispositivo.
- **Rimuovi dispositivo** è nel menu.

Cora Max e Neptune Apex possono servire più di una vasca, quindi il loro selettore di vasca è un elenco a scelta multipla. Cora Max si può assegnare a un massimo di quattro. Vedi [Più di un dispositivo Cora](/help/mobile-multi-device). Tutto il resto serve una vasca alla volta. Sceglierne una diversa sposta lì il dispositivo e lo toglie da quella vecchia.

:::warning Assegna la vasca prima di fidarti delle letture
Un dispositivo senza vasca continua a inviare dati, ma i suoi numeri non hanno dove andare. Se un dispositivo appena aggiunto non compare su una dashboard, controlla prima questo.
:::

Cosa fanno i comandi di ogni marca è spiegato in [Controllare la tua attrezzatura](/help/mobile-device-control). Quale parametro alimenta ciascuna lettura di un dispositivo si imposta in [Mappatura parametri](/help/mobile-probes).

## Rinominare {#renaming}

Apri il dispositivo e tocca **Rinomina** nel suo menu a tre puntini. Usa il nome con cui lo chiami tutti i giorni, come "Risalita", "Gyre sinistra" o "Riscaldatore sump". Il nome compare sui widget, negli avvisi e in tutto quello che chiedi a Cora.

I nomi possono avere fino a 40 caratteri. Lascia vuoto il nome per tornare al nome originale del dispositivo. Se due dispositivi dello stesso tipo non hanno un nome, Cora li distingue con un breve codice dopo il nome. Cora non usa mai un numero di serie come nome. Ovunque un dispositivo sia elencato, per esempio in Mappatura parametri o nell'editor della dashboard di Cora Max, compare con il nome che gli hai dato; il numero di serie o l'ID stanno solo dietro **Mostra dettagli** nella sua pagina.

Il nuovo nome vale solo in Cora. Non cambia il nome nell'app del produttore.

## Controllare se un dispositivo sta bene {#health}

Parti dall'alto della scheda Dispositivi. La riga di salute dice **Tutto funziona** oppure quanti dispositivi richiedono attenzione, e la nota di ogni sezione ti dice dove guardare. Ogni riga ha un piccolo indicatore di stato sull'icona:

| Indicatore | Cosa significa |
|---|---|
| Grigio | Cora non lo sa ancora |
| Verde | Risponde normalmente |
| Arancione | Richiede attenzione, per esempio una batteria scarica o un dispositivo Bluetooth in ritardo |
| Rosso | Offline, oppure un allarme come acqua o un guasto |

Per saperne di più, apri il dispositivo. La sua sezione **Stato** mostra quando Cora l'ha sentito l'ultima volta. Quello che vuoi vedere è un orario recente e nessun avviso.

| Cosa vedi | Cosa significa |
|---|---|
| Un orario di aggiornamento recente | Funziona normalmente |
| "Aggiornato 3 h fa" su un dispositivo che riporta solo ogni poche ore | Va bene |
| "Impossibile raggiungere…" | Un problema di rete, oppure il dispositivo è spento |
| "…ha rifiutato l'accesso" | L'account del produttore va ricollegato. Apri il dispositivo e accedi di nuovo |
| "In attesa di Cora Max" | Un monitor Inkbird appena aggiunto: compare quando un Cora Max l'ha letto |
| Letture più vecchie mentre sei via | Normale per Apex, Red Sea e Jecod senza un Cora Max nella vasca (vedi sopra) |
| Niente di niente | Non ha mai inviato dati. Controlla la vasca assegnata e la connessione |

Quando un dispositivo smette di inviare dati, Cora può avvisarti. I tempi sono in [Avvisi e soglie](/help/mobile-alerts). Per tutto il resto, vedi [Risoluzione dei problemi](/help/troubleshooting).

## Rimuovere un dispositivo {#removing-a-device}

Apri il dispositivo e tocca **Rimuovi dispositivo** nel suo menu a tre puntini, oppure scorri la sua riga verso sinistra nella scheda Dispositivi. Cora ti chiede di confermare: *"{name} verrà rimosso da Cora. Il dispositivo stesso non viene ripristinato né modificato."*

**Le tue letture restano.** Rimuovere un dispositivo impedisce a Cora di raccogliere nuovi dati da quel dispositivo. Lo storico già raccolto resta sulla vasca, e ogni widget che lo usava mantiene le letture passate.

Perdi il collegamento in tempo reale. Se il dispositivo si collegava tramite un account del produttore, perdi anche l'accesso salvato, quindi dovrai accedere di nuovo se lo aggiungi un'altra volta.

:::tip Zittisci un dispositivo rumoroso senza rimuoverlo
Se un dispositivo funziona bene ma avvisa troppo spesso, cambia le sue soglie o le impostazioni delle notifiche in [Avvisi e soglie](/help/mobile-alerts). Tieni il collegamento e i dati, e il rumore finisce.
:::
