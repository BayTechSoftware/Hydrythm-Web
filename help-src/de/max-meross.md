---
title: Meross-Steckdosenleisten am Cora Max
description: Füge eine Meross-Steckdosenleiste am Cora Max hinzu, schalte jede Steckdose über ihre Dashboard-Kachel, nutze Zeitpläne und behebe eine Leiste, die offline geht.
section: Cora Max
reviewed: 2026-12-22
order: 8
group: Equipment
twin: mobile-meross
---

Dein Cora Max ist das einzige Gerät, das mit einer Meross-Steckdosenleiste spricht. Er hält die Verbindung zur Leiste, findet sie in deinem Heimnetz und schaltet jede Steckdose. Jede Steckdose der Leiste ist in Cora eine eigene Steckdose, die USB-Anschlüsse sind eine. **Alle ausschalten** und **Alle einschalten** schalten jede Steckdose nacheinander und fragen vorher nach. Alles aus [Meross-Steckdosenleisten](/help/mobile-meross) gilt auch am Cora Max. Cora ist nicht mit Meross verbunden.

## Eine Leiste hinzufügen {#adding}

1. Gehe zu **Geräte → Gerät hinzufügen → Andere Marken → Meross**.
2. Melde dich mit deinem Meross-Konto an. Cora braucht das einmal, um den Schlüssel zu holen, mit dem Cora Max mit der Leiste sprechen kann. Dein Passwort wird nicht gespeichert. Wenn Meross einen Code verlangt, gib ihn ein.
3. Wähle die Leiste, die Cora Max in deinem Netz findet. Du musst keine Adresse eintippen. Ist sie nicht in der Liste, tippe auf **Erneut suchen**.
4. Sag, was in jeder Steckdose steckt (**Rückförderpumpe**, **Heizer**, **Licht**, **Abschäumer** oder **Sonstiges**), und gib ihr einen Namen. Die Steckdosen heißen **Switch 1** bis **Switch 6**, dazu **USB**. Wähle das Becken einmal für die ganze Leiste.
5. Wenn es heißt, dass die Leiste bereit ist, steht jede Steckdose in der Steckdosenliste des Beckens.

Wird die Leiste nicht gefunden, richte sie zuerst in der Meross-App ein und prüfe, dass sie im selben 2.4 GHz Netzwerk ist wie der Cora Max.

## Schalten und ablesen {#switching}

Jede Steckdose der Leiste ist in Cora eine eigene Steckdose. Ihre Dashboard-Kachel zeigt **An** oder **Aus**, keine Watt, darunter ihren nächsten Zeitplan (oder den Namen der Leiste, wenn sie keinen hat). Die Ein/Aus-Taste schaltet sie, ein Tippen auf die Kachel öffnet die Seite der Steckdose, und die Zeitplan-Taste öffnet ihre Zeitpläne. Bei einer kleinen Kachel tippe stattdessen auf die Zeile unter **An** oder **Aus**. Wie du eine Kachel hinzufügst, steht unter [Das Cora Max-Dashboard bearbeiten](/help/max-dashboard-editing#meross-tile).

Auf dem Cora Max, das die Leiste steuert, geht ein Schalten direkt über dein Heimnetz und kann deshalb auch funktionieren, wenn dein Internet ausgefallen ist. Dein Handy, andere Cora Max-Bildschirme, Zeitpläne, Szenen und Automationen brauchen das Internet. **Für Fütterung pausieren** (nur Rückförderpumpe oder Abschäumer) schaltet die Steckdose für 10 Minuten aus, und Cora schaltet sie wieder ein. Die Seite der Leiste zeigt **Online**, **Modell**, **Firmware** und **IP-Adresse** mit der Liste ihrer Steckdosen. Unter **Geräte** ist eine Leiste eine Zeile unter **Strom und Steckdosen**. Unter jeder Steckdose steht ihr nächster Zeitplan, zum Beispiel *An um 10:00*.

## Zeitpläne {#schedules}

Die Seite einer Steckdose hat eine Karte **Zeitpläne**. Ein Zeitplan dort ist eine Cora-Automation mit Zeit-Auslöser, die diese Steckdose zu einer gewählten Zeit an den gewählten Tagen **ein-** oder **ausschaltet**. Er erscheint auch unter **Automationen**, und du kannst ihn an beiden Stellen ändern. Er läuft über Cora Cloud, also muss zur geplanten Zeit das Internet da sein. Die Leiste hat keinen eigenen Zeitplan, den Cora nutzt.

## Was diese Leiste nicht bietet {#not-available}

- Keine Leistungswerte: keine Watt, Spannung, Stromstärke oder Energie.
- Kein Überstromschutz von der Leiste oder von Cora. Steckt ein Heizer in einer Steckdose, gib ihm einen eigenen Thermostat.
- Keine Einstellung **Nach einem Stromausfall**. Was eine Steckdose beim Zurückkehren des Stroms tut, entscheidet die Leiste.
- Keine Einstellungen für Taste oder Licht der Leiste und keine Zeitpläne auf der Leiste.

## Wenn die Leiste offline ist {#offline}

Dein Cora Max fragt die Leiste regelmäßig nach ihrem Zustand. Meldet sich die Leiste 15 Minuten lang nicht, zeigt Cora sie als offline und löst eine Meldung *meldet nichts mehr* aus. Solange sie offline ist, sind ihre Bedienelemente ausgegraut, und ein Befehl wird abgelehnt, ohne dass etwas gesendet wird. Gibt dein Router der Leiste eine neue Adresse, findet der Cora Max sie selbst wieder und merkt sich die neue Adresse. Du musst nichts tun.

## Automationen und Szenen {#automations}

Jede Steckdose der Leiste ist in Cora eine eigene Steckdose, du kannst sie also in Regeln, Szenen und im Cora Assistant auf **Ein** oder **Aus** setzen. Es gibt keinen Automatikmodus. Du kannst [das Ein- oder Ausschalten einer Steckdose](/help/mobile-automation#triggers) als Auslöser nutzen, und eine Leiste, die sich nicht mehr meldet, löst eine Meldung aus. Siehe [Automationen und Szenen](/help/mobile-automation). Jeder Befehl erscheint im Aktivitätsprotokoll.

## Fehlerbehebung {#troubleshooting}

- *Die Leiste wird nicht gefunden.* Prüfe, dass die Leiste eingeschaltet ist, zuerst in der Meross-App eingerichtet wurde und im selben 2.4 GHz Netzwerk ist wie dein Cora Max. Tippe dann auf **Erneut suchen**.
- *Die Anmeldung schlägt fehl.* Prüfe E-Mail und Passwort, indem du dich in der Meross-App anmeldest. Verlangt Meross einen Code, gib ihn ein. Cora speichert dein Passwort nicht, du kannst dich also jederzeit neu anmelden.
- *Ein Schalten wird abgelehnt, während die Leiste offline ist.* Es wurde nichts gesendet. Prüfe, dass die Leiste Strom und WLAN hat und dein Cora Max an und online ist. Die Leiste kommt von selbst zurück, sobald sie sich wieder meldet.
- *Die Leiste hat ihre Adresse geändert.* Du musst nichts tun. Der Cora Max findet sie wieder.
