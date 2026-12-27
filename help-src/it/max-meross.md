---
title: Ciabatte Meross su Cora Max
description: Aggiungi una ciabatta Meross da Cora Max, commuta ogni presa dal suo riquadro, imposta programmi con le automazioni e risolvi una ciabatta che va offline.
section: Cora Max
reviewed: 2026-12-22
order: 8
group: Equipment
twin: mobile-meross
---

Il tuo Cora Max è l'unico dispositivo che parla con una ciabatta Meross. Tiene il collegamento con la ciabatta, la trova sulla rete di casa e comanda ogni presa. Ogni presa della ciabatta è una presa a sé in Cora, le porte USB sono una sola presa. **Spegni tutte** e **Accendi tutte** comandano ogni presa, una dopo l'altra, e prima chiedono conferma. Tutto ciò che c'è in [Ciabatte Meross](/help/mobile-meross) vale anche su Cora Max. Cora non è affiliata a Meross.

## Aggiungere una ciabatta {#adding}

1. Vai su **Dispositivi → Aggiungi dispositivo → Altre marche → Meross**.
2. Accedi con il tuo account Meross. A Cora serve una sola volta, per ottenere la chiave che permette a Cora Max di parlare con la ciabatta. La tua password non viene salvata. Se Meross chiede un codice, inseriscilo.
3. Scegli la ciabatta che Cora Max trova sulla tua rete. Non c'è nessun indirizzo da scrivere. Se non è nell'elenco, tocca **Cerca di nuovo**.
4. Indica cosa è collegato a ogni presa (**Pompa di risalita**, **Riscaldatore**, **Luce**, **Schiumatoio** o **Altro**) e dalle un nome. Le prese sono da **Switch 1** a **Switch 6**, più **USB**. Scegli la vasca una sola volta per tutta la ciabatta.
5. Quando dice che la ciabatta è pronta, ogni presa è nell'elenco delle prese della vasca.

Se la ciabatta non viene trovata, configurala prima nell'app Meross e controlla che sia sulla stessa rete a 2.4 GHz di Cora Max.

## Comandarla e leggerla {#switching}

Ogni presa è una presa a sé. Il suo riquadro nella dashboard mostra **Accesa** o **Spenta**, non i watt, con sotto la prossima programmazione (o il nome della ciabatta se non ne ha). Il pulsante di accensione la commuta, un tocco sul riquadro apre la pagina della presa e il pulsante della programmazione apre le sue programmazioni. In un riquadro piccolo, tocca invece la riga sotto **Accesa** o **Spenta**. Per aggiungere un riquadro, vedi [Modificare la dashboard di Cora Max](/help/max-dashboard-editing#meross-tile).

Sul Cora Max che gestisce la ciabatta, la commutazione passa direttamente dalla tua rete di casa, quindi può funzionare anche mentre internet è giù. Telefono, altri schermi Cora Max, programmazioni, scene e automazioni hanno bisogno di internet. **Pausa per l’alimentazione** (solo pompa di risalita o schiumatoio) spegne la presa per 10 minuti, e Cora la riaccende. La pagina della ciabatta mostra **Online**, **Modello**, **Firmware** e **Indirizzo IP**, con l'elenco delle sue prese. In **Dispositivi**, una ciabatta è una riga sotto **Alimentazione e prese**. Sotto ogni presa la pagina mostra la sua prossima programmazione, per esempio *Accesa alle 10:00*.

## Programmi orari {#schedules}

La pagina di una presa ha una scheda **Programmi orari**. Un programma lì è un'automazione Cora con un'attivazione a orario che **accende** o **spegne** quella presa all'ora e nei giorni che scegli. Compare anche in **Automazioni**, e puoi modificarlo in entrambi i posti. Viene eseguito da Cora Cloud, quindi all'ora prevista deve esserci internet. La ciabatta non ha un programma proprio che Cora usi.

## Cosa questa ciabatta non offre {#not-available}

- Nessuna lettura di potenza: niente watt, tensione, corrente o energia.
- Nessuna protezione da sovracorrente, né dalla ciabatta né da Cora. Se a una presa è collegato un riscaldatore, dagli un termostato proprio.
- Nessuna impostazione **Dopo un'interruzione di corrente**. Cosa fa una presa al ritorno della corrente lo decide la ciabatta.
- Nessuna impostazione per il pulsante o la luce della ciabatta e nessun programma salvato sulla ciabatta.

## Quando la ciabatta è offline {#offline}

Il tuo Cora Max chiede regolarmente alla ciabatta il suo stato. Se la ciabatta non comunica per 15 minuti, Cora la mostra offline e genera *ha smesso di comunicare*. Finché è offline i suoi controlli sono disattivati e un comando viene rifiutato senza inviare nulla. Se il router dà alla ciabatta un nuovo indirizzo, Cora Max la ritrova da solo e tiene il nuovo indirizzo. Non devi fare nulla.

## Automazioni e scene {#automations}

Ogni presa è una presa a sé, quindi puoi usarla in regole, scene e Cora Assistant, su **Accesa** o **Spenta**. Non esiste una modalità automatica. Puoi usare [una presa che si accende o si spegne](/help/mobile-automation#triggers) come attivazione, e una ciabatta che smette di comunicare genera un avviso. Vedi [Automazioni e scene](/help/mobile-automation). Ogni comando compare nel Registro attività.

## Risoluzione dei problemi {#troubleshooting}

- *La ciabatta non viene trovata.* Controlla che sia accesa, che sia stata configurata prima nell'app Meross e che sia sulla stessa rete a 2.4 GHz del tuo Cora Max. Poi tocca **Cerca di nuovo**.
- *L'accesso non riesce.* Controlla e-mail e password accedendo all'app Meross. Se Meross chiede un codice, inseriscilo. Cora non conserva la tua password, quindi puoi accedere di nuovo quando vuoi.
- *Un comando viene rifiutato mentre la ciabatta è offline.* Non è stato inviato nulla. Controlla che la ciabatta abbia corrente e Wi-Fi e che il tuo Cora Max sia acceso e online. La ciabatta torna da sola quando ricomincia a comunicare.
- *La ciabatta ha cambiato indirizzo.* Non devi fare nulla. Cora Max la ritrova.
