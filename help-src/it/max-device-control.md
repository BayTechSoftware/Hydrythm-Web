---
title: Controllare l'attrezzatura da Cora Max
description: Le pagine dispositivo su Cora Max per Neptune Apex, Trident e DŌS, Red Sea ReefBeat, Jecod e AquaWiz, marca per marca.
section: Cora Max
reviewed: 2026-12-27
order: 6
group: Equipment
twin: mobile-device-control
---

Questa pagina spiega cosa puoi vedere e fare nella pagina di ogni dispositivo su Cora Max, marca per marca. Cora Max raggiunge la stessa attrezzatura del telefono. Apri la pagina di un dispositivo dall'icona dei dispositivi nella barra in alto, da **Impostazioni → Dispositivi**, oppure toccando il riquadro di un dispositivo sulla dashboard.

![La pagina di un Apex su Cora Max con i pulsanti di alimentazione e le prese](img/max-device-control.webp "Da Feed A a Feed D e Annulla, poi le prese, disposte per uno schermo a parete.")

:::warning Questi comandi agiscono sull'attrezzatura in funzione
Non c'è anteprima e non c'è annulla. Un comando parte appena tocchi, ma inviarlo non vuol dire che sia fatto. Torna come **Confermato**, **Non confermato**, **Rifiutato** o **Nessun cambiamento**, e puoi vedere quale nel [Registro attività](/help/max-activity).
:::

L'attrezzatura si aggiunge da Cora Max (**Aggiungi dispositivo** in **Impostazioni → Dispositivi**) o dal telefono. Spostarla su un'altra vasca e rimuoverla si fa dal telefono. Cora Max la mostra quando il tuo account ce l'ha. Vedi [Aggiungere e rimuovere dispositivi](/help/max-devices#adding-and-removing-devices) e [Collegare la tua attrezzatura](/help/mobile-connections).

## Cosa ha una pagina {#what-has-a-page}

| Dispositivo | Mostra |
|---|---|
| **Neptune Apex** | Sonde e prese, e puoi accendere e spegnere ogni presa |
| **Trident** | Stato del test, livelli di reagente e rifiuti, e un pulsante per avviare un test |
| **DŌS**, compreso il DŌS QD | Il dosaggio, la programmazione, l'autonomia e il volume del contenitore di ogni testa (con pausa, riempimento, dosa ora e una misura di venti secondi da fare una volta) |
| **Red Sea ReefBeat** | Quello che ha l'unità: teste di dosaggio, serbatoio, giorni del rotolo, modalità della pompa |
| **Jecod** | Modalità e intensità della pompa, e la sua programmazione giornaliera |
| **AquaWiz** | Le sue letture e la pompa, **Leggi ora** e l'interruttore **Leggi anche il pH** |
| **EcoTech** | Luci Radion e pompe dosometriche Versa, ognuno con la sua pagina. I comandi a Versa non sono ancora stati provati su hardware reale |
| **GNC** | Di una luce BluRay X: temperature e colori, **Temporale**, **Attenua**, **Foto**, **Pesci** e **Colori**, luminosità e, con un account GNC collegato, i suoi programmi, che puoi modificare. Si apre dalla sua riga in **Dispositivi** o dal suo riquadro della dashboard |
| **ATI** | Una plafoniera ATI Straton X: la programmazione di oggi, i sei canali, la luminosità, **Modifica programmazione**, **Programmazioni**, **Attenua**, **Foto**, **Pesci** e **Colori**. Si apre dalla pagina Lights |
| **Inkbird** | Letture dell'aria della stanza, in sola lettura |
| **Hydor** | Accensione, pausa per l'alimentazione, impostazione **Manuale** e programmazione giornaliera di una pompa Koralia Wi-Fi |
| **Telecamera** | Un'immagine dalla tua telecamera, come riquadro sulla dashboard o nella sua pagina, con il Controllo schiumatoio |


La maggior parte delle pagine dispositivo ha in alto a destra un menu a tre puntini con **Rinomina**, **Avvisi**, **Impostazioni**, **Sposta in un’altra vasca** e **Rimuovi**, e mostra solo ciò che il dispositivo supporta. La pagina dell'Apex non ne ha. Per le plafoniere, scegli una plafoniera o un gruppo prima di **Rinomina**. Il nuovo nome compare anche sul telefono. Di più in [Dispositivi e salute dei dispositivi](/help/max-devices).

## Quando internet non funziona {#internet-down}

Questo Cora Max commuta una parte dell'attrezzatura direttamente sulla tua rete di casa, per esempio le prese del tuo Neptune Apex sul Cora Max nella vasca. Un tocco lì può funzionare anche mentre internet è giù. I comandi dal telefono, le scene, le automazioni e i comandi da un secondo Cora Max passano da Cora Cloud, quindi hanno bisogno di internet.
Lo stesso vale per le prese Meross sul Cora Max che le gestisce.

## In corso {#running-now}

Finché qualcosa è in corso, nell'intestazione compare una pillola **In corso**: una modalità alimentazione, una scena a tempo, un dosaggio, il download di un aggiornamento o una calibrazione. Toccala per aprire una scheda con una riga per ogni attività in corso e il suo orologio. Una riga ha un pulsante **Ferma** dove Cora sa fermare quel tipo di attività, e un pulsante che apre la pagina del dispositivo. Dopo aver toccato **Ferma** diventa **Fermato**, oppure **Non confermato** in arancione se il dispositivo non ha confermato. Un'alimentazione avviata fuori da Cora non compare.

## Neptune Apex {#neptune-apex}

La pagina dell'Apex elenca sonde e prese, con i cicli di alimentazione in alto. Ogni presa passa tra **Auto**, **Off** e **On**, e le prese con il lucchetto ti chiedono di confermare. Come funzionano i tre stati e la modalità alimentazione è spiegato in [Prese e comandi](/help/max-controls).

Puoi raggiungere le prese anche dal pannello **Alimentazione e prese**, che apri scorrendo verso l'alto dal fondo della dashboard. Elenca le prese attivate per questa dashboard (o tutte, se non ne hai scelte).

Un Apex grande con più moduli mostra tutte le sue prese e sonde. Le teste DŌS non compaiono mai nell'elenco delle prese, quindi non puoi accenderne una lì e lasciarla andare. Dosa dalla pagina della testa.

Il foglio di una presa ha anche **Spegni per 30 min**. Spegne subito la presa, e Cora la riaccende allo scadere del tempo. Scegli 1, 5, 10, 15, 20, 30, 45, 60, 90 o 120 minuti con **Più breve** e **Più lungo**. Cora dice *Spenta. Cora la riaccende tra 30 min.* Se non è riuscita a impostare il timer, o se nessun Cora Max online può riaccendere la presa, lo dice, e la riaccendi tu. Il pulsante non è offerto quando la presa è già spenta, e ogni comando successivo alla presa annulla il timer.

Se all'indirizzo della tua vasca risponde un altro Neptune Apex, con un numero di serie diverso, Cora Max mostra una scheda che dice **Qui risponde un altro Neptune Apex**. Se hai sostituito o ripristinato il tuo Apex, tocca **Questo è il mio nuovo Neptune Apex**, poi **Usalo** nella finestra **Usare questo Neptune Apex?**: *Cora userà il nuovo Neptune Apex dalla prossima lettura.* Altrimenti tocca **Continua a cercare**.

### Trident {#trident}

La pagina del Trident mostra lo stato del test e i livelli di reagente e rifiuti. Da qui puoi avviare un test, e impostare un avviso di rifornimento con **Avvisi** nel menu a tre puntini della pagina.

## Teste DŌS {#dos-heads}

Devi misurare una testa DŌS una volta prima che Cora la usi per dosare a mano. **Misura per dosare** fa funzionare la testa per venti secondi in un contenitore graduato, e tu inserisci quanto è uscito. Cora tiene una misura per testa e usa la più recente, qualunque Cora Max l'abbia fatta. La pagina della testa mostra dove e quando è stata misurata.

Dopo una dose manuale, una testa che avevi impostato su Off in Apex Fusion resta su Off. Qualsiasi altra testa torna su Auto.

Un DŌS non ha un sensore di livello e continua a dosare da un contenitore vuoto. Imposta un avviso di rifornimento con **Avvisi** nel menu a tre puntini della pagina del DŌS. Di più in [Avvisi della pompa dosometrica](/help/mobile-device-control#doser-alerts).

Il pulsante **Consumo** in alto nella pagina del DŌS apre **Usa la pompa dosometrica per il consumo**, un solo interruttore per tutto il DŌS, e il prodotto **Conta come** di ogni testina, come sul telefono. Vedi [Consumo](/help/mobile-dosing#consumption).

### Se una testa potrebbe ancora dosare {#dos-held-head}

Dopo un dosaggio manuale, Cora Max ferma la testa e controlla che si sia fermata. Se non riesce a confermarlo, un banner rosso lo dice: *Cora non è riuscito a confermare che Iodio si sia fermata dopo un dosaggio manuale, quindi potrebbe ancora dosare. Apri subito Apex Fusion e rimetti la testa su Auto. Cora continua a provare a fermarla.* Ricevi anche una sola notifica critica, *Iodio: potrebbe ancora dosare*, e il tuo telefono mostra lo stesso banner. Apri Apex Fusion e rimetti la testa su Auto. Quando non è più su Manual On, cancella l'avviso con il pulsante del banner e conferma **Cancellare l'avviso per Iodio?** Cora smette allora di provare, e all'Apex non viene inviato nulla.

### A cosa serve una testa {#what-a-head-is-used-for}

Nel pannello delle impostazioni di una testa (**Impostazioni** nel menu a tre puntini) puoi impostarne il tipo di uso in **Usata per**. Le opzioni sono **Integratore**, **Cambio d’acqua: nuova acqua salata in entrata**, **Cambio d’acqua: acqua vecchia in uscita**, **Kalkwasser**, **Reattore di calcio**, **Cibo** o **Rabbocco**, e **Altro**. Il tipo di uso cambia due cose.

- Quanto può essere grande il contenitore che segue. Ogni tipo di uso può seguire un contenitore fino a 1.000 litri. Oltre il contatore dell'Apex da 150 litri, Cora segue il volume da sé, e azzera il contatore dell'Apex ogni 100 litri.
- Se può fare una dose grande a mano. Le teste Integratore e Cibo mantengono l'attuale limite piccolo e prudente. Ogni altro tipo di uso può avere il suo limite di **Dose massima manuale**, fino a un tetto fisso di 10 litri, e il suo **Limite giornaliero per automazioni e Assistant**.

Puoi collegare una coppia per il cambio d'acqua (nuova acqua salata in entrata, acqua vecchia in uscita) come **Testa abbinata** e impostare una quantità per **Avviso di squilibrio sopra**. Se i totali giornalieri delle due teste si allontanano di più di quella quantità, Cora ti avvisa. Una coppia sbilanciata di solito vuol dire che un lato non pompa come dovrebbe.


## Red Sea ReefBeat {#red-sea}

Ogni unità Red Sea ha una pagina adatta a quello che fa: teste e contenitori del ReefDose, il serbatoio del ReefATO+, i giorni del rotolo del ReefMat e le velocità delle pompe ReefRun. Gli avvisi sulle scorte per le teste ReefDose, il serbatoio del ReefATO+ e il rotolo del ReefMat si impostano con **Avvisi** nel menu a tre puntini della pagina dell'unità. Nella pagina di un ReefDose, il pulsante **Dosaggio** contiene **Coda di dosaggio**.

Nella pagina di un ReefDose puoi impostare anche qui **Usa la pompa dosometrica per il consumo** e il prodotto **Conta come** di ogni testina, come sul telefono. Cora Max elenca i prodotti integrati; un prodotto personalizzato creato sul telefono compare come **Prodotto personalizzato**. Vedi [Consumo](/help/mobile-dosing#consumption). Sotto le teste, **Nella libreria degli integratori** mostra che cosa aggiunge il prodotto di una testa e ne apre la pagina. Serve un prodotto in **Conta come** o un nome di testa che Cora conosce.

Se un'unità Red Sea si ferma da sola, la sua pagina ti dice cosa non va e mette la soluzione proprio accanto. È **Riprendi**, **Elimina emergenza**, **Sensore pulito**, **Ho già caricato un nuovo rotolo**, oppure **Ripristina** per una testa di dosaggio.

### Dose giornaliera massima {#reefdose-max-daily}

Ogni testa ha una **Dose giornaliera massima**, all'inizio 300 mL al giorno. Limita quanto possono dosare in un giorno le automazioni, l'Assistente, la voce e la dose giornaliera che imposti. Tocca il riquadro **Dose giornaliera massima**, inserisci i mL al giorno (più di 0, fino a 10.000) e salva, oppure tocca **Usa il valore predefinito**. Oltre il limite Cora dice *40 mL superano la dose giornaliera massima di 30 mL di questa testa. Alza prima la dose giornaliera massima nelle impostazioni di questa testa.* Gli altri dosatori condividono questa impostazione. Un Versa parte da 500 mL. Un Neptune DŌS mantiene il proprio **Limite giornaliero per automazioni e Assistente**, all'inizio 10 mL.

### Rabbocco a tempo {#reefato-timed}

Accanto a **Avvia rabbocco** e **Ferma rabbocco** c'è un rabbocco a tempo. Scegli da 1 a 60 secondi (all'inizio 10) e tocca **Rabbocca per 10 secondi**. Cora chiede **Avviare un rabbocco a tempo?**: *L'acqua osmotica scorre nella vasca per 10 secondi, poi Cora Max ferma la pompa.* Poi dice *Rabbocco per 10 secondi. Cora Max ferma la pompa allo scadere del tempo.* Un rabbocco a tempo passa sempre dal Cora Max della vasca e da Internet, quindi ne serve uno online. Se non ce n'è, Cora dice *Il rabbocco a tempo passa da Internet e Cora non è riuscita a raggiungerlo. Non è stato avviato nulla.* Mentre uno è in corso, un secondo dice *Su questo ReefATO+ è già in corso un rabbocco a tempo. Non è stato avviato nulla di nuovo.* L'attività mostra **Rabbocco a tempo**.

La pagina elenca anche ogni lettura che l'unità riporta, e ognuna si può usare in una regola. La lettura grezza della perdita si chiama **Valore grezzo del sensore perdite ATO** e non viene trattata come un sensore di perdite.



## Jecod {#jecod}

La pagina Jecod mostra la modalità e l'intensità della pompa, e puoi cambiarle entrambe. Ogni pagina di pompa di movimento su Cora Max (Jecod e Hydor) ha la stessa struttura: lo stato della pompa nella riga del titolo, accanto al suo nome, poi una barra in alto con l'interruttore e **Alimentazione**, poi due schede, **Manuale** e **Programmazione**.

Su una pompa Jecod la barra in alto contiene l'interruttore, lo schema in corso e **Alimentazione** con quattro pulsanti: **5**, **10**, **15** e **30** min. Tocca un pulsante per mettere in pausa la pompa per quel tempo. Sotto la barra ci sono le due schede:

- **Manuale**: tocca un'impostazione per eseguirla tutto il giorno.
- **Programmazione**: il grafico della giornata e l'elenco dei piani, con **ora** su quello attuale. **Modifica** apre l'editor e il menu ⋮ contiene **Copia programmazione su…**, **Salva programmazione come…**, **Programmazioni salvate…** e **Copia da…**.

La scheda in funzione ha un contorno e un'etichetta **In funzione**. Una pompa Jecod non ha il pulsante **Termina alimentazione**. Ogni pompa Jecod che può mettersi in pausa per l'alimentazione mostra i pulsanti **5**, **10**, **15** e **30** min. Su una Jecod Pro il riquadro Alimentazione tra gli schemi d'onda fa lo stesso, per 10 minuti. Tramite un Cora Max lontano dalla vasca, una pompa Jecod alimenta solo per 10 minuti. Una pompa che non può alimentare in questo momento mostra il motivo in una breve riga sotto i pulsanti, e una pressione lunga mostra la frase completa. Un'alimentazione avviata dal telefono viene conclusa anche dal Cora Max: allo scadere del tempo la pompa torna al suo programma.

Puoi scrivere le programmazioni giornaliere delle pompe Jecod sullo schermo a parete oltre che sul telefono. L'editor è lo stesso, con un grafico della giornata, il blocco scelto e una fila di pulsanti. I piani sulla scheda Programmazione sono solo da leggere: ogni modifica alla programmazione passa dall'editor, e non viene inviato nulla finché non tocchi **Applica** lì. Una programmazione scelta in **Programmazioni salvate…** o **Copia da…** si apre nell'editor allo stesso modo. Se chiudi l'editor con modifiche non salvate, prima te lo chiede. Di più in [Programmare l'attrezzatura](/help/mobile-schedules).

### Copiare una programmazione {#copying-a-schedule}

**Copia da…** prende la programmazione di un'altra pompa di movimento su qualsiasi vasca servita da questo Cora Max: una pompa Jecod o Hydor. Ogni piano riceve la modalità più vicina che ha questa pompa, le velocità restano entro quelle che può usare, e **Cosa cambia su questa pompa** elenca ogni modifica. **Carica nell’editor** mette la copia nell'editor di questa pompa. Non viene inviato nulla finché non tocchi **Applica** lì. Una pompa di cui Cora non ha ancora letto la programmazione è disattivata, con il motivo.

**Copia programmazione su…** dà questa giornata ad altre pompe di qualsiasi vasca servita da questo Cora Max (Jecod o Hydor), ciascuna indicata come *Vasca · Pompa*. Spunta le pompe e tocca **Rivedi**. Non viene ancora inviato nulla. **Rivedi le copie** elenca ogni pompa con il suo stato, **Non salvato**, **Salvato sulla pompa** o **Non riuscito** con il motivo, e quante modifiche riceve. **Apri editor** apre l'editor di quella pompa sulla giornata copiata, e solo il suo salvataggio la invia, e solo a quella pompa. Se un salvataggio non riesce, la bozza resta così puoi riprovare. Se esci mentre alcune pompe non sono salvate, Cora chiede prima *Scartare le copie non salvate?*

### Far andare in opposizione a un'altra pompa {#jecod-anti-sync}

Nell'editor del programma, **Anti-sync da** carica la giornata di un'altra pompa Jecod della stessa vasca nell'editor di questa pompa, con ogni velocità invertita: il 30 % di là diventa 70 % qui. I periodi di arresto e di alimentazione restano come sono. Scegli l'altra pompa in **In opposizione a quale pompa?** A questa pompa non viene inviato nulla finché non tocchi **Applica**. Se nessun'altra pompa Jecod della vasca ha un programma, Cora dice *Nessun'altra pompa Jecod di questa vasca ha un programma da invertire.*

La pagina di una pompa dosometrica Jecod ha la stessa sezione **Consumo** del telefono: **Usa la pompa dosometrica per il consumo** per la pompa e il prodotto **Conta come** di ogni testina. Vedi [Consumo](/help/mobile-dosing#consumption).

## AquaWiz {#aquawiz}

Un AquaWiz KH Controller ha una pagina propria su Cora Max. Aprila dalla sua riga in **Dispositivi**. **Leggi ora** chiede al controller una lettura fresca, al massimo una volta ogni 15 minuti per controller. Cora dice *Aggiornato*, oppure *Aggiornato da poco, prossimo aggiornamento disponibile alle 14:20*, oppure *Impossibile raggiungere AquaWiz. Riprova tra poco.* L'interruttore **Leggi anche il pH** aggiunge la sonda pH del controller alle altre fonti di pH. Puoi rinominarlo dalla sua riga in **Dispositivi**. Aggiungilo con **Aggiungi dispositivo → AquaWiz** o dal telefono. Vedi [Collegare la tua attrezzatura](/help/mobile-connections). Anche una regola o una scena può leggerlo, con il passo **Leggi l'AquaWiz ora**.

### Lettura oraria da Cora Max {#aquawiz-hourly}

AquaWiz lascia che Cora legga il suo cloud solo ogni 12 ore. Per tenere aggiornata l'alcalinità, il Cora Max principale della vasca legge anche direttamente il controller, una volta all'ora, dieci minuti prima dell'ora piena:

- Si collega per qualche secondo al Wi-Fi del controller, legge l'ultimo risultato e torna subito al tuo Wi-Fi di casa. Il Cora Max resta offline circa 4 secondi.
- La password del tuo Wi-Fi di casa non viene mai salvata né inviata da nessuna parte per questo.
- Lo fa solo il Cora Max principale della vasca. Un secondo Cora Max sulla stessa vasca no.
- Aspetta finché il Cora Max è occupato (sta parlando con te, si aggiorna, si associa o cambia Wi-Fi) e riprova ogni minuto o due fino alla fine di quell'ora. Poi aspetta l'ora successiva.
- Il controller deve essere nel raggio Wi-Fi del Cora Max e il suo firmware deve offrire l'accesso locale. Se due letture di fila falliscono, il Cora Max smette di provare per il resto della giornata e la lettura dal cloud ogni 12 ore continua.

Una lettura da Cora Max mostra **Ogni ora dal tuo Cora Max** sulla scheda AquaWiz del telefono. Porta anche gli avvisi sul livello del water box descritti in [Avvisi](/help/mobile-alerts#equipment-faults). Gli avvisi di pompa e sonda pH non richiedono un Cora Max.


## EcoTech, Inkbird e telecamere {#ecotech-inkbird-and-cameras}

Li aggiungi qui con **Aggiungi dispositivo** o dal telefono, e un Cora Max nella vasca fa la lettura.

### EcoTech {#ecotech}

Luci Radion e pompe dosometriche Versa hanno ognuno la sua pagina. Gli avvisi sulle scorte di un Versa sono in **Avvisi** nel menu a tre puntini; gli avvisi di una Radion sono in **Impostazioni** in quel menu. [Plafoniere e pompe dosometriche EcoTech](/help/mobile-ecotech) ha i dettagli. La scheda **Dispositivo** di un Versa ha la stessa sezione **Consumo** che trovi sul telefono.

**Cerca ora** chiede a questo Cora Max di cercare subito il dispositivo, con gli stessi messaggi del telefono. Se dice di non sentire il dispositivo, **Riavvia il Bluetooth di Cora Max e cerca di nuovo** riavvia per un attimo il Bluetooth di questo Cora Max e cerca ancora. Questo interrompe per un attimo ogni collegamento Bluetooth di questo Cora Max. I dettagli sono in [Luci, pompe e dosatori EcoTech](/help/mobile-ecotech#look-for-it-now).


### Inkbird {#inkbird}

Un monitor dell'aria ambiente Inkbird ha una pagina tutta sua sul Cora Max. Mostra le letture e nient'altro.

### Telecamere e Controllo schiumatoio {#cameras}

Per mostrare una telecamera sullo schermo a parete, aggiungi un riquadro **Telecamera** nell'[editor della dashboard](/help/max-dashboard-editing). Tocca il riquadro per aprire la telecamera a schermo intero. I suoi pulsanti spariscono dopo qualche secondo, e un tocco li fa ricomparire.

Con il Controllo schiumatoio attivo, il riquadro della telecamera e la vista a schermo intero mostrano il livello del bicchiere e quanto è vecchia la lettura, per esempio *Bicchiere 42% · 5 min fa*. Diventa ambra entro 10 punti dal tuo livello di avviso e rosso quando lo raggiunge. Sulla telecamera a schermo intero, **Avviso al 80%** (o il tuo livello) apre **Avviso bicchiere dello schiumatoio**, dove imposti il livello. Ricevi una notifica quando il bicchiere è davvero a quel livello. L'etichetta mostra anche tra quante ore il bicchiere dovrebbe essere pieno, per esempio *Pieno tra ~6 h* come terza riga sul riquadro piccolo. Il livello mostrato è il valore mediano degli ultimi cinque controlli, quindi un'immagine anomala non lo sposta. Un cambiamento reale compare dopo circa tre controlli (da 30 a 45 minuti) e uno svuotamento conta solo se il bicchiere era pieno almeno al 40 %.

Come configurare una telecamera e il Controllo schiumatoio è spiegato in [Telecamere e Controllo schiumatoio](/help/mobile-cameras).

## GNC {#gnc}

Una luce GNC BluRay X si aggiunge qui con **Aggiungi dispositivo → GNC** o sul telefono, e il Cora Max accanto a essa la legge via Bluetooth. Tieni quel Cora Max vicino alla luce. Temporale e Colori funzionano sul Cora Max che legge l'attrezzatura della vasca (il [Cora Max principale](/help/max-devices#primary-cora-max)).

**Colori** funziona anche da un secondo Cora Max di casa. Il comando passa dal cloud al Cora Max che legge la luce.

Una plafoniera GNC è elencata in **Dispositivi** su Cora Max, in un gruppo **GNC** tutto suo, con una riga per plafoniera. Tocca la riga per aprire la pagina della plafoniera. Puoi anche metterla sulla dashboard: aggiungi un riquadro **Luce** nell'[editor della dashboard](/help/max-dashboard-editing) e scegli la plafoniera per nome. Il riquadro mostra il nome della plafoniera, la temperatura del suo LED più caldo o il suo programma, e **Temporale** mentre ne è in corso uno. Fino alla prima lettura dice **In attesa della plafoniera GNC**. Tocca il riquadro per aprire la pagina della plafoniera.

La pagina Luci e gli strumenti dell'editor della programmazione funzionano per le plafoniere GNC come per quelle ATI (vedi [ATI Straton X](#ati-straton-x)). Le impostazioni di **Attenua**, **Foto** e **Pesci** sono condivise da tutte le plafoniere GNC della vasca.

La pagina mostra le temperature della plafoniera con un avviso quando scalda troppo, i suoi effetti e i colori che sta mostrando ora. Con il tuo account GNC collegato sul telefono, mostra anche il programma di oggi come grafico. L'anello **Luminosità** è il canale più luminoso del programma, come su una plafoniera ATI: scala l'intero programma in modo che il suo canale più luminoso diventi il valore. **100%** è il tuo programma com'è impostato. Dopo che lo rilasci, Cora dice *Luminosità impostata al 60%* e propone **Annulla**. Il dock in basso ha **Programmazione**, **Temporale**, **Attenua**, **Foto**, **Pesci** e **Colori**. **Attenua**, **Foto** e **Pesci** chiedono ciascuno per quanto tempo (1, 5, 15, 30 o 60 minuti); poi la plafoniera torna al suo programma. Di più in [Plafoniere GNC](/help/mobile-gnc#brightness-and-modes). Nella pagina delle luci, **Tutta la vasca** applica l'anello, **Modifica programmazione** e **Usa questo programma** a ogni plafoniera selezionata, perché le plafoniere di una stessa vasca GNC condividono un programma. **Emissione attuale della plafoniera** mostra solo una potenza stimata, calcolata dai 140 W nominali della plafoniera, senza PAR. Prima di ogni modifica del programma Cora conserva una copia del precedente, in **Prima di ogni modifica** con **Ripristina**.

In **Impostazioni** nel menu a tre puntini, gli **Avvisi** della plafoniera hanno due interruttori: **La plafoniera smette di rispondere** e **Avviso di sovratemperatura**.

- **Temporale** chiede *Quanto deve durare il temporale?* Scegli 1, 5, 15, 30 o 60 minuti. Il pulsante fa il conto alla rovescia **Stop tra 10 s**, poi diventa **Ferma temporale**. Dopo uno stop, la luce torna al suo programma in circa 10 secondi.
- **Colori** apre sette barre. Trascina una barra e la luce la segue entro pochi secondi. I colori manuali durano al massimo 30 minuti, con un conto alla rovescia. Tocca **Torna alla programmazione** per finire prima.
- **Programmazione** (e **Modifica programmazione** sopra il grafico) apre l'editor del programma che la plafoniera esegue ora. Cambia i punti e salva: un modello GNC viene copiato e la plafoniera riceve la copia. **Programmi** apre i programmi del tuo account GNC, con **Usa questo programma**, **Modifica programma**, **Duplica**, **Elimina programma**, **Nuovo programma** e **Ripristina il predefinito GNC**. Un modello non si può modificare (*Duplica un modello per modificarlo.*). Nell'editor puoi anche rinominare il programma e aggiungere una descrizione. Senza un account collegato, dice *Collega il tuo account GNC sul telefono per modificare la programmazione di questa plafoniera.*

Anche una scena può avviare o fermare un temporale, con il passaggio **Controlla una plafoniera GNC**. Puoi anche chiederlo a Cora a voce: *"Avvia un temporale sulla luce della vasca per 10 minuti."* (Cora Max 0.28.192 o più recente). Vedi [Scene su Cora Max](/help/max-automation) e [Parlare con Cora](/help/max-voice). I temporali, i colori e il resto compaiono nel [Registro attività](/help/max-activity).

**Impostazioni** nel menu a tre puntini della pagina apre le impostazioni della luce, dove **Leggi le plafoniere ogni** imposta ogni quanto il Cora Max legge la luce (all'inizio 30 minuti). **Cambia Wi-Fi** sposta la luce su un'altra rete Wi-Fi, ma è disattivato finché non è stato testato (*Questo controllo è disattivato finché non è stato testato*). C'è solo sul Cora Max principale.

Tutto il resto, incluso collegare il tuo account GNC, rimuovere la luce e l'avviso di sovratemperatura (avviso a 57 °C, critico a 60 °C, con un interruttore on/off), è sul telefono. Vedi [Plafoniere GNC](/help/mobile-gnc).

## ATI Straton X {#ati-straton-x}

Aggiungi una plafoniera ATI Straton X qui con **Aggiungi dispositivo → ATI**, o dal telefono (**Dispositivi**, **Aggiungi**, marca **ATI**), con l'app ATI Reef Pilot chiusa. Il Cora Max vicino la legge e la comanda via Bluetooth, quindi tieni quel Cora Max vicino alla plafoniera.

Sul Cora Max la plafoniera compare nella pagina Lights insieme alle plafoniere Radion e GNC. Mostra:

- La programmazione di oggi come grafico, i sei canali (**UV**, **Blu 1**, **Blu 2**, **Bianco 1**, **Bianco 2**, **Rosso**) e l'anello **Luminosità**. La **Luminosità** è il canale più luminoso della programmazione: l'anello scala l'intera programmazione in modo che il suo canale più luminoso diventi il valore, e i punti che hai modificato restano.
- **Modifica programmazione** e **Programmazioni**. La plafoniera non può riferire la propria programmazione, quindi Cora mostra l'ultima che ha inviato. Prima di ogni modifica della programmazione, Cora salva la programmazione precedente in **Prima di ogni modifica** (le ultime 20 vengono conservate), così puoi tornare a quella. Puoi passare a una programmazione integrata o salvare quella attuale con un nome.
- **Attenua**, **Foto** e **Pesci**: modalità a tempo, 15 minuti per impostazione predefinita, dopo le quali la plafoniera torna alla sua programmazione. **Colori** imposta i sei canali per 15 minuti.

La pagina Luci ha **Tutta la vasca** e ogni plafoniera. **Tutta la vasca** mostra **PAR medio** e **Potenza totale**, contando solo le plafoniere online. Ogni plafoniera compare una sola volta.

L'editor della programmazione ha **Sposta** (a passi di 15 minuti), **Fine** (allunga o accorcia la fine del plateau a passi di 15 minuti) e **Carica da un'altra plafoniera** (anche tra marche, con i canali abbinati). Una programmazione salvata si può usare su tutte le plafoniere ATI della vasca, e le impostazioni di **Attenua**, **Foto** e **Pesci** sono condivise da tutte le plafoniere ATI o GNC della vasca.

Il PAR (a 30 cm e a 60 cm) e i watt mostrati sono stime calcolate dai livelli dei canali, non misurate dalla plafoniera.

Le impostazioni comprendono una scheda **Modalità** (il **livello di attenuazione**, dal 5 al 100 %, e i colori di **Foto** e **Pesci**, con **Ripristina predefiniti**), **Imposta orologio** (il fuso orario viene inviato solo se è diverso da quello della vasca), l'intervallo di lettura e gli avvisi, tutti attivi all'inizio: **La plafoniera smette di rispondere**, **Avviso di sovratemperatura** (quando **LED 1**, **LED 2** o il controller arrivano a 60 °C) e **Orologio sfasato di oltre 5 min** (puoi impostare i minuti da 1 a 60).

Una scena può passare a una programmazione integrata o salvata, avviare **Attenua**, **Foto** o **Pesci** da 1 a 60 minuti o terminarlo, oppure impostare la luminosità, con il passaggio **Controlla una plafoniera ATI Straton X**. Cora Assistant può leggere la plafoniera e, dopo la tua conferma, avviare o fermare una modalità, passare a una programmazione integrata o impostare la luminosità. Le azioni compaiono nel [Registro attività](/help/max-activity) sotto **ATI**.

**Modificato fuori da Cora.** Se la plafoniera esegue una programmazione diversa dalla copia di Cora, per esempio perché l'hai cambiata in ATI Reef Pilot, Cora Max prende la programmazione della plafoniera come programmazione di Cora e non invia nulla alla plafoniera. La pagina della plafoniera dice "Modificato fuori da Cora 09:07: Cora ora mostra il programma della plafoniera. Il precedente è in Programmi." e [Registro attività](/help/max-activity) riporta "La programmazione della luce è stata modificata fuori da Cora". Cora Max aspetta 10 minuti dopo un salvataggio fatto da Cora prima di farlo, perché le plafoniere potrebbero ancora passarsi la programmazione.

**Salva come programma.** Nell'editor delle programmazioni ATI, l'icona del segnalibro (**Salva come programma**) chiede un nome (fino a 60 caratteri) e salva i punti che stai modificando come programmazione in **Programmazioni**. Un messaggio indica il nome della programmazione salvata. Alle plafoniere non viene inviato nulla. Una programmazione salvata si può usare su ogni plafoniera ATI della vasca.

Per salvare la programmazione che stai modificando come programmazione con un nome:

1. Nella pagina della plafoniera, tocca **Modifica programmazione**.
2. Tocca l'icona del segnalibro accanto a **Carica da un'altra plafoniera**.
3. Scrivi un nome (parte dal nome attuale della programmazione), poi tocca **Fatto**.

![Salva come programma nell'editor delle programmazioni ATI su Cora Max](img/max-ati-save-as.webp "Salva come programma chiede un nome. Alle plafoniere non viene inviato nulla.")

**Luce lunare.** L'icona della luna (**Luce lunare e stagioni**) nella pagina Luci apre il foglio **Luce lunare**. Finché Cora non ha un'impostazione della luce lunare per la vasca, l'interruttore mostra ciò che le plafoniere eseguono: una luce lunare accesa in ATI Reef Pilot risulta quindi accesa. Mostrarla non scrive nulla, e un'impostazione che fai in Cora vale da quel momento.

Cora non associa la plafoniera, non la reimposta, non ne aggiorna il firmware e non cambia le sue impostazioni Wi-Fi. Se non risponde, assicurati che Reef Pilot sia chiusa su ogni telefono, che la plafoniera sia alimentata e che il Cora Max sia nel raggio Bluetooth. Di più in [Plafoniere ATI Straton X](/help/mobile-straton).

## Hydor {#hydor}

Le pompe Hydor Koralia Wi-Fi si aggiungono qui con **Aggiungi dispositivo → Hydor** o sul telefono, e si rimuovono sul telefono. Il Cora Max principale della vasca invia ogni comando alle pompe tramite il tuo Wi-Fi, quindi deve essere sulla stessa rete. Le pompe ricevono solo comandi e non rispondono, quindi la pagina mostra ciò che Cora ha inviato per ultimo. **Informazioni su questa pompa** lo spiega nella pagina.

Anche un secondo Cora Max della vasca che non è sul Wi-Fi delle pompe può controllarle: i suoi comandi passano da Cora Cloud al Cora Max sul Wi-Fi delle pompe.

Apri una pompa da **Dispositivi**, dove la sua riga dice, per esempio, *Pompa di movimento · 60%*. Per metterne una sulla dashboard, aggiungi un riquadro **Pompa di movimento** nell'[editor della dashboard](/help/max-dashboard-editing) e scegli la pompa. Il riquadro mostra il flusso e cosa sta eseguendo la pompa.

Il suo stato è nella riga del titolo, accanto al nome della pompa, per esempio *Online · impostato da Cora alle 08:53*.

La pagina della pompa è organizzata come la pagina [Jecod](#jecod):

- L'interruttore e lo schema in corso. Quella delle due schede sotto, **Manuale** o **Programmazione**, che è in funzione ha un contorno e un'etichetta **In funzione**.
- **Alimentazione**: **5 min**, **10 min**, **15 min** o **30 min**. La pompa si ferma per la pausa, poi Cora rimette ciò che stava facendo. Una pompa Hydor da sola mantiene uno stop solo per circa 10-20 minuti, quindi il Cora Max continua a inviarlo per tutta l'alimentazione, e la pompa resta ferma per tutta la pausa. Mentre dura, la barra in alto fa il conto alla rovescia (*Alimentazione · ancora 7:42*) e mostra **Termina alimentazione**, che la finisce prima.
- **Manuale**: tocca una modalità (**Onda**, **Morbido**, **Costante**, **Casuale** o **Notte**) e imposta **Flusso**, **Flusso basso** e **Periodo dell'onda**. Cora lo salva sulla pompa come programma a un solo piano, perché un'impostazione dal vivo da sola torna al programma salvato dopo circa 10-20 minuti. Se la pompa potrebbe eseguire una programmazione dell'app Hydor, la prima volta che la spegni o la imposti qui Cora chiede: *Sostituire la programmazione dell'app Hydor?*
- **Programmazione**: tocca la sua intestazione per eseguirla. Mostra il grafico della giornata e l'elenco dei piani, con **ora** su quello attuale. **Crea** o **Modifica** apre l'editor della programmazione, dove aggiungi fino a 48 piani all'ora esatta o alla mezza, poi tocca **Applica**. Prima di allora non viene inviato nulla. I piani non possono sovrapporsi. Se una parte della giornata non ha un piano, Cora te lo dice prima di salvare, e la pompa è spenta in quei momenti. Se chiudi l'editor con modifiche non salvate, prima te lo chiede.
- Il menu della programmazione: **Copia programmazione su…**, **Salva programmazione come…**, **Programmazioni salvate…** e **Copia da…**. Una programmazione salvata (**Carica nell’editor**) o una copiata si apre nell'editor della programmazione, e solo **Applica** la invia. **Copia programmazione su…** e **Copia da…** funzionano come descritto in [Copiare una programmazione](#copying-a-schedule). Salvare una programmazione sulla pompa sostituisce la sua intera giornata.

Se un comando fallisce, un messaggio ne dice il motivo, per esempio *La pompa non ha risposto. Controlla che sia connessa al Wi-Fi.* Di più in [Pompe Hydor Koralia Wi-Fi](/help/mobile-hydor).

Sotto le schede c'è una nota: *Questa pompa riceve solo comandi e non invia risposte. Quindi l'app Hydor non mostrerà una programmazione impostata qui.* Il pulsante **(i)**, *Come Cora comunica con questa pompa*, ne spiega il motivo.


Una ciabatta Meross funziona allo stesso modo: Cora Max la trova sulla rete di casa e comanda ogni presa come una presa a sé. Altro in [Ciabatte Meross su Cora Max](/help/max-meross). Cora non è affiliata a Meross.

## Gruppi di luci e mappa della luce {#light-groups-and-map}

### Gruppi di luci {#max-light-groups}

Un gruppo di luci è un insieme con un nome di luci della vasca, di qualsiasi marca, mostrato da un solo riquadro della dashboard. Per crearne uno, aggiungi o modifica un riquadro **Luce** nell'[editor della dashboard](/help/max-dashboard-editing). Nell'elenco delle luci tocca **Nuovo gruppo di luci**, scrivi un **Nome del gruppo** (fino a 40 caratteri), spunta le **Luci di questo gruppo** (almeno due, fino a 24) e tocca **Salva gruppo**. Con un gruppo creato da te selezionato nel riquadro, **Modifica gruppo** lo rinomina o cambia le sue luci, e **Elimina gruppo** lo elimina. Eliminare un gruppo non tocca le sue luci.

Le plafoniere ATI Straton X che Reef Pilot ha raggruppato sono elencate come **ATI Straton X, gruppo 1**, **ATI Straton X, gruppo 2** e così via. Cora le legge dalle plafoniere, quindi non puoi modificarle in Cora. Se un gruppo creato da te contiene esattamente le plafoniere di un gruppo ATI, viene elencato solo il tuo.

Tocca un riquadro di gruppo per aprire la pagina Luci con solo le luci del gruppo, di tutte le marche in una sola pagina. **Intera vasca** agisce lì sulle luci del gruppo insieme. Altro in [Gruppi di luci](/help/mobile-lights#light-groups).

### La mappa della luce {#max-light-map}

Tocca **Mappa della luce** (un cubo) nella pagina Luci. **Mappa della luce** mostra il PAR e lo spettro stimati di tutta la vasca. Usa la programmazione di ogni luce all'ora mostrata, dove sono appese le luci e la dimensione della vasca.

- La vasca in 3D, con il PAR come nuvola di punti nell'acqua. **3D**, **Sezione lunga**, **Sezione trasversale** e **Dall'alto** impostano la vista. Una sezione passa per il punto scelto. Trascina per ruotare la vasca. Per lo zoom usa due dita, la rotellina del mouse o i pulsanti + e −. **Ripristina la vista**, o un doppio tocco, riporta la vista.
- Un'etichetta in alto dice **Stima · non calibrata**, **Stima · posizioni delle luci ipotizzate** o **Calibrato il** con una data. **Mostra dove il PAR è almeno** (**Tutto**, **Molli**, **LPS**, **SPS** o **Alto**) nasconde i punti sotto quel PAR.
- **Punto.** Tocca la vasca, oppure sposta i cursori **Da sinistra**, **Dal retro** e **Profondità** (i pulsanti − e + spostano di un centimetro). Cora mostra lì il PAR, quanto aggiunge ogni luce e lo spettro.
- **Riproduci la giornata** fa scorrere la mappa lungo la giornata secondo le programmazioni di tutte le luci, con un cursore per l'ora.
- Se le posizioni sono solo una prima ipotesi, lo dice l'etichetta in alto. Impostale con **Posizioni delle luci**.

La barra in alto ha **Calibra con misuratore PAR** e **Posizioni delle luci**. Funzionano come sul telefono: vedi [Posizioni delle luci](/help/mobile-lights#light-layout) e [Calibra con un misuratore PAR](/help/mobile-lights#light-calibration). Lo spazio libero tra le luci si misura tra i bordi delle loro facce, non tra i centri. Sotto **Plafoniere sopra questa vasca** disattiva una luce che non illumina la vasca.

![La mappa della luce su Cora Max, con la nuvola di PAR e lo spettro in un punto](img/max-light-map.webp "La mappa della luce alle 13:55 (Riproduci la giornata): il PAR nella vasca e lo spettro nel punto scelto.")

![Disposizione delle luci su Cora Max, con due plafoniere sopra la vasca e lo spazio tra loro](img/max-light-layout.webp "Imposta la posizione delle plafoniere: spunta le plafoniere sopra questa vasca, poi posiziona ciascuna. Viene mostrato lo spazio tra i loro bordi.")

![Calibra con un misuratore PAR su Cora Max](img/max-light-calibration.webp "Per ogni lettura, imposta dove hai tenuto il sensore e cosa indicava, poi tocca Aggiungi lettura.")

### Leggere lo spettro {#max-reading-the-spectrum}

Lo spettro nella pagina di una luce e nella mappa della luce è **stimato dalle impostazioni della tua luce**. Non viene misurato nulla, quindi non può mostrare un LED guasto o una luce invecchiata. Una luce per cui Cora non ha un modello non mostra alcuno spettro.

Il grafico mostra bande di colore con un nome. Tocca una banda per leggere cosa fa.

- **Il blu reale e il ciano** sono i più supportati e favoriscono il colore fluorescente, insieme a un'intensità sufficiente.
- **Il viola** fa risplendere alcuni pigmenti ai tuoi occhi. Non ci sono buone prove che cambi il corallo stesso.
- **Il verde, l'ambra e il rosso** cambiano soprattutto l'aspetto della vasca ai tuoi occhi.


## Se il Bluetooth smette di funzionare {#bluetooth-stopped}

Cora Max legge luci, pompe e sensori via Bluetooth. Se il suo Bluetooth si ferma e solo un riavvio lo riporta, compare una scheda sullo schermo: **Il Bluetooth ha smesso di funzionare**, con **Riavvia ora** e **Più tardi**. I passaggi sono in [Cora Max dice "Il Bluetooth ha smesso di funzionare"](/help/troubleshooting#bluetooth-stopped-working).

## Materiali di consumo {#consumables}

Le soglie di rifornimento (reagente, contenitori, serbatoi) si impostano qui nella pagina del dispositivo, come sul telefono. Di più in [Materiali di consumo](/help/mobile-consumables).

## Registrare e calcolare alla vasca {#logging-and-calculating-at-the-tank}

Due cose sono spesso più comode sullo schermo a parete che sul telefono.

- **Registra parametri** ti fa scrivere i risultati dei test con la tastiera sullo schermo. È nel menu della vasca.
- **Calcolatore dose** calcola una correzione dal volume della vasca e dalle concentrazioni dei tuoi prodotti. Aprilo dalla pagina di un parametro. Usa lo stesso volume e le stesse concentrazioni del telefono, quindi una dose calcolata qui coincide con una calcolata lì. Di più in [Dosaggio](/help/mobile-dosing).

## Su un secondo Cora Max {#on-a-second-cora-max}

Quando più di un Cora Max mostra una vasca, uno di loro legge l'attrezzatura di quella vasca. Le pagine dispositivo lo chiamano il Cora Max nella vasca. Gli altri possono comunque aprire le pagine dispositivo, e un'etichetta di stato **Cloud** vuol dire che sei su uno di loro. Mostrano quello che il Cora Max nella vasca ha letto l'ultima volta e quanto tempo fa. Ogni comando passa da Cora Cloud al Cora Max nella vasca, che lo esegue.

Alcune cose funzionano solo sul Cora Max nella vasca.

- **Misura per dosare** e **Rimisura** compaiono solo lì. Una volta misurata una testa, **Dosa ora** funziona da qualsiasi Cora Max.
- Puoi cambiare una programmazione Jecod da un altro Cora Max solo se il Cora Max nella vasca ha letto la pompa nell'ultima ora, e mai per una pompa che comunica solo via Bluetooth. Un solo **Applica** da lì invia al massimo 12 modifiche, quindi invia una modifica più grande in più parti.

## Cosa è stato cambiato, e da cosa {#what-was-changed-and-by-what}

Ogni azione viene registrata insieme a cosa l'ha causata. Di più in [Registro attività su Cora Max](/help/max-activity).
