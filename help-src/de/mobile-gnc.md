---
title: GNC-Leuchten
description: Füge eine GNC-Leuchte (BluRay X) hinzu, sieh Leistung, Temperaturen und Zeitplan, starte ein Gewitter oder stelle Farben ein, auch per Automation und Sprache.
section: Cora Mobile
reviewed: 2026-12-22
order: 19
group: Equipment
twin: max-device-control
---

Auf dieser Seite fügst du eine GNC-Leuchte zu Cora hinzu (das Modell ist die **BluRay X**), siehst, was sie gerade tut, und startest ein Gewitter oder stellst die Farben von Hand ein. Starte unter **Geräte → Gerät hinzufügen → GNC**.

## Was du brauchst {#what-you-need}

- Ein Cora Max am Becken, nah an der Leuchte. Das Cora Max liest die Leuchte über Bluetooth und schickt deine Befehle an sie. Ohne eins zeigt die Zeile **GNC** **Erfordert Cora Max** und bleibt ausgegraut.
- Dein Handy in der Nähe der Leuchte, während du sie hinzufügst, mit eingeschaltetem Bluetooth und Bluetooth-Berechtigung für Cora. Dein Handy macht den ersten Scan.
- Um den Zeitplan und die Programme der Leuchte zu sehen und zu bearbeiten, dein GNC-Konto (das, mit dem du dich in der GNC-App Neeos anmeldest). Dieser Teil ist optional.

## Eine Leuchte hinzufügen {#adding-a-light}

1. Geh zu **Geräte → Gerät hinzufügen → GNC**.
2. Dein Handy sucht per Bluetooth nach Leuchten in der Nähe, genauso wie bei einer Radion. Jede gefundene Leuchte zeigt ihren Namen und ihre Signalstärke. Wird nichts gefunden, siehst du *Keine GNC-Leuchte gefunden. Geh näher heran und suche erneut.* Tippe auf **Erneut suchen**.
3. Wähl deine Leuchte, tippe auf **Verknüpfen mit…** und wähl im Blatt, das sich öffnet, das Becken.
4. Danach kommt der Schritt mit dem GNC-Konto. Hast du schon einmal ein Konto verknüpft, kannst du bei seiner E-Mail auf **Verwenden** tippen oder auf **Mit einem anderen GNC-Konto anmelden**. Oder tippe auf **Ohne GNC-Konto fortfahren**: Dann nutzt du nur Bluetooth, und die Leuchte funktioniert weiter über das Cora Max.
5. Gib ihr unter **Leuchte benennen** einen Namen (der Name ist optional) und tippe auf **Hinzufügen**.

Eine Leuchte gehört zu einem Becken. Fügst du sie einem anderen Becken hinzu, wird sie aus dem ersten entfernt. Beim Hinzufügen wird nichts auf die Leuchte geschrieben.

Bevor die Leuchte gespeichert wird, prüft Cora eventuell, wie ausgelastet das Bluetooth des Cora Max ist. Siehe [Bluetooth-Kapazität](/help/mobile-devices#bluetooth-capacity).

## Dein GNC-Konto verknüpfen {#linking-your-gnc-account}

Wenn du dein GNC-Konto verknüpfst, kann Cora den Zeitplan und den Programmnamen der Leuchte zeigen, auch wenn kein Cora Max in der Nähe ist. Das geht im Kontoschritt beim Hinzufügen einer Leuchte oder später mit **GNC-Konto verknüpfen** auf der Seite der Leuchte.

1. Melde dich mit der E-Mail und dem Passwort an, die du in der GNC-App Neeos verwendest, und tippe auf **Verbinden**.
2. Wähle unter *Wähle für jede Leuchte das Becken, zu dem sie gehört.* für jede Leuchte des Kontos ein **Becken**.
3. Entscheide dich bei **Angemeldet bleiben**. Es ist anfangs eingeschaltet. Eingeschaltet speichert Cora dein GNC-Passwort verschlüsselt und meldet sich von selbst wieder an. Ausgeschaltet speichert Cora nur eine vorübergehende Anmeldung und schickt dir eine Benachrichtigung, wenn du dich erneut anmelden musst.
4. Tippe auf **Mit Cora verknüpfen**.

Cora prüft dein GNC-Konto alle 15 Minuten. Nimmt GNC die Anmeldung nicht mehr an, bekommst du die Benachrichtigung **GNC erneut verbinden**, und im Abschnitt **GNC-Konto** der Leuchte steht **Anmeldung nötig**. Tippe auf **Erneut verbinden**, um dich wieder anzumelden.

**Kontoverknüpfung aufheben** auf der Seite der Leuchte beendet das Lesen des Zeitplans dieser Leuchte von GNC und löscht die dafür gespeicherte Anmeldung.

## Die Seite der Leuchte {#the-lights-page}

Öffne die Leuchte im Tab **Geräte** oder tippe auf ihre Kachel im Dashboard (siehe [Im Dashboard](#on-the-dashboard)). Von oben nach unten zeigt die Seite:

- **Status**: das Modell, die Firmware und wann Cora zuletzt von der Leuchte gehört hat.
- **Steuerung**: **Gewitter** und **Farben** (siehe unten). Sie erscheinen erst, wenn ein Cora Max die Leuchte liest.
- **Zeitplan**: das Programm, das die Leuchte fährt, und ein Diagramm ihres Tages, daneben **Zeitplan bearbeiten** und **Programme** (siehe [Programme](#programs)). Ohne verknüpftes GNC-Konto steht dort *Verknüpfe dein GNC-Konto, um Programme zu bearbeiten.* und die Taste **GNC-Konto verknüpfen**.
- **Aktuelle Lichtleistung**: was jeder der sieben Kanäle gerade tut, dazu die geschätzte Leistung der Leuchte in Watt, berechnet aus ihren angegebenen 140 W. Für GNC gibt es keinen PAR-Wert.
- **Temperatur**: **LED 1**, **LED 2** und **Steuerung**, mit einer Warnung, wenn die Leuchte heiß wird.
- **Effekte**: **Wolkenwahrscheinlichkeit**, **Mond folgt der Mondphase**, der heutige **Mond** und, wenn er an ist, der **Manueller Modus**.
- **Verbindung**: der Zustand von **WLAN** und **GNC-Cloud** der Leuchte und wann sie zuletzt gesehen wurde.
- **GNC-Konto**: **Verknüpft**, **Anmeldung nötig**, **Update nötig** oder **Nicht verknüpft**.
- **Gerät entfernen**, im Drei-Punkte-Menü der Seite. Es ist die einzige Stelle zum Entfernen einer Leuchte, für Handy und Cora Max: Das Cora Max liest sie nicht mehr, der Verlauf bleibt.

## Im Dashboard {#on-the-dashboard}

Eine GNC-Leuchte kann als Kachel im Dashboard auf dem Handy stehen. Tippe im Dashboard-Editor auf **Kachel hinzufügen**, wähle **Licht** (*Jede Beleuchtung dieses Beckens*) und dann die Leuchte nach Namen. Ein Tipp auf die Kachel öffnet die Seite der GNC-Leuchte. Mehr in der [Widget-Referenz](/help/mobile-widgets). Sind zwei oder mehr GNC-Leuchten im Becken, bietet der Editor auch eine Kachel **Alle GNC-Leuchten** an, die die Seite **Alle GNC-Leuchten** öffnet (siehe [Alle GNC-Leuchten](#all-gnc-lights)).

## Alle GNC-Leuchten {#all-gnc-lights}

Hat das Becken mehrere GNC-Leuchten, tippe in **Geräte** auf die Gruppenzeile **GNC** oder auf dem Dashboard auf die Kachel **Alle GNC-Leuchten**, um die Seite **Alle GNC-Leuchten** zu öffnen. Sie hat dieselben Aktionen wie die Seite einer einzelnen Leuchte. Oben kannst du mit dem Chip **Ganzes Becken** und je einem Chip pro Leuchte alle Leuchten gemeinsam oder eine einzelne bearbeiten. Ist **Ganzes Becken** gewählt, gelten der Ring **Helligkeit**, **Zeitplan bearbeiten** und **Dieses Programm verwenden** für jede gewählte Leuchte, denn die Leuchten in einem GNC-Aquarium teilen sich ein Programm.

## Helligkeit und Modi {#brightness-and-modes}

**Helligkeit** ist ein Ring auf der Seite der Leuchte, wie der Intensitätsring bei einer Radion. Er entspricht dem hellsten Kanal des Programms, wie bei einer ATI-Leuchte: Der Ring skaliert das ganze Programm so, dass sein hellster Kanal den eingestellten Wert erreicht. **100 %** ist dein Programm wie eingestellt. Zieh daran, und die Leuchte folgt sofort, über den Cora Max daneben. Einen Moment nach dem Loslassen schreibt Cora das skalierte Programm in dein GNC-Konto, und die Leuchte führt es dann aus. Cora sagt *Helligkeit auf 60 % gesetzt* und bietet **Rückgängig** an. Dein GNC-Konto muss dafür verknüpft sein. Ohne Konto sagt der Ring es dir. Ist **Ganzes Becken** gewählt, gilt er für jede gewählte Leuchte.

Der **Helligkeitsverlauf** in den **Leuchten-Einstellungen** (**Einstellungen** im Drei-Punkte-Menü) listet jede Änderung. **Wiederherstellen** setzt die Leuchte so zurück, wie sie damals war. Vor jeder Programmänderung behält Cora außerdem eine Kopie des bisherigen Programms. Du findest sie unter **Vor jeder Änderung** in **Programme**; tippe auf **Wiederherstellen**, um dorthin zurückzukehren.

**Dimmen**, **Foto** und **Fisch** sind Modi. Wähl einen und lege fest, wie lange er läuft (1, 5, 15, 30 oder 60 Minuten). Danach kehrt die Leuchte zu ihrem Programm zurück, nach etwa 5 Sekunden auch, wenn du früher mit **Dimmen beenden** (oder Foto, oder Fisch) abbrichst. Unter **Leuchten-Einstellungen → Modi** legt die **Dimmstufe** fest, wie weit die Leuchte dimmt. Foto und Fisch legen je einen Anteil jeder Farbe fest. **Speichern** behält deine Werte, **Auf Standard zurücksetzen** bringt die Standardwerte zurück. Die Einstellungen für **Dimmen**, **Foto** und **Fisch** gelten für jede GNC-Leuchte im Becken.

Helligkeit und Modi warten, solange ein Gewitter oder ein anderer Modus läuft: *Warte, bis das Gewitter oder der Modus endet*.

## Gewitter und Farben {#storm-and-colours}

Diese gibt es auf dem Cora Max und auf deinem Handy. Vom Handy gehen sie an das Cora Max neben der Leuchte, funktionieren also auch unterwegs, solange dieses Cora Max an und online ist.

**Gewitter** fragt *Wie lange soll das Gewitter dauern?* Wähle 1, 5, 15, 30 oder 60 Minuten. Solange es läuft, zeigt die Seite, wann es endet. Direkt nach dem Start zählt die Taste **Stopp in 10 s** herunter und wird dann zu **Gewitter beenden**. Nach dem Beenden kehrt die Leuchte in etwa 10 Sekunden zu ihrem Programm zurück.

**Farben** öffnet sieben Balken: UV 405, UV 420, Blue, White, Red, Moon W und Moon B. Zieh an einem Balken, und die Leuchte folgt. Manuelle Farben halten bis zu 30 Minuten, mit Countdown (*Zurück zum Zeitplan in 29:41*). Tippe auf **Zurück zum Zeitplan**, um früher zu beenden. Schließt du das Blatt oder verlässt Cora Mobile, endet das ebenfalls. Während eines Gewitters kannst du keine Farben einstellen: **Farben** öffnet sich wieder, wenn das Gewitter endet.

Kann ein Befehl nicht ausgeführt werden, sagt Cora warum, zum Beispiel *Ein Cora Max in der Nähe dieser GNC-Leuchte muss online sein, um das zu senden.* oder *Cora Max konnte die GNC-Leuchte per Bluetooth nicht erreichen. Versuche es erneut.*

## Programme {#programs}

Mit verknüpftem GNC-Konto liest und änderst du die Programme der Leuchte im Teil **Zeitplan** ihrer Seite. Ohne verknüpftes Konto tippst du zuerst auf **GNC-Konto verknüpfen** (*Verknüpfe dein GNC-Konto, um Programme zu bearbeiten.*). Die Leuchte übernimmt eine Änderung in wenigen Minuten (*Gespeichert. Die Leuchte übernimmt es in wenigen Minuten.*).

- **Zeitplan bearbeiten** öffnet den Editor für das Programm, das die Leuchte gerade fährt. Ändere die Punkte im Diagramm und tippe dann auf **Programm speichern**. Eine GNC-Vorlage wird nie verändert: Beim Speichern entsteht deine eigene Kopie (" (Cora)" wird an den Namen gehängt), die die Leuchte dann fährt.
- **Programme** öffnet die Liste der Programme in deinem GNC-Konto. Das Programm, das die Leuchte fährt, ist mit **Aktiv** markiert, die eigenen Vorlagen von GNC mit **GNC-Vorlage**, und jede Zeile zeigt ihre Beschreibung und die Zahl ihrer Punkte. Tippe auf eine Zeile für **Dieses Programm verwenden**, **Programm bearbeiten**, **Duplizieren** oder **Programm löschen**. Eine Vorlage lässt sich nur duplizieren (*Dupliziere sie und bearbeite die Kopie.*), und das aktive Programm kannst du erst löschen, wenn du ein anderes verwendest. **Programm löschen** fragt nach einer Bestätigung, **Duplizieren** nach einem Namen und einer optionalen Beschreibung für die Kopie.
- **Neues Programm**, die Taste unten in der Liste, startet ein neues Programm im Editor.
- Das Menü oben rechts hat **Auf GNC-Standard zurücksetzen**. Nach deiner Bestätigung setzt es den Zeitplan der Leuchte auf die Werkseinstellungen von GNC zurück.

Unten im Editor enthält **Programmeinstellungen**: **Programmname** (1 bis 60 Zeichen), **Beschreibung (optional)** (bis zu 1000 Zeichen), **Wolkenwahrscheinlichkeit**, **Mondlicht** (mit **Mond blau** und **Mond weiß**) und **Mondlicht folgt der Mondphase**, wofür das Mondlicht an sein muss. Ein Programm hat 3 bis 48 Punkte. Der Editor hat denselben Ring **Helligkeit** wie der der Radion (siehe [EcoTech](/help/mobile-ecotech#radion)). Nimmt GNC eine Änderung nicht an, sagt Cora es, und nichts wird geändert. Der Editor hat außerdem **Verschieben**, **Ende** und **Von anderer Leuchte laden** (siehe [Werkzeuge im Zeitplan-Editor](/help/mobile-straton#editor-tools)).

## Lichtkarte und Leuchtengruppen {#light-map-and-groups}

**Lichtkarte** (ein Würfel) auf der Seite der Leuchte öffnet die Karte des ganzen Beckens. Auf der Karte ist das PAR eine Schätzung aus dem Zeitplan der Leuchte, wie bei den anderen Marken. Eine GNC-Leuchte kann auch Teil einer Leuchtengruppe sein, mit anderen GNC-Leuchten oder mit Leuchten anderer Marken. Siehe [Leuchtengruppen, Lichtkarte und Anordnung](/help/mobile-lights).

## Warnungen {#alerts}

- Die **Übertemperatur-Warnung**, ein Schalter auf der Seite der Leuchte, ist anfangs eingeschaltet. Sie benachrichtigt dich, wenn die Leuchte Überhitzung meldet oder 60 °C erreicht, und noch einmal, wenn wieder alles in Ordnung ist. Die Seite selbst zeigt ab 57 °C eine Warnung und ab 60 °C eine kritische.
- Eine Leuchte gilt als online, solange Cora innerhalb der längeren Zeitspanne aus 60 Minuten oder drei Messintervallen von ihr gehört hat (etwa 90 Minuten bei den üblichen 30 Minuten). Wird sie länger still, bekommst du *meldet keine Daten mehr*. Es zählt, wenn entweder das Cora Max oder dein verknüpftes GNC-Konto von der Leuchte hört. Prüfe ihre Stromversorgung, die Bluetooth-Reichweite und ob das Cora Max an ist. Mehr unter [Warnungen und Schwellenwerte](/help/mobile-alerts#stopped-reporting).

Der Schalter **Leuchte antwortet nicht mehr** auf der Seite der Leuchte ist zuerst eingeschaltet. Schaltest du ihn aus, schickt Cora für diese Leuchte keine *meldet sich nicht mehr*-Warnung mehr und löscht eine offene. **Effekte ändern** unter **Effekte** öffnet die Einstellungen des Programms, etwa das Mondlicht und das Folgen der Mondphase.

## Automationen, Sprache und Aktivitätsprotokoll {#automations-voice-activity}

- **Automationen.** Auf deinem Handy listet die Aktion **Ein EcoTech-, GNC- oder ATI-Gerät steuern** deine GNC-Leuchten auf. Eine GNC-Leuchte hat zwei Schritte: **Gewitter starten** (mit **Gewitterdauer**, 1 bis 60 Minuten) und **Gewitter beenden**. Szenen auf dem Cora Max haben dieselben zwei Schritte unter **Eine GNC-Leuchte steuern**. Siehe [Automationen](/help/mobile-automation).
- **Sprache.** Sag zu Cora Assistant oder Cora Max: *"Starte ein Gewitter auf der Riffleuchte für 10 Minuten."* oder *"Beende das Gewitter."* Cora fragt nach deinem Ja, bevor sie es tut. Dafür brauchst du Cora Max 0.28.192 oder neuer oder ein aktuelles Cora Mobile. Farben und Programme lassen sich nicht per Sprache einstellen.
- **Aktivitätsprotokoll.** Gewitterstarts und -enden sowie manuelle Farben erscheinen im [Aktivitätsprotokoll](/help/mobile-activity), auf dem Handy und auf dem Cora Max.
- **Weitere Regeln.** Die Gerätestörung **GNC-Leuchte zu heiß** kann eine Regel starten. Wie der Tab Geräte eine Leuchte beurteilt, die still geworden ist, steht unter [Bluetooth-Geräte](/help/mobile-devices#devices-bluetooth).

## Was unterwegs funktioniert {#away-from-home}

- Mit verknüpftem GNC-Konto: der Zeitplan, der Programmname, ob GNC die Leuchte sehen kann, die Temperaturwarnungen und das Bearbeiten von Programmen.
- Mit einem Cora Max neben der Leuchte, das online ist: **Gewitter**, **Farben** und Gewitter, die eine Automation oder die Sprache startet.
- Immer nur lesend: die aktuelle Leistung, die Effekte und der WLAN-Zustand.

Das WLAN der Leuchte lässt sich in Cora Mobile nicht ändern, deshalb gibt es dort keine Schaltfläche dafür. Nutze die GNC-App Neeos. Cora Max zeigt in den Einstellungen der Leuchte **WLAN ändern**, aber das ist deaktiviert, bis es getestet wurde.

## Fehlerbehebung {#troubleshooting}

- **Keine Leuchte gefunden.** Geh näher an die Leuchte, prüf, ob Bluetooth an ist und Cora die Berechtigung hat, und tippe dann auf **Erneut suchen**.
- **Kein Gewitter und keine Farben auf der Seite.** Noch liest kein Cora Max die Leuchte. Stell ein Cora Max näher an die Leuchte und prüf, ob es an ist.
- *Noch liest kein Cora Max diese GNC-Leuchte. Stelle ein Cora Max in ihre Nähe und versuche es erneut. Es wurde nichts gesendet.* Gleiche Lösung.
- *Zu viele Änderungen in kurzer Zeit, daher wurde diese nicht gesendet. Versuche es gleich noch einmal.* Warte einen Moment und versuch es dann erneut.
- *GNC hat diese E-Mail und dieses Passwort nicht akzeptiert.* Nimm die Anmeldung aus der GNC-App Neeos. Steht auf der Seite *Aktiviere dein GNC-Konto in der Neeos-App und verbinde dich dann erneut.*, tu das zuerst.

Dieselbe Leuchte auf dem Wandbildschirm ist unter [Ausrüstung mit Cora Max steuern](/help/max-device-control#gnc) beschrieben.
