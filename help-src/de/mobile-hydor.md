---
title: Hydor Koralia Wi-Fi Pumpen
description: Füge eine Hydor Koralia Wi-Fi Pumpe hinzu, stelle Strömung oder Zeitplan ein, pausiere sie zum Füttern und steuere sie per Automation und Sprache.
section: Cora Mobile
reviewed: 2026-12-23
order: 21
group: Equipment
twin: max-device-control
---

Auf dieser Seite fügst du eine Hydor Koralia Wi-Fi Strömungspumpe zu Cora hinzu und betreibst sie: eine Strömung für den ganzen Tag, ein Zeitplan oder eine Futterpause. Starte unter **Geräte → Gerät hinzufügen → Hydor**.

## Was du brauchst {#what-you-need}

- Ein Cora Max am Becken, im selben WLAN wie die Pumpe. Dein Handy spricht nie direkt mit der Pumpe. Jeder Befehl geht an dieses Cora Max, das ihn über dein WLAN zu Hause an die Pumpe schickt. Ohne Cora Max zeigt die Zeile **Hydor** **Erfordert Cora Max** und bleibt ausgegraut.
- Die Pumpe ist bereits in der Hydor-App und in deinem WLAN eingerichtet.
- E-Mail und Passwort deines Hydor-Kontos oder der Name bzw. die MAC-Adresse der Pumpe aus der Hydor-App.

## Wie Cora mit der Pumpe spricht {#how-cora-talks-to-the-pump}

Koralia Wi-Fi Pumpen empfangen nur Befehle. Sie melden weder ihre Einstellungen noch ihren Zeitplan zurück. Deshalb zeigt die Seite der Pumpe, was Cora ihr zuletzt gesendet hat, und nicht, was die Pumpe selbst gerade tut. Die Taste **(i)** auf der Seite erklärt dasselbe.

Ein in Cora eingestellter Zeitplan erscheint auch nicht in der Hydor-App. Speicherst du einen Zeitplan in der Hydor-App, ersetzt er den Zeitplan von Cora auf der Pumpe, und Cora kann diese Änderung nicht sehen.

Das Cora Max im WLAN der Pumpe sendet die Befehle. Auf einem Becken, dessen Hauptgerät kein Cora Max ist, übernimmt das Cora Max mit der niedrigsten Nummer, das auf dem Becken live ist, die Hydor-Arbeit, sodass sie weiter funktioniert. Ein zweites Cora Max am Becken, das nicht in diesem WLAN ist, kann die Pumpe trotzdem steuern: Von einem anderen Cora Max oder der App laufen die Befehle über Cora Cloud zum Cora Max im WLAN der Pumpe. Sprache und Automationen nehmen denselben Weg.

Unter den Karten steht der Hinweis *Diese Pumpe empfängt nur Befehle und meldet nichts zurück. Daher zeigt die Hydor-App einen hier eingestellten Zeitplan nicht an.* Die Schaltfläche **(i)**, *Wie Cora mit dieser Pumpe spricht*, erklärt, warum.

## Eine Pumpe hinzufügen {#adding-a-pump}

1. Geh zu **Geräte → Gerät hinzufügen → Hydor**. Der Bildschirm **Hydor-Pumpe hinzufügen** öffnet sich.
2. Melde dich mit der E-Mail und dem Passwort an, die du in der Hydor-App verwendest, und tippe auf **Verbinden**. Cora verwendet dein Hydor-Passwort einmal, um deine Pumpen zu lesen, und speichert es nie. Hast du dein Hydor-Konto auf andere Weise erstellt und kein Passwort, lege in der Hydor-App über **Passwort vergessen** eins fest oder tippe auf **Adresse manuell eingeben**.
3. Das Cora Max sucht in seinem WLAN nach Hydor-Pumpen. Das dauert einige Sekunden. Eine Pumpe, die das Cora Max gerade nicht sieht, ist mit **Nicht im WLAN gesehen** markiert. Du kannst sie trotzdem hinzufügen, prüf aber, ob sie an und im selben WLAN ist.
4. Tippe bei deiner Pumpe auf **Hinzufügen**. Gib ihr unter **Diese Pumpe hinzufügen** bei **Name** einen Namen, wähle das **Becken** und tippe auf **Pumpe hinzufügen**.

Hydor speichert Pumpennamen in seiner eigenen Cloud, daher gilt der Name, den du hier vergibst, nur in Cora. Eine Pumpe gehört immer zu einem Becken.

Ist deine Pumpe nicht in der Liste, öffne die Hydor-App, tippe in ihrem Menü auf **Sync** und dann auf **Erneut versuchen**.

**Die Adresse manuell eingeben.** Gib den Pumpennamen aus der Hydor-App (er sieht aus wie *Aqamai_KPM_a6:e5:7c:37:40:4d*) oder die MAC-Adresse der Pumpe bei **Pumpenadresse** ein. Erkennt Cora das Modell daran nicht, wähle unter **Modell** **Hydor Koralia Wi-Fi S** oder **M** und tippe auf **Hinzufügen**.

## Die Seite der Pumpe {#the-pumps-page}

Öffne die Pumpe im Tab **Geräte**. Oben siehst du, ob sie **Online** oder **Offline** ist und was Cora zuletzt getan hat, zum Beispiel **Von Cora um 08:53 eingestellt**, **Läuft mit dem gespeicherten Programm** oder **Füttert bis 12:30**. Eine neue Pumpe zeigt **Noch nicht von Cora eingestellt**.

Die Seite ist wie jede Strömungspumpen-Seite in Cora Mobile aufgebaut. Die obere Karte hat den Ein/Aus-Schalter, die aktuelle Einstellung, etwa *Welle · 20-80%*, und **Füttern**. Hat der letzte Befehl die Pumpe nicht erreicht, steht hier der Grund.

Darunter wählst du zwischen **Manuell** und **Zeitplan**, und jedes hat eine eigene Karte. Bei der Seite, die gerade läuft, steht **läuft**. Wählst du **Zeitplan**, startet der gespeicherte Zeitplan der Pumpe. Wählst du **Manuell**, geht es zurück zur letzten Einstellung für den ganzen Tag.

### Manuell {#same-all-day}

Tippe auf einen Modus, um ihn den ganzen Tag laufen zu lassen: **Welle**, **Sanft**, **Konstant**, **Zufall** oder **Nacht**. Stelle dann ein:

- **Strömung**, von 0 bis 100 %.
- **Niedrige Strömung**, die niedrigere Strömung, auf die ein Muster **Welle**, **Sanft** oder **Zufall** herunterschwingt.
- **Wellenperiode**, von 0,25 bis 2,5 Sekunden, nur für **Welle**.

Ein Regler sendet seinen neuen Wert, wenn du ihn loslässt.

Cora speichert **Manuell** als Ein-Plan-Programm auf der Pumpe und macht dasselbe, wenn du die Pumpe ausschaltest. Ein Live-Befehl allein hält nur etwa 10 bis 20 Minuten, danach fährt die Pumpe wieder ihr gespeichertes Programm, deshalb bleibt es erst durch das Speichern. Dein eigener Zeitplan bleibt in Cora gespeichert, und **Zeitplan** stellt ihn wieder her.

Läuft auf der Pumpe vielleicht ein Zeitplan, den du in der Hydor-App eingestellt hast und den Cora nicht lesen kann, fragt Cora beim ersten Ausschalten oder bei **Manuell** hier nach: *Zeitplan aus der Hydor-App ersetzen?* Tippe auf **Fortfahren**, um ihn zu ersetzen, oder auf **Abbrechen**, um ihn zu behalten. Sprache und Automationen fragen nicht, sie führen den Befehl aus.

### Futterpause {#feeding}

Tippe unter **Füttern** auf **5**, **10**, **15** oder **30** Minuten. Die Pumpe stoppt für die Pause, und die Seite zählt herunter (*Füttern · noch 4:32*). Tippe auf **Fütterung beenden**, um früher fertig zu sein. Eine Hydor-Pumpe hält einen Stopp von sich aus nur etwa 10 bis 20 Minuten, deshalb sendet das Cora Max ihn immer wieder, solange die Fütterung dauert, und die Pumpe bleibt die ganze Pause über stehen. Nach der Pause stellt das Cora Max wieder her, was die Pumpe vorher getan hat, du musst die Seite also nicht offen lassen.

### Zeitplan {#schedule}

Ein Zeitplan ist eine Reihe von Plänen, die sich jeden Tag wiederholen. Jeder Plan hat eine Start- und eine Endzeit, einen Modus und seine Strömung. Pläne beginnen und enden zur vollen oder halben Stunde, bis zu 48 am Tag. Ein Plan kann über Nacht laufen.

Jede Änderung läuft über den Zeitplan-Editor. **Ändern**, ein Tipp auf einen Plan und **Zum Zeitplan hinzufügen** öffnen alle den Editor, mit diesem Plan oder einem neuen, bereit zum Ändern. Nichts wird an die Pumpe gesendet, bis du auf **Anwenden** tippst, was den ganzen Tag auf einmal sendet (*Programm gespeichert und gestartet.*). Läuft auf der Pumpe vielleicht ein Zeitplan, den du in der Hydor-App eingestellt hast, fragt Cora an dieser Stelle *Zeitplan aus der Hydor-App ersetzen?* Schließt du den Editor vor dem Speichern, fragt Cora zuerst nach. Zeiten des Tages ohne Plan werden unter dem Diagramm gezeigt, und die Pumpe ruht dann. Ein neuer Plan, der einen bestehenden überlappt, ersetzt diese halben Stunden.

Das Menü des Zeitplans hat:

- **Zeitplan kopieren nach…**: Wähle andere Pumpen am Becken (Hydor, Jecod) und tippe auf **Prüfen**. Jede Pumpe öffnet sich in ihrem eigenen Editor mit dem kopierten Tag und wird einzeln gespeichert. Siehe [Ausrüstung planen](/help/mobile-schedules#copying-a-program-between-pumps).
- **Kopieren von…**: Übernimm den Zeitplan einer anderen Strömungspumpe an einem deiner Becken. Jeder Plan bekommt den ähnlichsten Hydor-Modus, die Zeiten rücken auf halbe Stunden, und die Kopie öffnet sich im Editor mit einer Liste dessen, was sich geändert hat.
- **Zeitplan speichern als…**: Behalte diesen Tag unter einem Namen, bis zu 60 Zeichen.
- **Gespeicherte Zeitpläne…**: Wähle einen gespeicherten Zeitplan und tippe auf **In den Editor laden**. Er ersetzt den ganzen Tag der Pumpe, sobald du speicherst. Gespeicherte Zeitpläne gehören zum Becken, jede Hydor-Pumpe darauf kann sie nutzen.
- **Diesen Zeitplan teilen** und **Zeitplan-Code einfügen…**: Auch ein eingefügter Code öffnet sich im Editor, und nichts wird gesendet, bis du auf **Anwenden** tippst.

### Umbenennen und entfernen {#renaming-and-removing}

Das Drei-Punkte-Menü oben rechts hat **Umbenennen**, **Einstellungen** und **Gerät entfernen**. Entfernst du eine Pumpe, steuert Cora sie nicht mehr. Die Pumpe macht weiter, was sie in diesem Moment tut, und an der Pumpe wird nichts zurückgesetzt.

## Auf dem Dashboard {#on-the-dashboard}

Eine Hydor-Kachel kannst du auf dem Handy und auf dem Cora Max hinzufügen. Tippe auf dem Handy im Dashboard-Editor auf **Kachel hinzufügen**, wähle **Strömungspumpe** (*Jede Strömungspumpe oder jeder Gyre dieses Beckens*) und dann die Pumpe. Auf dem Cora Max fügst du im Dashboard-Editor eine Kachel **Strömungspumpe** hinzu und wählst die Pumpe. Die Kachel zeigt den Durchfluss und was die Pumpe gerade fährt, und ein Tippen öffnet die Seite der Pumpe. Mehr unter [Ausrüstung mit Cora Max steuern](/help/max-device-control#hydor).

## Automationen {#automations}

Füge unter **Einstellungen → Automationen** die Aktion **Hydor-Strömungspumpe steuern** hinzu. Sie erscheint bei Becken mit einer Hydor-Pumpe und funktioniert mit jedem Auslöser.

Wähle die **Pumpe** und dann die **Aktion**:

- **Modus einstellen**: wähle den **Modus**, dann die **Strömung** und bei Welle, Sanft oder Zufall die **Niedrige Strömung**. Welle hat außerdem die **Wellenperiode**.
- **Ausschalten**.
- **Gespeichertes Programm ausführen**.
- **Fütterungspause beenden**.
- **Für Fütterung pausieren**: 5, 10, 15 oder 30 Minuten.

In der Pumpenliste zeigt jede Pumpe den Namen, den du ihr in Cora gegeben hast, sonst Modell und die letzten vier Zeichen ihrer MAC-Adresse, zum Beispiel *Hydor Koralia Wi-Fi M 404d*. Die MAC-Adresse steht im Abschnitt **Verbindung**, unter **Einstellungen** im Drei-Punkte-Menü der Pumpenseite. In der Automationsliste wird ein Hydor-Schritt in Worten beschrieben, zum Beispiel *Hydor-Pumpe ausschalten* oder *Hydor-Pumpe 10 Min. pausieren*. Mehr zu Regeln unter [Automationen und Szenen](/help/mobile-automation).

## Sprache und Cora Assistant {#voice}

Du kannst Cora bitten, Modus und Strömung einzustellen, die Pumpe auszuschalten, ihr gespeichertes Programm zu starten oder eine Futterpause zu beginnen oder zu beenden, zum Beispiel *"Stell die Hydor auf Welle bei 70 Prozent."* Cora sagt dir, was sie ändern will, und wartet auf dein Ja. Hat das Becken mehr als eine Hydor-Pumpe, fragt sie, welche. Cora sagt, der Befehl wurde gesendet, denn die Pumpe kann nicht bestätigen, dass sie läuft. Sprache und Automationen können keinen Zeitplan bearbeiten. Mehr unter [Cora fragen](/help/mobile-assistant). Cora kann die Pumpe auch für 1 bis 120 Minuten ausschalten und von selbst wieder zurückholen.

## Was unterwegs funktioniert {#away-from-home}

Alles auf der Seite funktioniert von überall, denn jeder Befehl läuft über das Cora Max zu Hause. Dieses Cora Max muss an und online sein und im selben WLAN wie die Pumpe. Ein Befehl, den das Cora Max nicht innerhalb von 45 Sekunden abholt, wird verworfen. Nichts wird verspätet gesendet, versuch es also noch einmal.

## Warnungen {#alerts}

Das Cora Max prüft jede Pumpe standardmäßig alle 30 Minuten, genau wie eine Jecod-Pumpe; ändern lässt sich das je Pumpe unter **Verbindungsprüfung** (5 oder 15 Minuten, 30 Minuten, 1, 3 oder 6 Stunden oder Aus). Das Cora Max prüft die Pumpe außerdem einmal, wenn du ihre Seite öffnest, und die Aktualisieren-Taste prüft sie sofort. Verpasst eine Pumpe eine Prüfung, wird sie einfach beim nächsten Intervall wieder geprüft. Nach drei verpassten Prüfungen (90 Minuten beim Standard) zeigt die Seite die Pumpe als **Offline** und du bekommst *meldet keine Daten mehr* und *meldet sich wieder*, wenn sie zurück ist. Eine Pumpe, die noch nie geantwortet hat, löst das nicht aus. Mehr unter [Warnungen und Schwellenwerte](/help/mobile-alerts#stopped-reporting).

## Im Aktivitätsprotokoll {#activity}

Hydor-Befehle erscheinen im Aktivitätsprotokoll, auf dem Handy und auf dem Cora Max, als **Strömungspumpe**-Zeilen: zum Beispiel *Ausgeschaltet*, *Sanft 35-45% eingestellt*, *Zeitplan gestartet*, *Gesamten Zeitplan geändert*, *Für Fütterung pausiert (10 Min.)*, *Fütterung beendet*. Jede Zeile sagt auch, was sie ausgelöst hat.

## Fehlerbehebung {#troubleshooting}

- *Cora Max hat nicht geantwortet. Prüfe, ob es eingeschaltet und online ist.* Das Cora Max am Becken hat den Befehl nicht abgeholt. Prüf, ob es eingeschaltet und verbunden ist.
- *Die Pumpe hat nicht geantwortet. Prüfe, ob sie im WLAN ist.* Der Befehl hat das Cora Max erreicht, aber die Pumpe hat nicht reagiert. Prüf, ob die Pumpe Strom hat und im selben WLAN ist wie das Cora Max.
- *Cora konnte das nicht an die Pumpe senden.* Versuch es erneut. Passiert es immer wieder, prüf die Pumpe in der Hydor-App.
- *Hydor hat diese E-Mail und dieses Passwort nicht akzeptiert.* Nimm die Anmeldung aus der Hydor-App oder gib die Adresse manuell ein.
- *Diese Pumpe ist bereits mit einem Becken verbunden.* Entferne sie zuerst aus dem anderen Becken.
- Die Pumpe tut nicht, was Cora zeigt. Vielleicht hat jemand in der Hydor-App einen Zeitplan gespeichert, der den von Cora ersetzt. Wähle in Cora noch einmal **Zeitplan** oder eine Einstellung, um sie zu senden.

Dieselbe Pumpe auf dem Wandbildschirm ist unter [Ausrüstung mit Cora Max steuern](/help/max-device-control#hydor) beschrieben.
