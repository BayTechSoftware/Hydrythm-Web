---
title: Automazioni su Cora Max
description: Crea, attiva, modifica ed elimina automazioni su Cora Max in Impostazioni, Automazioni: attivatori, condizioni, rami Se e Sempre, passaggi, orari e Cronologia esecuzioni.
section: Cora Max
reviewed: 2026-12-22
order: 12
group: Alerts and automation
twin: mobile-automation
---

Un'**automazione** è una regola che Cora esegue per te: *quando succede questo, controlla quello, poi fai quest'altro.* Puoi creare e modificare le automazioni su Cora Max oltre che sul telefono. Sono le stesse automazioni, condivise in tutto il tuo account: una che crei su Cora Max compare in Cora Mobile, e quella che crei in Cora Mobile compare su Cora Max.

Le automazioni non sono la stessa cosa delle scene. Una scena è un insieme salvato di azioni che avvii quando vuoi o a un orario, e non ha attivatori. Un'automazione ha attivatori e può avviare una scena come uno dei suoi passaggi. Le scene sono in [Scene su Cora Max](/help/max-automation). La pagina del telefono le tratta entrambe: [Automazioni e scene](/help/mobile-automation).

:::warning Le regole agiscono sull'attrezzatura vera
Se un'automazione accende o spegne una pompa, la pompa lo fa anche quando nessuno guarda lo schermo. Crea un'automazione alla volta e controlla cosa ha fatto nella **Cronologia esecuzioni** prima di aggiungere la successiva.
:::

## Dove trovarle {#where-to-find-them}

Apri **Impostazioni** e tocca il riquadro **Automazioni**. Il riquadro **Scene**, accanto, è l'elenco separato delle scene.

L'elenco mostra tutte le automazioni di tutte le vasche del tuo account. Se hai più di una vasca, c'è un'etichetta filtro per ognuna, più **Tutte le vasche**.

Ogni riga mostra:

- il nome dell'automazione
- un riassunto di una riga del suo primo attivatore, con **+2 altri** (per esempio) quando ne ha altri
- **Ultima esecuzione** con l'ora, oppure **Non ancora eseguita**
- un interruttore che la accende o la spegne senza aprirla

Tocca una riga per modificarla. Se non c'è ancora nulla, l'elenco dice *Ancora nessuna automazione. Un'automazione esegue i suoi passaggi da sola quando scatta uno dei suoi attivatori.*

Tocca **Nuova automazione** per crearne una. Se hai più di una vasca e non è scelto nessun filtro, Cora Max chiede prima **Per quale vasca sono i passaggi?** Un passaggio su un dispositivo segue comunque la vasca di quel dispositivo, quindi puoi usare i dispositivi di tutte le vasche su questo Cora Max.

## Creare un'automazione {#building}

L'editor si intitola **Nuova automazione**, oppure **Modifica automazione** per una esistente. Dall'alto verso il basso ha:

1. **Nome.** Tocca il campo del nome (**Dai un nome a questa automazione**) e scrivi un nome. È obbligatorio.
2. **Attiva.** Un interruttore. Spegnilo per tenere l'automazione senza eseguirla.
3. **Quando.** Uno o più attivatori. *Uno qualsiasi di questi avvia l'automazione.* Tocca **Aggiungi attivatore**.
4. **Se.** Il primo blocco di condizioni e passaggi. Tocca **Aggiungi altrimenti se** per aggiungere un altro blocco sotto.
5. **Attesa tra le esecuzioni** e **Orario attivo**.

Tocca **Salva** in basso. Cora Max dice **Automazione salvata.** e torna all'elenco. **Annulla** esce senza salvare. Se manca qualcosa, Cora Max te lo dice: *Dai un nome all'automazione.*, *Aggiungi almeno un attivatore.* oppure *Aggiungi almeno un passaggio.*

## Cosa può far partire un'automazione {#triggers}

Tocca **Aggiungi attivatore**. Scegli un **Tipo**, compila i suoi campi e tocca **Aggiungi**. Puoi aggiungere più attivatori. Se hai più di una vasca, un attivatore che legge una vasca chiede anche la **Vasca**.

| Attivatore | Scatta quando |
|---|---|
| **Quando cambia una misura** | Una **Misura** supera un valore che imposti. Scegli la **Direzione**: **In aumento**, **In calo** o **Qualsiasi variazione** |
| **Quando scatta un avviso** | Un avviso è **Generato**, **Risolto**, o entrambi, in **Quando è**. Scegli quale avviso in **Avviso**, come mostra la tabella seguente |
| **A un orario** | Un **Orario** del giorno, nei **Giorni** che scegli (nessuno scelto vuol dire ogni giorno). Segue il tuo fuso orario |
| **Quando un dispositivo Cora va offline o online** | Un dispositivo Cora (scegli in **Dispositivo**) va **Offline**, torna **Online**, o in entrambi i casi, in **Quando va** |
| **Quando una presa si accende o si spegne** | Una presa si commuta, chiunque l'abbia commutata. Scegli la **Presa** (tra tutte le vasche su questo Cora Max) e il **Cambiamento**: **Si accende**, **Si spegne** o **Si accende o si spegne** |
| **Quando inizia un'alimentazione** | Inizia un'alimentazione sulla vasca. Scegli **Alimentazione da**: **Qualsiasi alimentazione**, **Ciclo di alimentazione Neptune Apex**, **Alimentazione pompa Jecod** o **Un'alimentazione avviata da Cora** (da Cora Mobile, da un'automazione o da Cora Assistant). Usalo per spegnere una pompa o uno schiumatoio a ogni alimentazione |

**Quando una presa si accende o si spegne** parte quando Cora vede la presa cambiare, quindi può arrivare un po' dopo la commutazione. Una presa che passa da auto a manuale senza commutarsi non conta. Un'automazione che commuta la stessa presa che controlla aspetta almeno 2 minuti prima di poter ripartire. Se non c'è nulla da scegliere, dice *Ancora nessuna presa da controllare.*
Funziona anche con le prese Meross. Le prese Apex sono aperte a tutti.

:::tip Fatti avvisare quando un dispositivo Cora si scollega
Un'automazione con **Quando un dispositivo Cora va offline o online** e il passaggio **Inviami una notifica** ti dice quando il Cora Max che legge la tua attrezzatura perde la corrente o il Wi-Fi. Per l'attrezzatura di un altro marchio (Neptune Apex, Red Sea e così via), scegli **Quando scatta un avviso** e poi **Un dispositivo smette di inviare dati**.
:::

### Quale avviso {#which-alert}

Con **Quando scatta un avviso**, l'elenco **Avviso** offre:

| Scelta | Cosa copre |
|---|---|
| **Qualsiasi avviso** | Ogni avviso della vasca |
| **Perdita** | Un avviso di perdita |
| **Soglia** | Una misura fuori dal suo intervallo ideale |
| **Velocità di variazione** | Una misura che cambia più in fretta di quanto permetti |
| **Un dispositivo smette di inviare dati** | Un dispositivo è rimasto in silenzio. Scegli il tipo di dispositivo, per esempio Neptune Apex, Red Sea o AquaWiz. Cora usa lo stesso avviso di *dispositivo che non invia più dati* di [Avvisi](/help/mobile-alerts#stopped-reporting), quindi l'attesa prima che scatti è la tua impostazione di avviso |
| **Qualsiasi problema di un dispositivo** | Uno qualsiasi dei problemi dell'elenco seguente |
| **Un problema specifico di un dispositivo** | Un problema che scegli dall'elenco seguente |
| **Un avviso su una lettura** | Un avviso su una singola lettura che scegli |

Il Controllo schiumatoio aggiunge due scelte: **Bicchiere dello schiumatoio pieno** e **Resa dello schiumatoio cambiata**. Per **Un dispositivo smette di inviare dati**, vedi anche EcoTech (rete, luce, dosatore), Telecamera, Inkbird, Hydor, GNC e ATI.

I problemi di un dispositivo che puoi scegliere:

- **Guasto del Trident** e **Guasto del Trident NP**
- **Testa DŌS in attesa**, **Dose DŌS saltata**, **Guasto di dosaggio DŌS** e **Cambio d'acqua DŌS: entrata e uscita diverse**
- Un guasto di una pompa di movimento Jecod
- **Guasto della pompa AquaWiz**, **Livello dell'acqua AquaWiz**, **Sonda pH AquaWiz guasta** e **Sonda pH AquaWiz a fine vita**
- **Guasto ReefATO+**, **Guasto ReefMat**, **Guasto ReefDose** e **Guasto ReefRun**
- **Guasto di un dispositivo EcoTech**, **Luce EcoTech troppo calda** e **L'orologio EcoTech è sfasato**
- **Luce GNC troppo calda**
- **ATI Straton troppo caldo** e **Orologio dell'ATI Straton sbagliato**
- **Versa ancora in pausa dopo un pasto**

## Condizioni {#conditions}

Le condizioni decidono se i passaggi di un blocco vengono eseguiti. In **Se** (o **Altrimenti se**), tocca **Aggiungi condizione**, scegli un **Tipo** e compilalo. Per un dispositivo o una presa scegli il dispositivo stesso, tra tutte le vasche su questo Cora Max, elencato sotto il nome di ciascuna vasca. Se una vasca non si può leggere, Cora Max dice *Impossibile controllare <vasca>.* e mostra **Riprova**.

| Condizione | Controlla |
|---|---|
| **Misura sopra o sotto un valore** | Una **Misura**, con **Confronto** e un **Valore** |
| **Misura dentro o fuori un intervallo** | Una **Misura** rispetto a un **Min** e un **Max**. Attiva **Dentro l'intervallo** per "tra", disattivalo per "fuori". Il minimo deve essere inferiore al massimo |
| **Avviso attivo o risolto** | Se un **Avviso** è attivo in questo momento (**È attivo**) oppure no |
| **Presa Apex accesa o spenta** | Una **Presa** Apex, **È acceso** o spento |
| **Una presa Meross è accesa o spenta** | Quella presa, accesa o spenta |
| **Dispositivo Cora online o offline** | Un **Dispositivo**, **È online** o offline |
| **Il dispositivo è in funzione, rabbocca, è in alimentazione, in pausa o in una modalità** | Scegli **Dispositivo e stato**, poi se è in quello stato oppure no. Gli stati sono **In funzione**, **Sta rabboccando**, **Modalità alimentazione attiva** e **In pausa**, ciascuno con il suo contrario. Un dispositivo che non ha segnalato di recente conta come sconosciuto, e la condizione allora non è soddisfatta. Se nessun dispositivo della vasca segnala cosa sta facendo, l'elenco dice *Nessun dispositivo di questa vasca segnala ancora cosa sta facendo.* |
| **Ora del giorno** | Una fascia, **Dalle** e **Alle**. I due orari devono essere diversi |

Quando un blocco ha più di una condizione, scegli come si combinano: **Tutte queste** o **Almeno una**.

Una condizione di stato del dispositivo copre anche un controller ATI Straton in una modalità a tempo (**In una modalità a tempo**, oppure **In modalità Dim**, **In modalità Photo** e così via).

## Se, Altrimenti se e Sempre {#branches}

Un'automazione può fare cose diverse in casi diversi. Il suo primo blocco è **Se**. Tocca **Aggiungi altrimenti se** per aggiungere un altro blocco sotto. Cora esegue il primo blocco le cui condizioni sono vere, e nessun altro.

- **Aggiungi altrimenti se** è disattivato finché **Se** non ha una condizione: *Aggiungi una condizione a Se prima di aggiungere un altro ramo.*
- L'ultimo blocco può essere senza condizioni. Si chiama **Altrimenti**, e viene eseguito quando nessun blocco sopra corrisponde. Solo l'ultimo blocco può essere senza condizioni: *Solo l'ultimo ramo può essere senza condizioni. Aggiungi una condizione o rimuovi i rami successivi.*
- Tocca il cestino su un blocco per rimuoverlo (**Rimuovi questo ramo**). Il blocco **Se** non si può rimuovere.
- Ogni blocco che ha condizioni ha bisogno di almeno un passaggio: *Ogni ramo con condizioni ha bisogno di un passaggio. Aggiungine uno o rimuovi il ramo.*

### Sempre {#anytime}

Quando un'automazione ha un solo blocco, **Se** mostra un'etichetta **Sempre**. Sceglila e il blocco non ha condizioni: *I passaggi partono ogni volta che scatta l'attivatore.* Se il blocco aveva già condizioni, Cora Max chiede prima **Rimuovere le condizioni di questo ramo?**, e il pulsante **Rimuovi condizioni** conferma. Tocca **Aggiungi condizione** per tornare a un normale **Se**.

## Passaggi {#steps}

In **Allora**, tocca **Aggiungi passo** per scegliere cosa fa l'automazione. Un passaggio fa una cosa sola, e vengono eseguiti in ordine. I passaggi sono gli stessi di una scena, e vengono proposti solo i tipi di attrezzatura che hanno le tue vasche su questo Cora Max. Sono tutti elencati in [Scene su Cora Max](/help/max-automation#building-a-scene).

Su ogni passaggio:

- Le frecce lo spostano su o giù, e la croce lo rimuove.
- L'icona del filtro è **Solo se**. Toccala per dare a quel passaggio una condizione sua. Il passaggio mostra allora **Solo se** e la condizione. Senza condizione, dice **Si avvia sempre**. In **Solo se** di un passaggio puoi anche controllare come è andato un passaggio precedente (**Esito di un passaggio precedente**, con **Riuscito**, **Non riuscito** o **Saltato**): "prova questo, e se non ha funzionato, fai invece quest'altro".

Un passaggio creato sul telefono che Cora Max non può modificare dice **Non modificabile qui**. Viene eseguito comunque. Modificalo dal telefono.

:::warning Una dose non si può annullare, ed è limitata
Non puoi togliere una dose dalla vasca. Ogni testa di dosaggio ha un limite giornaliero proprio per automazioni, scene e Cora Assistant: **Limite giornaliero per automazioni e Assistant** su una testa Neptune DŌS (10 mL al giorno se non lo cambi nelle impostazioni della testa) e **Dose giornaliera massima** su una testa ReefDose. Un passaggio che supererebbe il limite della sua testa viene rifiutato quando viene eseguito. Nessuno è lì a confermarlo, quindi controlla il limite prima di creare un'automazione che dosa.
:::

## Quando può essere eseguita {#when-it-may-run}

- **Attesa tra le esecuzioni** impedisce a un'automazione di scattare di nuovo troppo presto. Toccala e inserisci i minuti tra le esecuzioni, da 0 a 1440. Parte da 10 minuti.
- **Orario attivo** la limita a una fascia, per esempio solo di giorno. Toccalo, poi scegli l'inizio e la fine (**Dalle** e **Alle**). Devono essere diversi. Il valore predefinito è **Tutto il giorno**. La croce accanto lo riporta a **Tutto il giorno**.

Un attivatore che scatta durante l'attesa, o fuori dall'orario attivo, non esegue i passaggi. La Cronologia esecuzioni lo registra come *Non eseguita: Cora l'ha trattenuta*.

## Cronologia esecuzioni {#run-history}

Apri un'automazione e tocca l'icona dell'orologio nella barra in alto (**Cronologia esecuzioni**) per vedere cosa ha fatto. Ogni esecuzione mostra:

- l'ora in cui è partita
- il risultato: **3 riusciti, 0 non riusciti, 1 saltati**, oppure **In esecuzione** finché è ancora in corso
- **Ramo 2** e così via, quando l'automazione ha più di un blocco, per dirti quale blocco è stato eseguito
- per un passaggio saltato, quale passaggio e perché (per esempio *la sua condizione non era soddisfatta*)

Un'esecuzione trattenuta mostra **Non eseguita: Cora l'ha trattenuta**. Se non ci sono ancora esecuzioni, dice **Ancora nessuna esecuzione.** Se non si carica, vedi **Impossibile caricare la cronologia.** e **Riprova**.

Un passaggio che fallisce o che dovrebbe aspettare non resta in sospeso. Scade subito, l'esecuzione viene registrata come non riuscita e ricevi una notifica che indica l'automazione, il passaggio e il motivo. Un passaggio fallisce, per esempio, se il suo dispositivo è offline, se nessun Cora Max può eseguirlo, se il dispositivo lo rifiuta o non risponde, oppure se un riscaldatore o un refrigeratore è stato commutato un attimo fa. Ogni azione eseguita da un'automazione viene registrata nel [Registro attività](/help/max-activity) con **Regola di automazione** come origine.

## Spegnere o eliminare un'automazione {#turning-off-or-deleting}

Per metterne in pausa una, spegni il suo interruttore nell'elenco, oppure **Attiva** nell'editor. Le sue impostazioni vengono conservate. Per toglierla, aprila e tocca il cestino (**Elimina automazione**). Cora Max chiede **Eliminare questa automazione?** e dice *Non verrà più eseguita da nessuna parte. L'operazione non si può annullare.*

## Automazioni, scene e blocco bambini {#scenes-and-child-lock}

- Un'automazione può avviare una scena con il passaggio **Avvia una scena**, e accendere o spegnere un'altra automazione o scena con **Attiva o disattiva un'automazione o una scena**. Anche una scena può contenere questi due passaggi. Cora non esegue una scena che richiama se stessa.
- Mentre il [Blocco bambini](/help/max-settings#child-lock) tiene bloccato lo schermo, ogni tocco viene ignorato, quindi non puoi aprire, modificare o accendere un'automazione da lì, come per ogni altro comando. Sblocca prima. Le automazioni continuano a funzionare mentre lo schermo è bloccato.
