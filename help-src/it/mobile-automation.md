---
title: Automazioni e scene
description: Fai agire Cora da sola quando cambia una lettura, scatta un avviso, inizia un'alimentazione, arriva un'ora o un dispositivo va offline, e raggruppa le azioni in scene.
section: Cora Mobile
reviewed: 2026-12-23
order: 26
group: Alerts and automation
twin: max-automation
---

Un'automazione è una regola che Cora esegue per te: *quando succede questo, controlla quello, poi fai quest'altro.* Una scena raggruppa più azioni in un'unica cosa che avvii quando vuoi.

Vai in **Impostazioni** e tocca il riquadro **Automazioni**. Le scene hanno una pagina propria: tocca il riquadro **Scene**. Entrambe sono anche sulla dashboard, sotto **Altro per questa vasca → Controllo**.

![La schermata Automazioni in Cora Mobile](img/mobile-automation.webp "Ogni regola ha il suo interruttore.")

**Automazioni** e **Scene** sono due pagine separate, con un pulsante **Nuova automazione** o **Nuova scena**. Ogni regola mostra un riassunto di una riga, un interruttore di attivazione e un menu per **Modifica** o **Elimina**. Una regola che non è ancora stata eseguita lo dice.

:::warning Le regole agiscono sull'attrezzatura vera
Se una regola accende o spegne una pompa, la pompa lo fa anche quando non stai guardando. Crea una regola alla volta e controlla che faccia quello che ti aspetti prima di aggiungere la successiva.
:::

## Com'è fatta una regola {#shape}

Ogni automazione ha tre parti.

- Il trigger la fa partire.
- Le condizioni devono essere anch'esse vere.
- Le azioni sono quello che fa poi, in ordine.

![Un modulo Nuova automazione vuoto in Cora Mobile](img/mobile-rule-builder.webp "Una nuova automazione: trigger, condizioni Se, azioni Allora, Altrimenti-se e Altrimenti, poi l'attesa e la fascia oraria.")

## Cosa può far partire una regola {#triggers}

Aggiungi uno o più trigger in **Quando: qualsiasi trigger**. Uno qualsiasi di questi avvia la regola.

| Trigger | Scatta quando |
|---|---|
| **Quando un parametro cambia** | Un parametro supera un valore che imposti. Scegli la **Direzione**: **In aumento**, **In diminuzione** o **Qualsiasi variazione** |
| **Quando un avviso scatta** | Un avviso è **Generato**, **Risolto**, o entrambi. Scegli quale avviso in **Tipo di avviso**, come mostra l'elenco seguente |
| **A un’ora del giorno** | Un'ora del giorno, nel tuo fuso orario |
| **Quando un dispositivo va offline** | Un dispositivo Cora (il tuo Cora Max, per esempio) va **Offline**, torna **Online**, o in entrambi i casi |
| **Quando una presa si accende o si spegne** | Una presa si commuta, chiunque l'abbia commutata. Scegli la **Presa** (sono elencate le prese di tutte le tue vasche) e **Quando**: **si accende**, **si spegne** o **si accende o si spegne** |
| **Quando inizia un'alimentazione** | Inizia un'alimentazione sulla vasca. Scegli **Alimentazione da**: **Qualsiasi alimentazione**, **Ciclo di alimentazione Neptune Apex**, **Alimentazione pompa Jecod** o **Un'alimentazione avviata da Cora** (da Cora Mobile, da un'automazione o da Cora Assistant). Usalo per spegnere una pompa o uno schiumatoio a ogni alimentazione |

**Quando una presa si accende o si spegne** parte quando Cora vede la presa cambiare, quindi può arrivare un po' dopo la commutazione. Una presa che passa da auto a manuale senza commutarsi non conta. Una regola che commuta la stessa presa che controlla aspetta almeno 2 minuti prima di poter ripartire. Se non c'è nulla da scegliere, dice *Nessuna presa trovata sulle tue vasche.*
Funziona anche con le prese Meross. Le prese Apex sono aperte a tutti.

Con **Quando un avviso scatta**, **Tipo di avviso** offre:

- **Qualsiasi avviso**, **Perdita**, **Soglia** e **Velocità di variazione**
- **Un dispositivo smette di rispondere**: un dispositivo è rimasto in silenzio. Scegli il tipo di dispositivo, per esempio Neptune Apex, Red Sea o AquaWiz. Usa lo stesso avviso di *dispositivo che non invia più dati* di [Avvisi](/help/mobile-alerts#stopped-reporting), quindi l'attesa prima che scatti è la tua impostazione di avviso
- **Qualsiasi problema di un dispositivo**, oppure **Un problema specifico di un dispositivo** e poi quello che vuoi, dall'elenco qui sotto
- **Un avviso su una lettura**, per una singola lettura che scegli
- **Bicchiere schiumatoio pieno** e **Resa dello schiumatoio cambiata** (Controllo schiumatoio). Per **Un dispositivo smette di inviare dati**, vedi anche EcoTech (rete, luce, dosatore), Telecamera, Inkbird, Hydor, GNC e ATI.

I problemi di un dispositivo che puoi scegliere:

- **Guasto del Trident** e **Guasto del Trident NP**
- **Testa DŌS in attesa**, **Dose DŌS saltata**, **Guasto di dosaggio DŌS** e **Cambio d’acqua DŌS: entrata e uscita diverse**
- Un guasto di una pompa di movimento Jecod
- **Guasto della pompa AquaWiz**, **Livello dell'acqua AquaWiz**, **Sonda pH AquaWiz guasta** e **Sonda pH AquaWiz a fine vita**
- **Guasto ReefATO+**, **Guasto ReefMat**, **Guasto ReefDose** e **Guasto ReefRun**
- **Guasto di un dispositivo EcoTech**, **Luce EcoTech troppo calda** e **L'orologio EcoTech è sfasato**
- **Luce GNC troppo calda**
- **ATI Straton troppo caldo** e **Orologio dell'ATI Straton sbagliato**
- **Versa ancora in pausa dopo un pasto**

:::tip Fatti avvisare quando il tuo Cora Max si scollega
Una regola con **Quando un dispositivo va offline** e **Inviami una notifica** ti dice quando il Cora Max che legge la tua attrezzatura perde la corrente o il Wi-Fi. Per l'attrezzatura di un altro marchio, usa **Quando un avviso scatta** e poi **Un dispositivo smette di rispondere**.
:::

## Condizioni {#conditions}

Le condizioni decidono se le azioni vengono eseguite. Tocca **Aggiungi condizione** e scegli un tipo. Per un dispositivo o una presa scegli il dispositivo stesso, tra tutte le tue vasche, raggruppato sotto il nome di ciascuna vasca. Non scegli prima la vasca. Letture, avvisi e ora del giorno chiedono ancora la **Vasca** dove serve.

Se Cora non riesce a leggere i dispositivi di una vasca, dice *Impossibile controllare <vasca>.* e mostra **Riprova**. I dispositivi delle altre vasche restano elencati.

I tipi sono:

- **Confronto parametro**, una lettura sopra, sotto o uguale a un valore
- **Parametro dentro / fuori un intervallo**
- **Avviso attivo**
- **Presa acceso / spento**, per una presa Apex
- **Una presa Meross è accesa o spenta**
- **Il dispositivo è online / offline**: scegli il **Tipo di dispositivo**, **Dispositivo Cora** o **Un altro marchio su una vasca**, poi il dispositivo
- **Il dispositivo è in funzione, rabbocca, è in alimentazione, in pausa o in una modalità**: scegli **Dispositivo e stato**, poi se è in quello stato oppure no. Gli stati sono **In funzione**, **Sta rabboccando**, **Modalità alimentazione attiva** e **In pausa**, ciascuno con il suo contrario. Un dispositivo che non ha segnalato di recente conta come sconosciuto, e la condizione allora non è soddisfatta. Se nessun dispositivo della vasca segnala cosa sta facendo, l'elenco dice *Nessun dispositivo di questa vasca segnala ancora cosa sta facendo.*
- **Ora del giorno**, una fascia come dalle 22:00 alle 06:00
- **Come è andato un passo precedente**, che controlla se un passo precedente è andato **OK** o è stato **Saltato**. Usalo per "prova questo, e se non ha funzionato, fai invece quest'altro"
- **Luce del sensore di presenza**: **Buio** o **Luminoso**. Il sensore aggiorna la luce solo mentre rileva qualcuno, quindi finché non ne ha una la condizione non è soddisfatta
- **Qualcuno al sensore di presenza**: **In questo momento**, il sensore rileva qualcuno o non rileva nessuno
- L'elenco degli stati comprende anche un controller ATI Straton in una modalità a tempo (**In una modalità a tempo**, oppure **In modalità Dim**, **In modalità Photo** e così via)

Con più condizioni, imposta **Corrispondenza** su **Tutte (E)** o **Una qualsiasi (O)**.

## Rami e controlli per singolo passo {#branches}

Un'automazione può fare cose diverse in casi diversi. Il suo primo blocco è **Se**. Tocca **Altrimenti-se** per aggiungere un altro caso, oppure aggiungi un blocco **Altrimenti** per tutto il resto. Cora esegue il primo blocco le cui condizioni sono vere.

Quando un blocco deve essere sempre eseguito, scegli **Sempre**: *Nessuna condizione: le azioni partono ogni volta che scatta l'attivatore.* Aggiungere un **Altrimenti-se** dopo di esso lo riporta a un **Se**.

Puoi anche condizionare una singola azione. Tocca **Solo se…** su quel passo e dagli una condizione sua. Senza condizione, il passo viene sempre eseguito.

## Quando può essere eseguita {#when-it-may-run}

- **Attesa tra le esecuzioni** impedisce a una regola di scattare di nuovo troppo presto. Parte da 10 min.
- **Esegui solo tra** limita la regola a una fascia oraria, per esempio solo di giorno.
- **Testa con i valori in tempo reale** prova la regola sulle letture attuali della vasca, senza fare niente. Ti dice cosa *verrebbe eseguito*, o perché non verrebbe eseguito niente.

## Cosa può fare una regola {#actions}

**Come avvio Cora Assistant da un’automazione?** Aggiungi alla regola o alla scena l’azione **Avvia Cora Assistant**: avvia una sessione vocale sul tuo Cora Max.

Un'azione che richiede un'attrezzatura compare quando una delle tue vasche ce l'ha. Scegli il dispositivo, e Cora prende da lì la vasca. Una scena o un'automazione può usare dispositivi di più vasche. Se c'è una sola cosa da scegliere che non è un dispositivo, come un ciclo di alimentazione o un'attività di manutenzione, Cora chiede la **Vasca** quando ce n'è più di una adatta.

| Azione | Cosa fa |
|---|---|
| **Controlla apparecchiatura Apex** | Accende o spegne una presa |
| **Avvia o termina un ciclo di alimentazione Apex** | **Avvia il ciclo di alimentazione**, oppure **Termina ora il ciclo di alimentazione**. L'Apex gestisce il timer dell'alimentazione e riprende da solo |
| **Avvia un test Trident** | Avvia un test. Ogni esecuzione consuma reagente |
| **Dosa con una testa DŌS** | Esegue una dose misurata su una testa DŌS, mette in pausa o riprende il suo programma, oppure imposta il volume del suo contenitore |
| **Controlla un’apparecchiatura Red Sea** | Comanda un'unità ReefBeat. Vedi l'elenco qui sotto |
| **Controlla una pompa Jecod o di movimento** | Imposta flusso, modalità onda o potenza di una pompa Jecod, oppure **Pausa per l’alimentazione**. Il Cora Max nella vasca rimette la pompa com'era quando l'alimentazione finisce. Una pompa che comunica solo via Bluetooth non si può usare: *Solo Bluetooth: Cora non può raggiungerla dalle automazioni* |
| **Leggi l'AquaWiz ora** | Chiede all'AquaWiz KH Controller una lettura nuova. Al massimo una volta ogni 15 minuti per AquaWiz. Una regola eseguita prima salta la lettura |
| **Avvia Cora Assistant** | Avvia una sessione vocale su ogni Cora Max di questa vasca, o su uno solo. Viene proposta solo su una vasca che ha un Cora Max. Il Cora Max la avvia solo se la richiesta ha meno di 2 minuti |
| **Controlla una presa Meross** | Mette una presa di una ciabatta Meross su **Accesa** o **Spenta**. Non ha una modalità automatica |
| **Controlla una pompa di movimento Hydor** | Imposta modalità e flusso di una pompa Hydor, la spegne, esegue il suo programma salvato o la mette in pausa per l'alimentazione. Vedi [Hydor](/help/mobile-hydor#automations) |
| **Controlla un dispositivo EcoTech, GNC o ATI** | Imposta intensità o scena di una Radion, oppure **Luce lunare accesa o spenta**. Dosa da un Versa, segna il suo **contenitore riempito** (porta la quantità rimasta al contenitore pieno e non dosa nulla, quindi usalo il giorno in cui lo riempi), oppure **imposta la capacità del contenitore**. Riporta uno qualsiasi di questi alla sua programmazione. Per una luce GNC: **Avvia un temporale** (da 1 a 60 minuti) o **Ferma il temporale**. Per una plafoniera ATI Straton X, scegli la plafoniera nel passo: passa a una programmazione integrata o salvata, avvia **Attenua**, **Foto** o **Pesci** da 1 a 60 minuti o terminalo, imposta la luminosità come % della programmazione, oppure **Imposta l'orologio**. Vedi [Plafoniere ATI Straton X](/help/mobile-straton#automations-voice-activity) |
| **Inviami una notifica** | Ti invia una notifica push con il tuo **Titolo** e **Messaggio** |
| **Attendi prima del passo successivo** | Fa una pausa prima di continuare |
| **Avvia una scena** | Avvia una scena dall'interno di questa regola |
| **Attiva o disattiva un’automazione o una scena** | Attiva o disattiva un'altra regola o scena |
| **Crea un’attività di manutenzione** | Mette un lavoro nell'elenco della [manutenzione](/help/mobile-maintenance) della vasca, per esempio cambiare il materiale dello scrubber di CO2 quando il pH scende sotto un valore |

**Cosa può fare un passo Red Sea.** Viene elencato solo ciò che hanno i dispositivi della tua vasca:

- **ReefDose:** **dosa adesso**, **imposta dose giornaliera**, **programmazione attiva/disattivata**, **imposta volume bottiglia**, **ripristina la testina** (una regola lo fa al massimo una volta ogni 30 minuti).
- **ReefRun:** **pompa accesa/spenta**, **imposta velocità pompa** (dal 5 al 100 %), **controllo sensore**, **Over-Skim e bicchiere pieno**, **ripristina la pompa dopo un guasto**, e **annulla l’arresto di emergenza** (riavvia la pompa, e una regola lo fa al massimo una volta ogni 30 minuti).
- **ReefMat:** **avanza il rotolo**, **avanzamento automatico**, **riprendi dopo un inceppamento**, **sensore pulito**, **avanzamento programmato**. Una regola riprende il ReefMat al massimo una volta ogni 30 minuti.
- **ReefATO+:** **ATO: avvia un riempimento manuale**, **interrompi il riempimento**, **riempimento automatico**, **imposta volume del serbatoio**, **elimina guasto / riprendi**, e **rabbocco per un tempo scelto** (da 1 a 60 secondi, e Cora Max ferma la pompa quando il tempo scade).




:::warning Una dose non si può annullare, ed è limitata
Non puoi togliere una dose dalla vasca. Una regola può dosare solo da una testa che è stata misurata con **Misura per dosare** su un Cora Max. La dose viene eseguita da un Cora Max nella vasca. Ogni testa ha il proprio limite giornaliero per regole, scene e Cora Assistant: il **Limite giornaliero per automazioni e Assistant** su una testa Neptune DŌS (10 mL al giorno se non lo cambi nelle impostazioni della testa) e la **Dose giornaliera massima** su una testa ReefDose. Il builder mostra il limite mentre aggiungi il passo, e un passo che lo supererebbe viene rifiutato quando viene eseguito. Nessuno è lì a confermarlo.
:::

:::note Cosa fa Crea un'attività di manutenzione
Scegli la vasca, poi **Attività esistente** (un'attività esistente diventa subito in scadenza) o **Nuova attività** (dagli un **Nome attività**). Una nuova attività è una tantum, in scadenza subito, e la regola non la ricrea finché è ancora aperta. Ricevi una sola notifica, e l'attività una tantum esce dall'elenco quando la completi.
:::

:::note L'attesa è breve
**Attendi prima del passo successivo** fa una pausa fino a 60 secondi, e un ramo può aspettare 60 secondi in totale. Dopo la pausa, il passo successivo vede letture fresche. Per una pausa più lunga, come una pompa di risalita spenta per 30 minuti durante un cambio d'acqua, usa una scena con **Esegui per** (sotto).
:::


## Scene {#scenes}

Una scena è un gruppo di azioni con un nome, come "Cambio d'acqua", "Modalità foto" o "Notte". Apri la pagina **Scene** e tocca **Nuova scena**. Una scena non ha trigger. La avvii con **Esegui ora** nell'elenco, dall'interno di una regola con **Avvia una scena**, oppure secondo un orario tramite una regola con **A un’ora del giorno**.

**Esegui per** imposta quanto dura una scena: un numero di minuti o di ore, oppure **Finché non lo cambio**. Allo scadere del tempo, Cora rimette le prese della scena com'erano. L'altra attrezzatura resta come l'ha lasciata la scena. Mentre una scena a tempo è in corso, l'elenco mostra un conto alla rovescia e un pulsante **Ferma** che la termina prima.

Se una scena accende o spegne una presa importante, come un riscaldatore, un refrigeratore, una pompa di risalita o il rabbocco, Cora chiede conferma prima di eseguirla ed elenca quei passi. Puoi disattivarlo con **Chiedi prima di eseguire** sulla scena.

Una scena può richiamarne un'altra, fino a 3 livelli. Cora non esegue una scena che richiama se stessa, perché potrebbe andare in loop e continuare ad agire sulla vasca.

Dopo che una scena è stata eseguita, vedi cosa è successo passo per passo, compreso quello che non è riuscito o non è stato eseguito.

### Mettere tutto in pausa per l'alimentazione {#pause-for-feeding}

**Come metto tutto in pausa mentre do da mangiare?** Crea due scene e collegale ad Alimenta.

1. Crea una scena per l'inizio del pasto. Imposta **Durata** su qualche minuto in più di quanto ti serve di solito.
2. Aggiungi i passi: metti le pompe in modalità alimentazione, imposta su **Spento** lo schiumatoio e le altre prese che non vuoi in funzione, e avvia un ciclo di alimentazione Apex se hai un Apex.
3. In **Mostra nel menu Alimenta**, scegli **Inizio pasto**.
4. Crea una seconda scena che riaccende tutto, e per quella scegli **Fine pasto**.
5. Tocca **Alimenta** sulla dashboard, poi la scena di inizio. Quando hai finito, tocca la scena di fine.

Una scena può avviare e terminare una pausa ReefRun (pompa spenta e accesa) e un ciclo di alimentazione Apex. Può fare lo stesso con EcoTech e Hydor. Un'alimentazione Jecod termina da sola dopo il tempo impostato.

:::warning Riaccendi la pompa di risalita e il riscaldatore
Se **Inizio pasto** spegne la pompa di risalita o il riscaldatore, **Fine pasto** deve riaccenderli. Per una presa Apex, rimettila su **Auto**. Imposta anche **Durata** nella scena **Inizio pasto**: quando scade, Cora ripristina da sola le prese. Il resto dell'attrezzatura resta come l'ha lasciato la scena, quindi **Fine pasto** deve comunque riavviarlo.
:::

## Scene e automazioni create su Cora Max {#scenes-on-cora-max}

Puoi creare e modificare scene e automazioni anche su un Cora Max. Su Cora Max, **Impostazioni → Scene** è l'elenco delle scene e **Impostazioni → Automazioni** è l'elenco delle automazioni, ciascuna con un interruttore, un editor e una **Cronologia esecuzioni**. Sono le stesse scene e automazioni del telefono, condivise in tutto l'account. Un Cora Max più vecchio può comunque eseguire una scena creata sul telefono. La modifica sul dispositivo però è più recente, quindi un Cora Max più vecchio potrebbe mostrare una scena senza permetterti di cambiarla. Modificala invece dal telefono. Di più in [Scene su Cora Max](/help/max-automation) e [Automazioni su Cora Max](/help/max-rules).

## Disattivare una regola {#turning-a-rule-off}

Ogni regola ha un interruttore di attivazione. Disattivare una regola ne conserva le impostazioni, il che è comodo quando la vuoi di nuovo la prossima stagione.

## Vedere cosa ha fatto una regola {#seeing-what-a-rule-did}

Ogni azione eseguita da una regola viene registrata con **Regola di automazione** come origine. La trovi nel [Registro attività](/help/mobile-activity). Su Cora Max, la **Cronologia esecuzioni** di ogni automazione elenca le sue esecuzioni e quanti passaggi sono riusciti, non riusciti o saltati. Vedi [Automazioni su Cora Max](/help/max-rules#run-history).

Un passaggio che fallisce o che dovrebbe aspettare non resta in sospeso. Scade subito, l'esecuzione viene registrata come non riuscita e ricevi una notifica che indica l'automazione, il passaggio e il motivo. Un passaggio fallisce, per esempio, se il suo dispositivo è offline, se nessun Cora Max può eseguirlo, se il dispositivo lo rifiuta o non risponde, oppure se un riscaldatore o un refrigeratore è stato commutato un attimo fa. Per un passaggio su una vasca rimossa non ricevi notifiche.
