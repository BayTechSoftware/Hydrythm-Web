---
title: Automationen auf Cora Max
description: Automationen auf Cora Max anlegen, einschalten, bearbeiten und löschen: Auslöser, Bedingungen, Wenn- und Jederzeit-Zweige, Schritte, Zeiten und Verlauf.
section: Cora Max
reviewed: 2026-12-22
order: 12
group: Alerts and automation
twin: mobile-automation
---

Eine **Automation** ist eine Regel, die Cora für dich ausführt: *Wenn das passiert, prüf jenes und tu dann dies.* Du kannst Automationen auf Cora Max genauso anlegen und bearbeiten wie auf deinem Handy. Es sind dieselben Automationen, im ganzen Konto geteilt: Eine, die du auf Cora Max anlegst, erscheint in Cora Mobile, und umgekehrt.

Automationen sind nicht dasselbe wie Szenen. Eine Szene ist eine gespeicherte Gruppe von Aktionen, die du auf Abruf oder nach Zeitplan startest, und sie hat keinen Auslöser. Eine Automation hat Auslöser und kann eine Szene als einen ihrer Schritte starten. Szenen findest du unter [Szenen auf Cora Max](/help/max-automation). Die Handy-Seite behandelt beides: [Automationen und Szenen](/help/mobile-automation).

:::warning Regeln wirken auf echte Ausrüstung
Schaltet eine Automation eine Pumpe, schaltet die Pumpe auch dann, wenn niemand auf den Bildschirm schaut. Bau eine Automation nach der anderen und prüf im **Verlauf**, was sie getan hat, bevor du die nächste hinzufügst.
:::

## Wo du sie findest {#where-to-find-them}

Öffne **Einstellungen** und tippe auf die Kachel **Automationen**. Die Kachel **Szenen** daneben ist die getrennte Liste der Szenen.

Die Liste zeigt jede Automation jedes Beckens in deinem Konto. Hast du mehr als ein Becken, gibt es für jedes einen Filter-Chip und dazu **Alle Becken**.

Jede Zeile zeigt:

- den Namen der Automation
- eine einzeilige Zusammenfassung ihres ersten Auslösers, mit zum Beispiel **+2 weitere**, wenn sie noch andere hat
- **Zuletzt gelaufen** mit der Zeit, oder **Noch nicht gelaufen**
- einen Schalter, der sie ein- oder ausschaltet, ohne sie zu öffnen

Tippe auf eine Zeile, um sie zu bearbeiten. Solange es noch keine gibt, steht dort *Noch keine Automationen. Eine Automation führt ihre Schritte von selbst aus, sobald einer ihrer Auslöser anspricht.*

Tippe auf **Neue Automation**, um eine anzulegen. Hast du mehr als ein Becken und ist kein Beckenfilter gewählt, fragt Cora Max zuerst **Für welches Becken sind die Schritte?** Ein Schritt für ein Gerät folgt trotzdem dem Becken dieses Geräts, du kannst also Geräte aus jedem Becken auf diesem Cora Max nutzen.

## Eine Automation anlegen {#building}

Der Editor heißt **Neue Automation**, bei einer bestehenden **Automation bearbeiten**. Von oben nach unten hat er:

1. **Name.** Tippe auf das Namensfeld (**Gib der Automation einen Namen**) und gib einen Namen ein. Er ist Pflicht.
2. **An.** Ein Schalter. Schalte ihn aus, um die Automation zu behalten, ohne sie auszuführen.
3. **Wenn.** Ein oder mehrere Auslöser. *Jeder dieser Auslöser startet die Automation.* Tippe auf **Auslöser hinzufügen**.
4. **Wenn.** Der erste Block aus Bedingungen und Schritten. Tippe auf **Sonst wenn hinzufügen**, um darunter einen weiteren Block anzulegen.
5. **Pause zwischen Läufen** und **Aktive Zeit**.

Tippe unten auf **Speichern**. Cora Max sagt **Automation gespeichert.** und geht zurück zur Liste. **Abbrechen** verlässt den Editor ohne Speichern. Fehlt etwas, sagt dir Cora Max, was: *Gib der Automation einen Namen.*, *Füge mindestens einen Auslöser hinzu.* oder *Füge mindestens einen Schritt hinzu.*

## Was eine Automation wecken kann {#triggers}

Tippe auf **Auslöser hinzufügen**. Wähl eine **Art**, füll die Felder aus und tippe auf **Hinzufügen**. Du kannst mehrere Auslöser hinzufügen. Hast du mehr als ein Becken, fragt ein Auslöser, der ein Becken abliest, auch nach dem **Becken**.

| Auslöser | Löst aus, wenn |
|---|---|
| **Wenn sich ein Messwert ändert** | Ein **Messwert** einen Wert überschreitet, den du festlegst. Wähl die **Richtung**: **Steigend**, **Fallend** oder **Jede Änderung** |
| **Wenn ein Alarm auslöst** | Ein Alarm **Ausgelöst** oder **Aufgehoben** wird, oder beides, festgelegt unter **Wenn er**. Welchen Alarm, wählst du unter **Alarm**, wie die nächste Tabelle zeigt |
| **Zu einer Uhrzeit** | Eine **Uhrzeit** an den **Tagen**, die du wählst (keiner gewählt heißt jeden Tag). Sie läuft in deiner eigenen Zeitzone |
| **Wenn ein Cora Gerät offline oder online geht** | Ein Cora Gerät (wähl es unter **Gerät**) **Offline** geht, wieder **Online** kommt oder beides, festgelegt unter **Wenn es** |
| **Wenn sich eine Steckdose ein- oder ausschaltet** | Eine Steckdose schaltet, egal wer sie geschaltet hat. Wähl die **Steckdose** (aus jedem Becken auf diesem Cora Max) und die **Änderung**: **Schaltet sich ein**, **Schaltet sich aus** oder **Schaltet sich ein oder aus** |
| **Wenn eine Fütterung startet** | Am Becken eine Fütterung beginnt. Wähl **Fütterung von**: **Jede Fütterung**, **Neptune Apex Fütterungszyklus**, **Jecod Pumpen-Fütterung** oder **Eine von Cora gestartete Fütterung** (aus Cora Mobile, einer Automation oder Cora Assistant). Damit schaltest du bei jeder Fütterung eine Pumpe oder einen Abschäumer aus |

**Wenn sich eine Steckdose ein- oder ausschaltet** läuft, wenn Cora die Änderung an der Steckdose sieht, es kann also etwas nach dem Schalten kommen. Wechselt eine Steckdose zwischen Auto und manuell, ohne zu schalten, zählt das nicht. Eine Automation, die dieselbe Steckdose schaltet, die sie beobachtet, wartet mindestens 2 Minuten, bevor sie erneut laufen kann. Gibt es nichts zu wählen, steht dort *Noch keine Steckdose zum Beobachten.*
Das funktioniert auch für Meross-Steckdosen. Apex-Steckdosen sind für alle offen.

:::tip Erfahre es, wenn ein Cora Gerät wegfällt
Eine Automation mit **Wenn ein Cora Gerät offline oder online geht** und dem Schritt **Mir eine Benachrichtigung senden** sagt dir, wenn das Cora Max, das deine Ausrüstung abfragt, Strom oder WLAN verliert. Für Ausrüstung einer anderen Marke (Neptune Apex, Red Sea und so weiter) wähl **Wenn ein Alarm auslöst** und dann **Ein Gerät meldet sich nicht mehr**.
:::

### Welcher Alarm {#which-alert}

Bei **Wenn ein Alarm auslöst** bietet die Liste **Alarm** an:

| Auswahl | Was sie abdeckt |
|---|---|
| **Jeder Alarm** | Jeder Alarm am Becken |
| **Leck** | Ein Leckalarm |
| **Grenzwert** | Ein Messwert außerhalb seines gesunden Bereichs |
| **Änderungsrate** | Ein Messwert, der sich schneller ändert, als du erlaubst |
| **Ein Gerät meldet sich nicht mehr** | Ein Gerät ist verstummt. Wähl die Geräteart, zum Beispiel Neptune Apex, Red Sea oder AquaWiz. Cora nutzt denselben Alarm *meldet sich nicht mehr* wie unter [Warnungen](/help/mobile-alerts#stopped-reporting), die Wartezeit davor ist also deine eigene Alarmeinstellung |
| **Irgendein Geräteproblem** | Eines der Probleme aus der nächsten Liste |
| **Ein bestimmtes Geräteproblem** | Ein Problem, das du aus der nächsten Liste wählst |
| **Ein Alarm zu einem Messwert** | Ein Alarm zu einem einzelnen Messwert, den du wählst |

Skimmer Watch bringt zwei weitere Auswahlen: **Abschäumerbecher voll** und **Abschäumerleistung geändert**. Bei **Ein Gerät meldet sich nicht mehr** siehst du außerdem EcoTech (Netzwerk, Lampe, Dosierer), Kamera, Inkbird, Hydor, GNC und ATI.

Diese Geräteprobleme kannst du wählen:

- **Trident-Störung** und **Trident-NP-Störung**
- **DŌS-Kopf angehalten**, **DŌS-Dosis ausgelassen**, **DŌS-Dosierstörung** und **DŌS-Wasserwechsel: Zu- und Ablauf weichen ab**
- Eine Störung einer Jecod Strömungspumpe
- **AquaWiz-Pumpenstörung**, **AquaWiz-Wasserstand**, **AquaWiz-pH-Sonde ausgefallen** und **AquaWiz-pH-Sonde bald verbraucht**
- **ReefATO+-Störung**, **ReefMat-Störung**, **ReefDose-Störung** und **ReefRun-Störung**
- **EcoTech-Gerätestörung**, **EcoTech-Leuchte zu heiß** und **EcoTech-Uhr geht falsch**
- **GNC-Leuchte zu heiß**
- **ATI Straton zu heiß** und **Uhr der ATI Straton geht falsch**
- **Versa nach einer Fütterung noch pausiert**

## Bedingungen {#conditions}

Bedingungen entscheiden, ob die Schritte eines Blocks laufen. Tippe unter **Wenn** (oder **Sonst wenn**) auf **Bedingung hinzufügen**, wähl eine **Art** und füll sie aus. Bei einem Gerät oder einer Steckdose wählst du das Gerät selbst, aus jedem Becken auf diesem Cora Max, aufgelistet unter dem Namen jedes Beckens. Kann ein Becken nicht gelesen werden, sagt Cora Max *<Becken> konnte nicht geprüft werden.* und zeigt **Erneut versuchen**.

| Bedingung | Prüft |
|---|---|
| **Messwert über oder unter einem Wert** | Einen **Messwert**, mit **Vergleich** und einem **Wert** |
| **Messwert innerhalb oder außerhalb eines Bereichs** | Einen **Messwert** gegen **Min** und **Max**. Schalte **Innerhalb des Bereichs** ein für "zwischen", aus für "außerhalb". Min muss kleiner als Max sein |
| **Alarm aktiv oder aufgehoben** | Ob ein **Alarm** gerade aktiv ist (**Ist aktiv**) oder nicht |
| **Apex Steckdose ist an oder aus** | Eine Apex-**Steckdose**, **Ist an** oder aus |
| **Eine Meross-Steckdose ist an oder aus** | Diese Steckdose, an oder aus |
| **Cora Gerät ist online oder offline** | Ein **Gerät**, **Ist online** oder offline |
| **Gerät läuft, füllt nach, füttert, ist pausiert oder in einem Modus** | Wähl **Gerät und Zustand**, dann ob es in diesem Zustand ist oder nicht. Die Zustände sind **Läuft**, **Füllt nach**, **Fütterungsmodus an** und **Pausiert**, jeweils mit dem Gegenteil. Ein Gerät, das sich zuletzt nicht gemeldet hat, gilt als unbekannt, und die Bedingung ist dann nicht erfüllt. Meldet kein Gerät am Becken, was es gerade tut, steht in der Liste *Kein Gerät in diesem Becken meldet bisher, was es gerade tut.* |
| **Uhrzeit** | Ein Zeitfenster, **Von** und **Bis**. Die beiden Zeiten müssen verschieden sein |

Hat ein Block mehr als eine Bedingung, wähl, wie sie zusammenspielen: **Alle davon** oder **Eine davon**.

Eine Gerätezustand-Bedingung deckt auch einen ATI-Straton-Controller in einem zeitlichen Modus ab (**In einem zeitlichen Modus**, oder **Im Modus Dimmen**, **Im Modus Foto** und so weiter).

## Wenn, Sonst wenn und Jederzeit {#branches}

Eine Automation kann in verschiedenen Fällen verschiedene Dinge tun. Ihr erster Block ist **Wenn**. Tippe auf **Sonst wenn hinzufügen**, um darunter einen weiteren Block anzulegen. Cora führt den ersten Block aus, dessen Bedingungen zutreffen, und keinen weiteren.

- **Sonst wenn hinzufügen** ist ausgegraut, solange **Wenn** keine Bedingung hat: *Füge Wenn eine Bedingung hinzu, bevor du einen weiteren Zweig hinzufügst.*
- Der letzte Block darf ohne Bedingung sein. Er heißt **Sonst** und läuft, wenn kein Block darüber gepasst hat. Nur der letzte Block darf ohne Bedingung sein: *Nur der letzte Zweig darf ohne Bedingung sein. Füge eine Bedingung hinzu oder entferne die Zweige danach.*
- Tippe auf den Mülleimer an einem Block, um ihn zu entfernen (**Diesen Zweig entfernen**). Der Block **Wenn** lässt sich nicht entfernen.
- Jeder Block mit Bedingungen braucht mindestens einen Schritt: *Jeder Zweig mit Bedingungen braucht einen Schritt. Füge einen hinzu oder entferne den Zweig.*

### Jederzeit {#anytime}

Hat eine Automation nur einen Block, zeigt **Wenn** einen Chip **Jederzeit**. Wählst du ihn, hat der Block keine Bedingung: *Die Schritte laufen jedes Mal, wenn der Auslöser eintritt.* Hatte der Block schon Bedingungen, fragt Cora Max zuerst **Die Bedingungen dieses Zweigs entfernen?**, und die Taste **Bedingungen entfernen** bestätigt es. Tippe auf **Bedingung hinzufügen**, um zu einem normalen **Wenn** zurückzukehren.

## Schritte {#steps}

Tippe unter **Dann** auf **Schritt hinzufügen**, um zu wählen, was die Automation tut. Ein Schritt tut eine Sache, und sie laufen der Reihe nach. Die Schritte sind dieselben wie in einer Szene, und du siehst nur die Arten von Ausrüstung, die deine Becken auf diesem Cora Max haben. Alle sind unter [Szenen auf Cora Max](/help/max-automation#building-a-scene) aufgelistet.

An jedem Schritt:

- Die Pfeile schieben ihn nach oben oder unten, das Kreuz entfernt ihn.
- Das Filtersymbol ist **Nur wenn**. Tippe darauf, um genau diesem Schritt eine eigene Bedingung zu geben. Der Schritt zeigt dann **Nur wenn** und die Bedingung. Ohne Bedingung steht dort **Läuft immer**. Im **Nur wenn** eines Schritts kannst du auch prüfen, wie ein früherer Schritt lief (**Wie ein früherer Schritt lief**, mit **Hat geklappt**, **Fehlgeschlagen** oder **Übersprungen**): "versuch das, und wenn es nicht geklappt hat, mach stattdessen jenes".

Ein auf dem Handy angelegter Schritt, den Cora Max nicht bearbeiten kann, zeigt **Hier nicht bearbeitbar**. Er läuft trotzdem. Bearbeite ihn auf dem Handy.

:::warning Eine Dosierung lässt sich nicht rückgängig machen, und sie ist begrenzt
Eine Dosierung bekommst du nicht mehr aus dem Becken heraus. Jeder Dosierkopf hat sein eigenes Tageslimit für Automationen, Szenen und Cora Assistant: **Tageslimit für Automationen und den Assistant** an einem Neptune DŌS-Kopf (10 mL am Tag, solange du es nicht in den Einstellungen des Kopfes änderst) und **Maximale Tagesdosis** an einem ReefDose-Kopf. Ein Schritt, der das Limit seines Kopfes überschreiten würde, wird beim Ausführen abgelehnt. Niemand ist da, um es zu bestätigen, prüf also das Limit, bevor du eine Dosier-Automation anlegst.
:::

## Wann sie laufen darf {#when-it-may-run}

- **Pause zwischen Läufen** verhindert, dass eine Automation zu schnell wieder auslöst. Tippe darauf und gib die Minuten zwischen den Läufen ein, von 0 bis 1440. Sie beginnt bei 10 Minuten.
- **Aktive Zeit** beschränkt sie auf ein Zeitfenster, zum Beispiel nur tagsüber. Tippe darauf und wähl dann Beginn und Ende (**Von** und **Bis**). Sie müssen verschieden sein. Die Voreinstellung ist **Den ganzen Tag**. Das Kreuz daneben stellt sie wieder auf **Den ganzen Tag**.

Ein Auslöser, der während der Pause oder außerhalb der aktiven Zeit eintritt, führt die Schritte nicht aus. Der Verlauf hält ihn als *Nicht gelaufen: Cora hat es zurückgehalten* fest.

## Verlauf {#run-history}

Öffne eine Automation und tippe in der oberen Leiste auf das Uhrsymbol (**Verlauf**), um zu sehen, was sie getan hat. Jeder Lauf zeigt:

- die Zeit, zu der er begann
- das Ergebnis: **3 erledigt, 0 fehlgeschlagen, 1 übersprungen**, oder **Läuft gerade**, solange er noch läuft
- **Zweig 2** und so weiter, wenn die Automation mehr als einen Block hat, damit du siehst, welcher Block lief
- bei einem übersprungenen Schritt, welcher Schritt und warum (zum Beispiel *seine Bedingung war nicht erfüllt*)

Ein zurückgehaltener Lauf zeigt **Nicht gelaufen: Cora hat es zurückgehalten**. Gibt es noch keine Läufe, steht dort **Noch keine Läufe.** Lässt er sich nicht laden, siehst du **Der Verlauf konnte nicht geladen werden.** und **Erneut versuchen**.

Ein Schritt, der fehlschlägt oder warten müsste, bleibt nicht offen. Er verfällt sofort, der Lauf wird als fehlgeschlagen festgehalten, und du bekommst eine Benachrichtigung, die die Automation, den Schritt und den Grund nennt. Ein Schritt scheitert zum Beispiel, wenn sein Gerät offline ist, kein Cora Max ihn ausführen kann, das Gerät ihn ablehnt oder nicht antwortet oder ein Heizer oder Kühler gerade erst geschaltet wurde. Jede Aktion, die eine Automation ausführt, wird mit **Automationsregel** als Auslöser unter [Aktivitätsprotokoll](/help/max-activity) festgehalten.

## Eine Automation ausschalten oder löschen {#turning-off-or-deleting}

Um eine zu pausieren, schalte ihren Schalter in der Liste aus, oder **An** im Editor. Ihre Einstellungen bleiben erhalten. Um sie zu entfernen, öffne sie und tippe auf den Mülleimer (**Automation löschen**). Cora Max fragt **Diese Automation löschen?** und sagt *Sie läuft dann nirgends mehr. Das lässt sich nicht rückgängig machen.*

## Automationen, Szenen und Kindersicherung {#scenes-and-child-lock}

- Eine Automation kann mit dem Schritt **Eine Szene starten** eine Szene starten und mit **Eine Automation oder Szene ein- oder ausschalten** eine andere Automation oder Szene ein- oder ausschalten. Auch eine Szene kann diese beiden Schritte enthalten. Eine Szene, die sich selbst aufruft, führt Cora nicht aus.
- Solange die [Kindersicherung](/help/max-settings#child-lock) den Bildschirm gesperrt hat, wird jede Berührung ignoriert, du kannst also dort keine Automation öffnen, ändern oder schalten, wie bei jeder anderen Steuerung. Entsperre ihn zuerst. Automationen laufen weiter, während der Bildschirm gesperrt ist.
