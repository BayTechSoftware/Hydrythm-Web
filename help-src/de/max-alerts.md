---
title: Warnungen auf Cora Max
description: Was du tust, wenn auf Cora Max eine Warnung erscheint, wie du sie verschiebst oder verwirfst, Warnschwellen an der Wand änderst und den Warnton einstellst.
section: Cora Max
reviewed: 2026-12-22
order: 10
group: Alerts and automation
twin: mobile-alerts
---

Auf dieser Seite geht es darum, was Cora Max tut, wenn etwas deine Aufmerksamkeit braucht, und was du an der Wand ändern kannst. Wie Bereiche, Regeln und Handy-Benachrichtigungen funktionieren, steht unter [Warnungen und Schwellenwerte](/help/mobile-alerts).

## Wenn eine Warnung erscheint

Wenn ein Messwert den Bereich verlässt, ein Gerät einen Fehler meldet, eine Dosierung verpasst wird oder ein Vorrat zur Neige geht, zeigt Cora Max die Warnung in der Mitte des Bildschirms. Darunter gibt es drei Tasten.

1. **Sprachantwort** startet ein Gespräch mit Cora über diese Warnung, damit du nichts weiter tippen musst. Mehr dazu unter [Mit Cora sprechen](/help/max-voice).
2. **Verschieben** macht die Warnung auf diesem Cora Max eine Weile still. Die Taste zeigt, wie lange, zum Beispiel **1 Std. schlummern**. Das ist die Abklingzeit, die für diese Warnung in den Warneinstellungen von Cora Mobile festgelegt ist, und sie kann bis zu 1 Woche dauern (praktisch etwa bei einem niedrigen Reagenzstand, der sich tagelang nicht ändert).
3. **Verwerfen** schließt die Warnung sofort. Sie bleibt auf diesem Bildschirm still, bis das Problem vorbei ist. Kommt es später zurück, bekommst du eine neue Warnung.

Geht es bei der Warnung um eine Dosierpumpe, etwa einen DŌS- oder ReefDose-Kopf, der zur Neige geht, oder eine verpasste Dosierung, hat die Karte zusätzlich eine Taste **DŌS öffnen** oder **ReefDose öffnen** (**Versa öffnen** bei einem EcoTech Versa). Sie bringt dich zur Seite dieser Dosierpumpe, wo ihre Warnungen eingestellt werden.

Auch Kameras bekommen eine Warnung *meldet keine Daten mehr*. Cora Max prüft jede Kamera in deinem Netzwerk alle 5 Minuten. Hat eine Kamera 15 Minuten lang nicht geantwortet, bekommst du eine Warnung mit dem Namen der Kamera, und sie verschwindet von selbst, sobald die Kamera wieder antwortet. Die Kamera erscheint unter **Geräte** als online oder offline. Eine Kamera wird erst überwacht, wenn das Cora Max sie mindestens einmal erreicht hat.


Zeigt Verschieben oder Verwerfen einen Fehler, versuch es noch einmal. Klappt es weiterhin nicht, siehe [Eine Warnung verschwindet nicht](/help/troubleshooting#an-alert-is-not-clearing).

:::note Verschieben wirkt nur auf diesem Cora Max
Solange eine Warnung verschoben oder verworfen ist, zeigt dieses Cora Max sie nicht mehr groß an, spielt keinen Ton und spricht sie nicht, und sie verschwindet aus der oberen Leiste. Dein Handy bekommt weiterhin seine Benachrichtigungen, andere Cora Max-Bildschirme zeigen die Warnung weiter, sie bleibt im **Benachrichtigungsverlauf**, und an deinen Warneinstellungen ändert sich nichts.
:::

Ist dein **Antwortgerät** online, hat aber seit mehr als 15 Minuten nicht auf „Hey Cora“ gehört, bekommst du auch eine Warnung. Siehe [Dein Antwortgerät hört nicht mehr zu](/help/mobile-alerts#not-listening).

## Warnungen in der oberen Leiste

Jede aktive Warnung erscheint außerdem als kleiner Hinweis in der oberen Leiste, groß genug, um ihn quer durch den Raum zu sehen. Passen nicht alle hinein, siehst du **+2** (oder wie viele es eben sind).

- Tippe auf einen Hinweis, um diese Warnung wieder in die Mitte des Bildschirms zu holen.
- Tippe auf **+2**, um **Aktive Alarme** zu öffnen, die Liste mit allem, was gerade aktiv ist. Tippe in der Liste auf einen Eintrag, um ihn zu öffnen.

## Der Benachrichtigungs-Posteingang

**Einstellungen → Alarme und Briefing → Benachrichtigungsverlauf** ist der Posteingang für dein ganzes Konto. Dort stehen alle Briefings, Alarme und Kontohinweise für dein System, auch die, die dieser Bildschirm nicht ausgelöst hat, und alles, was dein Handy verpasst hat. Verlässt ein Messwert den Bereich und kommt zurück, siehst du beides.

## Schwellenwerte ändern {#editing-thresholds}

![Die Einstellungen eines Beckens auf Cora Max, mit Warnschwellen, Einheiten und Primäres Cora Max](img/max-tank-settings.webp "Zuerst Warnschwellen und Einheiten, dann das primäre Cora Max für dieses Becken.")

Tippe in der oberen Leiste auf den Beckennamen und wähl **Warnschwellen**, oder geh zu **Einstellungen → [dein Becken] → Warnschwellen**. Beide öffnen dieselben Bereiche, die du auf dem Handy siehst, und eine Änderung hier gilt überall.

Du kannst einen Schwellenwert auch ändern, indem du auf dem Dashboard lange auf sein Widget drückst, oder per Sprache: *"Hey Cora, stell die pH-Warnung auf 7,9 bis 8,4."* Cora nennt dir die Änderung und wartet auf dein OK.

Jeder Wasserwert in der Liste hat seinen eigenen Schalter. Bei einer ausgeschalteten Warnung steht **Warnung aus**. Cora behält ihren Bereich, bewertet diesen Messwert aber nicht, solange sie aus ist. Das Widget bleibt neutral grau und löst nie eine Warnung aus. Hat ein Wasserwert noch keine Warnung, steht dort **Keine Warnung eingerichtet**, und **Warnung hinzufügen** richtet eine mit dem angezeigten Bereich ein.

![Die Liste der Warnschwellen auf Cora Max](img/max-alerts.webp "Jeder Messwert hat seinen eigenen Schalter. Ein Messwert ohne Warnung zeigt Keine Warnung eingerichtet und eine Taste Warnung hinzufügen.")

Das Schwellenwert-Fenster hat denselben Schalter oben, neben **Warnung an** oder **Warnung aus**. Speicherst du einen neuen Bereich für eine ausgeschaltete Warnung, fragt Cora **Diese Warnung einschalten?** Tippe auf **Einschalten**, um sie mit den neuen Werten einzuschalten, oder auf **Aus lassen**, um sie zu speichern und ausgeschaltet zu lassen.

## Geräte- und Vorratswarnungen {#doser-alerts}

Ausrüstung mit etwas, das zur Neige geht, hat auf Cora Max im Drei-Punkte-Menü oben rechts auf ihrer Seite den Eintrag **Warnungen**. Das sind ein Trident (Reagenzien und Abfall), DŌS-Köpfe, Red Sea ReefDose, ReefATO+ und ReefMat sowie die EcoTech Versa. Bei einer Radion stehen die Warnungen in diesem Menü unter **Einstellungen**. Wähl den Stand, bei dem du Bescheid bekommen willst, und du bekommst eine Benachrichtigung, sobald er unterschritten ist. Bei einem DŌS-Kopf meldet dir **Warnungen bei verpasster Dosierung** außerdem, wenn der Kopf seine geplanten Dosierungen auslässt.

Was jede Dosierpumpen-Warnung bedeutet, steht unter [Dosierpumpen-Warnungen](/help/mobile-device-control#doser-alerts).

Kann Cora Max nach einer manuellen Dosierung nicht bestätigen, dass ein DŌS-Kopf gestoppt hat, steht auf der Seite dieses Kopfes ein roter Banner: Er dosiert vielleicht noch, öffne Apex Fusion und setze ihn wieder auf Auto. Cora Max versucht weiter, ihn zu stoppen, und **Jetzt versuchen zu stoppen** probiert es sofort noch einmal. Du bekommst außerdem einmal eine kritische Benachrichtigung, *„[Kopf]: dosiert möglicherweise noch“*. Hast du den Kopf in Apex Fusion geprüft, tippe auf **Ich habe den Kopf in Fusion geprüft** und bestätige mit **Löschen**. Cora Max hört dann auf, es zu versuchen, und an den Apex wird nichts gesendet.

## Warnton, gesprochene Warnungen und Aufwecken des Bildschirms

Diese Einstellungen gehören nur zu diesem Bildschirm. Du findest sie unter **Einstellungen → Dieser Bildschirm**.

- **Warnton** (im Tab **Ton und Sprache**) spielt einen Ton, wenn eine neue Warnung kommt. Sein Schieberegler stellt die Lautstärke ein.
- **Gesprochene Warnungen** (im Tab **Ton und Sprache**) lässt Cora die Warnung laut aussprechen.
- **Bildschirm bei Alarm wecken** (im Tab **Anzeige**) schaltet einen gedimmten Bildschirm ein, wenn eine Warnung kommt. Kritische Warnungen wecken ihn immer.

Damit ein Cora Max überhaupt keine Warnungen mehr auf seinem Bildschirm zeigt, öffne Cora Mobile, geh zu **Geräte →** dein Cora Max und schalte **Warnungen** aus. Der Benachrichtigungsverlauf und die Benachrichtigungen auf deinem Handy ändern sich nicht.

:::note Eine Warnung für das ganze Konto
Jedes Gerät erzeugt keine eigene Kopie einer Warnung. Cora Max, dein Handy und jeder andere Bildschirm zeigen dieselbe, und sie verschwindet überall, sobald der Messwert um eine kleine Spanne wieder im Bereich liegt. Ein Gerät, das ständig meldet, braucht zwei Messwerte hintereinander außerhalb des Bereichs, bevor eine neue Warnung auslöst.
:::
