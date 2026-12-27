---
title: Avvisi su Cora Max
description: Cosa fare quando compare un avviso su Cora Max, come rinviarlo o ignorarlo, cambiare le soglie di avviso dallo schermo a parete e impostare il suono degli avvisi.
section: Cora Max
reviewed: 2026-12-22
order: 10
group: Alerts and automation
twin: mobile-alerts
---

Questa pagina spiega cosa fa Cora Max quando qualcosa richiede la tua attenzione, e cosa puoi cambiare dallo schermo a parete. Come funzionano intervalli, regole e notifiche sul telefono è spiegato in [Avvisi e soglie](/help/mobile-alerts).

## Quando compare un avviso

Quando una lettura esce dall'intervallo, un dispositivo segnala un guasto, una dose viene saltata o una scorta sta finendo, Cora Max mostra l'avviso al centro dello schermo. Sotto ci sono tre pulsanti.

1. **Rispondi a voce** avvia una conversazione con Cora su questo avviso, così non devi toccare nient'altro. Di più in [Parlare con Cora](/help/max-voice).
2. **Rinvia** silenzia l'avviso su questo Cora Max per un po'. Il pulsante mostra per quanto, per esempio **Rinvia 1 h**. È l'attesa impostata per questo avviso nelle impostazioni degli avvisi di Cora Mobile, e può arrivare a 1 settimana (comodo per qualcosa come un livello basso di reagente che non cambierà per giorni).
3. **Ignora** chiude subito l'avviso. Resta in silenzio su questo schermo finché il problema non sparisce. Se torna più avanti, riceverai un nuovo avviso.

Quando l'avviso riguarda una pompa dosometrica, come una testa DŌS o ReefDose quasi vuota o una dose mancata, la scheda ha anche un pulsante **Apri DŌS** o **Apri ReefDose** (**Apri Versa** per un EcoTech Versa). Ti porta alla pagina di quella pompa dosometrica, dove si impostano i suoi avvisi.

Anche le telecamere hanno un avviso *ha smesso di inviare dati*. Cora Max controlla ogni telecamera della tua rete ogni 5 minuti. Se una telecamera non risponde per 15 minuti, ricevi un avviso con il nome della telecamera, e si chiude da solo quando la telecamera risponde di nuovo. La telecamera risulta online o offline in **Dispositivi**. Una telecamera è controllata solo dopo che Cora Max l'ha raggiunta almeno una volta.


Se Rinvia o Ignora mostra un errore, riprova una volta. Se continua a non funzionare, vedi [Un avviso non si chiude](/help/troubleshooting#an-alert-is-not-clearing).

:::note Rinvia vale solo per questo Cora Max
Mentre un avviso è rinviato o ignorato, questo Cora Max smette di mostrarlo, suonarlo e dirlo a voce, e l'avviso esce dalla barra in alto. Il telefono riceve comunque le sue notifiche, gli altri schermi Cora Max mostrano comunque l'avviso, resta in **Cronologia notifiche** e le tue impostazioni degli avvisi non cambiano.
:::

Se il tuo **Dispositivo di risposta** è online ma non ascolta "Hey Cora" da più di 15 minuti, ricevi anche un avviso. Vedi [Il tuo dispositivo di risposta smette di ascoltare](/help/mobile-alerts#not-listening).

## Gli avvisi nella barra in alto

Ogni avviso attivo compare anche come piccola etichetta nella barra in alto, abbastanza grande da vederla dall'altra parte della stanza. Se sono più di quelli che ci stanno, vedrai **+2** (o quanti sono).

- Tocca un'etichetta per riportare quell'avviso al centro dello schermo.
- Tocca **+2** per aprire **Allarmi attivi**, l'elenco di tutto quello che è attivo. Toccane uno nell'elenco per aprirlo.

## La casella delle notifiche

**Impostazioni → Avvisi e briefing → Cronologia notifiche** è la casella di tutto il tuo account. Contiene ogni briefing, allarme e comunicazione dell'account per il tuo impianto, compresi quelli che questo schermo non ha mostrato e tutto quello che il telefono si è perso. Quando una lettura esce dall'intervallo e poi ci rientra, vedi entrambe le cose.

## Modificare le soglie {#editing-thresholds}

![Le impostazioni di una vasca su Cora Max, con Soglie di avviso, Unità e Cora Max principale](img/max-tank-settings.webp "Prima Soglie di avviso e Unità, poi il Cora Max principale di questa vasca.")

Tocca il nome della vasca nella barra in alto e scegli **Soglie di avviso**, oppure vai in **Impostazioni → [la tua vasca] → Soglie di avviso**. Entrambi aprono gli stessi intervalli che vedi sul telefono, e una modifica fatta qui vale ovunque.

Puoi anche cambiare una soglia tenendo premuto il suo widget sulla dashboard, oppure a voce: *"Hey Cora, imposta l'avviso del pH da 7,9 a 8,4."* Cora ti dice la modifica e aspetta il tuo OK.

Ogni parametro nell'elenco ha il suo interruttore. Un avviso che hai spento dice **Avviso disattivato**. Cora conserva il suo intervallo, ma non valuta quella lettura finché è spento. Il widget resta grigio neutro e non fa mai scattare un avviso. Se un parametro non ha ancora un avviso, dice **Nessun avviso impostato**, e **Aggiungi avviso** ne crea uno con l'intervallo mostrato.

![L'elenco Soglie di avviso su Cora Max](img/max-alerts.webp "Ogni lettura ha il suo interruttore. Una lettura senza avviso mostra Nessun avviso impostato e un pulsante Aggiungi avviso.")

Il pannello della soglia ha lo stesso interruttore in alto, accanto ad **Avviso attivo** o **Avviso disattivato**. Se salvi un nuovo intervallo su un avviso spento, Cora chiede **Attivare questo avviso?** Tocca **Attiva** per accenderlo con i nuovi valori, oppure **Lascia disattivato** per salvarli e lasciarlo spento.

## Avvisi di dispositivi e scorte {#doser-alerts}

L'attrezzatura con qualcosa che finisce ha **Avvisi** nel menu a tre puntini in alto a destra della sua pagina su Cora Max. Sono il Trident (reagenti e rifiuti), le teste DŌS, Red Sea ReefDose, ReefATO+ e ReefMat, e la EcoTech Versa. Una Radion ha i suoi avvisi in **Impostazioni** in quel menu. Scegli il livello di cui vuoi essere avvisato, e ricevi una notifica quando viene superato. Su una testa DŌS, **Avvisi di dose mancata** ti dice anche quando la testa salta le sue dosi programmate.

Cosa significa ogni avviso della pompa dosometrica è spiegato in [Avvisi della pompa dosometrica](/help/mobile-device-control#doser-alerts).

Se Cora Max non riesce a confermare che una testa DŌS si sia fermata dopo un dosaggio manuale, un banner rosso nella pagina di quella testa dice che potrebbe ancora dosare e ti chiede di aprire Apex Fusion e rimetterla su Auto. Cora Max continua a provare a fermarla, e **Prova a fermarla ora** riprova subito. Ricevi anche una volta una notifica critica, *"[Testa]: potrebbe stare ancora dosando"*. Dopo aver controllato la testa in Apex Fusion, tocca **Ho controllato la testa in Fusion** e conferma con **Annullala**. Cora Max smette allora di provare, e all'Apex non viene inviato nulla.

## Suono degli avvisi, avvisi parlati e risveglio dello schermo

Queste impostazioni valgono solo per questo schermo. Le trovi in **Impostazioni → Questo schermo**.

- **Suono degli avvisi** (nella scheda **Audio e voce**) suona un tono quando arriva un nuovo avviso. Il suo cursore imposta il volume.
- **Avvisi parlati** (nella scheda **Audio e voce**) fa dire a Cora l'avviso ad alta voce.
- **Attiva schermo con allarme** (nella scheda **Schermo**) riaccende uno schermo attenuato quando arriva un avviso. Gli avvisi critici lo riaccendono sempre.

Per far sì che un Cora Max non mostri proprio gli avvisi sul suo schermo, apri Cora Mobile, vai in **Dispositivi →** il tuo Cora Max e spegni **Avvisi**. La cronologia delle notifiche e le notifiche del telefono non cambiano.

:::note Un solo avviso per tutto l'account
Ogni dispositivo non genera una propria copia di un avviso. Cora Max, il telefono e ogni altro schermo mostrano lo stesso, e si chiude su tutti quando la lettura è tornata nell'intervallo con un piccolo margine. Un dispositivo che invia dati di continuo ha bisogno di due letture di fila fuori intervallo prima che scatti un nuovo avviso.
:::
