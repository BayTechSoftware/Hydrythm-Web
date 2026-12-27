---
title: Registro attività su Cora Max
description: Controlla su Cora Max se un comando è davvero arrivato alla tua attrezzatura, chi o cosa l'ha chiesto e perché uno è stato rifiutato.
section: Cora Max
reviewed: 2026-12-22
order: 14
group: Records
twin: mobile-activity
---

Il Registro attività è il registro dei tentativi di cambiare qualcosa sulla tua attrezzatura, come commutazioni delle prese, dosi, impostazioni di pompe e luci, programmazioni, e di cosa ne è stato. È lo stesso registro che mostra il telefono. Guarda qui per prima cosa quando qualcosa che hai chiesto sembra non essere successo.

Aprilo dal **menu della vasca** (tocca il nome della vasca nella barra in alto), oppure vai in **Impostazioni → [la tua vasca] → Registro attività**. Il riquadro **Registro attività** nella schermata delle impostazioni mostra lo stesso registro per tutte le vasche, con un filtro per **Tutto**, **Casa** e ogni vasca.

![Il registro dell'attività su Cora Max](img/max-activity.webp "La legenda in alto spiega ogni esito.")

## Cosa ti dice ogni voce {#what-each-entry-tells-you}

Ogni riga mostra l'attrezzatura e cosa è stato chiesto, per esempio *Risalita: Spenta*, e l'orario. Quando c'è un valore, una testa o una porta, la riga li mostra. Ti dice anche altre due cose.

I comandi Hydor compaiono nel Registro attività, sul telefono e su Cora Max, come righe **Pompa di movimento**: per esempio *Spenta*, *Impostato su Morbido 35-45%*, *Programmazione avviata*, *Programmazione modificata*, *In pausa per l'alimentazione (10 min)*, *Alimentazione terminata*. Ogni riga dice anche cosa li ha richiesti.

Le azioni sulle luci GNC compaiono anche nel Registro attività, sul telefono e su Cora Max: avviare o fermare un temporale (con la sua durata) e avviare o terminare i colori manuali. Ogni riga dice anche cosa le ha richieste, per esempio tu, un'automazione o Cora a voce.
Anche le azioni della plafoniera ATI Straton X compaiono nel Registro attività, sotto **ATI**, sul telefono e sul Cora Max. Ogni riga dice anche cosa le ha richieste.


Per vedere cosa ha fatto una scena o un’automazione, tocca **Casa** (o **Tutto**).

**Vasca, Casa o Tutto.** In alto ci sono tre etichette: il nome della tua vasca, **Casa** e **Tutto**. **Casa** elenca le azioni che non appartengono a nessuna vasca. Una scena o un’automazione che non tocca nessuna vasca, o ne tocca più di una, registra qui la sua riga **Scena** (*Scena eseguita*). **Tutto** mostra insieme la vasca e Casa, dal più recente.

**Cosa l'ha chiesto.** Per esempio **Toccato su un Cora**, **Voce su un Cora**, **App Cora**, **Voce nell’app Cora**, **Regola di automazione**, **Inviato da Cora Cloud** o **Modificato sul dispositivo**.


**Che strada ha fatto.** **LAN** vuol dire che è passato sulla tua rete. **TRAMITE CLOUD** vuol dire che è passato da Cora Cloud. Se hai più di un Cora Max, la voce dice anche quale l'ha eseguito.

## Cambi fatti fuori da Cora {#outside-changes}

Una presa Neptune Apex o una pompa Red Sea ReefRun commutata sul dispositivo o nell'app del produttore compare come **Modificato sul dispositivo**. Una presa Apex conta quando viene messa a mano su On o Off. Quello che il programma Apex fa in Auto non viene registrato.
Lo stesso vale per le prese Meross.

Vengono registrati solo accensioni e spegnimenti, non velocità o modalità. Cora si accorge del cambio alla lettura successiva, quindi l'orario sulla riga può essere in ritardo di qualche minuto. Vengono registrate anche le pompe Jecod. Sono lette meno spesso, ogni 30 minuti se non lo cambi, quindi la loro riga può arrivare con questo ritardo. Non viene registrato nulla per una commutazione fatta mentre Cora non leggeva il dispositivo, per esempio mentre questo Cora Max era spento. Quando Cora non riesce a capire chi l'ha commutato, la riga non la scrive.

## I quattro esiti

La legenda in alto nella schermata li ripete.

| Esito | Significato |
|---|---|
| **Confermato** | L'attrezzatura ha risposto di averlo fatto |
| **Non confermato** | Inviato, ma non è tornata nessuna risposta. Non sappiamo se ha funzionato |
| **Rifiutato** | Non è stato eseguito. Una regola di sicurezza, un blocco o l'attrezzatura stessa l'ha respinto |
| **Nessun cambiamento** | Era già nello stato che hai chiesto |

Sotto una voce **Rifiutato** o **Non confermato**, una riga dice perché, e cosa controllare prima di riprovare. Per esempio: *Nessun dispositivo ha risposto in tempo, quindi POTREBBE essere stato eseguito comunque. Controlla l'apparecchiatura prima di ripetere questo.*

Un rabbocco a tempo di un ReefATO+ compare come **Rabbocco a tempo**. Se Cora Max non è riuscito a confermare che una testa DŌS si sia fermata dopo un dosaggio manuale, la voce lo dice e ti chiede di aprire Apex Fusion e rimettere la testa su Auto.

## Quando qualcosa non è successo

Su un touchscreen, un comando inviato ma mai confermato sembra uguale a uno che ha funzionato. Questa schermata ti mostra la differenza.

1. Trova la voce di quello che hai chiesto.
2. Se è **Rifiutato**, leggi il motivo sotto. Non è stato eseguito niente.
3. Se è **Non confermato**, controlla l'attrezzatura stessa prima di riprovare, così non lo fai due volte.

Se i conti ancora non tornano, vedi [Capire perché qualcosa è cambiato](/help/troubleshooting#establishing-why-something-changed).

## Leggerla insieme al diario

Il Registro attività mostra cosa ha fatto il sistema. Il [diario](/help/max-records#journal) mostra cosa hai fatto tu a mano. Insieme spiegano la maggior parte delle sorprese.
