---
title: Leggere la dashboard
description: Come leggere la dashboard di Cora, dalle azioni rapide e dalle schede di oggi all'età delle letture, ai colori e a tutto il resto della vasca.
section: Cora Mobile
reviewed: 2026-12-22
order: 6
group: Your dashboard
---

La dashboard mostra una vasca. In alto ci sono il nome della vasca e quattro pulsanti, poi le tue sezioni: le schede di oggi, i tuoi **widget** e tutto il resto della vasca. Ogni widget è un riquadro. Decidi tu cosa metterci, come spiegato in [Modificare la dashboard](/help/mobile-dashboard-editing).

![Una dashboard di Cora Mobile](img/mobile-dashboard.webp "L'intestazione della vasca e la scheda di Reef Buddy, poi indicatori, valori, grafici e riquadri dei dispositivi.")

## L'intestazione della vasca {#the-tank-header}

Il nome della vasca è in alto. Toccalo per aprire il menu della vasca:

- Le tue vasche, sotto **Cambia vasca**.
- **Rinomina**, per cambiare il nome della vasca.
- **Modifica vasca**, che apre [il profilo della vasca](/help/mobile-tank-profile).

Se hai più di una vasca, puoi anche scorrere di lato per passare dall'una all'altra. Vedi [Gestire le tue vasche](/help/mobile-tanks).

Sotto il nome ci sono quattro pulsanti:

- **Registra test**, per inserire a mano le letture dei test.
- **Alimenta** apre il menu Alimenta, su ogni vasca. Mostra le tue scene collegate come **Inizio pasto** e **Fine pasto**, poi, su una vasca con un Neptune Apex, i cicli di alimentazione da **A** a **D** del tuo Apex, poi **Registro alimentazione**. Dove non è collegata nessuna scena, **Crea scena** ne crea una. **Modifica** apre una scena collegata, e una scena a tempo in corso mostra il tempo rimanente e **Ferma**. Per i cicli Apex, è il tuo Apex a decidere cosa si mette in pausa e quando riparte, come l'hai impostato lì. Mentre un ciclo è in corso, il pulsante mostra quale, per esempio **Alimentazione A**. Toccalo e scegli **Annulla alimentazione** per terminarlo prima. Lontano da casa, un Cora Max nella vasca invia il comando Apex per te. **Registro alimentazione** registra un pasto diverso dalla tua routine. Vedi [Il diario](/help/mobile-journal) e [Mettere tutto in pausa per l'alimentazione](/help/mobile-automation#pause-for-feeding).
- **Manutenzione**, per le attività della vasca.
- **Chiedi a Cora**, che apre l'[Assistente](/help/mobile-assistant).

Mentre è in funzione una modalità pasto, una scena o un dosaggio, sopra i pulsanti compare una fascia con il suo nome e un pulsante **Ferma**. Tocca la fascia per vedere **In corso**, con una riga per ogni cosa in funzione e il suo timer. **Ferma** c'è dove Cora può fermare quel tipo di cosa. Dopo la riga dice **Fermato**, oppure **Non confermato** se il dispositivo non lo ha confermato. Un pasto avviato fuori da Cora non mostra la fascia.

## Oggi {#today}

**Oggi** contiene fino a tre schede. Il titolo compare solo quando c'è una scheda.

- **Avvisi.** Dice quanti avvisi sono attivi e li nomina. Toccala per aprire **Soglie di avviso**. Se non c'è niente di attivo, una riga dice **Nessun avviso**.
- **Da fare oggi.** L'attività di manutenzione più vecchia in scadenza o in ritardo, con il numero delle altre. Tocca **Fatto** per completarla. Puoi annullare subito.
- **Reef Buddy.** Il briefing di oggi, descritto qui sotto.

Tocca **×** per mettere via una scheda. Le schede degli avvisi e di **Da fare oggi** tornano dopo mezzanotte, o prima se compare un nuovo avviso o una nuova attività. Mettere via una scheda non chiude l'avviso e non completa l'attività. Puoi nascondere tutta la sezione **Oggi** in **Modifica dashboard**.

## La scheda di Reef Buddy {#the-reef-buddy-card}

Questa riga in **Oggi** mostra il titolo dell'ultimo briefing. Dice anche se ci sono letture da controllare, e mostra la data quando il briefing non è di oggi. Toccala per aprire il briefing completo, oppure chiudila per quel giorno con **×**. Puoi comunque aprirlo da **Reef Buddy** sotto **Altro per questa vasca**. Di più in [Reef Buddy](/help/mobile-reef-buddy).

## Come si legge un widget di parametro {#how-to-read-a-parameter-widget}

Un widget per un **parametro misurato** mostra la lettura sotto il nome del parametro. I riquadri di dispositivi e comandi, come una presa, un'unità di dosaggio o una pompa, mostrano invece il loro stato.

L'età, come `1h` o `2d`, compare quando una lettura ha più di 15 minuti. Indica quanto tempo fa la fonte ha confermato quel valore l'ultima volta, non quando si è aggiornato lo schermo. Per una sonda è quando il suo dispositivo si è fatto sentire l'ultima volta, quindi una lettura stabile da una sonda funzionante resta fresca anche quando il numero non cambia. Per un test o un risultato ICP è quando hai fatto il test. Un'età che continua a crescere su una sonda vuol dire che il suo dispositivo ha smesso di inviare dati.

Sui riquadri **Indicatore**, **Grafico** e **Stato** un piccolo segno della fonte sta accanto all'età. Tocca un widget di parametro per vedere da dove arriva il numero: una sonda, un controller, un risultato di laboratorio, oppure tu con un test.

Sotto il titolo **Parametri**, una riga dice quando si sono aggiornate le letture l'ultima volta. Se finisce con **tramite Cora + Cora Cloud**, toccala per vedere come sono arrivate al tuo telefono.

:::note Perché l'età conta
Una lettura di alcalinità perfetta di quattro giorni fa non è la tua alcalinità di oggi. Controlla l'età prima di agire in base a un numero.
:::

## Colori {#colours}

Un riquadro con la lettura nell'intervallo non ha nessun segnale di attenzione. Quando qualcosa va guardato, tutto il riquadro cambia colore, mostra un piccolo segnale di avviso e, se c'è spazio, dice perché.

| Cosa vedi | Significato |
|---|---|
| Un riquadro normale | Dentro l'intervallo di questo parametro, oppure nessun intervallo per valutarlo |
| Riquadro ambra: **Vicino al limite** | **Ancora dentro l'intervallo**, nell'ultimo decimo |
| Riquadro ambra: **Sopra il target** o **Sotto il target** | Appena oltre un intervallo **fornito da Cora** |
| Riquadro rosso: **Sopra il target**, **Sotto il target** o **Fuori range** | Oltre il tuo intervallo, o ben oltre quello di Cora, e vale la pena intervenire |

Le parole esatte dipendono dal riquadro. Anche il segno su un indicatore è verde mentre la lettura è nell'intervallo.

:::note Ambra di solito vuol dire "a posto per ora, ma in deriva"
Ci sono due precisazioni.

**Un intervallo impostato da te è un confine netto.** Se lo superi, il riquadro passa subito al rosso. Un intervallo **fornito da Cora** è più morbido. Superarlo mostra ambra per il primo 10% oltre il limite, poi rosso.

**Un limite su un solo lato**, come un tetto per un contaminante o un minimo per un nutriente, viene valutato solo da quel lato.
:::

Per cambiare un intervallo, tieni premuto il widget. Di più in [Avvisi e soglie](/help/mobile-alerts).

## Schede che vanno e vengono {#cards-that-come-and-go}

Alcune schede compaiono solo quando c'è qualcosa da dire. La maggior parte sta sotto i quattro pulsanti, sopra le tue sezioni.

| Scheda | Quando compare | Cosa toccare |
|---|---|---|
| **Nuova versione** | Nell'App Store o su Google Play c'è una versione più recente di Cora. La riga sta sotto il logo, per ogni vasca | **Aggiorna**. Su iPhone si apre l'App Store. Su Android l'aggiornamento si scarica in background, poi tocca **Riavvia**. La **X** nasconde la riga per una settimana |
| **Registra il tuo primo test dell’acqua** | Nessuna lettura e nessuna attrezzatura collegata | La scheda. Vedi [Configurare Cora Mobile](/help/mobile-setup#the-first-test-card) |
| **Stai avviando una nuova vasca?** | Su una vasca senza nessuna lettura. Dopo che hai iniziato, diventa **Continua la maturazione** | La scheda, per avviare la maturazione guidata. Vedi [Percorsi guidati](/help/mobile-journeys) |
| **Un risultato di laboratorio da {lab} ti sta aspettando.** | Un laboratorio ha inviato un risultato e Cora deve sapere per quale vasca è | **Scegli vasca**. Vedi [ICP e report di salute](/help/mobile-icp-health) |
| Suggerimento del profilo (**Sblocca approfondimenti più intelligenti**) | Il profilo della vasca è completo per meno dell'80% | La scheda, per continuare con il profilo |
| **Prova Cora Advanced: 9 giorni rimanenti** | Gli ultimi giorni della tua prova | La scheda, oppure **Mantieni Advanced**. Vedi [Piani e abbonamenti](/help/mobile-plans) |
| **Come nutri di solito?** | Non hai impostato una routine di alimentazione | **Imposta la routine** |
| *I valori Red Sea non si aggiornano più.* | Nessun dispositivo sta leggendo i dispositivi Red Sea di questa vasca | Vedi [Avvisi e soglie](/help/mobile-alerts) |
| *Nessuna lettura ancora* (sotto **Parametri**) | La vasca non ha ancora letture | **Configura vasca** |
| *Impossibile raggiungere le tue letture: vengono mostrati i dati in cache.* (sotto **Parametri**) | Cora non riesce a caricare le ultime letture, spesso per mancanza di connessione | **Riprova** |

Una vasca con una telecamera ha anche una sezione **Telecamere**. Tocca **Guarda dal vivo** per vedere l'immagine.

## Altro per questa vasca {#below-the-widgets}

![Il fondo della dashboard in Cora Mobile](img/mobile-dashboard-foot.webp)

Questa sezione porta al resto delle schermate della vasca, in quattro gruppi:

- **Controllo**: **Scene**, **Automazioni** e **Registro attività**.
- **Cura**: **Manutenzione**, **Registro alimentazione** e **Popolazione**.
- **Registri**: **Diario**, **Cronologia**, **Soglie di avviso** e **Reef Buddy**. **Cronologia** apre lo storico di qualsiasi parametro che ha dati, anche senza widget. Vedi [Approfondire un parametro](/help/mobile-metric-detail).
- **Vasca**: **Dispositivi** (i dispositivi di questa vasca), **Modifica vasca**, **Unità** e **Condividi istantanea**. Vedi [Condividere la tua vasca](/help/mobile-sharing).

Puoi spostare **Altro per questa vasca** in **Modifica dashboard**, ma non puoi disattivarlo.

## Toccare e tenere premuto {#tapping-through}

Tocca un widget di parametro qualsiasi per aprirne i dettagli. Vedrai lo storico completo in un grafico, tutte le fonti che l'hanno riportato e la tua fascia di avviso. Da lì puoi confrontare le fonti, escludere una lettura sbagliata o registrare la cura della sonda. Vedi [Approfondire un parametro](/help/mobile-metric-detail).

**Tieni premuto** un widget di un singolo parametro per impostarne l'intervallo di avviso direttamente dalla dashboard.

## Se un widget non ha un valore {#if-a-widget-has-no-value}

Un widget mostra un valore quando ne riceve uno. Se è vuoto, di solito il motivo è uno di questi:

- Il dispositivo è offline. Controlla la scheda **Dispositivi**.
- Il parametro non ha ancora una fonte. Registralo a mano, oppure collega un'attrezzatura che lo riporta.
- Per il parametro non è mai stato riportato né registrato niente.

Una lettura vecchia non sparisce solo perché è più vecchia del periodo del grafico. Resta sul widget con la sua età, così un valore vecchio sembra vecchio e non sembra mancante.

Per tutto il resto, vedi [Risoluzione dei problemi](/help/troubleshooting#a-widget-shows-no-value).
