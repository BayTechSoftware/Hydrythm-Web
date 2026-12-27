---
title: Telecamere e Controllo schiumatoio
description: Aggiungi a Cora una telecamera Wyze, Tapo, Sonoff o RTSP, guarda la vasca dal vivo e ricevi un avviso prima che il bicchiere dello schiumatoio trabocchi.
section: Cora Mobile
reviewed: 2026-11-29
order: 17
group: Equipment
---

Aggiungi una telecamera per vedere la vasca da Cora, sul telefono e su Cora Max, e per lasciare che il Controllo schiumatoio tenga d'occhio il bicchiere dello schiumatoio. Parti da **Dispositivi → Aggiungi dispositivo → Telecamera**. Una telecamera richiede un Cora Max nella vasca, quindi la riga **Telecamera** mostra **Richiede Cora Max** finché la vasca non ne ha uno. In una vasca il cui dispositivo principale non è un Cora Max, il Cora Max attivo della vasca con l'ID più basso svolge il lavoro delle telecamere (istantanee, Controllo schiumatoio e controllo delle telecamere), quindi continua a funzionare.

## Aggiungere una telecamera {#adding-a-camera}

1. Vai in **Dispositivi → Aggiungi dispositivo → Telecamera**, poi **Aggiungi una telecamera**.
2. Scegli il tipo: Wyze, Tapo, Sonoff o **Altra telecamera (RTSP)**.
3. Segui i passaggi che Cora mostra per quel tipo. Ti dicono cosa attivare prima nell'app della telecamera.
4. Compila nome, indirizzo del flusso, nome utente, password e vasca, poi tocca **Prova la connessione**. Quando la telecamera risponde, tocca **Aggiungi telecamera**.

Mentre la aggiungi, il telefono deve essere sullo stesso Wi-Fi della telecamera. L'indirizzo deve essere sulla tua rete di casa, e nome utente e password vanno inseriti nei loro campi, non nell'indirizzo.

Una vasca può avere fino a 4 telecamere. Cora Max mostra *1 telecamera su 4 in questa vasca* mentre ne aggiungi una, e al limite *4 telecamere su 4. Questa vasca è piena: rimuovi una telecamera per aggiungerne un'altra.* Il telefono mostra lo stesso conteggio.

Le telecamere Wyze, Tapo e Sonoff sono state provate (Wyze Cam v4, Tapo C120 e Sonoff Cam S3W). Possono funzionare anche altre telecamere che offrono RTSP.

| Telecamera | Attiva prima questo |
|---|---|
| Wyze | Nell'app Wyze, apri la telecamera, poi Impostazioni, Impostazioni avanzate, RTSP. Attiva RTSP, scegli un nome utente e una password, poi riavvia la telecamera. La telecamera deve avere il firmware 4.52.17 o più recente. |
| Tapo | Nell'app Tapo, apri Impostazioni, Impostazioni avanzate, Account della telecamera e crea un nome utente e una password. Non è il tuo account TP-Link. Una telecamera Tapo può fare contemporaneamente solo due cose tra Tapo Care, registrazione su scheda SD e streaming verso altre app. |
| Sonoff | In eWeLink, attiva RTSP per la telecamera e imposta il suo account. Cora compila per te un'impostazione predefinita **Indirizzo Sonoff**. |
| Altra telecamera (RTSP) | Attiva RTSP o ONVIF nell'app della telecamera, imposta un accesso per la telecamera e inserisci l'indirizzo del flusso indicato nel manuale. Lascia vuoto l'accesso se la telecamera non ne ha uno. |

**Tieni fisso l’indirizzo della telecamera.** Il router può dare un nuovo indirizzo a una telecamera, per esempio dopo un’interruzione di corrente. Allora Cora non la raggiunge più e mostra **Video non disponibile**, mentre l’app della telecamera continua a funzionare. L’ultimo passo di configurazione di ogni tipo spiega come evitarlo: su una telecamera Tapo, Impostazioni, Impostazioni avanzate, Impostazioni di rete, Static IP (alcuni modelli vecchi o a batteria non lo hanno); su una telecamera Wyze, che non ha l’IP fisso, prenota l’indirizzo nel router (spesso si chiama prenotazione DHCP); sulle altre telecamere imposta un IP fisso nella loro app o prenota l’indirizzo nel router. Se l’indirizzo è già cambiato, l’avviso che la telecamera non risponde più apre la telecamera, e **Modifica indirizzi** accetta quello nuovo. Se una telecamera salta due controlli di fila, Cora Max la cerca sulla rete di casa e passa da sola al suo nuovo indirizzo, purché sia sicura di aver trovato la stessa telecamera.

## Modificare una telecamera {#changing-a-camera}

Apri la telecamera e usa il suo menu: **Rinomina**, **Modifica indirizzi**, **Cambia password** o **Rimuovi dispositivo**. Rimuoverla elimina anche la sua password salvata.

## Guardarla {#watching-it}

![La pagina di una telecamera](img/mobile-camera.webp "La pagina della telecamera, con l'immagine in alto e la scheda Controllo schiumatoio sotto.")

Una telecamera può essere un riquadro della dashboard, fino a 3×2. Vedi [Modificare la dashboard](/help/mobile-dashboard-editing). Aprila per **Schermo intero** e **Ruota**.

A casa, con il telefono sul Wi-Fi della telecamera, Cora riproduce il **Video dal vivo** direttamente dalla telecamera. Fuori casa, o quando scegli **Istantanee**, il tuo Cora Max prende immagini fisse dalla telecamera e Cora le mostra quasi in tempo reale, aggiornate ogni pochi secondi. Se Cora Max non sta inviando immagini, il riquadro lo dice.

## Controllo schiumatoio {#skimmer-watch}

:::note
Il Controllo schiumatoio non sa ancora dov'è il bicchiere. Tocca **Segna il bicchiere** e trascina il riquadro sopra.
:::

Il Controllo schiumatoio guarda il bicchiere di raccolta dello schiumatoio attraverso una telecamera e ti avvisa prima che trabocchi. Si trova nella pagina della telecamera, nella scheda **Controllo schiumatoio**.

![Segnare il bicchiere](img/mobile-camera-mark-cup.webp "Trascina il riquadro sul bicchiere: bordo inferiore appena sopra l'anello alla base del bicchiere, bordo superiore appena sotto l'orlo.")

1. Punta la telecamera sul bicchiere e attiva **Controlla il bicchiere**.
2. Tocca **Segna il bicchiere**. Trascina il riquadro sul bicchiere e tira gli angoli per adattarlo: il bordo inferiore appena sopra l'anello alla base del bicchiere, dove resta il liquido quando il bicchiere è vuoto, il bordo superiore appena sotto l'orlo, dove il bicchiere è pieno. Lascia l'anello alla base fuori dal riquadro: Cora Max potrebbe scambiarlo per il livello del liquido. In seguito il pulsante dice **Sposta il riquadro del bicchiere**.
3. Svuota il bicchiere e tocca **Il bicchiere è vuoto ora**. Cora scatta un'immagine del bicchiere vuoto da usare come confronto. Ci vogliono circa 10 secondi. Se sposti la telecamera o il riquadro, rifallo.
4. Trascina il cursore **Avviso al** fino al livello di riempimento che deve avvisarti. Lascia un po' di margine, perché Cora controlla ogni 15 minuti.

![La scheda Controllo schiumatoio nella pagina di una telecamera](img/mobile-skimmer-watch.webp "Il bicchiere è vuoto ora, l'ultima lettura, le ultime 24 ore, Controlla ora e i consigli per la videocamera.")

Cora Max controlla il bicchiere ogni 15 minuti. La scheda mostra l'ultima lettura e quanto tempo fa è stata fatta, e anche il riquadro della telecamera sulla dashboard mostra il livello del bicchiere. **Controlla ora** controlla subito il bicchiere, e ci vogliono circa 10 secondi. **Ultime 24 ore** mostra come si è riempito il bicchiere nel corso della giornata.

Sotto il grafico la scheda mostra a che velocità si sta riempiendo il bicchiere in questo momento, per esempio **Si riempie di +5,2 %/h**. Sotto, **Bicchieri al giorno** è un grafico a barre degli ultimi 30 giorni. Un bicchiere al giorno vuol dire che il bicchiere si è riempito una volta da vuoto a pieno. Le barre piene sono giorni completi. Le barre grigie sono giorni con letture mancanti o con il bicchiere rimasto pieno, quindi la produzione lì è sottostimata. La barra con contorno è oggi fino ad ora. Il grafico resta vuoto finché non c'è un giorno di letture.

Ogni controllo dà una lettura, e il livello che Cora mostra è il valore centrale degli ultimi cinque controlli, così un’immagine strana non lo sposta. Un cambiamento vero si vede dopo circa tre controlli (da 30 a 45 minuti). **Controlla ora** aggiunge subito una lettura. Dopo aver segnato il bicchiere o toccato **Il bicchiere è vuoto ora**, il conteggio riparte. Uno svuotamento conta solo se il bicchiere era pieno almeno al 40 %. Un bicchiere rimesso a posto dopo una lettura «bicchiere assente» conta come svuotato solo se legge almeno 10 punti sotto il picco del giorno e sotto il 30 %. Una sola immagine «nessun bicchiere» tra immagini normali non fa ripartire il conteggio, due di fila sì. Un fotogramma video rotto non conta affatto come immagine.

Quando il bicchiere raggiunge il tuo livello **Avviso al**, ricevi una notifica. Scatta solo quando il bicchiere è davvero a quel livello, quindi un bicchiere appena svuotato non la fa partire. Viene inviata come **Guasti dell'apparecchiatura**, quindi tieni attiva quella categoria in [Notifiche](/help/mobile-notifications). Dopo che hai svuotato il bicchiere, l'avviso è pronto a scattare di nuovo.

### Altri avvisi del Controllo schiumatoio {#skimmer-watch-output}

Il Controllo schiumatoio ti avvisa anche quando cambia lo schiumatoio stesso. Questi avvisi usano lo stesso interruttore **Guasti dell'apparecchiatura** dell'avviso del bicchiere.

| Notifica | Arriva quando |
|---|---|
| **Lo schiumatoio non produce più** | Il bicchiere non è salito per 12 ore pur non essendo pieno (24 ore se il bicchiere risulta vuoto, perché la telecamera non vede il primo strato sottile). Servono 3 giorni di storico |
| **Produzione dello schiumatoio in calo** | Due giorni completi di fila sotto la metà dei bicchieri al giorno abituali. Servono 7 giorni di storico |
| **Produzione dello schiumatoio in forte aumento** | Un giorno con più di 2,5 volte i bicchieri al giorno abituali. Servono 7 giorni di storico |

Il titolo inizia con il nome della vasca e il messaggio dice cosa controllare, per esempio la pompa dello schiumatoio, il livello dell'acqua e l'ingresso dell'aria. Per spegnere qualcosa quando il bicchiere è pieno, usa il trigger **Bicchiere schiumatoio pieno** nelle [Automazioni](/help/mobile-automation).

### Insegnare il livello a Cora {#skimmer-watch-teach}

Se il livello che Cora mostra non è giusto, mostrale dove si trova davvero il liquido. Cora Max conserva quello che insegni e lo usa nei controlli successivi di quel bicchiere.

- **Imposta il livello** apre l'immagine misurata più recente del bicchiere con una scala in percentuale (100% sul bordo alto del riquadro, 0% su quello basso). Trascina la linea sulla superficie del liquido nel bicchiere: non sulla schiuma sopra, né sulle macchie sulla parete. **Linea su dell'1%** e **Linea giù dell'1%** la spostano a piccoli passi. Tocca **Salva**. Cora Max ricontrolla subito il bicchiere (*Salvato. Cora Max ricontrolla ora il bicchiere.*). Se non c'è ancora un'immagine misurata, dice *Non c'è ancora un'immagine misurata del bicchiere. Attendi il prossimo controllo del bicchiere, poi riprova.* Un livello impostato così è una correzione: fissa il picco al tuo livello e non conta alcuna salita, svuotamento o tempo.
- **N% è giusto?** La scheda lo chiede sulla lettura appena fatta, con **Sì** e **Correggi**, finché non le hai insegnato 3 livelli, e poi ogni volta che Cora Max non è sicuro. **Sì** insegna quel livello (*Grazie, Cora Max impara da questo.*), mentre **Correggi** apre **Imposta il livello**.
- **N livelli insegnati**, sotto i pulsanti, conta i livelli che hai insegnato.
- **Non sicuro (N%)** significa che Cora Max vede un secondo livello quasi probabile quanto il primo, quindi può continuare a mostrare il livello precedente (N%) invece di cambiare. Insegnagli il livello giusto con **Imposta il livello**.

Insegnare è facoltativo: il Controllo schiumatoio funziona anche senza.

### Se la lettura sembra sbagliata {#skimmer-watch-problems}

| La scheda dice | Cosa fare |
|---|---|
| **Luce troppo forte dietro il bicchiere** | Spegni o sposta la luce dietro il bicchiere. Vedi i consigli per la videocamera più sotto |
| **Non sicuro (bassa affidabilità)** | L'immagine era difficile da leggere. Controlla i consigli per la videocamera, poi tocca **Controlla ora** |
| **Non sicuro (N%)** | Cora Max vede un secondo livello quasi altrettanto probabile. Tocca **Imposta il livello** e trascina la linea sulla superficie del liquido. Vedi [Insegnare il livello a Cora](#skimmer-watch-teach) |
| **Segna prima il bicchiere** | Tocca **Segna il bicchiere** e disegna il riquadro |
| **Non calibrato: svuota il bicchiere e tocca Il bicchiere è vuoto ora** | Svuota il bicchiere, poi tocca **Il bicchiere è vuoto ora** |
| **Riquadro spostato: calibra di nuovo** | Hai spostato il riquadro. Svuota il bicchiere e tocca di nuovo **Il bicchiere è vuoto ora** |
| **Cora Max non è riuscito a ottenere un'immagine della videocamera.** | Controlla che la telecamera sia accesa e che il Cora Max della vasca sia online |
| **L'ultimo controllo non è riuscito.** | Tocca **Controlla ora**. Se continua a non riuscire, vedi [Risoluzione dei problemi](/help/troubleshooting) |
| **Nessuna lettura per ora. Cora Max controlla ogni 15 minuti.** | Aspetta il primo controllo, oppure tocca **Controlla ora** |

### Consigli per la videocamera {#camera-tips}

**Consigli per la videocamera** sulla scheda ti dà gli stessi consigli che trovi qui.

- Imposta la visione notturna della telecamera su On (sempre a infrarossi), non su Auto, così ogni immagine è uguale di giorno e di notte.
- Imposta il faretto della telecamera su Manuale e lascialo spento. Le bolle e l'acqua nella sump contano come movimento e continuano ad accenderlo.
- Evita che luci forti puntino dritte verso la telecamera da dietro il bicchiere.

### Su Cora Max {#skimmer-watch-on-cora-max}

![Riquadri delle telecamere su Cora Max, uno con il livello del bicchiere dello schiumatoio](img/max-skimmer-watch.webp "Su Cora Max, il riquadro della telecamera mostra il livello del bicchiere e quanto è vecchia la lettura.")

Su Cora Max, il riquadro della telecamera e la telecamera a schermo intero mostrano **Bicchiere** con il livello di riempimento e quanto è vecchia la lettura. L'etichetta diventa ambra quando il bicchiere è entro 10 punti dal tuo livello di avviso e rossa quando lo raggiunge. Sulla telecamera a schermo intero, il pulsante **Avviso al** apre **Avviso bicchiere dello schiumatoio**, dove puoi cambiare anche il livello. Mentre è in corso un controllo, l'immagine dal vivo può fermarsi per qualche secondo. Di più in [Controllare l'attrezzatura da Cora Max](/help/max-device-control).

L'etichetta mostra anche tra quante ore il bicchiere dovrebbe essere pieno, per esempio *Bicchiere 36% · 5 min fa · Pieno tra ~6 h*. È il numero di ore, arrotondato e mai inferiore a 1 h, dopo cui il bicchiere dovrebbe arrivare al 100 %. Viene ricalcolata a ogni lettura in base alle ultime 2 ore di riempimento, e nascosta quando il bicchiere non si sta riempiendo, quando è vicino al bordo (95 % o più) o quando la lettura è vecchia. Sul riquadro piccolo della telecamera è una terza riga, **Pieno tra ~6 h**. Cora Mobile mostra la stessa etichetta sull'immagine della telecamera e sul riquadro della dashboard, e aggiunge le ore solo dove l'intera riga ci sta.

## Cosa succede alle immagini {#pictures}

A casa, il video passa direttamente dalla telecamera e non viene registrato. Fuori casa si conserva una sola immagine fissa per telecamera, e ogni nuova sostituisce la precedente. Il Controllo schiumatoio conserva l'ultima immagine del bicchiere segnato, le letture di riempimento delle ultime 24 ore (solo numeri) e una piccola immagine del bicchiere vuoto. Vengono eliminate quando rimuovi la telecamera o elimini il tuo account. L'[informativa sulla privacy](/privacy-policy.html) ha tutti i dettagli.
