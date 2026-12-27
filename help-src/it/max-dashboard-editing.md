---
title: Modificare la dashboard di Cora Max
description: Aggiungi, sposta e togli riquadri sulla dashboard di Cora Max, scegli una griglia, usa i modelli o Progetta con l'IA, e salva layout da riusare su qualsiasi Cora Max.
section: Cora Max
reviewed: 2026-11-29
order: 4
group: Your dashboard
twin: mobile-dashboard-editing
---

Questa pagina mostra come disporre i riquadri sulla dashboard di un Cora Max. Usa una **griglia fissa**: lo schermo non scorre, quindi ogni riquadro deve stare in una sola schermata. È la differenza principale rispetto alla dashboard del telefono.

Apri l'editor dal **menu della vasca**: tocca il nome della vasca nella barra in alto, poi **Layout dashboard**. Lo trovi anche in **Impostazioni → [la tua vasca] → Layout dashboard**.

![L'editor della dashboard su Cora Max](img/max-dashboard-editor.webp "Le dimensioni della griglia in alto, poi i riquadri. È una schermata di layout, quindi ogni riquadro mostra il suo tipo e la sua fonte invece di una lettura. Non viene salvato niente finché non premi Salva.")

:::tip Puoi modificarla anche dal telefono
In Cora Mobile, apri la scheda **Dispositivi**, tocca il tuo Cora Max, poi tocca **Layout dashboard** sulla scheda della vasca. È più veloce che sistemare i riquadri a mano su uno schermo a parete, e il risultato compare su Cora Max appena salvi.
:::

## Scegliere una griglia {#choosing-a-grid}

Scegli prima la dimensione della griglia. Cambiarla dopo sposta tutti i riquadri.

| Griglia | Riquadri | Come risulta |
|---|---|---|
| 2×2, 3×2, 3×3 | 4–9 | Grande. Facile da leggere dall'altra parte della stanza. |
| 4×4, 5×3, 6×4 | 15–24 | La scelta abituale per un impianto completo. |
| 6×5, 8×4, 8×5 | 30–40 | Fitta. Un'intera stanza dell'acquario in una schermata. |
| 9×5, 10×5 | 45–50 | Molto fitta. Rende meglio sugli schermi più grandi. |
| **Auto** | fino a 32 | Cora sceglie una forma adatta a quanti riquadri hai aggiunto. |

Una griglia fissa contiene tanti riquadri quante celle ha, fino a 50 su 10×5. **Auto** ha un suo limite di 32 riquadri. Oltre, il testo diventa troppo piccolo da leggere a distanza.

:::note Non sei sicuro? Parti da Auto
Aggiungi i riquadri che vuoi e lascia la griglia su **Auto**. Cora sceglie una forma adatta. Se ti piace, puoi passare dopo a quella forma fissa.
:::

:::warning Cambiare la griglia toglie riquadri solo quando non ci stanno
Quando cambi la griglia, Cora non butta via i riquadri in base alla posizione. I riquadri che hanno ancora una cella valida restano dove sono, e gli altri vengono risistemati in ordine. Perdi riquadri solo quando la nuova griglia ha **meno celle dei riquadri che hai**, e Cora ti dice quanti sono andati persi. Passare da 10×5 (50 celle) a 3×3 (9) ne fa perdere la maggior parte.
:::

## Aggiungere e disporre i riquadri {#adding-and-arranging}

1. Tocca una cella vuota (mostra un **+**) per aprire **Aggiungi widget**.
2. In **TIPO**, scegli il tipo di riquadro, poi cosa mostra (una lettura, una presa, un dispositivo o una scena).
3. In **DIMENSIONE**, scegli quanto è grande. Un riquadro può essere largo una o due celle e alto una o due celle. Un Grafico ha anche un **INTERVALLO DI TEMPO**. Un riquadro di una pompa dosometrica ha **Mostra il rimanente come**, in **Giorni** o **Millilitri (mL)**.
4. Tocca **Aggiungi**.

Un parametro che hai appena associato sul telefono, compreso un **Nuovo parametro** creato in **Mostra questa lettura come**, compare subito nel selettore di **Aggiungi widget**.

Su un riquadro **Valore**, **Indicatore**, **Grafico** o **Stato**, la riga sotto il nome dice quale dispositivo sta alimentando quella lettura in questo momento, per esempio *Indicatore · Main Apex*. Usa il nome che hai dato al dispositivo, o la sua marca se non gliene hai mai dato uno, e mai un numero di serie o un ID. Una lettura che nessuno ha ancora riportato dice *Nessuna lettura ancora*. Il selettore delle letture e le impostazioni del riquadro nominano la fonte allo stesso modo. Per cambiare quale dispositivo alimenta una lettura, usa **Mappatura parametri** in Cora Mobile. Vedi [Mappatura parametri](/help/mobile-probes).

I gesti sono elencati in alto nell'editor: **tocca un riquadro per modificarlo**, **tieni premuto per spostarlo** e **✕ per rimuoverlo**. **Svuota tutto** svuota la griglia così puoi ricominciare.

I tipi di riquadro sono Valore, Indicatore, Grafico, Stato, Presa, Scena, ReefBeat, Modulo Apex, Versa, Telecamera e Jecod. **Luce**, **Pompa di movimento** e **Pompa** elencano tutte le luci, le pompe di movimento e le pompe della vasca, di qualsiasi marca, e ciascuna compare solo quando la vasca ne ha una. Li trovi nella [Guida ai widget](/help/mobile-widgets). Il riquadro **Scena** esiste solo su Cora Max. Avvia una [scena](/help/max-automation) con un tocco.

Una base Versa con più di una testa, come una VX-4, può essere un solo riquadro che mostra ogni testa, come un riquadro ReefDose. Scegli la voce con il nome della base e il numero delle sue teste, per esempio *Base Versa (4 teste)*. Ogni singola testa resta comunque disponibile.

Luci, pompe di movimento e pompe, comprese quelle GNC, ATI, EcoTech e Hydor, sono sotto **Luce**, **Pompa di movimento** e **Pompa**.

### Riquadri delle prese Meross {#meross-tile}

Per mettere una presa Meross nella griglia, scegli **Meross** sotto **TIPO** in **Aggiungi widget**, poi la presa. L'elenco del riquadro **Presa** non include le prese Meross. Una presa aggiunta in passato come riquadro Presa compare come riquadro Meross. Il riquadro mostra il nome della presa, **Accesa** o **Spenta** e la prossima programmazione. Vedi [Ciabatte Meross su Cora Max](/help/max-meross#switching).

## Alimentazione e prese {#outlets-feed}

**Alimentazione e prese** nell'editor sceglie quali prese e quali cicli di alimentazione Apex compaiono nel pannello che apri scorrendo verso l'alto dal fondo della dashboard. Non aggiunge riquadri. Se non ne scegli nessuno, il pannello li elenca tutti. Per mettere una presa sulla griglia stessa, aggiungi un riquadro **Presa**. Di più in [Prese e comandi](/help/max-controls).

Quando togli un dispositivo da una vasca, i suoi riquadri lasciano la dashboard da soli, sul telefono e su ogni Cora Max di quella vasca. Un riquadro il cui dispositivo non c'è più dice **Questo dispositivo non è più in questa vasca** e non apre nulla.

## Modelli {#templates}

**Modelli** si trova in alto nell'editor, accanto a **Le mie dashboard** e **Progetta con l'IA**. È disponibile con tutti i piani e non usa mai l'IA, quindi funziona anche senza la condivisione dei dati con l'IA.

Apre **Modelli di dashboard**, alcuni layout pronti costruiti in base a quello che questa vasca riporta e ha collegato:

- **Panoramica**: pochi riquadri grandi, con i parametri principali come indicatori e i tuoi dispositivi principali
- **Attrezzatura**: prima un riquadro per dispositivo, poi le prese e i parametri principali
- **Parametri**: prima grafici e letture, con dispositivi e prese per ultimi
- **Fotocamera**: una grande vista in diretta in alto a sinistra con i parametri principali accanto. Compare solo quando la vasca ha una telecamera.

Ognuno mostra un'anteprima e quanti riquadri ha su quale griglia. Tocca **Usa questo**. Cora chiede prima **Sostituire la dashboard?** Tocca **Salva prima l'attuale come preset** se vuoi tenere il layout che hai, oppure **Sostituisci**. Non viene salvato niente finché non premi **Salva**.

## Progetta con l'IA {#design-with-ai}

L'editor ha un pulsante **Progetta con l'IA**. Funziona con un piano a pagamento e durante la prova. Cora propone un layout completo in base a quello che questa vasca riporta e ha collegato, e mostra quanti riquadri ha e su quale griglia. Tocca **Usa questo** per portarlo nell'editor, oppure **Riprova** per averne un altro. Puoi fare 5 design per vasca al giorno.

Un design dell'IA sostituisce quello che c'è adesso su questa dashboard. Non viene salvato niente finché non premi **Salva**, e puoi prima tenere il layout attuale salvandolo in **Le mie dashboard**. Con il piano gratuito, **Progetta con l'IA** ti rimanda ai piani. Richiede anche la condivisione dei dati con l'IA attiva in Cora Mobile. Di più in [Fare domande a Cora](/help/mobile-assistant).

## Progettare per la distanza {#designing-for-distance}

Uno schermo a parete si legge da più lontano di un telefono, e di solito con un'occhiata veloce.

- Fai i parametri chiave due per due. Alcalinità, temperatura e pH sono cose che vorrai leggere senza avvicinarti.
- Metti i comandi ai bordi. I riquadri delle prese sono quelli che tocchi, e ai lati si raggiungono più facilmente.
- Raggruppa i riquadri per argomento. Tieni insieme tutto il dosaggio e tutto il movimento, perché uno schermo a parete si guarda per zone.
- Tieni piccoli gli elementi in traccia. Loro e gli altri numeri che cambiano lentamente servono da riferimento, quindi basta un riquadro valore uno per uno.

## Salvare e riusare i layout {#saving-layouts}

Niente di quello che fai nell'editor ha effetto finché non premi **Salva**. Se esci con modifiche non salvate, Cora chiede prima **Scartare le modifiche?**

**Le mie dashboard** conserva i design a cui vuoi tornare. Sono salvati nel tuo account, non su questo schermo, quindi qualsiasi Cora Max del tuo account può caricarli, per un'altra vasca o per uno schermo sostitutivo.

- **Salva questo progetto** salva quello che c'è nell'editor. Puoi tenerne fino a 30.
- **Carica** mette un design salvato nell'editor. I design salvati dal telefono sono segnati **Telefono**.
- Prima di caricare, Cora ti dice quanti riquadri verranno portati. Quelli che non possono, come una lettura che questa vasca non riporta o un dispositivo che non è su questa vasca, sono elencati sotto **Lasciati indietro:** con il motivo.

Per esempio, potresti tenere un layout fitto per tutti i giorni e uno a riquadri grandi per quando lavori in vasca.

## Più vasche {#multiple-tanks}

Ogni vasca ha il suo layout. Passa a quella vasca e apri **Layout dashboard** dal suo menu della vasca, oppure usa **Impostazioni → [quella vasca] → Layout dashboard**.
