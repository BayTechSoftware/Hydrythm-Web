---
title: Aktivitätsprotokoll und Zeitleiste
description: Jede Änderung sehen, die an deine Ausrüstung geschickt wurde, wer oder was sie ausgelöst hat und ob sie geklappt hat, und die Zeitleiste des Beckens rund um ein Datum lesen.
section: Cora Mobile
reviewed: 2026-12-22
order: 32
group: Records
twin: max-activity
---

Das Aktivitätsprotokoll listet Versuche auf, etwas an deiner Ausrüstung zu ändern: Steckdosen schalten, Fütterungszyklen, Dosierungen, Einstellungen von Pumpen und Licht, Zeitpläne und alles, was eine Szene oder Automation getan hat. Jede Zeile zeigt, was es ausgelöst hat und was danach passiert ist, auch bei den Anfragen, die nicht geklappt haben. Gibt es einen Wert, einen Kopf oder einen Anschluss, zeigt die Zeile ihn.

Hydor-Befehle erscheinen im Aktivitätsprotokoll, auf dem Handy und auf dem Cora Max, als **Strömungspumpe**-Zeilen: zum Beispiel *Ausgeschaltet*, *Sanft 35-45% eingestellt*, *Zeitplan gestartet*, *Gesamten Zeitplan geändert*, *Für Fütterung pausiert (10 Min.)*, *Fütterung beendet*. Jede Zeile sagt auch, was sie ausgelöst hat.

GNC-Leuchten-Aktionen erscheinen ebenfalls im Aktivitätsprotokoll, auf dem Handy und auf dem Cora Max: ein Gewitter starten oder beenden (mit seiner Dauer) und manuelle Farben starten oder beenden. Jede Zeile sagt auch, was sie ausgelöst hat, zum Beispiel du, eine Automation oder Cora per Sprache.
Aktionen der ATI Straton X erscheinen ebenfalls im Aktivitätsprotokoll, unter **ATI**, auf deinem Handy und am Cora Max. Jede Zeile sagt auch, was sie ausgelöst hat.
Aktionen an Reef-Factory-Geräten erscheinen ebenfalls im Aktivitätsprotokoll, auf dem Handy und auf dem Cora Max. Jede Zeile sagt auch, was sie ausgelöst hat.
Cora-Plug-Befehle erscheinen auch im Aktivitätsprotokoll, auf deinem Handy und auf Cora Max. Ebenso Änderungen, die der Stecker selbst vorgenommen hat: **Am Stecker geschaltet**, **Zeitplan des Steckers**, **Sicherheitsabschaltung**, **Timer abgelaufen** und **Nach einem Stromausfall**.


Öffne die **Einstellungen** und tippe auf die Kachel **Aktivitätsprotokoll**, oder öffne das Dashboard und tippe unter **Mehr für dieses Becken → Steuerung** auf **Aktivitätsprotokoll**. Vom Dashboard aus öffnet es sich für dieses Becken. Wähl mit den Chips oben, was angezeigt wird: **Alle**, **Zuhause** oder eines deiner Becken (siehe [Alle, Zuhause und Becken](#scopes)).

Ein zeitgesteuertes Nachfüllen einer ReefATO+ erscheint als **Zeitgesteuertes Nachfüllen**. Konnte Cora Max nicht bestätigen, dass ein DŌS-Kopf nach einer manuellen Dosierung gestoppt hat, steht das im Detail der Zeile, mit dem Hinweis, Apex Fusion zu öffnen und den Kopf wieder auf Auto zu setzen.

![Das Aktivitätsprotokoll in Cora Mobile](img/mobile-activity.webp "Oben die Legende der Ergebnisse, dann jede Aktion mit Ergebnis, Auslöser und Weg.")

## Alle, Zuhause und Becken {#scopes}

Um zu sehen, was eine Szene oder eine Automation getan hat, öffne das **Aktivitätsprotokoll** und tippe auf **Zuhause** (oder **Alle**).

- **Ein Becken-Chip** listet auf, was an diesem Becken passiert ist.
- **Zuhause** listet Aktionen, die zu keinem Becken gehören. Eine Szene oder Automation, die kein Becken oder mehr als eines betrifft, legt ihre Zeile **Szene** hier ab.
- **Alle** zeigt jedes Becken und Zuhause zusammen, das Neueste zuerst. Die Beschriftung jeder Zeile beginnt mit dem Namen des Beckens oder **Zuhause**.

Ganz ohne Becken ist Zuhause die einzige Liste, und die Chips werden nicht angezeigt.


## Änderungen außerhalb von Cora {#outside-changes}

Manche Ausrüstung lässt sich auch am Gerät selbst oder in der App des Herstellers schalten. Bei Neptune Apex-Steckdosen und Red Sea ReefRun-Pumpen protokolliert Cora auch das, als **Am Gerät geändert**. Eine Apex-Steckdose zählt, wenn sie von Hand auf Ein oder Aus geschaltet wird. Was das Apex-Programm in Auto tut, wird nicht protokolliert.
Dasselbe gilt für Meross-Steckdosen.

Protokolliert werden nur Ein und Aus, keine Geschwindigkeiten oder Modi. Cora bemerkt die Änderung beim nächsten Ablesen, die Uhrzeit in der Zeile kann also ein paar Minuten später liegen. Auch Jecod-Pumpen werden protokolliert. Sie werden seltener gelesen, alle 30 Minuten, wenn du nichts änderst. Ihre Zeile kann also so viel später kommen. Für ein Schalten, während Cora das Gerät nicht gelesen hat, etwa während das Cora Max aus war, wird nichts protokolliert. Kann Cora nicht sagen, wer geschaltet hat, lässt es die Zeile weg.

## Was die Ergebnisse bedeuten {#outcomes}

Jede Zeile hat ein Ergebnis. Dieselbe Legende steht oben auf dem Bildschirm unter **WAS DIE ERGEBNISSE BEDEUTEN**.

| Ergebnis | Bedeutung |
|---|---|
| **Bestätigt** | Das Gerät hat gemeldet, dass es das getan hat |
| **Unbestätigt** | Es wurde gesendet, aber es kam keine Rückmeldung. Vielleicht hat es das Gerät erreicht, vielleicht nicht |
| **Abgelehnt** | Es wurde abgelehnt und nicht ausgeführt. Lies die Zeile, um zu sehen, warum |
| **Keine Änderung** | Die Ausrüstung war schon in diesem Zustand, deshalb wurde nichts gesendet |

Eine Ablehnung ist anders. *Kein Gerät hat rechtzeitig geantwortet* bedeutet, dass die Anfrage trotzdem ausgeführt worden sein kann. Prüf die Ausrüstung, bevor du es noch einmal versuchst.

Ein Befehl, der still nichts getan hat, ist genau das, was du hier finden willst. Deshalb bleiben fehlgeschlagene und wirkungslose Anfragen zusammen mit denen, die geklappt haben, im Protokoll.

## Was es ausgelöst hat {#causes}

Jede Zeile nennt ihren Auslöser:

| Auslöser | Bedeutung |
|---|---|
| **Diese App** | Du hast es in Cora Mobile angetippt |
| **Sprache in dieser App** | Du hast auf diesem Handy per Sprache gefragt |
| **Auf einem Cora getippt** | Jemand hat einen Cora Max-Bildschirm benutzt. Die Zeile sagt, welchen |
| **Sprache an einem Cora Max** | Jemand hat mit einem Cora Max gesprochen |
| **Cora Assistant** | Du hast Cora Assistant in einem Chat darum gebeten |
| **Automationsregel** | Eine [Automation oder Szene](/help/mobile-automation) hat es getan. Der Lauf einer Szene oder Automation erscheint als eine Zeile **Szene**, *Szene ausgeführt*, mit ihrem Namen |
| **Von Cora Cloud gesendet** | Es kam von deinem Konto über Cora Cloud |
| **Am Gerät geändert** | Außerhalb von Cora geschaltet. Siehe [Änderungen außerhalb von Cora](#outside-changes) |
| **Unbekannte Quelle** | Aufgezeichnet, bevor Cora sagen konnte, woher es kam |

## Welchen Weg es genommen hat {#route}

Jede Zeile hat außerdem einen Chip für den Weg. Wenn etwas schiefgeht, erklärt oft der Weg, auf dem die Anfrage deine Ausrüstung erreicht hat, warum.

| Chip | Bedeutung |
|---|---|
| **LAN** | Über dein eigenes Netzwerk direkt an die Ausrüstung geschickt |
| **ÜBER CLOUD** | Über dein Konto geschickt, für Ausrüstung, die Cora nicht direkt erreicht |
| **ROUTE ?** | Aufgezeichnet, bevor Wege festgehalten wurden, deshalb ist der Weg unbekannt |

Hast du mehr als ein Cora Max, sagt die Zeile auch, welches die Anfrage ausgeführt hat.

## Die Zeitleiste des Beckens {#tank-timeline}

Beim Aktivitätsprotokoll geht es um Ausrüstung. Bei der Zeitleiste des Beckens, auf dem Bildschirm **Riffgeschichte** genannt, geht es um das Becken. Sie zeigt Tagebucheinträge, Wartung, Änderungen am Besatz, Wassertests und Warnungen in zeitlicher Reihenfolge, mit Meilensteinen unterwegs.

Um sie zu öffnen, geh zum [Tagebuch](/help/mobile-journal) und tippe oben auf das Symbol **Beckenzeitleiste**. Mit den Chips oben zeigst du nur **Tagebuch**, **Wartung**, **Besatz**, **Wassertests** oder **Warnungen**, oder **Alle**. **Ältere Geschichte laden** geht weiter zurück. Mit **Neuer Eintrag** kannst du hier auch einen Eintrag anlegen oder diktieren.

Nimm das Aktivitätsprotokoll, wenn du wissen willst *"Was hat etwas getan?"* Nimm die Zeitleiste, wenn du wissen willst *"Was war rund um dieses Datum los?"*

:::note Nutze die Zeitleiste zusammen mit dem Tagebuch
Die Zeitleiste sammelt, was Cora aufgezeichnet hat. Das Tagebuch enthält, was du getan hast und warum. Lies beide nebeneinander, um Ursache und Wirkung rund um ein Datum zu sehen.
:::

### Was in [dein Becken] passiert ist {#tank-story}

Diese Karte steht oben in der Zeitleiste. Sie zeigt die letzten 32 Tage: eine Kurve eines Wasserwerts, etwa Alkalinität oder Calcium, und was in dieser Zeit erfasst wurde, etwa Tagebucheinträge, Gerätebefehle, Tiere, Dosierung und Wartung. Zeitliche Nähe beweist noch keine Ursache.

Auf Cora Max öffnest du das **Tagebuch** und tippst oben auf **Was in [dein Becken] passiert ist**.

