---
title: Guida ai widget
description: Tutti i widget della dashboard di Cora Mobile, dagli stili numerici, indicatori e grafici ai riquadri combinati, di dosaggio, delle prese e dei dispositivi.
section: Cora Mobile
reviewed: 2026-12-22
order: 9
group: Your dashboard
---

Un widget è un riquadro della dashboard e mostra una cosa sola. Questa pagina passa in rassegna ogni tipo e cosa puoi impostarci.

I widget si aggiungono e si dispongono nell'[editor della dashboard](/help/mobile-dashboard-editing). Lì tocca un widget per aprirne le impostazioni: **Tipo** e **Parametro** per un parametro, la presa o il dispositivo per gli altri, poi **Larghezza** e **Altezza**, e **Intervallo di tempo** per un grafico.

![Il pannello delle impostazioni di un widget in Cora Mobile](img/mobile-widget-config.webp "La metà inferiore delle impostazioni di un widget: parametro, larghezza, altezza e intervallo di tempo, poi Rimuovi e Fatto.")

## I tipi di widget {#the-widget-types}

| Tipo | Cosa mostra |
|---|---|
| **Essenziale**, **Intervallo**, **Andamento**, **Variazione**, **Dettagliato** | Una lettura come numero, in cinque stili |
| **Indicatore** | La lettura su una scala |
| **Grafico** | Una tendenza nel periodo che scegli |
| **Stato** | La lettura come semplice testo |
| **Combinato** | Più letture in un solo riquadro |
| **Dosaggio** | Le tue teste di dosaggio in un solo riquadro |
| **Presa** | Un comando a tre posizioni: Auto, Off, On |
| **Meross** | Una presa Meross: Accesa o Spenta e la prossima programmazione |
| **ReefBeat** | Un'unità Red Sea, con il suo riepilogo |
| **Modulo Apex** | Un modulo Apex installato, come un Trident o un DŌS |
| **Jecod** | Una pompa Jecod, con modalità e intensità |
| **Hydor** | Una pompa Hydor Koralia, con l'ultima impostazione di Cora |
| **Radion** | Una luce EcoTech Radion, una rete Radion collegata, una luce GNC o una luce ATI Straton X |
| **Versa** | Una pompa dosometrica EcoTech Versa, con le sue teste |
| **Telecamera** | Una vista in diretta da una delle tue telecamere, larga fino a tre colonne e alta due righe |

I riquadri elencati dopo **Presa** sono riquadri **dispositivo**. Ognuno appartiene a un apparecchio invece che a un parametro, e mostra quello che l'unità riporta. Cora Max ha anche un riquadro **Scena**, che aggiungi su Cora Max. Vedi [Modificare la dashboard di Cora Max](/help/max-dashboard-editing).

Vedi questi riquadri solo quando hai il dispositivo. I riquadri Radion, Versa, Hydor, GNC e ATI si aggiungono da **Luce**, **Pompa di movimento**, **Pompa**, **Schiumatoio** o **Dosatore** nell'editor della dashboard. Una presa Meross si aggiunge con **Presa**.

## Dimensioni {#sizing}

**Larghezza** e **Altezza** possono essere ciascuna **1×** o **2×**, quindi un widget è largo una o due celle e alto una o due celle. I riquadri **Combinato** e **Dosaggio** possono essere larghi quanto la dashboard. Una telecamera può essere larga fino a **3×**. I riquadri Grafico e combinati sono larghi almeno due celle.

## Cosa mostra un widget di parametro {#what-a-parameter-widget-shows}

Un riquadro di parametro mostra il nome del parametro e l'ultimo valore. Una lettura nell'intervallo non ha nessun segnale di attenzione. Una che va guardata fa diventare il riquadro ambra o rosso e dice perché, per esempio **Vicino al limite** o **Sopra il target**. Vedi [I colori](/help/mobile-dashboard#colours).

Quando una lettura ha più di 15 minuti, il riquadro mostra anche la sua età, come `1h` o `2d`. Di più in [Leggere la dashboard](/help/mobile-dashboard#how-to-read-a-parameter-widget).

Un widget di parametro non ha un'impostazione di intervallo o di fonte sua. L'intervallo viene dalle soglie di avviso della vasca (tieni premuto il widget sulla dashboard), e la fonte da [Mappatura parametri](/help/mobile-probes). Tocca il widget sulla dashboard per vedere lo storico completo, tutte le fonti che lo riportano e la tua fascia di avviso.

## Riquadri numerici {#value}

Un riquadro numerico mostra la lettura in caratteri grandi. Scegli uno stile:

| Stile | Cosa aggiunge al numero |
|---|---|
| **Essenziale** | Niente. Solo il valore e l'eventuale avviso |
| **Intervallo** | Una barra che mostra dove sta il valore rispetto al tuo obiettivo |
| **Andamento** | Di quanto si è mosso e un piccolo grafico |
| **Variazione** | La variazione in grande, e il valore da cui è partito |
| **Dettagliato** | Un grafico più grande con minimo, massimo, media e obiettivo |

I test e i risultati di laboratorio si confrontano con il test precedente. Sonde e tester automatici si confrontano con 24 ore prima.

Un riquadro piccolo mostra meno. **Dettagliato** ha bisogno di un riquadro largo due celle e alto due, e dove non c'è spazio si presenta come **Andamento**. Anche **Intervallo** si presenta come **Andamento** quando non c'è un intervallo. Su un riquadro stretto, come in una dashboard a 4 colonne, potresti vedere solo nome, valore e unità.

## Indicatore {#gauge}

Un indicatore mostra dove sta il valore su una scala. Un riquadro grande disegna un arco con il valore al centro. Un riquadro piccolo mostra il valore con una barra sottile sotto. Alla fine della scala compaiono segni rossi quando il valore è vicino a quel limite o lo supera. Senza un intervallo non c'è nessun segno.

Usalo per i parametri che gestisci attivamente, come alcalinità, pH, salinità o temperatura.

## Grafico {#graph}

Un grafico è una piccola linea di andamento nel periodo che scegli: 1h, 6h, 24h, 7g, 30g o 1a. Segna il massimo e il minimo e indica il valore attuale.

Per un parametro che misuri con i test (con un Trident o un kit), la linea unisce i tuoi test reali. Se nel periodo c'è un solo test, la linea arriva dal test precedente, e non ci sono massimo e minimo. Se nel periodo non c'è nessun test, o non c'è niente di precedente a cui collegare un test isolato, il riquadro mostra **Raccolta in corso…** al posto della linea.

Usalo per tutto quello che si muove, come il pH durante il giorno, la temperatura in un'ondata di caldo o l'alcalinità tra un dosaggio e l'altro.

Un grafico è sempre largo **almeno due celle**. Una linea schiacciata in una cella non dice niente, quindi l'editor non te lo permette.

:::note Scegli il periodo adatto al parametro
Il pH oscilla con un ciclo giornaliero, quindi con 24 ore ne vedi l'andamento. L'alcalinità si muove nell'arco di giorni, quindi 7 o 30 giorni ti dicono molto di più.
:::

## Stato {#status}

Mostra la lettura come semplice testo. Quando va guardata dice **Vicino al limite** o **Fuori range**. Usalo per un parametro che non ha un intervallo utile per un indicatore.

## Combinato {#combined}

Un solo riquadro per più letture. Tocca una lettura per aprirne lo storico.

- **Chimica**: alcalinità, calcio e magnesio.
- **Nutrienti**: nitrati e fosfati.
- **Temperatura**: le ultime 24 ore, con una riga sotto il grafico che mostra quando erano accesi riscaldatore, refrigeratore o ventola. Controlla sotto **Riscaldamento e raffreddamento** nelle impostazioni del riquadro che ogni presa abbia il nome giusto.
- **pH e CO₂ ambiente**: entrambi su un solo grafico. È disponibile quando la vasca misura la CO₂ ambiente.

## Dosaggio {#dosing-tile}

Un solo riquadro per le teste di dosaggio della vasca, dai tuoi Apex DŌS, ReefDose o dosatori Jecod.

- Una barra piena è ciò che la pompa dichiara di aver erogato.
- Un segno nero mostra dove dovrebbe essere arrivata la programmazione a quest'ora.
- Una barra vuota tratteggiata vuol dire che la pompa dosometrica non riporta le erogazioni. Una dose prevista non viene mai mostrata come erogata.

Il blu vuol dire in linea con la programmazione, l'ambra che sta per finire il liquido, e il rosso una dose saltata, un contenitore vuoto o un guasto. Il riquadro scrive il motivo. Mostra anche la prossima dose e quanto resta, dove la pompa lo riporta.

Il riquadro mostra solo quello che la pompa dichiara. Non può sapere se il liquido è davvero arrivato in vasca, quindi controlla i contenitori e testa l'acqua come sempre.

Nelle impostazioni del riquadro puoi ordinare le teste e nasconderne alcune.

## Presa {#outlet}

È un interruttore a tre posizioni per una presa, per esempio una presa Apex: **Auto**, **Off** e **On**. Scegli tu quale presa comanda.

- **Auto** restituisce la presa a quello che la gestisce di solito. Può essere una programmazione, una regola o il controller a cui appartiene.
- **Off** e **On** sono comandi manuali. Restano finché non li cambi tu.

:::warning I comandi manuali non scadono
Off vuol dire spento finché non la rimetti su Auto. Se spegni una pompa di risalita per lavorare in vasca, rimettila su Auto quando hai finito. Cora non lo fa al posto tuo.
:::

## ReefBeat {#reefbeat}

È un riquadro per un intero apparecchio. Mostra il riepilogo dell'unità invece di un singolo parametro, per esempio stato e serbatoio di un ATO, le teste di una pompa dosometrica o quanti giorni restano al rotolo di un ReefMat. Scegli tu quale dispositivo mostra.

Quali dispositivi possono avere un riquadro dipende da cosa hai collegato. Vedi [Collegare la tua attrezzatura](/help/mobile-connections).

## Riquadri delle pompe dosometriche {#doser-tiles}

Il riquadro di una pompa dosometrica (un Apex DŌS, un EcoTech Versa o un ReefDose) mostra una riga per testa. Il nome di una testa non viene mai rimpicciolito sotto una dimensione leggibile. Su un riquadro alto la riga occupa due linee, con il nome sulla prima e quello che resta sulla seconda, per esempio *40g* e *2,8 L*. Su un riquadro basso la linea di dettaglio viene tolta e il nome resta leggibile.

Imposta cosa viene prima con **Mostra il rimanente come**: **Giorni** o **Millilitri (mL)**. Una testa ReefDose senza un nome suo viene mostrata con il nome del dispositivo seguito da "testa" e dal suo numero. Il riquadro di una pompa dosometrica Jecod è in sola lettura e mostra il piano giornaliero, perché Jecod non riporta quanto resta nel flacone.

Una base Versa con più di una testa, come una VX-4, può essere un solo riquadro, come un ReefDose. Nell'editor, sotto **Dosatore**, scegli la voce con il nome della base e il numero delle sue teste, per esempio *Base Versa (4 teste)*. Il riquadro mostra il nome della base e una riga per testa: quanto resta, e quanto la testa ha dosato oggi rispetto al suo obiettivo, per esempio *5 / 12 mL*. L'obiettivo è la programmazione del giorno della testa. Un badge accanto al nome conta le teste da controllare. Tocca una testa per aprirne la pagina.
