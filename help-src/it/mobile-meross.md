---
title: Ciabatte Meross
description: Aggiungi una ciabatta Meross, dai un nome a ogni presa, comandala da Cora, imposta programmi con le automazioni e scopri cosa una ciabatta Meross non offre.
section: Cora Mobile
reviewed: 2026-12-22
order: 22
group: Equipment
twin: max-meross
---

Una ciabatta Meross è una ciabatta Wi-Fi che lavora con il tuo Cora Max sulla rete di casa. Ogni presa diventa una presa a sé in Cora. Le porte USB contano come una sola presa, perché la ciabatta le comanda insieme. **Spegni tutte** e **Accendi tutte** comandano ogni presa, una dopo l'altra, e prima chiedono conferma, così un solo tocco non può spegnere tutto per errore. Il tuo telefono non parla mai con la ciabatta: ogni comando dal telefono passa da Cora Cloud al Cora Max che la gestisce, il quale la comanda sulla tua rete. Cora non è affiliata a Meross.

## Cosa ti serve {#what-you-need}

- Un Cora Max nella vasca, acceso e online.
- La ciabatta configurata prima nell'app Meross, su Wi-Fi a 2.4 GHz, la stessa rete usata dal tuo Cora Max. Un modello che funziona anche con Apple Home può essere anche in Apple Home. Va bene così.
- L'e-mail e la password del tuo account Meross.

## Aggiungere una ciabatta {#adding}

1. Vai su **Dispositivi → Aggiungi dispositivo → Altre marche → Meross**.
2. Accedi con il tuo account Meross. A Cora serve una sola volta, per ottenere la chiave che permette al tuo Cora Max di parlare con la ciabatta. La tua password non viene salvata. Se Meross chiede un codice, inseriscilo.
3. Scegli la ciabatta che Cora trova. Il tuo Cora Max la cerca da solo sulla tua rete, quindi non c'è nessun indirizzo da scrivere. Se non è nell'elenco, tocca **Cerca di nuovo**.
4. Indica cosa è collegato a ogni presa (**Pompa di risalita**, **Riscaldatore**, **Luce**, **Schiumatoio** o **Altro**) e dalle un nome. Le prese sono da **Switch 1** a **Switch 6**, più **USB**. Scegli la vasca una sola volta per tutta la ciabatta.
5. Quando dice che la ciabatta è pronta, ogni presa è nell'elenco delle prese della vasca.

## Comandarla e leggerla {#switching}

La pagina della ciabatta mostra il suo **Stato**: **Online**, **Modello**, **Firmware** e **Indirizzo IP**, e l'elenco delle sue prese con un interruttore acceso e spento per ciascuna. Tocca una presa per aprire la sua pagina: **Accendi** o **Spegni**, **Pausa per l’alimentazione** (solo pompa di risalita o schiumatoio, la presa si spegne per 10 minuti e Cora la riaccende) e **Cosa è collegato?**. Il menu a tre puntini ha **Rinomina**, **Impostazioni** (dove la sposti in un’altra vasca) e **Rimuovi dispositivo** (l'intera ciabatta). Sulla dashboard ogni presa ha il suo riquadro **Presa** che mostra **Accesa** o **Spenta**, non i watt. In **Dispositivi**, una ciabatta è una riga sotto **Alimentazione e prese**. Sotto ogni presa la pagina mostra la sua prossima programmazione, per esempio *Accesa alle 10:00*.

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
