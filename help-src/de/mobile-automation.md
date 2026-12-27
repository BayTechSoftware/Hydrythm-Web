---
title: Automationen und Szenen
description: Cora von selbst handeln lassen, wenn ein Messwert, eine Warnung, eine Fütterung, eine Uhrzeit oder ein Gerät offline geht, und Aktionen zu Ein-Tipp-Szenen bündeln.
section: Cora Mobile
reviewed: 2026-12-23
order: 26
group: Alerts and automation
twin: max-automation
---

Eine Automation ist eine Regel, die Cora für dich ausführt: *Wenn das passiert, prüf jenes und tu dann dies.* Eine Szene fasst mehrere Aktionen zu einer Sache zusammen, die du startest, wann du willst.

Öffne die **Einstellungen** und tippe auf die Kachel **Automationen**. Szenen haben eine eigene Seite: Tippe auf die Kachel **Szenen**. Beide findest du auch auf dem Dashboard unter **Mehr für dieses Becken → Steuerung**.

![Der Automationsbildschirm in Cora Mobile](img/mobile-automation.webp "Jede Regel hat ihren eigenen Schalter.")

**Automationen** und **Szenen** sind zwei getrennte Seiten, mit einer Taste **Neue Automation** oder **Neue Szene**. Jede Regel zeigt eine einzeilige Zusammenfassung, einen Schalter zum Aktivieren und ein Menü zum **Bearbeiten** oder **Löschen**. Bei einer Regel, die noch nicht gelaufen ist, steht das dabei.

:::warning Regeln wirken auf echte Ausrüstung
Schaltet eine Regel eine Pumpe, schaltet die Pumpe auch dann, wenn du nicht hinschaust. Bau eine Regel nach der anderen und prüf, ob sie tut, was du erwartest, bevor du die nächste hinzufügst.
:::

## Wie eine Regel aufgebaut ist {#shape}

Jede Automation hat drei Teile.

- Der Auslöser weckt sie.
- Die Bedingungen müssen außerdem zutreffen.
- Die Aktionen sind das, was sie dann der Reihe nach tut.

![Ein leeres Formular Neue Automation in Cora Mobile](img/mobile-rule-builder.webp "Eine neue Automation: Auslöser, Wenn-Bedingungen, Dann-Aktionen, Sonst-wenn und Sonst, dann die Abklingzeit und das Zeitfenster.")

## Was eine Regel wecken kann {#triggers}

Füg unter **Wenn: ein beliebiger Auslöser** einen oder mehrere Auslöser hinzu. Jeder davon startet die Regel.

| Auslöser | Löst aus, wenn |
|---|---|
| **Wenn sich ein Wasserwert ändert** | Ein Wasserwert einen Wert überschreitet, den du festlegst. Wähl die **Richtung**: **Steigend**, **Fallend** oder **Jede Änderung** |
| **Wenn eine Warnung ausgelöst wird** | Eine Warnung **Ausgelöst** oder **Behoben** wird, oder beides. Welche Warnung, wählst du unter **Warnungstyp**, wie die nächste Liste zeigt |
| **Zu einer Tageszeit** | Eine Uhrzeit, in deiner eigenen Zeitzone |
| **Wenn ein Gerät offline geht** | Ein Cora-Gerät (zum Beispiel dein Cora Max) **Offline** geht, wieder **Online** kommt, oder in beiden Fällen |
| **Wenn eine Steckdose ein- oder ausschaltet** | Eine Steckdose schaltet, egal wer sie geschaltet hat. Wähl die **Steckdose** (die Steckdosen aller deiner Becken stehen zur Wahl) und **Wenn sie**: **einschaltet**, **ausschaltet** oder **ein- oder ausschaltet** |
| **Wenn eine Fütterung startet** | Am Becken eine Fütterung beginnt. Wähl **Fütterung von**: **Jede Fütterung**, **Neptune Apex Fütterungszyklus**, **Jecod Pumpen-Fütterung** oder **Eine von Cora gestartete Fütterung** (aus Cora Mobile, einer Automation oder Cora Assistant). Damit schaltest du bei jeder Fütterung eine Pumpe oder einen Abschäumer aus |

**Wenn eine Steckdose ein- oder ausschaltet** läuft, wenn Cora die Änderung an der Steckdose sieht, es kann also etwas nach dem Schalten kommen. Wechselt eine Steckdose zwischen Auto und manuell, ohne zu schalten, zählt das nicht. Eine Regel, die dieselbe Steckdose schaltet, die sie beobachtet, wartet mindestens 2 Minuten, bevor sie erneut laufen kann. Gibt es nichts zu wählen, steht dort *Noch keine Steckdose an deinen Becken gefunden.*
Das funktioniert auch für Meross-Steckdosen. Apex-Steckdosen sind für alle offen.

Bei **Wenn eine Warnung ausgelöst wird** bietet **Warnungstyp** an:

- **Jede Warnung**, **Leck**, **Schwellenwert** und **Änderungsrate**
- **Ein Gerät meldet sich nicht mehr**: Ein Gerät ist verstummt. Wähl die Geräteart, zum Beispiel Neptune Apex, Red Sea oder AquaWiz. Es nutzt dieselbe Warnung *meldet sich nicht mehr* wie unter [Warnungen](/help/mobile-alerts#stopped-reporting), die Wartezeit davor ist also deine eigene Warnungseinstellung
- **Irgendein Geräteproblem**, oder **Ein bestimmtes Geräteproblem** und dann das, das du willst, aus der Liste unten
- **Ein Alarm zu einem Messwert**, für einen einzelnen Messwert, den du wählst
- **Abschäumerbecher voll** und **Abschäumatmenge geändert** (Skimmer Watch). Bei **Ein Gerät meldet sich nicht mehr** siehst du außerdem EcoTech (Netzwerk, Lampe, Dosierer), Kamera, Inkbird, Hydor, GNC und ATI.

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

:::tip Erfahre es, wenn dein Cora Max wegfällt
Eine Regel mit **Wenn ein Gerät offline geht** und **Mir eine Benachrichtigung senden** sagt dir, wenn das Cora Max, das deine Ausrüstung abfragt, Strom oder WLAN verliert. Für Ausrüstung einer anderen Marke nimm **Wenn eine Warnung ausgelöst wird** und dann **Ein Gerät meldet sich nicht mehr**.
:::

## Bedingungen {#conditions}

Bedingungen entscheiden, ob die Aktionen laufen. Tippe auf **Bedingung hinzufügen** und wähl eine Art. Bei einem Gerät oder einer Steckdose wählst du das Gerät selbst, aus allen deinen Becken, gruppiert unter dem Namen jedes Beckens. Du wählst nicht zuerst ein Becken. Messwerte, Warnungen und Tageszeit fragen weiterhin nach dem **Becken**, wo es darauf ankommt.

Kann Cora die Geräte eines Beckens nicht lesen, sagt es *<Becken> konnte nicht geprüft werden.* und zeigt **Erneut versuchen**. Die Geräte der anderen Becken stehen trotzdem da.

Die Arten sind:

- **Wasserwert vergleichen**, ein Messwert über, unter oder gleich einem Wert
- **Wasserwert innerhalb / außerhalb eines Bereichs**
- **Warnung aktiv**
- **Steckdose ist ein / aus**, für eine Apex-Steckdose
- **Eine Meross-Steckdose ist an oder aus**
- **Gerät ist online / offline**: wähl die **Geräteart**, **Cora-Gerät** oder **Eine andere Marke an einem Becken**, dann das Gerät
- **Gerät läuft, füllt nach, füttert, ist pausiert oder in einem Modus**: wähl **Gerät und Zustand**, dann ob es in diesem Zustand ist oder nicht. Die Zustände sind **Läuft**, **Füllt nach**, **Fütterungsmodus an** und **Pausiert**, jeweils mit dem Gegenteil. Ein Gerät, das sich zuletzt nicht gemeldet hat, gilt als unbekannt, und die Bedingung ist dann nicht erfüllt. Meldet kein Gerät am Becken, was es gerade tut, steht in der Liste *Kein Gerät in diesem Becken meldet bisher, was es gerade tut.*
- **Tageszeit**, ein Zeitfenster wie 22:00 bis 06:00
- **Wie ein früherer Schritt verlaufen ist**, das prüft, ob ein früherer Schritt **OK** war oder **Übersprungen** wurde. Nutze es für "versuch das, und wenn es nicht geklappt hat, mach stattdessen jenes"
- **Licht am Anwesenheitssensor**: **Dunkel** oder **Hell**. Der Sensor aktualisiert sein Licht nur, solange er jemanden sieht, bis er eines hat, ist die Bedingung also nicht erfüllt
- **Jemand am Anwesenheitssensor**: **Gerade jetzt**, der Sensor erkennt jemanden oder erkennt niemanden
- **Gerät ist ein / aus**, für ein IR-Gerät, mit einem **Modus**. Cora prüft den letzten Befehl, den sie gesendet hat, nicht das Gerät selbst
- Die Liste der Gerätezustände enthält auch einen ATI-Straton-Controller in einem zeitlichen Modus (**In einem zeitlichen Modus**, oder **Im Modus Dimmen**, **Im Modus Foto** und so weiter)

Bei mehreren Bedingungen stellst du **Übereinstimmung** auf **Alle (UND)** oder **Beliebig (ODER)**.

## Verzweigungen und Prüfungen pro Schritt {#branches}

Eine Automation kann in verschiedenen Fällen verschiedene Dinge tun. Ihr erster Block ist **Wenn**. Tippe auf **Sonst-wenn**, um einen weiteren Fall hinzuzufügen, oder füg einen Block **Sonst** für alles andere hinzu. Cora führt den ersten Block aus, dessen Bedingungen zutreffen.

Soll ein Block immer laufen, wähl **Jederzeit**: *Keine Bedingung: Die Aktionen laufen bei jedem Auslösen.* Fügst du danach ein **Sonst-wenn** hinzu, wird daraus wieder ein **Wenn**.

Du kannst auch eine einzelne Aktion absichern. Tippe bei diesem Schritt auf **Nur wenn …** und gib ihm eine eigene Bedingung. Ohne Bedingung läuft der Schritt immer.

## Wann sie laufen darf {#when-it-may-run}

- **Abklingzeit zwischen Ausführungen** verhindert, dass eine Regel zu schnell wieder auslöst. Sie beginnt bei 10 Min.
- **Nur ausführen zwischen** beschränkt die Regel auf ein Zeitfenster, zum Beispiel nur tagsüber.
- **Mit aktuellen Werten testen** prüft die Regel gegen die aktuellen Messwerte deines Beckens, ohne etwas zu tun. Es sagt dir, was *laufen würde*, oder warum nichts laufen würde.

## Was eine Regel tun kann {#actions}

**Wie starte ich Cora Assistant aus einer Automation?** Füge der Regel oder Szene die Aktion **Cora Assistant starten** hinzu: Sie startet eine Sprachsitzung auf deinem Cora Max.

Eine Aktion, die Ausrüstung braucht, erscheint, wenn eines deiner Becken sie hat. Du wählst das Gerät, und Cora nimmt das Becken davon. Eine Szene oder Automation kann Geräte aus mehreren Becken nutzen. Gibt es nur eins zu wählen, das kein Gerät ist, etwa einen Fütterungszyklus oder eine Wartungsaufgabe, fragt Cora nach dem **Becken**, wenn mehr als eines passt.

| Aktion | Was sie tut |
|---|---|
| **Apex-Gerät steuern** | Eine Steckdose schalten |
| **Einen Apex-Fütterungszyklus starten oder beenden** | **Fütterungszyklus starten** oder **Fütterungszyklus jetzt beenden**. Der Apex führt den Fütterungstimer selbst und macht danach allein weiter |
| **Einen Trident-Test starten** | Einen Test starten. Jeder Lauf verbraucht Reagenz |
| **Einen DŌS-Kopf dosieren** | Eine abgemessene Dosis an einem DŌS-Kopf abgeben, seinen Zeitplan pausieren oder fortsetzen oder sein Behältervolumen setzen |
| **Ein Red-Sea-Gerät steuern** | Ein ReefBeat-Gerät steuern. Siehe die Liste unten |
| **Eine Jecod-Pumpe oder Strömungspumpe steuern** | Strömung, Wellenmodus oder Leistung einer Jecod-Pumpe einstellen oder **Für Fütterung pausieren**. Das Cora Max am Becken stellt die Pumpe zurück, wenn die Fütterung endet. Eine Pumpe, die nur über Bluetooth spricht, lässt sich nicht nutzen: *Nur Bluetooth: Cora erreicht sie aus Automationen nicht* |
| **AquaWiz jetzt auslesen** | Den AquaWiz KH Controller um einen frischen Messwert bitten. Höchstens einmal alle 15 Minuten pro AquaWiz. Läuft eine Regel früher, wird das Auslesen übersprungen |
| **Cora Assistant starten** | Eine Sprachsitzung auf jedem Cora Max an diesem Becken oder auf einem davon starten. Das gibt es nur an einem Becken mit einem Cora Max. Das Cora Max startet sie nur, wenn die Anfrage jünger als 2 Minuten ist |
| **Eine Meross-Steckdose steuern** | Eine Steckdose einer Meross-Leiste auf **Ein** oder **Aus** schalten. Es gibt keinen Automatikmodus |
| **Eine Hydor-Strömungspumpe steuern** | Modus und Strömung einer Hydor-Pumpe einstellen, sie ausschalten, ihr gespeichertes Programm starten oder sie für die Fütterung pausieren. Siehe [Hydor](/help/mobile-hydor#automations) |
| **Ein EcoTech-, GNC- oder ATI-Gerät steuern** | Intensität oder Szene einer Radion einstellen oder **Mondlicht an oder aus**. Aus einem Versa dosieren, ihn als **Behälter aufgefüllt** markieren (setzt die Restmenge auf den vollen Behälter und dosiert nichts, nutze es also an dem Tag, an dem du auffüllst) oder die **Behältergröße festlegen**. Jedes davon zum Zeitplan zurückgeben. Bei einer GNC-Leuchte: **Gewitter starten** (1 bis 60 Minuten) oder **Gewitter beenden**. Bei einer ATI-Straton-X-Leuchte wählst du die Leuchte im Schritt: zu einem eingebauten oder gespeicherten Zeitplan wechseln, **Dimmen**, **Foto** oder **Fisch** für 1 bis 60 Minuten starten oder beenden, die Helligkeit als % des Zeitplans einstellen oder **Uhr stellen**. Siehe [ATI-Straton-X-Leuchten](/help/mobile-straton#automations-voice-activity) |
| **Mir eine Benachrichtigung senden** | Dir eine Push-Nachricht mit deinem eigenen **Titel** und deiner eigenen **Nachricht** schicken |
| **Vor dem nächsten Schritt warten** | Eine Pause einlegen, bevor es weitergeht |
| **Eine Szene starten** | Eine Szene aus dieser Regel heraus starten |
| **Eine Automation oder Szene ein- oder ausschalten** | Eine andere Regel oder Szene ein- oder ausschalten |
| **Eine Wartungsaufgabe anlegen** | Eine Aufgabe auf die [Wartungsliste](/help/mobile-maintenance) des Beckens setzen, zum Beispiel das Material des CO2-Scrubbers wechseln, wenn der pH unter einen Wert fällt |

**Was ein Red-Sea-Schritt kann.** Aufgelistet ist nur, was die Geräte an deinem Becken haben:

- **ReefDose:** **jetzt dosieren**, **Tagesdosis einstellen**, **Zeitplan ein/aus**, **Flaschenvolumen einstellen**, **Kopf zurücksetzen** (eine Regel macht das höchstens einmal alle 30 Minuten).
- **ReefRun:** **Pumpe ein/aus**, **Pumpengeschwindigkeit einstellen** (5 bis 100 %), **Sensorsteuerung**, **Überschäumen und voller Becher**, **Pumpe nach einer Störung zurücksetzen** und **Notstopp aufheben** (das startet die Pumpe neu, und eine Regel hebt ihn höchstens einmal alle 30 Minuten auf).
- **ReefMat:** **Rolle weiterspulen**, **automatischer Vorschub**, **nach einem Stau fortsetzen**, **Sensor gereinigt**, **geplanter Vorschub**. Eine Regel setzt die ReefMat höchstens einmal alle 30 Minuten fort.
- **ReefATO+:** **ATO: manuelle Befüllung starten**, **Befüllung stoppen**, **automatische Befüllung**, **Behältervolumen einstellen**, **Fehler löschen / fortsetzen** und **für eine bestimmte Zeit nachfüllen** (1 bis 60 Sekunden, und Cora Max stoppt die Pumpe, wenn die Zeit um ist).




:::warning Eine Dosierung lässt sich nicht rückgängig machen, und sie ist begrenzt
Eine Dosierung bekommst du nicht mehr aus dem Becken heraus. Eine Regel kann nur aus einem Kopf dosieren, der auf einem Cora Max mit **Zum Dosieren messen** gemessen wurde. Die Dosierung läuft auf einem Cora Max am Becken. Jeder Kopf hat sein eigenes Tageslimit für Regeln, Szenen und Cora Assistant: das **Tageslimit für Automationen und den Assistant** an einem Neptune DŌS-Kopf (10 mL am Tag, solange du es nicht in den Einstellungen des Kopfes änderst) und die **Maximale Tagesdosis** an einem ReefDose-Kopf. Der Builder zeigt das Limit, wenn du den Schritt hinzufügst, und ein Schritt, der es überschreiten würde, wird beim Ausführen abgelehnt. Niemand ist da, um es zu bestätigen.
:::

:::note Was Wartungsaufgabe erstellen macht
Wähl das Becken, dann **Bestehende Aufgabe** (eine bestehende Aufgabe wird sofort fällig) oder **Neue Aufgabe** (gib ihr einen **Aufgabenname**). Eine neue Aufgabe ist einmalig und sofort fällig, und die Regel legt sie nicht noch einmal an, solange sie offen ist. Du bekommst eine Benachrichtigung, und die einmalige Aufgabe verschwindet aus der Liste, wenn du sie erledigst.
:::

:::note Warten ist kurz
**Vor dem nächsten Schritt warten** pausiert bis zu 60 Sekunden, und eine Verzweigung kann insgesamt 60 Sekunden warten. Nach der Pause sieht der nächste Schritt frische Messwerte. Für eine längere Pause, etwa eine Rückförderpumpe, die während eines Wasserwechsels 30 Minuten aus ist, nimm eine Szene mit **Ausführen für** (siehe unten).
:::


## Szenen {#scenes}

Eine Szene ist eine benannte Gruppe von Aktionen, etwa "Wasserwechsel", "Fotomodus" oder "Nacht". Öffne die Seite **Szenen** und tippe auf **Neue Szene**. Eine Szene hat keinen Auslöser. Du startest sie mit **Jetzt ausführen** in der Liste, aus einer Regel heraus mit **Eine Szene starten** oder nach Zeitplan über eine Regel mit **Zu einer Tageszeit**.

**Ausführen für** legt fest, wie lange eine Szene dauert: eine Zahl von Minuten oder Stunden, oder **Bis ich es ändere**. Ist die Zeit um, schaltet Cora die Steckdosen der Szene zurück, wie sie waren. Andere Ausrüstung bleibt so, wie die Szene sie gelassen hat. Während eine zeitgesteuerte Szene läuft, zeigt die Liste einen Countdown und eine Taste **Stopp**, die sie vorzeitig beendet.

Schaltet eine Szene eine wichtige Steckdose, etwa einen Heizer, Kühler, eine Rückförderpumpe oder die Nachfüllanlage, fragt Cora vor dem Start nach und listet diese Schritte auf. Du kannst das mit **Vor der Ausführung fragen** an der Szene ausschalten.

Eine Szene kann eine andere Szene aufrufen, bis zu 3 Ebenen tief. Eine Szene, die sich selbst aufruft, führt Cora nicht aus, weil sie in einer Schleife immer weiter auf das Becken einwirken könnte.

Nachdem eine Szene gelaufen ist, siehst du Schritt für Schritt, was passiert ist, auch was fehlgeschlagen ist oder nicht gelaufen ist.

### Alles zum Füttern pausieren {#pause-for-feeding}

**Wie pausiere ich alles, während ich füttere?** Leg zwei Szenen an und verknüpf sie mit dem Füttern.

1. Leg eine Szene für den Beginn der Fütterung an. Stell **Laufzeit** auf ein paar Minuten mehr, als du normalerweise brauchst.
2. Füg die Schritte hinzu: Stell deine Pumpen auf Fütterung, schalte den Abschäumer und andere Steckdosen, die nicht laufen sollen, auf **Aus** und starte einen Apex-Fütterungszyklus, wenn du einen Apex hast.
3. Wähl unter **Im Füttern-Menü zeigen** die Option **Fütterung starten**.
4. Leg eine zweite Szene an, die alles wieder zurückstellt, und wähl für sie **Fütterung beenden**.
5. Tippe auf dem Dashboard auf **Füttern**, dann auf deine Startszene. Tippe auf deine Stoppszene, wenn du fertig bist.

Eine Szene kann eine ReefRun-Pause (Pumpe aus und ein) und einen Apex-Fütterungszyklus starten und beenden. Das geht auch für EcoTech und Hydor. Eine Jecod-Fütterung endet nach der eingestellten Zeit von selbst.

:::warning Schalte Rückförderpumpe und Heizer wieder ein
Schaltet **Fütterung starten** die Rückförderpumpe oder den Heizer aus, muss **Fütterung beenden** sie wieder einschalten. Eine Apex-Steckdose stellst du zurück auf **Auto**. Stell außerdem **Laufzeit** bei der Szene **Fütterung starten** ein: Ist sie um, stellt Cora Steckdosen von selbst zurück. Andere Ausrüstung bleibt so, wie die Szene sie hinterlassen hat, deshalb muss **Fütterung beenden** sie trotzdem neu starten.
:::

## Szenen und Automationen, die auf Cora Max angelegt wurden {#scenes-on-cora-max}

Du kannst Szenen und Automationen auch auf einem Cora Max anlegen und bearbeiten. Auf Cora Max ist **Einstellungen → Szenen** die Liste der Szenen und **Einstellungen → Automationen** die Liste der Automationen, jeweils mit einem Schalter, einem Editor und einem **Verlauf**. Es sind dieselben Szenen und Automationen wie auf deinem Handy, im ganzen Konto geteilt. Ein älteres Cora Max kann eine auf dem Handy angelegte Szene trotzdem starten. Das Bearbeiten am Gerät ist aber neuer, ein älteres Cora Max zeigt eine Szene also vielleicht, ohne dich etwas ändern zu lassen. Bearbeite sie dann auf dem Handy. Mehr dazu unter [Szenen auf Cora Max](/help/max-automation) und [Automationen auf Cora Max](/help/max-rules).

## Eine Regel ausschalten {#turning-a-rule-off}

Jede Regel hat einen Schalter zum Aktivieren. Schaltest du eine Regel aus, bleiben ihre Einstellungen erhalten. Das hilft, wenn du sie nächste Saison wieder willst.

## Sehen, was eine Regel getan hat {#seeing-what-a-rule-did}

Jede Aktion, die eine Regel ausführt, wird mit **Automationsregel** als Auslöser festgehalten. Du findest sie unter [Aktivitätsprotokoll](/help/mobile-activity). Auf Cora Max listet der **Verlauf** jeder Automation ihre Läufe und wie viele Schritte geklappt haben, fehlgeschlagen sind oder übersprungen wurden. Siehe [Automationen auf Cora Max](/help/max-rules#run-history).

Ein Schritt, der fehlschlägt oder warten müsste, bleibt nicht offen. Er verfällt sofort, der Lauf wird als fehlgeschlagen festgehalten, und du bekommst eine Benachrichtigung, die die Automation, den Schritt und den Grund nennt. Ein Schritt scheitert zum Beispiel, wenn sein Gerät offline ist, kein Cora Max ihn ausführen kann, das Gerät ihn ablehnt oder nicht antwortet oder ein Heizer oder Kühler gerade erst geschaltet wurde. Für einen Schritt in einem entfernten Becken bekommst du keine Benachrichtigung.
