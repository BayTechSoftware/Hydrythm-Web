---
title: Aktivitätsprotokoll auf Cora Max
description: Prüf auf Cora Max, ob ein Befehl deine Ausrüstung wirklich erreicht hat, wer oder was ihn ausgelöst hat und warum einer abgelehnt wurde.
section: Cora Max
reviewed: 2026-12-22
order: 14
group: Records
twin: mobile-activity
---

Das Aktivitätsprotokoll ist das Protokoll der Versuche, etwas an deiner Ausrüstung zu ändern, etwa Steckdosen schalten, Dosierungen, Einstellungen von Pumpen und Licht, Zeitpläne, und was daraus geworden ist. Es ist dasselbe Protokoll, das dein Handy zeigt. Schau zuerst hier nach, wenn etwas, worum du gebeten hast, anscheinend nicht passiert ist.

Du öffnest es über das **Beckenmenü** (tippe in der oberen Leiste auf den Beckennamen) oder über **Einstellungen → [dein Becken] → Aktivitätsprotokoll**. Die Kachel **Aktivitätsprotokoll** auf dem Einstellungsbildschirm zeigt dasselbe Protokoll für alle Becken, mit einem Filter für **Alle**, **Zuhause** und jedes Becken.

![Das Aktivitätsprotokoll auf Cora Max](img/max-activity.webp "Die Legende oben erklärt jedes Ergebnis.")

## Was dir jeder Eintrag sagt {#what-each-entry-tells-you}

Jede Zeile zeigt die Ausrüstung und was angefragt wurde, zum Beispiel *Rückförderpumpe: Ausgeschaltet*, und die Uhrzeit. Gibt es einen Wert, einen Kopf oder einen Anschluss, zeigt die Zeile ihn. Außerdem sagt sie dir zwei weitere Dinge.

Hydor-Befehle erscheinen im Aktivitätsprotokoll, auf dem Handy und auf dem Cora Max, als **Strömungspumpe**-Zeilen: zum Beispiel *Ausgeschaltet*, *Sanft 35-45% eingestellt*, *Zeitplan gestartet*, *Gesamten Zeitplan geändert*, *Für Fütterung pausiert (10 Min.)*, *Fütterung beendet*. Jede Zeile sagt auch, was sie ausgelöst hat.

GNC-Leuchten-Aktionen erscheinen ebenfalls im Aktivitätsprotokoll, auf dem Handy und auf dem Cora Max: ein Gewitter starten oder beenden (mit seiner Dauer) und manuelle Farben starten oder beenden. Jede Zeile sagt auch, was sie ausgelöst hat, zum Beispiel du, eine Automation oder Cora per Sprache.
Aktionen der ATI Straton X erscheinen ebenfalls im Aktivitätsprotokoll, unter **ATI**, auf deinem Handy und am Cora Max. Jede Zeile sagt auch, was sie ausgelöst hat.
Aktionen an Reef-Factory-Geräten erscheinen ebenfalls im Aktivitätsprotokoll, auf dem Handy und auf dem Cora Max. Jede Zeile sagt auch, was sie ausgelöst hat.


Um zu sehen, was eine Szene oder eine Automation getan hat, tippe auf **Zuhause** (oder **Alle**).

**Becken, Zuhause oder Alle.** Oben sitzen drei Chips: der Name deines Beckens, **Zuhause** und **Alle**. **Zuhause** listet Aktionen, die zu keinem Becken gehören. Eine Szene oder Automation, die kein Becken oder mehr als eines betrifft, legt ihre Zeile **Szene** (*Szene ausgeführt*) hier ab. **Alle** zeigt das Becken und Zuhause zusammen, das Neueste zuerst.

**Wer es ausgelöst hat.** Zum Beispiel **Auf diesem Cora getippt**, **Sprache auf diesem Cora**, **Cora-App**, **Sprache in der Cora-App**, **Automationsregel**, **Von Cora Cloud gesendet** oder **Am Gerät geändert**.


**Welchen Weg es genommen hat.** **LAN** heißt, es lief über dein eigenes Netzwerk. **ÜBER CLOUD** heißt, es lief über Cora Cloud. Hast du mehr als ein Cora Max, steht im Eintrag auch, welches es ausgeführt hat.

## Änderungen außerhalb von Cora {#outside-changes}

Wird eine Neptune Apex-Steckdose oder eine Red Sea ReefRun-Pumpe am Gerät oder in der App des Herstellers geschaltet, erscheint sie als **Am Gerät geändert**. Eine Apex-Steckdose zählt, wenn sie von Hand auf Ein oder Aus geschaltet wird. Was das Apex-Programm in Auto tut, wird nicht protokolliert.
Dasselbe gilt für Meross-Steckdosen.

Protokolliert werden nur Ein und Aus, keine Geschwindigkeiten oder Modi. Cora bemerkt die Änderung beim nächsten Ablesen, die Uhrzeit in der Zeile kann also ein paar Minuten später liegen. Auch Jecod-Pumpen werden protokolliert. Sie werden seltener gelesen, alle 30 Minuten, wenn du nichts änderst. Ihre Zeile kann also so viel später kommen. Für ein Schalten, während Cora das Gerät nicht gelesen hat, etwa während dieses Cora Max aus war, wird nichts protokolliert. Kann Cora nicht sagen, wer geschaltet hat, lässt es die Zeile weg.

## Die vier Ergebnisse

Die Legende oben auf dem Bildschirm wiederholt sie.

| Ergebnis | Bedeutung |
|---|---|
| **Bestätigt** | Die Ausrüstung hat zurückgemeldet, dass sie es getan hat |
| **Unbestätigt** | Gesendet, aber es kam keine Rückmeldung. Wir wissen nicht, ob es geklappt hat |
| **Abgelehnt** | Wurde nicht ausgeführt. Eine Sicherheitsregel, eine Sperre oder die Ausrüstung selbst hat es abgelehnt |
| **Keine Änderung** | Es war schon in dem Zustand, den du wolltest |

Unter einem Eintrag **Abgelehnt** oder **Unbestätigt** sagt eine Zeile, warum, und was du prüfen solltest, bevor du es noch einmal versuchst. Zum Beispiel: *Kein Gerät hat rechtzeitig geantwortet, es KÖNNTE also trotzdem ausgeführt worden sein. Prüf die Ausrüstung, bevor du es wiederholst.*

Ein zeitgesteuertes Nachfüllen einer ReefATO+ erscheint als **Zeitgesteuertes Nachfüllen**. Konnte Cora Max nicht bestätigen, dass ein DŌS-Kopf nach einer manuellen Dosierung gestoppt hat, steht das im Eintrag, mit dem Hinweis, Apex Fusion zu öffnen und den Kopf wieder auf Auto zu setzen.

## Wenn etwas nicht passiert ist

Auf einem Touchscreen sieht ein Befehl, der gesendet, aber nie bestätigt wurde, genauso aus wie einer, der geklappt hat. Dieser Bildschirm zeigt dir den Unterschied.

1. Such den Eintrag für das, worum du gebeten hast.
2. Steht dort **Abgelehnt**, lies den Grund darunter. Es wurde nichts ausgeführt.
3. Steht dort **Unbestätigt**, prüf die Ausrüstung selbst, bevor du es noch einmal versuchst, damit es nicht zweimal passiert.

Wenn es dann immer noch keinen Sinn ergibt, siehe [Herausfinden, warum sich etwas geändert hat](/help/troubleshooting#establishing-why-something-changed).

## Zusammen mit dem Tagebuch lesen

Das Aktivitätsprotokoll zeigt, was das System getan hat. Das [Tagebuch](/help/max-records#journal) zeigt, was du von Hand gemacht hast. Zusammen erklären sie die meisten Überraschungen.
