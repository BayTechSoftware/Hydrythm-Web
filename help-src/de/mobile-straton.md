---
title: ATI-Straton-X-Leuchten
description: Füge eine ATI Straton X hinzu, sieh Zeitplan und sechs Kanäle, starte Dimmen, Foto oder Fisch, stelle Farben ein, speichere Zeitpläne und steuere sie per Sprache.
section: Cora Mobile
reviewed: 2026-12-22
order: 20
group: Equipment
twin: max-device-control
---

Die ATI Straton X ist eine Riff-Leuchte, die nur per Bluetooth arbeitet. Cora liest und steuert sie über das Cora Max des Beckens, deshalb muss ein Cora Max in der Nähe der Leuchte sein. Starte unter **Geräte → Gerät hinzufügen → ATI**.

## Was du brauchst {#what-you-need}

- Ein Cora Max im Becken, nahe der Leuchte. Das Cora Max liest die Leuchte per Bluetooth und schickt deine Befehle an sie. Ohne eines zeigt die Zeile **ATI** **Erfordert Cora Max** und bleibt ausgegraut.
- Dein Handy nahe der Leuchte, solange du sie hinzufügst, mit eingeschaltetem Bluetooth und Bluetooth-Berechtigung für Cora.
- Die ATI-App Reef Pilot, geschlossen auf jedem Handy (siehe unten).

## Eine Leuchte hinzufügen {#adding-a-light}

1. Schließe zuerst die ATI-App Reef Pilot. Die Leuchte taucht nur auf, solange nichts anderes mit ihr verbunden ist.
2. Geh zu **Geräte → Gerät hinzufügen → ATI**.
3. Dein Handy findet die Leuchte an ihrem Namen. Wähl sie aus.
4. Wähl das Becken und gib der Leuchte einen Namen.

Eine Leuchte gehört zu einem Becken. Cora koppelt die Leuchte nicht, setzt sie nicht zurück, aktualisiert ihre Firmware nicht und ändert ihre WLAN-Einstellungen nicht.

Du kannst mehrere Leuchten auf einmal hinzufügen. Cora fragt nur nach einem Namen, wenn du eine einzelne Leuchte hinzufügst.

## Die Seite der Leuchte {#the-lights-page}

Auf dem Handy hat die Leuchte eine eigene Seite mit denselben Aktionen wie am Cora Max. Sie zeigt:

- Den heutigen Zeitplan als Diagramm und die sechs Kanäle: **UV**, **Blau 1**, **Blau 2**, **Weiß 1**, **Weiß 2** und **Rot**.
- Den Status: online oder nicht, wann Cora Max sie zuletzt gelesen hat, Modell, Firmware und **MAC** sowie die Temperaturen von **LED 1**, **LED 2** und **Controller**.
- Den **Helligkeits**-Regler.
- **Zeitplan bearbeiten** und **Zeitpläne**.
- **Dimmen**, **Foto**, **Fisch** und **Farben**.
- Geschätzte **PAR** und Watt (siehe [Helligkeit, PAR und Watt](#brightness-par-watts)).

Am Cora Max erscheint die Leuchte auf der Seite Lights zusammen mit Radion- und GNC-Leuchten. Siehe [Geräte am Cora Max steuern](/help/max-device-control#ati-straton-x).

## Modi und Farben {#modes-and-colours}

**Dimmen**, **Foto** und **Fisch** sind zeitgesteuerte Modi. Standard sind 15 Minuten, danach kehrt die Leuchte zu ihrem Zeitplan zurück. Mit **Farben** stellst du die sechs Kanäle 15 Minuten lang von Hand ein.

Wenn du auf **Dimmen**, **Foto** oder **Fisch** tippst, fragt Cora nach der Dauer: 1, 5, 15, 30 oder 60 Minuten. **Dimmen** nutzt die **Dimmstufe** aus den Leuchteneinstellungen, **Foto** und **Fisch** nutzen die dort eingestellten Farben.

## Zeitpläne {#schedules}

Cora zeigt den Zeitplan, den sie zuletzt gesendet hat. Cora Max kann außerdem den Zeitplan lesen, den die Leuchte wirklich ausführt (siehe [Mondlicht, Jahreszeiten und mehr](#moonlight-seasons-more)).

- **Zeitplan bearbeiten** ändert den Zeitplan, den die Leuchte fährt.
- **Zeitpläne** listet die eingebauten Zeitpläne: **Cora**, **SPS**, **LPS**, **Mixed**, **Deep Sea**, **Shallow Reef** und **Toms Korallen**. Du kannst den aktuellen Zeitplan auch unter einem Namen speichern.
- Vor jeder Zeitplanänderung speichert Cora den bisherigen Zeitplan unter **Vor jeder Änderung** in **Zeitpläne** (die letzten 20 bleiben erhalten), sodass du zu ihm zurückkehren kannst. Eine Helligkeitsänderung machst du stattdessen mit **Rückgängig** rückgängig.
- Ein gespeicherter Zeitplan lässt sich umbenennen oder löschen. Cora fragt nach, bevor sie einen löscht.
- Ein gespeicherter Zeitplan lässt sich auf jeder ATI-Leuchte im Becken verwenden.

## Werkzeuge im Zeitplan-Editor {#editor-tools}

Der Zeitplan-Editor hat diese Werkzeuge, für jede Leuchtenmarke:

- **Verschieben** schiebt den Zeitplan in Schritten von 15 Minuten früher oder später.
- **Ende** verlängert oder verkürzt das Ende des Plateaus in Schritten von 15 Minuten.
- **Von anderer Leuchte laden** kopiert den Zeitplan einer anderen Leuchte in den Editor. Das geht auch zwischen Marken: Cora ordnet die Kanäle so gut wie möglich zu.
- **Aus einem Freigabecode** und, auf dem Handy, **Aus einer Datei** sind zwei weitere Quellen unter **Von anderer Leuchte laden**. Sie füllen den Editor auf dieselbe Weise, mit derselben Kanalzuordnung.

## Zeitplan teilen {#share-a-schedule}

Du kannst den Zeitplan einer Leuchte mit anderen Riffaquarianern teilen, für jede Leuchtenmarke.

- **Teilen** (beim aktuellen Zeitplan einer Leuchte und bei einem gespeicherten Zeitplan) erzeugt einen Freigabecode wie `CORA-7K2M-9QXD`. Schick den Code an die andere Person. Ein Code funktioniert ein Jahr lang. Du siehst deine Codes und kannst jeden jederzeit widerrufen. Ein widerrufener Code funktioniert sofort nicht mehr.
- Auf dem Handy speichert **Datei exportieren** denselben Zeitplan als Datei, die du per Chat oder E-Mail verschicken kannst.
- Die andere Person öffnet im Zeitplan-Editor **Von anderer Leuchte laden** und wählt **Aus einem Freigabecode** (Code eingeben) oder, auf dem Handy, **Aus einer Datei**. Cora liest auch die Zeitplan-Datei, die ATI Reef Pilot exportiert. Cora ordnet die Kanäle so gut wie möglich zu, und an der Leuchte ändert sich nichts, bis die Person **Speichern** tippt.
- Eine Freigabe enthält nur den Zeitplan: Name, Leuchtenmarke, Kanalnamen und Punkte (bis zu 48 Punkte und 16 Kanäle). Sie enthält keine Beckendaten und keine persönlichen Daten. Du kannst 20 Codes pro Tag erstellen.

## Alle ATI-Leuchten {#all-ati-lights}

Hat das Becken mehrere ATI-Leuchten, tippe in **Geräte** auf die Gruppenzeile **ATI** oder auf dem Dashboard auf die Kachel **Alle ATI-Leuchten**, um die Seite **Alle ATI-Leuchten** zu öffnen. Sie hat dieselben Aktionen wie die Seite einer einzelnen Leuchte. Oben kannst du mit dem Chip **Ganzes Becken** und je einem Chip pro Leuchte alle Leuchten gemeinsam oder eine einzelne bearbeiten.

## Helligkeit, PAR und Watt {#brightness-par-watts}

**Helligkeit** ist der hellste Kanal des Zeitplans, als Regler auf der Seite der Leuchte. Bewegst du ihn, skaliert Cora den ganzen Zeitplan so, dass sein hellster Kanal den eingestellten Wert erreicht. Die Punkte, die du bearbeitet hast, bleiben erhalten und werden nur skaliert. Nach einer Änderung stellt **Rückgängig** in der Meldung unten die vorherige Helligkeit wieder her.

Die angezeigten PAR-Werte (in den Tiefen, die du wählst, siehe [Mondlicht, Jahreszeiten und mehr](#moonlight-seasons-more)) und die Watt sind Schätzungen, die aus den Kanalwerten berechnet werden. Die Leuchte misst sie nicht.

## Mondlicht, Jahreszeiten und mehr {#moonlight-seasons-more}

Sie nutzen die eigenen Funktionen der Leuchte, daher hängt es von ihrer Firmware ab, was möglich ist.

- **Mondlicht.** Nachts zeigt die Leuchte den Mond für dein Riff: seine Phase, den Aufgang und den Untergang. Schalte **Mondlicht** in den Einstellungen der Leuchte ein und wähle die höchste Helligkeit, 0,2 bis 0,5 %, derselbe Bereich wie in Reef Pilot. Die Einstellung gilt für das ganze Becken. Cora Max schreibt sie auf jede Leuchte, die sie unterstützt, und schreibt sie erneut, wenn eine Leuchte zurückgesetzt wird.
- **Jahreszeiten.** Die Tageslänge folgt einem Riffstandort. Wähle eines von neun Riffen (zum Beispiel das Great Barrier Reef oder das Rote Meer) oder gib eigene Koordinaten ein. Auch das ist eine Einstellung für das ganze Becken.
- **PAR nach Tiefe.** Gib die Beckenhöhe und den Abstand von der Lampe zum Wasser ein und wähle bis zu vier Tiefen. Cora schätzt den PAR in jeder Tiefe für die Farben, die die Leuchte gerade zeigt, pro Lampe, und bewertet ihn für SPS-, LPS- oder gemischte Korallen. Das ist eine Schätzung aus den Referenzdaten von ATI, keine Messung.
- **Spektrum.** Ein Diagramm der Leistung der Leuchte über die Wellenlängen für die aktuellen Farben, mit den Bändern, die Korallen nutzen.
- **Tag Vorschau.** Spielt den ganzen Tag in 20 bis 60 Sekunden auf der Leuchte ab. Danach läuft die Leuchte wieder nach ihrem Zeitplan.
- **Zeitplan-Prüfung.** Cora Max liest den Zeitplan, den die Leuchte wirklich ausführt, und sagt dir, ob er mit dem von Cora gesendeten übereinstimmt. Führt die Leuchte einen anderen Zeitplan aus, etwa weil du ihn in ATI Reef Pilot geändert hast, übernimmt Cora Max ihn (siehe [Außerhalb von Cora geändert](#changes-outside-cora)). Innerhalb von 10 Minuten nach einem Speichern aus Cora tut es das nicht, und dann kannst du den Zeitplan der Leuchte als Coras Zeitplan übernehmen oder Coras Zeitplan wiederherstellen. Cora sichert zuvor den bisherigen Zeitplan. Reef Buddy nutzt den eigenen Zeitplan der Leuchte, wenn er neuer ist als der von Cora.
- **Sprache.** Cora Assistant kann **Mondlicht** und **Jahreszeiten** ein- oder ausschalten und den Mond, den PAR und lesen, ob die Leuchte Coras Zeitplan ausführt. Per Sprache geht Mondlicht bis 0,5 %. Für einen helleren Mond nutze die App.

**Firmware.** Eine Leuchte mit älterer Firmware funktioniert wie bisher weiter. **Mondlicht** und **Jahreszeiten** brauchen die Leuchtenfirmware 1.4 oder neuer. Cora zeigt sie bei einer älteren Leuchte als nicht verfügbar an, mit der Meldung „Braucht Leuchtenfirmware 1.4 oder neuer (Update in ATI Reef Pilot)“. Cora aktualisiert nie die Firmware: Nutze dafür ATI Reef Pilot.

## Außerhalb von Cora geändert {#changes-outside-cora}

Änderst du den Zeitplan einer Leuchte außerhalb von Cora, etwa in ATI Reef Pilot, sieht Cora Max, dass die Leuchte einen anderen Zeitplan ausführt als Coras Kopie, und übernimmt den Zeitplan der Leuchte als Coras Zeitplan. Es sendet nichts an die Leuchte. Dein bisheriger Zeitplan bleibt unter **Zeitpläne**, und das [Aktivitätsprotokoll](/help/mobile-activity) listet „Der Zeitplan der Lampe wurde außerhalb von Cora geändert“. Cora Max tut das nicht innerhalb von 10 Minuten nach einem Speichern aus Cora, weil die Leuchten diesen Zeitplan womöglich noch weitergeben. Das Handy zeigt den Zeitplan, den Cora Max übernommen hat.

Drei Dinge gibt es nur auf Cora Max: einen Hinweis auf der Seite der Leuchte („Außerhalb von Cora geändert 09:07: Cora zeigt jetzt den Zeitplan der Leuchte. Dein vorheriger ist unter Zeitpläne.“), **Als Zeitplan speichern** im Zeitplan-Editor und einen Schalter **Mondlicht**, der zeigt, was die Leuchten ausführen, solange Cora keine Mondlicht-Einstellung für das Becken hat. Siehe [Ausrüstung mit Cora Max steuern](/help/max-device-control#ati-straton-x).

## Lichtkarte und Leuchtengruppen {#light-map-and-groups}

**Lichtkarte** (ein Würfel) auf der Seite einer Leuchte öffnet die Karte des ganzen Beckens. Du kannst ATI-Leuchten auch in einer Leuchtengruppe zusammenfassen, allein oder zusammen mit Leuchten anderer Marken. Siehe [Leuchtengruppen, Lichtkarte und Anordnung](/help/mobile-lights).


## Das Mondlicht-Blatt {#moonlight-sheet}

Ein **Mondlicht**-Blatt listet alle Leuchten des Beckens auf, mit der Bedienung, die zur jeweiligen Marke passt:

- **ATI Straton X** (Firmware 1.4 oder neuer): **Mondlicht** ein- oder ausschalten und die hellste Stufe wählen, wie unter [Mondlicht, Jahreszeiten und mehr](#moonlight-seasons-more).
- **Radion**: Das Blatt zeigt die Mondeinstellung der Leuchte und ändert sie, wo Cora das sicher kann. Sonst zeigt es nur den Zustand.
- **GNC**: Ob der Mond der Mondphase folgt, ist eine Einstellung des GNC-Programms. Das Blatt zeigt sie deshalb nur an und verweist auf den Programm-Editor.
- **Jahreszeiten** gibt es nur für ATI Straton X. Die anderen Leuchten zeigen „Für diese Leuchte nicht verfügbar“.

## Einstellungen und Warnungen {#settings-and-alerts}

**Einstellungen** im Drei-Punkte-Menü der Seite der Leuchte öffnet die **Leuchteneinstellungen**:

- **Modi**: die **Dimmstufe** (5 bis 100 %, anfangs 30 %) und die Farben von **Fotomodus** und **Fischmodus**. **Auf Standard zurücksetzen** holt Coras Farben zurück. Die Einstellungen für **Dimmen**, **Foto** und **Fisch** gelten für jede ATI-Leuchte im Becken.
- **Auslesen**: wie oft Cora Max die Leuchte liest (5, 15, 30 oder 60 Minuten).
- **Warnungen**, alle standardmäßig eingeschaltet:
  - **Leuchte antwortet nicht mehr**. Siehe [Warnungen und Schwellenwerte](/help/mobile-alerts#stopped-reporting).
  - **Übertemperatur-Warnung**: wenn **LED 1**, **LED 2** oder der Controller 60 °C erreicht.
  - **Uhr mehr als 5 Min. falsch**: die Minuten lassen sich von 1 bis 60 einstellen.
- **Umbenennen** und **Gerät entfernen** stehen im Drei-Punkte-Menü der Seite, und das Becken änderst du in den **Leuchteneinstellungen**. Beim Entfernen der Leuchte bleiben ihre gespeicherten Zeitpläne und Einstellungen beim Becken. Füge die Leuchte demselben Becken wieder hinzu, und sie sind wieder da. Beim Verschieben in ein anderes Becken werden ihre gespeicherten Zeitpläne, Einstellungen und ihr Name dorthin kopiert.

**Uhr stellen** ist auf der Seite der Leuchte. Es stellt die Uhr der Leuchte, und die Seite zeigt die Zeitzone der Leuchte. Die Zeitzone wird nur gesendet, wenn sie von der des Beckens abweicht.

Eine Regel oder Szene kann die Uhr der Leuchte mit dem Schritt **ATI: Uhr stellen** (am Handy **Uhr stellen**) auf die eigene Zeit und Zeitzone des Cora Max stellen. Auch die Gerätestörungen **ATI Straton zu heiß** und **Uhr der ATI Straton geht falsch** können eine Regel starten. Wie der Tab Geräte eine Leuchte beurteilt, die still geworden ist, steht unter [Bluetooth-Geräte](/help/mobile-devices#devices-bluetooth).

## Automationen, Sprache und Aktivitätsprotokoll {#automations-voice-activity}

- **Automationen.** Automationen auf dem Handy und Szenen am Cora Max können **Dimmen**, **Foto** oder **Fisch** für 1 bis 60 Minuten starten, ihn beenden, zu einem eingebauten oder gespeicherten Zeitplan wechseln oder die Helligkeit als % des Zeitplans einstellen. Siehe [Automationen](/help/mobile-automation).
- **Mondlicht und Jahreszeiten.** Eine Regel oder Szene kann außerdem Mondlicht und Jahreszeiten ein- oder ausschalten.
- **Sprache.** Cora Assistant kann die Leuchte lesen. Nach deiner Bestätigung kann er einen Modus starten oder beenden, zu einem eingebauten Zeitplan wechseln oder die Helligkeit einstellen.
- **Uhr per Sprache.** Cora Assistant kann auch die Uhr der Leuchte auf die Zeit des Cora Max stellen, nachdem du bestätigt hast.
- **Aktivitätsprotokoll.** Aktionen erscheinen im [Aktivitätsprotokoll](/help/mobile-activity) unter **ATI**.

## Fehlerbehebung {#troubleshooting}

Wenn die Leuchte nicht antwortet:

- Stell sicher, dass die App Reef Pilot auf jedem Handy geschlossen ist.
- Stell sicher, dass die Leuchte Strom hat.
- Stell sicher, dass das Cora Max in Bluetooth-Reichweite der Leuchte ist.
- Taucht die Leuchte beim Hinzufügen nicht auf, schließe Reef Pilot und suche erneut.

Dieselbe Leuchte auf dem Wandbildschirm ist unter [Geräte am Cora Max steuern](/help/max-device-control#ati-straton-x) beschrieben.
