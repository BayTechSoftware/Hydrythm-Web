---
title: Ausrüstung mit Cora Max steuern
description: Geräteseiten auf Cora Max für Neptune Apex, Trident und DŌS, Red Sea ReefBeat, Jecod und AquaWiz, nach Marke sortiert.
section: Cora Max
reviewed: 2026-12-22
order: 6
group: Equipment
twin: mobile-device-control
---

Auf dieser Seite geht es darum, was du auf der Seite jedes Geräts auf Cora Max sehen und tun kannst, Marke für Marke. Cora Max erreicht dieselbe Ausrüstung wie dein Handy. Öffne eine Geräteseite über das Gerätesymbol in der oberen Leiste, über **Einstellungen → Geräte** oder indem du auf dem Dashboard auf eine Gerätekachel tippst.

![Eine Apex-Seite auf Cora Max mit ihren Fütterungstasten und Steckdosen](img/max-device-control.webp "Feed A bis D und Abbrechen, dann die Steckdosen, für einen Wandbildschirm angeordnet.")

:::warning Diese Steuerung wirkt auf laufende Ausrüstung
Es gibt keine Vorschau und kein Rückgängig. Ein Befehl geht raus, sobald du tippst, aber gesendet heißt nicht erledigt. Er kommt mit **Bestätigt**, **Unbestätigt**, **Abgelehnt** oder **Keine Änderung** zurück, und unter [Aktivitätsprotokoll](/help/max-activity) siehst du, was davon.
:::

Ausrüstung fügst du am Cora Max (**Gerät hinzufügen** unter **Einstellungen → Geräte**) oder auf dem Handy hinzu. An ein anderes Becken verschieben und entfernen geht auf dem Handy. Cora Max zeigt sie, sobald dein Konto sie hat. Siehe [Geräte hinzufügen und entfernen](/help/max-devices#adding-and-removing-devices) und [Deine Ausrüstung verbinden](/help/mobile-connections).

## Was eine Seite hat {#what-has-a-page}

| Gerät | Zeigt |
|---|---|
| **Neptune Apex** | Sonden und Steckdosen, und du kannst jede Steckdose schalten |
| **Trident** | Teststatus, Reagenz- und Abfallstand und eine Taste, um einen Test zu starten |
| **DŌS**, auch der DŌS QD | Für jeden Kopf Dosierung, Zeitplan, Reichweite und Behältervolumen (mit Pausieren, Befüllen, Jetzt dosieren und einer einmaligen Messung über zwanzig Sekunden) |
| **Red Sea ReefBeat** | Was das Gerät hat: Dosierköpfe, Nachfüllbehälter, Rollentage, Pumpenmodus |
| **Jecod** | Pumpenmodus und Intensität und ihr Zeitplan |
| **AquaWiz** | Seine Messwerte und die Pumpe, **Jetzt auslesen** und den Schalter **Auch pH-Wert lesen** |

Die meisten Geräteseiten haben oben rechts ein Drei-Punkte-Menü mit **Umbenennen**, **Warnungen**, **Einstellungen**, **In ein anderes Becken verschieben** und **Entfernen**, jeweils nur, was das Gerät unterstützt. Die Apex-Seite hat keines. Bei Leuchten wählst du vor **Umbenennen** eine Leuchte oder Gruppe aus. Ein neuer Name erscheint auch auf deinem Handy. Mehr dazu unter [Geräte und Gerätezustand](/help/max-devices).

## Wenn das Internet ausfällt {#internet-down}

Manche Ausrüstung schaltet dieses Cora Max direkt über dein Heimnetz, zum Beispiel deine Neptune Apex-Steckdosen auf dem Cora Max am Becken. Ein Tippen dort kann also auch funktionieren, wenn dein Internet ausgefallen ist. Befehle von deinem Handy, Szenen, Automationen und Befehle von einem zweiten Cora Max gehen über Cora Cloud und brauchen deshalb das Internet.

## Läuft gerade {#running-now}

Solange etwas läuft, sitzt in der Kopfzeile eine Anzeige **Läuft gerade**: ein Fütterungsmodus, eine zeitgesteuerte Szene, eine Dosierung, ein Update-Download oder eine Kalibrierung. Tippe darauf, dann öffnet sich eine Karte mit einer Zeile für jede laufende Aufgabe und ihrer Uhr. Eine Zeile hat die Schaltfläche **Stopp**, wo Cora diese Art von Aufgabe stoppen kann, und eine Schaltfläche, die die Seite des Geräts öffnet. Nach dem Tippen auf **Stopp** wird daraus **Gestoppt**, oder in Orange **Nicht bestätigt**, wenn das Gerät es nicht bestätigt hat. Eine Fütterung, die du außerhalb von Cora gestartet hast, wird nicht angezeigt.

## Neptune Apex {#neptune-apex}

Die Apex-Seite listet deine Sonden und Steckdosen auf, mit deinen Fütterungszyklen oben. Jede Steckdose schaltet zwischen **Auto**, **Aus** und **Ein**, und Steckdosen mit Vorhängeschloss bitten um Bestätigung. Wie die drei Zustände und der Fütterungsmodus funktionieren, steht unter [Steckdosen und Steuerung](/help/max-controls).

Steckdosen erreichst du auch über das Fenster **Füttern und Steckdosen**, das du unten auf dem Dashboard nach oben wischst. Es listet die Steckdosen auf, die für dieses Dashboard eingeschaltet sind (oder alle, wenn du keine ausgewählt hast).

Ein großer Apex mit mehreren Modulen zeigt alle seine Steckdosen und Sonden. DŌS-Köpfe erscheinen nie in der Steckdosenliste, du kannst dort also keinen einschalten und laufen lassen. Dosiere über die eigene Seite des Kopfes.

Das Blatt einer Steckdose hat außerdem **Aus für 30 Min.** Es schaltet die Steckdose sofort aus, und Cora schaltet sie nach Ablauf der Zeit wieder ein. Wähl 1, 5, 10, 15, 20, 30, 45, 60, 90 oder 120 Minuten mit **Kürzer** und **Länger**. Cora sagt *Aus. Cora schaltet sie in 30 Min. wieder ein.* Konnte sie den Timer nicht setzen oder ist kein Cora Max online, das die Steckdose wieder einschalten kann, sagt sie es, und du schaltest sie selbst wieder ein. Die Schaltfläche erscheint nicht, wenn die Steckdose schon aus ist, und jeder spätere Befehl an die Steckdose bricht den Timer ab.

Antwortet an der Adresse deines Beckens ein anderer Neptune Apex mit einer anderen Seriennummer, zeigt Cora Max eine Karte mit **Hier antwortet ein anderes Neptune Apex**. Hast du deinen Apex ersetzt oder zurückgesetzt, tippe auf **Das ist mein neues Neptune Apex** und im Fenster **Dieses Neptune Apex verwenden?** auf **Verwenden**: *Cora nutzt das neue Neptune Apex ab dem nächsten Lesen.* Sonst tippe auf **Weitersuchen**.

### Trident {#trident}

Die Trident-Seite zeigt den Teststatus und den Reagenz- und Abfallstand. Du kannst hier einen Test starten und mit **Warnungen** im Drei-Punkte-Menü der Seite eine Nachfüllwarnung festlegen.

## DŌS-Köpfe {#dos-heads}

Du musst einen DŌS-Kopf einmal messen, bevor Cora damit von Hand dosiert. **Zum Dosieren messen** lässt den Kopf zwanzig Sekunden lang in einen Messbecher laufen, und du gibst ein, wie viel herausgekommen ist. Cora behält eine Messung pro Kopf und nimmt die neueste, egal welches Cora Max sie gemacht hat. Die Seite des Kopfes zeigt, wo und wann er gemessen wurde.

Nach einer manuellen Dosierung bleibt ein Kopf, den du in Apex Fusion auf Aus gestellt hast, auf Aus. Jeder andere Kopf geht zurück auf Auto.

Ein DŌS hat keinen Füllstandssensor und dosiert auch aus einem leeren Behälter weiter. Leg mit **Warnungen** im Drei-Punkte-Menü der DŌS-Seite eine Nachfüllwarnung fest. Mehr dazu unter [Dosierpumpen-Warnungen](/help/mobile-device-control#doser-alerts).

Die Schaltfläche **Verbrauch** oben auf der Seite des DŌS öffnet **Dosierpumpe für Verbrauch verwenden**, einen einzigen Schalter für den ganzen DŌS, und das Produkt unter **Zählt als** jedes Kopfes, genauso wie auf deinem Handy. Siehe [Verbrauch](/help/mobile-dosing#consumption).

### Wenn ein Kopf vielleicht noch dosiert {#dos-held-head}

Nach einer manuellen Dosierung stoppt Cora Max den Kopf und prüft, ob er gestoppt hat. Kann es das nicht bestätigen, sagt das ein roter Hinweis: *Cora konnte nicht bestätigen, dass Iod nach einer manuellen Dosierung gestoppt hat, der Kopf dosiert also vielleicht noch. Öffne jetzt Apex Fusion und setze den Kopf wieder auf Auto. Cora versucht weiter, ihn zu stoppen.* Dazu bekommst du einmal eine kritische Benachrichtigung, *Iod: dosiert vielleicht noch*, und dein Handy zeigt denselben Hinweis. Öffne Apex Fusion und setze den Kopf wieder auf Auto. Steht er nicht mehr auf Manual On, lösche die Warnung mit der Schaltfläche des Hinweises und bestätige **Warnung für Iod löschen?** Cora versucht dann nicht mehr, ihn zu stoppen, und es wird nichts an den Apex gesendet.

### Wofür ein Kopf verwendet wird {#what-a-head-is-used-for}

In den Einstellungen eines Kopfes (**Einstellungen** im Drei-Punkte-Menü) legst du unter **Verwendet für** fest, wofür er genutzt wird. Die Optionen sind **Supplement**, **Wasserwechsel: neues Salzwasser rein**, **Wasserwechsel: altes Wasser raus**, **Kalkwasser**, **Calciumreaktor**, **Futter** oder **Nachfüllen** und **Andere**. Der Verwendungstyp ändert zwei Dinge.

- Wie groß ein Behälter sein kann, den er verfolgt. Jeder Verwendungstyp kann einen Behälter mit bis zu 1.000 Litern verfolgen. Über dem eigenen 150-Liter-Zähler des Apex verfolgt Cora das Volumen selbst und setzt den Apex-Zähler alle 100 Liter zurück.
- Ob er von Hand eine große Dosierung bekommen kann. Supplement- und Futter-Köpfe behalten die bisherige kleine, vorsichtige Obergrenze. Jeder andere Verwendungstyp kann eine eigene Grenze **Größte manuelle Dosierung** haben, bis zu einer festen Obergrenze von 10 Litern, und ein eigenes **Tageslimit für Automationen und den Assistant**.

Zwei Köpfe für den Wasserwechsel (neues Salzwasser rein, altes Wasser raus) kannst du als **Gekoppelter Kopf** verbinden und eine Menge für **Ausgleichswarnung ab** festlegen. Weichen die Tagessummen der beiden Köpfe um mehr als das voneinander ab, warnt Cora dich. Ein Paar, das nicht im Gleichgewicht ist, heißt meist, dass eine Seite nicht pumpt, wie sie sollte.


## Red Sea ReefBeat {#red-sea}

Jedes Red Sea-Gerät hat eine Seite, die zu dem passt, was es tut: ReefDose-Köpfe und Behälter, den Nachfüllbehälter des ReefATO+, die Rollentage des ReefMat und die Pumpengeschwindigkeiten des ReefRun. Vorratswarnungen für ReefDose-Köpfe, den ReefATO+-Nachfüllbehälter und die ReefMat-Rolle legst du mit **Warnungen** im Drei-Punkte-Menü der Geräteseite fest. Auf einer ReefDose-Seite enthält die Taste **Dosierung** die Einträge **Dosierwarteschlange**.

Auf der Seite eines ReefDose kannst du **Dosierpumpe für Verbrauch verwenden** und das Produkt unter **Zählt als** jedes Kopfes auch hier einstellen, genauso wie auf deinem Handy. Cora Max listet die eingebauten Produkte; ein auf deinem Handy angelegtes eigenes Produkt erscheint als **Eigenes Produkt**. Siehe [Verbrauch](/help/mobile-dosing#consumption).

Stoppt sich ein Red Sea-Gerät selbst, sagt dir seine Seite, was los ist, und setzt die Lösung gleich daneben. Das ist **Fortsetzen**, **Notstopp aufheben**, **Sensor gereinigt**, **Ich habe bereits eine neue Rolle eingelegt** oder **Zurücksetzen** bei einem Dosierkopf.

### Maximale Tagesdosis {#reefdose-max-daily}

Jeder Kopf hat eine **Maximale Tagesdosis**, anfangs 300 mL am Tag. Sie begrenzt, was Automationen, der Assistent, Sprache und die von dir eingestellte Tagesdosis an einem Tag dosieren dürfen. Tippe auf die Kachel **Maximale Tagesdosis**, gib mL pro Tag ein (mehr als 0, bis 10.000) und speichere, oder tippe auf **Standard verwenden**. Darüber sagt Cora *40 mL liegen über der maximalen Tagesdosis von 30 mL dieses Kopfes. Erhöhe zuerst die maximale Tagesdosis in den Einstellungen dieses Kopfes.* Ein Neptune DŌS behält sein eigenes **Tageslimit für Automationen und den Assistenten**, anfangs 10 mL.

### Zeitgesteuertes Nachfüllen {#reefato-timed}

Neben **Nachfüllung starten** und **Nachfüllung stoppen** gibt es ein zeitgesteuertes Nachfüllen. Stell 1 bis 60 Sekunden ein (anfangs 10) und tippe auf **10 Sekunden nachfüllen**. Cora fragt **Zeitgesteuertes Nachfüllen starten?**: *Osmosewasser läuft 10 Sekunden lang ins Becken, dann stoppt Cora Max die Pumpe.* Danach sagt es *Füllt 10 Sekunden lang nach. Cora Max stoppt die Pumpe, wenn die Zeit um ist.* Ein zeitgesteuertes Nachfüllen läuft immer über das Cora Max des Beckens und das Internet, es muss also eines online sein. Ist keines online, sagt Cora *Zeitgesteuertes Nachfüllen läuft über das Internet, und Cora konnte es nicht erreichen. Es wurde nichts gestartet.* Läuft schon eines, sagt ein zweites *Auf diesem ReefATO+ läuft schon ein zeitgesteuertes Nachfüllen. Es wurde nichts Neues gestartet.* Das Aktivitätsprotokoll zeigt **Zeitgesteuertes Nachfüllen**.

Die Seite listet außerdem jeden Messwert, den das Gerät meldet, und jeder davon lässt sich in einer Regel verwenden. Der rohe Lecklesewert heißt **Rohwert des ATO-Lecksensors** und gilt nicht als Lecksensor.



## Jecod {#jecod}

Die Jecod-Seite zeigt Modus und Intensität der Pumpe, und du kannst beides ändern. Jede Strömungspumpen-Seite auf Cora Max (Jecod) hat denselben Aufbau: der Status der Pumpe in der Titelzeile neben ihrem Namen, dann eine obere Leiste mit dem Ein/Aus-Schalter und **Füttern**, dann zwei Karten, **Manuell** und **Zeitplan**.

Bei einer Jecod-Pumpe enthält die obere Leiste den Ein/Aus-Schalter, das Muster, das gerade läuft, und **Füttern** mit vier Chips: **5**, **10**, **15** und **30** Min. Tippe auf einen Chip, um die Pumpe so lange zu pausieren. Darunter liegen die zwei Karten:

- **Manuell**: tippe auf eine Einstellung, um sie den ganzen Tag laufen zu lassen.
- **Zeitplan**: die Tagesgrafik und die Liste der Pläne, mit **jetzt** beim aktuellen. **Ändern** öffnet den Editor, und das ⋮-Menü enthält **Zeitplan kopieren nach…**, **Zeitplan speichern als…**, **Gespeicherte Zeitpläne…** und **Kopieren von…**.

Die Karte, die läuft, hat einen Rahmen und einen Chip **Läuft**. Eine Jecod-Pumpe hat keine Schaltfläche **Fütterung beenden**. Jede Jecod-Pumpe, die für die Fütterung pausieren kann, zeigt die Chips **5**, **10**, **15** und **30** Min. Bei einer Jecod Pro tut die Kachel Füttern in den Wellenmustern dasselbe, für 10 Minuten. Über ein Cora Max, das nicht am Becken ist, füttert eine Jecod-Pumpe nur 10 Minuten lang. Kann eine Pumpe gerade nicht füttern, steht der Grund in einer kurzen Zeile unter den Chips, und ein langer Druck zeigt den ganzen Satz. Eine vom Telefon gestartete Fütterung beendet auch das Cora Max: Läuft die Zeit ab, kehrt die Pumpe zu ihrem Programm zurück.

Zeitpläne für Jecod-Pumpen kannst du an der Wand genauso schreiben wie auf dem Handy. Der Editor ist derselbe, mit einer Tagesgrafik, einer Liste der Zeiträume und einer Reihe von Aktionen. Die Pläne auf der Karte Zeitplan sind nur zum Lesen: Jede Änderung am Zeitplan läuft über den Editor, und nichts wird gesendet, bis du dort auf **Auf Pumpe speichern** tippst. Ein Zeitplan, den du unter **Gespeicherte Zeitpläne…** oder **Kopieren von…** auswählst, öffnet sich genauso im Editor. Schließt du den Editor mit ungespeicherten Änderungen, fragt er zuerst nach. Mehr dazu unter [Ausrüstung planen](/help/mobile-schedules).

### Einen Zeitplan kopieren {#copying-a-schedule}

**Kopieren von…** übernimmt den Zeitplan einer anderen Strömungspumpe an einem beliebigen Becken, das dieses Cora Max betreut. Jeder Plan bekommt den ähnlichsten Modus, den diese Pumpe hat, die Geschwindigkeiten bleiben in dem Bereich, den sie fahren kann, und **Was sich an dieser Pumpe ändert** listet jede Änderung auf. **In den Editor laden** legt die Kopie in den Editor dieser Pumpe. Nichts wird gesendet, bis du dort auf **Auf Pumpe speichern** tippst. Eine Pumpe, deren Zeitplan Cora noch nicht gelesen hat, ist ausgegraut, und der Grund steht dabei.

**Zeitplan kopieren nach…** gibt diesen Tag an andere Pumpen an jedem Becken weiter, das dieses Cora Max versorgt, jede als *Becken · Pumpe* aufgeführt. Hake die Pumpen an und tippe auf **Prüfen**. Noch wird nichts gesendet. **Kopien prüfen** listet jede Pumpe mit ihrem Zustand, **Nicht gespeichert**, **Auf Pumpe gespeichert** oder **Fehlgeschlagen** mit dem Grund, und wie viele Änderungen sie bekommt. **Editor öffnen** öffnet den eigenen Editor dieser Pumpe mit dem kopierten Tag, und erst dort sendet das Speichern ihn, nur an diese Pumpe. Schlägt ein Speichern fehl, bleibt der Entwurf erhalten, damit du es noch einmal versuchen kannst. Verlässt du die Seite, solange einige Pumpen nicht gespeichert sind, fragt Cora zuerst *Nicht gespeicherte Kopien verwerfen?*

### Gegenläufig zu einer anderen Pumpe laufen {#jecod-anti-sync}

Im Zeitplan-Editor lädt **Gegenlauf von** den Tag einer anderen Jecod-Pumpe desselben Beckens in den Editor dieser Pumpe, mit umgekehrter Geschwindigkeit in jeder Laufperiode: 30 % dort werden zu 70 % hier. Stopp- und Futterperioden bleiben, wie sie sind. Wähl die andere Pumpe unter **Gegenläufig zu welcher Pumpe?** An diese Pumpe wird erst etwas gesendet, wenn du auf **Auf Pumpe speichern** tippst. Hat keine andere Jecod-Pumpe des Beckens einen Zeitplan, sagt Cora *Keine andere Jecod-Pumpe in diesem Becken hat einen Zeitplan, zu dem diese gegenläufig laufen kann.*


## AquaWiz {#aquawiz}

Ein AquaWiz KH Controller hat auf Cora Max eine eigene Seite. Öffne sie über seine Zeile unter **Geräte**. **Jetzt auslesen** fordert beim Controller einen frischen Messwert an, höchstens alle 15 Minuten pro Controller. Cora sagt *Aktualisiert*, oder *Gerade erst aktualisiert, nächste Aktualisierung ab 14:20*, oder *AquaWiz nicht erreichbar. Versuch es gleich noch einmal.* Der Schalter **Auch pH-Wert lesen** fügt die pH-Sonde des Controllers zu deinen anderen pH-Quellen hinzu. Umbenennen kannst du ihn in seiner Zeile unter **Geräte**. Füge ihn mit **Gerät hinzufügen → AquaWiz** oder auf dem Handy hinzu. Siehe [Deine Ausrüstung verbinden](/help/mobile-connections). Auch eine Regel oder Szene kann ihn auslesen, mit dem Schritt **AquaWiz jetzt auslesen**.

### Stündliches Auslesen durch Cora Max {#aquawiz-hourly}

AquaWiz lässt Cora seine Cloud nur alle 12 Stunden auslesen. Damit die Alkalinität aktuell bleibt, liest das Haupt-Cora-Max des Beckens den Controller auch direkt aus, einmal pro Stunde, zehn Minuten vor der vollen Stunde:

- Es verbindet sich für ein paar Sekunden mit dem eigenen WLAN des Controllers, liest das letzte Ergebnis und wechselt sofort zurück in dein Heim-WLAN. Dabei ist das Cora Max etwa 4 Sekunden offline.
- Dein Heim-WLAN-Passwort wird dabei weder gespeichert noch irgendwohin gesendet.
- Nur das Haupt-Cora-Max des Beckens macht das. Ein zweites Cora Max am selben Becken nicht.
- Es wartet, solange das Cora Max beschäftigt ist (es spricht mit dir, aktualisiert, koppelt oder wechselt das WLAN), und versucht es bis zum Ende dieser Stunde alle ein bis zwei Minuten erneut. Danach wartet es auf die nächste Stunde.
- Der Controller muss in WLAN-Reichweite des Cora Max sein, und seine Firmware muss lokalen Zugriff bieten. Schlagen zwei Messungen hintereinander fehl, versucht das Cora Max es für den Rest des Tages nicht mehr, und die 12-Stunden-Messung aus der Cloud läuft weiter.

Ein Messwert vom Cora Max zeigt auf der AquaWiz-Karte im Handy **Stündlich von deinem Cora Max**. Er bringt außerdem die Warnungen zum Wasserbox-Füllstand mit, die unter [Warnungen](/help/mobile-alerts#equipment-faults) beschrieben sind. Warnungen zu Pumpe und pH-Sonde brauchen kein Cora Max.


## Wenn Bluetooth nicht mehr funktioniert {#bluetooth-stopped}

Cora Max liest Leuchten, Pumpen und Sensoren über Bluetooth. Bleibt sein Bluetooth stehen und bringt nur ein Neustart es zurück, erscheint eine Karte über dem Bildschirm: **Bluetooth funktioniert nicht mehr**, mit **Jetzt neu starten** und **Später**. Die Schritte stehen unter [Cora Max sagt "Bluetooth funktioniert nicht mehr"](/help/troubleshooting#bluetooth-stopped-working).

## Verbrauchsmaterial {#consumables}

Nachfüllschwellen (Reagenz, Behälter, Reservoirs) legst du hier auf der Seite des Geräts fest, genau wie auf dem Handy. Mehr dazu unter [Verbrauchsmaterial und Nachfüllwarnungen](/help/mobile-consumables).

## Am Becken eintragen und rechnen {#logging-and-calculating-at-the-tank}

Zwei Dinge gehen an der Wand oft leichter als auf dem Handy.

- **Werte erfassen** lässt dich Testergebnisse über die Bildschirmtastatur eintragen. Du findest es im Beckenmenü.
- **Dosierrechner** berechnet eine Korrektur aus dem Beckenvolumen und der Stärke deiner Produkte. Öffne ihn auf der Seite eines Wasserwerts. Er nutzt dasselbe Volumen und dieselben Produktstärken wie dein Handy, eine hier berechnete Dosis stimmt also mit einer dort berechneten überein. Mehr dazu unter [Dosierung](/help/mobile-dosing).

## Auf einem zweiten Cora Max {#on-a-second-cora-max}

Zeigt mehr als ein Cora Max ein Becken, fragt eins davon die Ausrüstung dieses Beckens ab. Die Geräteseiten nennen es das Cora Max am Becken. Die anderen können die Geräteseiten trotzdem öffnen, und eine Statusanzeige **Cloud** heißt, dass du auf einem von ihnen bist. Sie zeigen, was das Cora Max am Becken zuletzt gelesen hat und wie lange das her ist. Jeder Befehl geht über Cora Cloud an das Cora Max am Becken, das ihn ausführt.

Ein paar Dinge funktionieren nur am Cora Max am Becken.

- **Zum Dosieren messen** und **Erneut messen** erscheinen nur dort. Ist ein Kopf gemessen, funktioniert **Jetzt dosieren** auf jedem Cora Max.
- Einen Jecod-Zeitplan kannst du von einem anderen Cora Max nur ändern, wenn das Cora Max am Becken die Pumpe in der letzten Stunde gelesen hat, und nie bei einer Pumpe, die nur über Bluetooth spricht. Ein **Auf Pumpe speichern** von dort schickt höchstens 12 Änderungen, schick eine größere Änderung also in Teilen.

## Was geändert wurde, und wodurch {#what-was-changed-and-by-what}

Jede Aktion wird zusammen mit ihrem Auslöser protokolliert. Mehr dazu unter [Aktivitätsprotokoll auf Cora Max](/help/max-activity).
