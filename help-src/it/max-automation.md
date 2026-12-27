---
title: Scene su Cora Max
description: Crea, avvia, modifica ed elimina scene su Cora Max, da Impostazioni, Scene o da un riquadro scena sulla dashboard, con tutti i tipi di passo che una scena può contenere.
section: Cora Max
reviewed: 2026-12-23
order: 11
group: Alerts and automation
twin: mobile-automation
---

Una **scena** è un insieme salvato di azioni sull'attrezzatura che vengono eseguite insieme, per un tempo stabilito o finché non la fermi. Puoi creare, avviare e modificare scene su Cora Max. Le scene create sul telefono e su Cora Max sono le stesse.

Una scena non ha attivatori: la avvii tu, oppure la avvia un'automazione. Le regole del tipo "quando succede questo, fai quello" sono le **automazioni**, e puoi crearle anche su Cora Max. Le trovi in [Automazioni su Cora Max](/help/max-rules). La pagina del telefono le tratta entrambe: [Automazioni e scene](/help/mobile-automation).

![L'elenco delle scene su Cora Max, con un'etichetta filtro per ogni vasca e un pulsante Nuova scena](img/max-automation.webp "L'elenco delle scene, filtrato per vasca. Se non ci sono ancora scene, lo dice e propone Nuova scena.")

## Dove trovare le scene {#where-to-find-scenes}

**Impostazioni → Scene** apre l'elenco di tutte le scene di tutte le tue vasche. Se hai più di una vasca, c'è un'etichetta filtro per ognuna, più **Tutte le vasche**. Accanto c'è il riquadro **Automazioni**, che è l'elenco delle automazioni, non delle scene.

Tocca una scena per modificarla, oppure tocca **Nuova scena** per crearne una. Se hai più di una vasca e non è scelto nessun filtro, Cora Max chiede **Per quale vasca è questa scena?**

## Creare una scena {#building-a-scene}

**Come avvio Cora Assistant da un’automazione?** Aggiungi alla scena o all’automazione il passaggio **Avvia Cora Assistant**: avvia una sessione vocale sul tuo Cora Max.

![Un modulo Nuova scena vuoto su Cora Max](img/max-scene-builder.webp "Una nuova scena: un nome, Permanente o A tempo, Chiedi prima di eseguire, poi Aggiungi passo.")

1. Scrivi un **Nome scena**.
2. Tocca **Aggiungi passo** e scegli cosa fa il passo. Vedi i tipi di attrezzatura che ha una qualsiasi vasca su questo Cora Max. Per un passo su un dispositivo scegli il dispositivo tra tutte quelle vasche, elencato sotto il nome di ciascuna, così una scena può usare più vasche. Se una vasca non si può leggere, Cora Max dice *Impossibile controllare <vasca>.* e mostra **Riprova**. I tipi di passo sono:
   - **Controlla apparecchiatura Apex**: porta una presa Neptune Apex su **ON**, **OFF** o **AUTO**.
   - **Controlla un'apparecchiatura Red Sea**: scegli un **Dispositivo Red Sea** e cosa **Fai**. Vedi l'elenco qui sotto.
   - **Controlla una pompa Jecod o di movimento**: imposta flusso, modalità onda o frequenza di una pompa Jecod, accendila o spegnila, oppure **Pausa per l’alimentazione**. Il Cora Max nella vasca rimette la pompa com'era quando l'alimentazione finisce. Una pompa che comunica solo via Bluetooth non si può usare da una scena o da un'automazione.
   - **Avvia o termina un ciclo di alimentazione Apex**: scegli il **Ciclo** (Alimentazione A, B e così via) e **Avvia il ciclo di alimentazione**, oppure **Termina ora il ciclo di alimentazione**. L'Apex gestisce il timer e riprende da solo.
   - **Avvia un test Trident**: alcalinità, combinato o nutrienti. Ogni esecuzione consuma reagente.
   - **Dosa con una testa DŌS**: scegli la **Testa DŌS** e **Cosa fare**: **Dosa ora** (con una quantità), **Metti in pausa il programma della testa**, **Riprendi il programma della testa**, oppure **Imposta il volume del contenitore** (il volume ora nel contenitore e, se vuoi, la sua dimensione).
   - **Attendi prima del passo successivo**: fa una pausa fino a 60 secondi. Una scena può attendere 60 secondi in totale.
   - **Inviami una notifica**: una notifica push per te, con **Titolo** e **Messaggio** facoltativi.
   - **Avvia Cora Assistant**: avvia una sessione vocale su **Ogni Cora Max di questa vasca** o su **Questo Cora Max**. Viene proposto solo su una vasca che ha un Cora Max, e il Cora Max la avvia solo se la richiesta ha meno di 2 minuti.
   - **Leggi l'AquaWiz ora**: chiede all'AquaWiz KH Controller una lettura nuova, come **Leggi ora** sulla sua pagina. Legge al massimo una volta ogni 15 minuti per AquaWiz. Una scena o un'automazione eseguita prima salta la lettura.
   - **Avvia una scena**: avvia un'altra scena dall'interno di questa.
   - **Attiva o disattiva un'automazione o una scena**: accende o spegne un'altra automazione o scena.
   - **Crea un'attività di manutenzione**: mette un lavoro nell'elenco della manutenzione della vasca. Dagli un **Nome dell'attività**, oppure imposta come da fare un'attività esistente.
   - **Controlla una presa Meross**: scegli la **Presa** e impostala su **Accesa** o **Spenta**. Non ha una modalità automatica.
   - **Controlla una pompa di movimento Hydor**: imposta una modalità e un flusso, spegni, esegui il programma salvato o metti in pausa per l'alimentazione.
   - **Controlla un dispositivo EcoTech**: intensità o scena di una Radion, **Radion: luce lunare accesa o spenta**, dose Versa, **Versa: contenitore riempito** (porta la quantità rimasta al contenitore pieno e non dosa nulla, quindi usalo il giorno in cui lo riempi), **Versa: imposta la capacità del contenitore**, o ritorno alla programmazione.
   - **Controlla una plafoniera GNC**: **GNC: avvia un temporale** (da 1 a 60 minuti) o **GNC: ferma il temporale**.
   - **Controlla una plafoniera ATI Straton X**: scegli la plafoniera, poi **ATI: avvia Attenua, Foto o Pesci** (da 1 a 60 minuti), **ATI: torna alla programmazione**, **ATI: usa una programmazione** (una integrata o salvata), **ATI: imposta la luminosità** o **ATI: imposta l'orologio** (Cora Max porta la plafoniera sulla propria ora e fuso).
3. Aggiungi altri passi allo stesso modo. Puoi riordinarli o toglierli. Un passo che questa schermata non può modificare dice **Non modificabile qui**. Modificalo dal telefono.
4. Scegli quanto dura. **A tempo** dura i minuti che imposti in **Durata (minuti)**, da 1 a 1440. **Permanente** dura finché non la fermi. Quando una scena a tempo finisce, Cora rimette le sue prese com'erano. *Solo i passi di presa vengono ripristinati alla fine.*
5. Lascia attivo **Chiedi prima di eseguire** a meno che tu non sia sicuro che la scena non tocchi mai niente che meriti un secondo controllo.
6. Tocca **Salva**.

**Cosa può fare un passo Red Sea.** Viene elencato solo ciò che hanno i dispositivi della tua vasca:

- **ReefDose:** **dosa adesso**, **imposta dose giornaliera**, **programmazione attiva/disattivata**, **imposta volume bottiglia**, **ripristina la testina** (una regola lo fa al massimo una volta ogni 30 minuti).
- **ReefRun:** **pompa accesa/spenta**, **imposta velocità pompa** (dal 5 al 100 %), **controllo sensore**, **Over-Skim e bicchiere pieno**, **ripristina la pompa dopo un guasto**, e **annulla l’arresto di emergenza** (riavvia la pompa, e una regola lo fa al massimo una volta ogni 30 minuti).
- **ReefMat:** **avanza il rotolo**, **avanzamento automatico**, **riprendi dopo un inceppamento**, **sensore pulito**, **avanzamento programmato**. Una regola riprende il ReefMat al massimo una volta ogni 30 minuti.
- **ReefATO+:** **ATO: avvia un riempimento manuale**, **interrompi il riempimento**, **riempimento automatico**, **imposta volume del serbatoio**, **elimina guasto / riprendi**, e **rabbocco per un tempo scelto** (da 1 a 60 secondi, e Cora Max ferma la pompa quando il tempo scade).


:::note Dosi in una scena
Una testa Neptune DŌS è un passo di scena: usa **Dosa con una testa DŌS**. Lo è anche un passo **ReefDose: dosa adesso**, e ha il suo **Massimo per dose (mL)**. Lascialo vuoto per 10 mL. Una dose sopra quel tetto viene rifiutata, mai ridotta.

Ogni testa di dosaggio ha anche un limite giornaliero proprio per scene, automazioni e Cora Assistant, che viene applicato quando la scena viene eseguita: **Limite giornaliero per automazioni e Assistant** su una testa DŌS (10 mL al giorno se non lo cambi nelle impostazioni della testa) e **Dose giornaliera massima** su una testa ReefDose. Un passo che supererebbe il limite della sua testa viene rifiutato. Tieni attivo **Chiedi prima di eseguire** per qualsiasi scena che dosa.
:::


### Mettere tutto in pausa per l'alimentazione {#pause-for-feeding}

**Come metto tutto in pausa mentre do da mangiare?** Crea due scene e collegale ad Alimentazione.

1. Crea una scena per l'inizio del pasto. Falla **A tempo**, di qualche minuto più lunga di quanto ti serve di solito.
2. Aggiungi i passi: metti le pompe in modalità alimentazione, imposta su **Spenta** lo schiumatoio e le altre prese che non vuoi in funzione, e avvia un ciclo di alimentazione Apex se hai un Apex.
3. In **Mostra nel menu Alimentazione**, scegli **Inizio pasto**.
4. Crea una seconda scena che riaccende tutto, e per quella scegli **Fine pasto**.
5. Scorri verso l'alto sulla dashboard e tocca la scena di inizio. Quando hai finito, tocca la scena di fine.

Una scena può avviare e terminare una pausa ReefRun (pompa spenta e accesa) e un ciclo di alimentazione Apex. Può fare lo stesso con EcoTech e Hydor. Un'alimentazione Jecod termina da sola dopo il tempo impostato.

:::warning Riaccendi la pompa di risalita e il riscaldatore
Se **Inizio pasto** spegne la pompa di risalita o il riscaldatore, **Fine pasto** deve riaccenderli. Per una presa Apex, rimettila su **Auto**. Tieni la scena **Inizio pasto** **A tempo**: quando il tempo scade, Cora ripristina da sola le prese. Il resto dell'attrezzatura resta come l'ha lasciato la scena, quindi **Fine pasto** deve comunque riavviarlo.
:::

## Avviare una scena {#running-a-scene}

Le scene compaiono come riquadri sulla dashboard. Tocca **Esegui** per avviarne una.

Se la scena chiede conferma prima di partire, Cora Max elenca prima cosa sta per fare, una riga per passo. Leggila, poi avviala o annulla.

Mentre una scena a tempo è in corso, il suo riquadro fa il conto alla rovescia fino alla fine e mostra **Ferma** se vuoi terminarla prima. Il riquadro di una scena permanente la mostra in corso finché non tocchi **Ferma**. Quando una scena finisce o la fermi, il riquadro mostra **Ripristino…** mentre Cora rimette a posto l'attrezzatura.

Avviare o fermare una scena passa da Cora Cloud, come qualsiasi altro comando. Trovi il risultato nel [Registro attività](/help/max-activity).

Puoi anche avviare una scena a voce: *"Avvia la scena cambio acqua."* Il blocco bambini la impedisce come ogni altro controllo. Altrimenti usa il riquadro, **Impostazioni → Scene**, oppure il telefono.

Se una scena non parte o non si ferma, dai un'occhiata a [Risoluzione dei problemi](/help/troubleshooting).

:::note Il blocco bambini vale anche per le scene
Mentre il [Blocco bambini](/help/max-settings#child-lock) tiene bloccato lo schermo, non puoi avviare, fermare o modificare una scena da lì, proprio come per tutti gli altri comandi.
:::

Un passaggio che fallisce o che dovrebbe aspettare non resta in sospeso. Scade subito, l'esecuzione viene registrata come non riuscita e ricevi una notifica che indica l'automazione, il passaggio e il motivo. Un passaggio fallisce, per esempio, se il suo dispositivo è offline, se nessun Cora Max può eseguirlo, se il dispositivo lo rifiuta o non risponde, oppure se un riscaldatore o un refrigeratore è stato commutato un attimo fa. Per un passaggio su una vasca rimossa non ricevi notifiche.

## Modificare o eliminare una scena {#editing-or-deleting-a-scene}

Per cambiare una scena, aprila da **Impostazioni → Scene** oppure tieni premuto il suo riquadro sulla dashboard. Cambia quello che ti serve e tocca **Salva**. Per toglierla, tocca **Elimina scena**. Non si può annullare.

:::note Un Cora Max più vecchio può avviare una scena ma non modificarla
Le versioni più vecchie di Cora Max mostrano e avviano comunque tutte le scene, ma non possono cambiarle. Aggiorna Cora Max ([Aggiornamenti e ripristino](/help/max-updates)), oppure modifica la scena dal telefono.
:::
