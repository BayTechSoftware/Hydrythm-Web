---
title: Gruppi di luci, mappa della luce e disposizione
description: Raggruppa le plafoniere di ogni marca, vedi PAR e spettro di tutta la vasca sulla mappa della luce, indica dove è ogni plafoniera e calibra la stima con un misuratore PAR.
section: Cora Mobile
reviewed: 2026-11-29
order: 23
group: Equipment
twin: max-device-control
---

Questa pagina tratta quattro cose per le luci di una vasca: i gruppi di luci, la mappa della luce, la disposizione delle plafoniere e la calibrazione con un misuratore PAR. Ogni marca ha la sua pagina: [EcoTech](/help/mobile-ecotech#radion), [GNC](/help/mobile-gnc) e [ATI Straton X](/help/mobile-straton). Le stesse funzioni sullo schermo a parete sono in [Controllare l'attrezzatura da Cora Max](/help/max-device-control#light-groups-and-map).

## Gruppi di luci {#light-groups}

Un gruppo di luci è un insieme con un nome di luci di una vasca. Le luci possono essere di qualsiasi marca e il gruppo compare nella dashboard come un solo riquadro. Crei un gruppo dove scegli una luce per un riquadro.

### Creare un gruppo {#make-a-light-group}

1. Nell'editor della dashboard tocca **Aggiungi riquadro**, poi **Luce** (vedi [Modificare la dashboard](/help/mobile-dashboard-editing)).
2. In cima all'elenco tocca **Nuovo gruppo di luci**.
3. Scrivi un **Nome del gruppo**. Può avere fino a 40 caratteri.
4. Sotto **Luci di questo gruppo** spunta le luci. Un gruppo richiede almeno due luci e ne contiene fino a 24. Finché non ne hai spuntate due, Cora dice *Scegli almeno due luci.* Una rete Radion è una sola voce dell'elenco.
5. Tocca **Salva gruppo**. Il riquadro mostra poi il gruppo.

Se il salvataggio non riesce, Cora dice che non ha potuto salvare il gruppo e ti chiede di controllare la connessione e riprovare.

### Rinominare, modificare o eliminare un gruppo {#edit-a-light-group}

Quando scegli una luce per un riquadro, i gruppi sono elencati per primi, ciascuno con il numero delle sue luci, per esempio *Luci della barriera (4)*. Tocca la matita (**Modifica gruppo**) accanto a un gruppo che hai creato per rinominarlo o per spuntare e togliere la spunta alle sue luci. **Elimina gruppo** è nella stessa finestra. Eliminare un gruppo non tocca le sue luci. Un riquadro che mostra ancora un gruppo eliminato dice *Questo gruppo di luci è stato eliminato.* Rimuovi quel riquadro o scegli per lui un'altra luce.

Su Cora Max, eliminare un gruppo chiede prima conferma, come sul telefono.

### Gruppi ATI letti dalle plafoniere {#ati-light-groups}

Reef Pilot può raggruppare le plafoniere ATI Straton X. Quando due o più plafoniere della vasca indicano lo stesso gruppo, Cora le elenca come **ATI Straton X, gruppo 1**, **ATI Straton X, gruppo 2** e così via. Cora legge questi gruppi dalle plafoniere, quindi non hanno la matita: in Cora non puoi rinominarli né eliminarli. Una plafoniera con firmware più vecchio può non indicare il suo gruppo. Crea allora un gruppo tuo. Se un gruppo creato da te contiene esattamente le plafoniere di un gruppo ATI, viene elencato solo il tuo.

### Cosa apre un riquadro di gruppo {#light-group-tile}

Il riquadro mostra il nome del gruppo e il numero delle sue luci. Toccalo per aprire la pagina del gruppo.

- Un gruppo di una sola marca apre la pagina Luci di quella marca con solo le luci del gruppo. **Tutta la vasca** agisce lì solo sul gruppo.
- Un gruppo con più marche apre una pagina con il nome del gruppo e una riga per marca, per esempio *ATI in questo gruppo (2)*, *GNC in questo gruppo (1)*. Una riga apre la pagina Luci di quella marca con solo le luci del gruppo di quella marca, e **Tutta la vasca** agisce lì su quelle luci insieme. Ogni rete Radion del gruppo mantiene la sua riga.

## La mappa della luce {#light-map}

La mappa della luce stima il PAR e lo spettro in qualsiasi punto della vasca. Usa la programmazione di ogni luce all'ora mostrata, dove è appesa ogni luce e la dimensione della vasca.

**Aprila** con **Mappa della luce** (un cubo) nella pagina di una plafoniera Radion, GNC, ATI. Sul telefono vedi la vasca in 3D.

Per aprire la mappa della luce:

1. Apri **Dispositivi**, poi una plafoniera Radion, GNC, ATI, oppure un gruppo di luci. In un gruppo di più marche, tocca la riga di una marca.
2. Tocca **Mappa della luce**.
3. Tocca un punto della vasca, oppure usa i cursori sotto **Punto**: **Da sinistra**, **Dal retro** e **Profondità**.
4. Per vedere la giornata, tocca il pulsante di riproduzione (**Riproduci la giornata**) o trascina il cursore dell'ora. **Adesso** torna all'ora attuale.

**Cosa mostra:**

- Un'etichetta in alto: **Stima · non calibrata**, **Stima · posizioni delle luci ipotizzate**, **Stima · modificato dopo la calibrazione**, **Stima · una luce è in acclimatazione**, oppure **Calibrato il** con una data (vedi [Calibra con un misuratore PAR](#light-calibration)).
- **Vasca** mostra dimensioni e vetro dalle impostazioni della tua vasca. Toccalo per cambiarli lì. Sotto ci sono **Posizioni delle luci** e **Calibra con misuratore PAR**.
- La vasca in 3D, con il PAR come nuvola di punti nell'acqua e le luci sopra. Scegli **3D**, **Sezione lunga**, **Sezione trasversale** o **Dall'alto**. Una sezione passa per il punto scelto. Trascina per ruotare la vasca. Per lo zoom pizzica o tocca + e −. **Ripristina la vista**, o un doppio tocco, riporta la vista.
- **Intensità.** Sposta il cursore per vedere la mappa a un'altra intensità. Il pulsante **Programma** torna indietro. Alle luci non viene inviato nulla.
- **Il punto.** Il PAR lì, per cosa va bene (**Luce scarsa** sotto 50, **Adatto ai coralli molli** da 50, **Adatto ai coralli molli e agli LPS** da 75, **Adatto agli LPS** da 150, **Adatto agli SPS** da 200), quanto aggiunge ogni luce e un grafico dello spettro. Tocca **Bande** sotto il grafico per leggere cosa fa ogni banda di colore. Se una luce non ha dati sullo spettro, Cora dice *Nessun dato di spettro per ...: solo PAR.*
- **Mostra dove il PAR è almeno.** Scegli **Tutto**, **Molli** (50), **LPS** (75), **SPS** (200) o **Alto** (350). I punti sotto quel PAR vengono nascosti.
- **I tuoi coralli.** I coralli che hai segnato sulla [mappa dei coralli](/help/mobile-stocking#coral-map) compaiono qui con nome e PAR.

I valori sono stime ricavate dai dati pubblicati delle luci e dalla disposizione, non misure. Se nessuna luce è collegata alla vasca, vedi *Nessuna plafoniera ancora collegata a questa vasca.* Finché non indichi dove sono appese le luci, Cora ipotizza e mostra **Stima · posizioni delle luci ipotizzate**. Contano solo le luci sopra la vasca (vedi **Plafoniere sopra questa vasca** più sotto).

![La mappa della luce in Cora Mobile, con un punto scelto e la vista laterale sotto](img/mobile-light-map.webp "La mappa della luce alle 14:16: il PAR stimato nella vasca, con il PAR nel punto scelto.")

## Leggere lo spettro {#reading-the-spectrum}

Lo spettro nella pagina di una luce e nella mappa della luce è **stimato dalle impostazioni della tua luce**. Non viene misurato nulla, quindi non può mostrare un LED guasto o una luce invecchiata. Una luce per cui Cora non ha un modello non mostra alcuno spettro.

Il grafico mostra bande di colore con un nome. Tocca una banda per leggere cosa fa.

- **Il blu reale e il ciano** sono i più supportati e favoriscono il colore fluorescente, insieme a un'intensità sufficiente.
- **Il viola** fa risplendere alcuni pigmenti ai tuoi occhi. Non ci sono buone prove che cambi il corallo stesso.
- **Il verde, l'ambra e il rosso** cambiano soprattutto l'aspetto della vasca ai tuoi occhi.


## Posizioni delle luci {#light-layout}

Tocca **Posizioni delle luci** sulla mappa della luce. Le posizioni non cambiano nulla sulle luci. Tocca **Applica** in alto quando hai finito. Se non riesce, Cora dice *Impossibile salvare la disposizione. Controlla la connessione e riprova.*

Dall'alto in basso:

- **Vasca.** Dimensioni e vetro dalle impostazioni della tua vasca. Toccalo per cambiarli lì.
- **La vasca vista dall'alto**, con il vetro posteriore in alto. Ogni luce è un riquadro con il suo nome. Trascina un riquadro per spostare la luce, o toccalo per selezionarla. Le distanze tra luci vicine e dai vetri sono disegnate in cm. Tocca una parete per passare da **Vetro** a **Scura** e viceversa. Il vetro riflette la luce dentro la vasca. Una parete dipinta, nera o coperta (per esempio il fondo di una vasca a penisola) no. Una parete che non hai impostato conta come vetro.
- **Plafoniere sopra questa vasca.** Un'etichetta per ogni luce collegata alla vasca. Disattiva una luce che non illumina questa vasca, per esempio quella della sump o del refugium. La mappa la lascia fuori. Una luce che riattivi e che non ha ancora un posto parte dal centro della vasca.
- **La luce selezionata.** Il modello e le dimensioni (scegli un modello solo quando Cora non riconosce la luce), **Da sinistra** e **Dal retro** (il centro della luce, in cm), **Sopra l'acqua** (da 0 a 60 cm) e **Rotazione**, a passi di 5 gradi. I cursori hanno i pulsanti − e +.
- **Tra le plafoniere.** Lo spazio libero tra i bordi delle luci vicine. Spostandolo le luci si distribuiscono in modo uniforme lungo la lunghezza, nel loro ordine. Compare quando due o più luci sono in fila. **Centra e distanzia in modo uniforme** le sistema in un passo.

Una disposizione contiene fino a 12 luci.

## Calibra con un misuratore PAR {#light-calibration}

La mappa parte come stima. Con un misuratore PAR puoi adattarla alla tua vasca. Tocca **Calibra con misuratore PAR** sulla mappa della luce.

1. Misura il PAR in acqua in alcuni punti. I cerchi sulla pianta mostrano i punti migliori.
2. Sotto **Dove misuri**, tocca sulla pianta il punto in cui tenevi il sensore.
3. **Rilevata alle** è l'ora della lettura. Lascia **Adesso**, oppure impostala con − e +. Cora usa i colori che le tue luci avevano a quell'ora.
4. Imposta la **Profondità sensore** e, sotto **Il tuo misuratore indica**, il numero (con − e +, o toccalo per scriverlo). Accanto Cora mostra **Stima di Cora qui**.
5. Tocca **Aggiungi lettura**. Ogni lettura è salvata appena la aggiungi. Sotto **Letture**, le colonne **Misura**, **Prima**, **Dopo**, **Dagli altri** e **Errore** la confrontano con l'adattamento. Il cestino toglie una lettura dall'adattamento.
6. Controlla **Risultato**: quanto si discosta l'adattamento e quanto dà ogni luce rispetto al valore pubblicato. Con 4 o più letture distribuite di lato, Cora adatta anche la forma del fascio. Se vedi *Questo adattamento non è ancora affidabile*, controlla le letture.
7. Tocca **Applica**. Cora dice *Calibrazione salvata.* e la mappa ora dice **Calibrato il** con la data.

**Rimuovi calibrazione** torna alla stima propria di Cora.
