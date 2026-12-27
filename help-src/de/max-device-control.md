---
title: Ausrüstung mit Cora Max steuern
description: Geräteseiten auf Cora Max für Neptune Apex, Trident und DŌS, Red Sea ReefBeat, Jecod und AquaWiz, nach Marke sortiert.
section: Cora Max
reviewed: 2026-12-27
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
| **EcoTech** | Radion-Leuchten und Versa-Dosierpumpen, jeweils mit eigener Seite. Befehle an Versa sind an echter Hardware noch nicht erprobt |
| **GNC** | Temperaturen und Farben einer BluRay X Leuchte, **Gewitter**, **Dimmen**, **Foto**, **Fisch** und **Farben**, Helligkeit und, mit verknüpftem GNC-Konto, ihre Programme, die du bearbeiten kannst. Geöffnet von ihrer Zeile unter **Geräte** oder ihrer Dashboard-Kachel |
| **ATI** | Eine ATI Straton X: heutiger Zeitplan, die sechs Kanäle, Helligkeit, **Zeitplan bearbeiten**, **Zeitpläne**, **Dimmen**, **Foto**, **Fisch** und **Farben**. Geöffnet von der Seite „Leuchten“ |
| **Inkbird** | Raumluftwerte, nur zum Lesen |
| **Hydor** | Ein/Aus, Futterpause, Einstellung **Manuell** und Zeitplan einer Koralia Wi-Fi Pumpe |
| **Kamera** | Ein Bild deiner Kamera, als Kachel auf dem Dashboard oder auf einer eigenen Seite, mit dem Skimmer-Wächter |


Die meisten Geräteseiten haben oben rechts ein Drei-Punkte-Menü mit **Umbenennen**, **Warnungen**, **Einstellungen**, **In ein anderes Becken verschieben** und **Entfernen**, jeweils nur, was das Gerät unterstützt. Die Apex-Seite hat keines. Bei Leuchten wählst du vor **Umbenennen** eine Leuchte oder Gruppe aus. Ein neuer Name erscheint auch auf deinem Handy. Mehr dazu unter [Geräte und Gerätezustand](/help/max-devices).

## Wenn das Internet ausfällt {#internet-down}

Manche Ausrüstung schaltet dieses Cora Max direkt über dein Heimnetz, zum Beispiel deine Neptune Apex-Steckdosen auf dem Cora Max am Becken. Ein Tippen dort kann also auch funktionieren, wenn dein Internet ausgefallen ist. Befehle von deinem Handy, Szenen, Automationen und Befehle von einem zweiten Cora Max gehen über Cora Cloud und brauchen deshalb das Internet.
Dasselbe gilt für Meross-Steckdosen auf dem Cora Max, das sie steuert.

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

Auf der Seite eines ReefDose kannst du **Dosierpumpe für Verbrauch verwenden** und das Produkt unter **Zählt als** jedes Kopfes auch hier einstellen, genauso wie auf deinem Handy. Cora Max listet die eingebauten Produkte; ein auf deinem Handy angelegtes eigenes Produkt erscheint als **Eigenes Produkt**. Siehe [Verbrauch](/help/mobile-dosing#consumption). Unter den Köpfen zeigt **In der Supplement-Bibliothek**, was das Produkt eines Kopfes zuführt, und öffnet seine Seite. Dafür braucht es ein Produkt unter **Zählt als** oder einen Kopfnamen, den Cora kennt.

Stoppt sich ein Red Sea-Gerät selbst, sagt dir seine Seite, was los ist, und setzt die Lösung gleich daneben. Das ist **Fortsetzen**, **Notstopp aufheben**, **Sensor gereinigt**, **Ich habe bereits eine neue Rolle eingelegt** oder **Zurücksetzen** bei einem Dosierkopf.

### Maximale Tagesdosis {#reefdose-max-daily}

Jeder Kopf hat eine **Maximale Tagesdosis**, anfangs 300 mL am Tag. Sie begrenzt, was Automationen, der Assistent, Sprache und die von dir eingestellte Tagesdosis an einem Tag dosieren dürfen. Tippe auf die Kachel **Maximale Tagesdosis**, gib mL pro Tag ein (mehr als 0, bis 10.000) und speichere, oder tippe auf **Standard verwenden**. Darüber sagt Cora *40 mL liegen über der maximalen Tagesdosis von 30 mL dieses Kopfes. Erhöhe zuerst die maximale Tagesdosis in den Einstellungen dieses Kopfes.* Andere Dosierer teilen sich diese Einstellung. Ein Versa startet bei 500 mL. Ein Neptune DŌS behält sein eigenes **Tageslimit für Automationen und den Assistenten**, anfangs 10 mL.

### Zeitgesteuertes Nachfüllen {#reefato-timed}

Neben **Nachfüllung starten** und **Nachfüllung stoppen** gibt es ein zeitgesteuertes Nachfüllen. Stell 1 bis 60 Sekunden ein (anfangs 10) und tippe auf **10 Sekunden nachfüllen**. Cora fragt **Zeitgesteuertes Nachfüllen starten?**: *Osmosewasser läuft 10 Sekunden lang ins Becken, dann stoppt Cora Max die Pumpe.* Danach sagt es *Füllt 10 Sekunden lang nach. Cora Max stoppt die Pumpe, wenn die Zeit um ist.* Ein zeitgesteuertes Nachfüllen läuft immer über das Cora Max des Beckens und das Internet, es muss also eines online sein. Ist keines online, sagt Cora *Zeitgesteuertes Nachfüllen läuft über das Internet, und Cora konnte es nicht erreichen. Es wurde nichts gestartet.* Läuft schon eines, sagt ein zweites *Auf diesem ReefATO+ läuft schon ein zeitgesteuertes Nachfüllen. Es wurde nichts Neues gestartet.* Das Aktivitätsprotokoll zeigt **Zeitgesteuertes Nachfüllen**.

Die Seite listet außerdem jeden Messwert, den das Gerät meldet, und jeder davon lässt sich in einer Regel verwenden. Der rohe Lecklesewert heißt **Rohwert des ATO-Lecksensors** und gilt nicht als Lecksensor.



## Jecod {#jecod}

Die Jecod-Seite zeigt Modus und Intensität der Pumpe, und du kannst beides ändern. Jede Strömungspumpen-Seite auf Cora Max (Jecod und Hydor) hat denselben Aufbau: der Status der Pumpe in der Titelzeile neben ihrem Namen, dann eine obere Leiste mit dem Ein/Aus-Schalter und **Füttern**, dann zwei Karten, **Manuell** und **Zeitplan**.

Bei einer Jecod-Pumpe enthält die obere Leiste den Ein/Aus-Schalter, das Muster, das gerade läuft, und **Füttern** mit vier Chips: **5**, **10**, **15** und **30** Min. Tippe auf einen Chip, um die Pumpe so lange zu pausieren. Darunter liegen die zwei Karten:

- **Manuell**: tippe auf eine Einstellung, um sie den ganzen Tag laufen zu lassen.
- **Zeitplan**: die Tagesgrafik und die Liste der Pläne, mit **jetzt** beim aktuellen. **Ändern** öffnet den Editor, und das ⋮-Menü enthält **Zeitplan kopieren nach…**, **Zeitplan speichern als…**, **Gespeicherte Zeitpläne…** und **Kopieren von…**.

Die Karte, die läuft, hat einen Rahmen und einen Chip **Läuft**. Eine Jecod-Pumpe hat keine Schaltfläche **Fütterung beenden**. Jede Jecod-Pumpe, die für die Fütterung pausieren kann, zeigt die Chips **5**, **10**, **15** und **30** Min. Bei einer Jecod Pro tut die Kachel Füttern in den Wellenmustern dasselbe, für 10 Minuten. Über ein Cora Max, das nicht am Becken ist, füttert eine Jecod-Pumpe nur 10 Minuten lang. Kann eine Pumpe gerade nicht füttern, steht der Grund in einer kurzen Zeile unter den Chips, und ein langer Druck zeigt den ganzen Satz. Eine vom Telefon gestartete Fütterung beendet auch das Cora Max: Läuft die Zeit ab, kehrt die Pumpe zu ihrem Programm zurück.

Zeitpläne für Jecod-Pumpen kannst du an der Wand genauso schreiben wie auf dem Handy. Der Editor ist derselbe, mit einer Tagesgrafik, dem gewählten Block und einer Reihe von Tasten. Die Pläne auf der Karte Zeitplan sind nur zum Lesen: Jede Änderung am Zeitplan läuft über den Editor, und nichts wird gesendet, bis du dort auf **Anwenden** tippst. Ein Zeitplan, den du unter **Gespeicherte Zeitpläne…** oder **Kopieren von…** auswählst, öffnet sich genauso im Editor. Schließt du den Editor mit ungespeicherten Änderungen, fragt er zuerst nach. Mehr dazu unter [Ausrüstung planen](/help/mobile-schedules).

### Einen Zeitplan kopieren {#copying-a-schedule}

**Kopieren von…** übernimmt den Zeitplan einer anderen Strömungspumpe an einem beliebigen Becken, das dieses Cora Max betreut: einer Jecod- oder Hydor-Pumpe. Jeder Plan bekommt den ähnlichsten Modus, den diese Pumpe hat, die Geschwindigkeiten bleiben in dem Bereich, den sie fahren kann, und **Was sich an dieser Pumpe ändert** listet jede Änderung auf. **In den Editor laden** legt die Kopie in den Editor dieser Pumpe. Nichts wird gesendet, bis du dort auf **Anwenden** tippst. Eine Pumpe, deren Zeitplan Cora noch nicht gelesen hat, ist ausgegraut, und der Grund steht dabei.

**Zeitplan kopieren nach…** gibt diesen Tag an andere Pumpen an jedem Becken weiter, das dieses Cora Max versorgt (Jecod oder Hydor), jede als *Becken · Pumpe* aufgeführt. Hake die Pumpen an und tippe auf **Prüfen**. Noch wird nichts gesendet. **Kopien prüfen** listet jede Pumpe mit ihrem Zustand, **Nicht gespeichert**, **Auf Pumpe gespeichert** oder **Fehlgeschlagen** mit dem Grund, und wie viele Änderungen sie bekommt. **Editor öffnen** öffnet den eigenen Editor dieser Pumpe mit dem kopierten Tag, und erst dort sendet das Speichern ihn, nur an diese Pumpe. Schlägt ein Speichern fehl, bleibt der Entwurf erhalten, damit du es noch einmal versuchen kannst. Verlässt du die Seite, solange einige Pumpen nicht gespeichert sind, fragt Cora zuerst *Nicht gespeicherte Kopien verwerfen?*

### Gegenläufig zu einer anderen Pumpe laufen {#jecod-anti-sync}

Im Zeitplan-Editor lädt **Gegenlauf von** den Tag einer anderen Jecod-Pumpe desselben Beckens in den Editor dieser Pumpe, mit umgekehrter Geschwindigkeit in jeder Laufperiode: 30 % dort werden zu 70 % hier. Stopp- und Futterperioden bleiben, wie sie sind. Wähl die andere Pumpe unter **Gegenläufig zu welcher Pumpe?** An diese Pumpe wird erst etwas gesendet, wenn du auf **Anwenden** tippst. Hat keine andere Jecod-Pumpe des Beckens einen Zeitplan, sagt Cora *Keine andere Jecod-Pumpe in diesem Becken hat einen Zeitplan, zu dem diese gegenläufig laufen kann.*

Die Seite einer Jecod-Dosierpumpe hat dieselbe Karte **Verbrauch** wie auf deinem Handy: **Dosierpumpe für Verbrauch verwenden** für die Pumpe und das Produkt unter **Zählt als** für jeden Kopf. Siehe [Verbrauch](/help/mobile-dosing#consumption).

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


## EcoTech, Inkbird und Kameras {#ecotech-inkbird-and-cameras}

Du fügst sie hier mit **Gerät hinzufügen** oder auf dem Handy hinzu, und ein Cora Max am Becken fragt sie ab.

### EcoTech {#ecotech}

Radion-Leuchten und Versa-Dosierpumpen haben jeweils eine eigene Seite. Die Vorratswarnungen eines Versa stehen im Drei-Punkte-Menü unter **Warnungen**, die Warnungen einer Radion in diesem Menü unter **Einstellungen**. [EcoTech-Leuchten und -Dosierpumpen](/help/mobile-ecotech) hat die Details. Der Tab **Gerät** eines Versa hat dieselbe Karte **Verbrauch** wie auf deinem Handy.

**Jetzt suchen** bittet dieses Cora Max, sofort nach dem Gerät zu suchen, mit denselben Meldungen wie auf deinem Handy. Sagt es, dass es das Gerät nicht hört, startet **Bluetooth auf Cora Max neu starten und erneut suchen** das Bluetooth dieses Cora Max kurz neu und sucht noch einmal. Das trennt für einen Moment jede Bluetooth-Verbindung dieses Cora Max. Die Einzelheiten stehen unter [EcoTech-Leuchten, -Pumpen und -Dosierer](/help/mobile-ecotech#look-for-it-now).


### Inkbird {#inkbird}

Ein Inkbird-Raumluftmonitor hat auf dem Cora Max eine eigene Seite. Sie zeigt die Messwerte und sonst nichts.

### Kameras und Skimmer-Wächter {#cameras}

Um eine Kamera an der Wand zu zeigen, füg im [Dashboard-Editor](/help/max-dashboard-editing) eine Kachel **Kamera** hinzu. Tippe auf die Kachel, um die Kamera im Vollbild zu öffnen. Ihre Tasten blenden sich nach ein paar Sekunden aus, und ein Tippen holt sie zurück.

Mit eingeschaltetem Skimmer-Wächter zeigen die Kamerakachel und die Vollbildansicht den Füllstand des Bechers und wie alt er ist, zum Beispiel *Becher 42 % · vor 5 Min.* Er wird bernsteinfarben, wenn er bis auf 10 Punkte an deine Warnschwelle herankommt, und rot, wenn er ihn erreicht. In der Vollbild-Kamera öffnet **Warnung bei 80 %** (oder deine Schwelle) **Warnung für den Abschäumerbecher**, wo du die Schwelle festlegst. Du bekommst eine Benachrichtigung, wenn der Becher wirklich auf diesem Stand ist. Der Chip zeigt auch, in wie vielen Stunden der Becher voraussichtlich voll ist, zum Beispiel *Voll in ~6 Std.* als dritte Zeile auf der kleinen Kachel. Der angezeigte Füllstand ist der mittlere Wert der letzten fünf Prüfungen, ein ungewöhnliches Bild verschiebt ihn also nicht. Eine echte Änderung zeigt sich nach etwa drei Prüfungen (30 bis 45 Minuten), und ein Leeren zählt nur bei einem Becher, der mindestens zu 40 % voll war.

Wie du eine Kamera und den Skimmer-Wächter einrichtest, steht unter [Kameras und Skimmer-Wächter](/help/mobile-cameras).

## GNC {#gnc}

Eine GNC BluRay X Leuchte fügst du hier mit **Gerät hinzufügen → GNC** oder auf dem Handy hinzu, und das Cora Max daneben liest sie über Bluetooth. Halte dieses Cora Max nah an der Leuchte. Gewitter und Farben laufen auf dem Cora Max, das die Ausrüstung des Beckens liest (das [primäre Cora Max](/help/max-devices#primary-cora-max)).

**Farben** funktioniert auch von einem zweiten Cora Max im Haushalt aus. Der Befehl läuft über die Cloud zu dem Cora Max, das die Leuchte liest.

Eine GNC-Leuchte steht auf dem Cora Max unter **Geräte** in einer eigenen Gruppe **GNC**, mit einer Zeile pro Leuchte. Tippe auf die Zeile, um die Seite der Leuchte zu öffnen. Du kannst sie auch aufs Dashboard bringen: Füg im [Dashboard-Editor](/help/max-dashboard-editing) eine Kachel **Licht** hinzu und wähl die Leuchte nach Namen. Die Kachel zeigt den Namen der Leuchte, ihre heißeste LED-Temperatur oder ihr Programm und **Gewitter**, solange eins läuft. Bis zur ersten Messung steht dort **Warte auf die GNC-Leuchte**. Tippe auf die Kachel, um die Seite der Leuchte zu öffnen.

Die Seite „Leuchten“ und die Werkzeuge im Zeitplan-Editor funktionieren bei GNC-Leuchten wie bei ATI-Leuchten (siehe [ATI Straton X](#ati-straton-x)). Die Einstellungen für **Dimmen**, **Foto** und **Fisch** gelten für jede GNC-Leuchte im Becken.

Die Seite zeigt die Temperaturen der Leuchte mit einer Warnung, wenn sie heiß wird, ihre Effekte und die Farben, die sie gerade zeigt. Ist dein GNC-Konto auf dem Handy verknüpft, zeigt sie auch das heutige Programm als Diagramm. Der Ring **Helligkeit** entspricht dem hellsten Kanal des Programms, wie bei einer ATI-Leuchte: Er skaliert das ganze Programm so, dass sein hellster Kanal den Wert erreicht. **100 %** ist dein Programm wie eingestellt. Nach dem Loslassen sagt Cora *Helligkeit auf 60 % gesetzt* und bietet **Rückgängig** an. Die Leiste unten hat **Zeitplan**, **Gewitter**, **Dimmen**, **Foto**, **Fisch** und **Farben**. **Dimmen**, **Foto** und **Fisch** fragen jeweils, wie lange (1, 5, 15, 30 oder 60 Minuten); danach fährt die Leuchte wieder ihr Programm. Mehr unter [GNC-Leuchten](/help/mobile-gnc#brightness-and-modes). Auf der Leuchten-Seite wendet **Ganzes Becken** den Ring, **Zeitplan bearbeiten** und **Dieses Programm verwenden** auf jede gewählte Leuchte an, denn die Leuchten in einem GNC-Aquarium teilen sich ein Programm. **Aktuelle Lichtleistung** zeigt nur eine geschätzte Leistung, berechnet aus den angegebenen 140 W der Leuchte, ohne PAR. Vor jeder Programmänderung behält Cora eine Kopie des bisherigen Programms, unter **Vor jeder Änderung** mit **Wiederherstellen**.

Unter **Einstellungen** im Drei-Punkte-Menü hat **Warnungen** der Leuchte zwei Schalter: **Leuchte antwortet nicht mehr** und **Übertemperatur-Warnung**.

- **Gewitter** fragt *Wie lange soll das Gewitter dauern?* Wähle 1, 5, 15, 30 oder 60 Minuten. Die Taste zählt **Stopp in 10 s** herunter und wird dann zu **Gewitter beenden**. Nach dem Beenden kehrt die Leuchte in etwa 10 Sekunden zu ihrem Programm zurück.
- **Farben** öffnet sieben Balken. Zieh an einem Balken, und die Leuchte folgt nach wenigen Sekunden. Manuelle Farben halten bis zu 30 Minuten, mit Countdown. Tippe auf **Zurück zum Zeitplan**, um früher zu beenden.
- **Zeitplan** (und **Zeitplan bearbeiten** über dem Diagramm) öffnet den Editor für das Programm, das die Leuchte gerade fährt. Ändere die Punkte und speichere: Eine GNC-Vorlage wird kopiert, und die Leuchte bekommt die Kopie. **Programme** öffnet die Programme in deinem GNC-Konto, mit **Dieses Programm verwenden**, **Programm bearbeiten**, **Duplizieren**, **Programm löschen**, **Neues Programm** und **Auf GNC-Standard zurücksetzen**. Eine Vorlage lässt sich nicht ändern (*Dupliziere eine Vorlage, um sie zu bearbeiten.*). Im Editor kannst du das Programm auch umbenennen und eine Beschreibung hinzufügen. Ohne verknüpftes Konto steht dort *Verknüpfe dein GNC-Konto auf dem Telefon, um den Zeitplan dieser Leuchte zu bearbeiten.*

Eine Szene kann ebenfalls ein Gewitter starten oder beenden, mit dem Schritt **Eine GNC-Leuchte steuern**. Du kannst auch Cora per Sprache fragen: *"Starte ein Gewitter auf der Riffleuchte für 10 Minuten."* (Cora Max 0.28.192 oder neuer). Siehe [Szenen auf Cora Max](/help/max-automation) und [Mit Cora sprechen](/help/max-voice). Gewitter, Farben und der Rest erscheinen im [Aktivitätsprotokoll](/help/max-activity).

**Einstellungen** im Drei-Punkte-Menü der Seite öffnet die Einstellungen der Leuchte, wo **Leuchten auslesen alle** festlegt, wie oft das Cora Max die Leuchte liest (anfangs alle 30 Minuten). **WLAN ändern** setzt die Leuchte auf ein anderes WLAN um, ist aber deaktiviert, bis es getestet wurde (*Diese Steuerung ist deaktiviert, bis sie getestet wurde*). Es erscheint nur am primären Cora Max.

Alles andere, auch das Verknüpfen deines GNC-Kontos, das Entfernen der Leuchte und die Übertemperatur-Warnung (Warnung bei 57 °C, kritisch bei 60 °C, mit Ein/Aus-Schalter), findest du auf deinem Handy. Siehe [GNC-Leuchten](/help/mobile-gnc).

## ATI Straton X {#ati-straton-x}

Du fügst eine ATI Straton X hier mit **Gerät hinzufügen → ATI** hinzu oder am Handy (**Geräte**, **Hinzufügen**, Marke **ATI**), jeweils bei geschlossener ATI-App Reef Pilot. Das Cora Max in ihrer Nähe liest und steuert sie per Bluetooth, halte dieses Cora Max also nah an der Leuchte.

Am Cora Max erscheint die Leuchte auf der Seite „Leuchten“ zusammen mit Radion- und GNC-Leuchten. Sie zeigt:

- Den heutigen Zeitplan als Diagramm, die sechs Kanäle (**UV**, **Blau 1**, **Blau 2**, **Weiß 1**, **Weiß 2**, **Rot**) und den **Helligkeits**-Ring. **Helligkeit** ist der hellste Kanal des Zeitplans: Der Ring skaliert den ganzen Zeitplan so, dass sein hellster Kanal den Wert erreicht, und deine bearbeiteten Punkte bleiben erhalten.
- **Zeitplan bearbeiten** und **Zeitpläne**. Die Leuchte kann ihren eigenen Zeitplan nicht melden, deshalb zeigt Cora den zuletzt gesendeten. Vor jeder Zeitplanänderung speichert Cora den bisherigen Zeitplan unter **Vor jeder Änderung** (die letzten 20 bleiben erhalten), sodass du zu ihm zurückkehren kannst. Du kannst zu einem eingebauten Zeitplan wechseln oder den aktuellen unter einem Namen speichern.
- **Dimmen**, **Foto** und **Fisch**: zeitgesteuerte Modi, standardmäßig 15 Minuten, danach kehrt die Leuchte zu ihrem Zeitplan zurück. **Farben** stellt die sechs Kanäle 15 Minuten lang ein.

Die Seite „Leuchten“ hat **Ganzes Becken** und jede einzelne Leuchte. **Ganzes Becken** zeigt **Durchschnittliche PAR** und **Gesamtleistung**, gezählt werden nur Leuchten, die online sind. Jede Leuchte steht nur einmal in der Liste.

Der Zeitplan-Editor hat **Verschieben** (in Schritten von 15 Minuten), **Ende** (verlängert oder verkürzt das Ende des Plateaus in Schritten von 15 Minuten) und **Von anderer Leuchte laden** (auch zwischen Marken, mit zugeordneten Kanälen). Ein gespeicherter Zeitplan lässt sich auf jeder ATI-Leuchte im Becken verwenden, und die Einstellungen für **Dimmen**, **Foto** und **Fisch** gelten für jede ATI- oder GNC-Leuchte im Becken.

Die angezeigten PAR-Werte (bei 30 cm und 60 cm) und Watt sind Schätzungen, berechnet aus den Kanalwerten, und werden nicht von der Leuchte gemessen.

Zu den Einstellungen gehören eine Karte **Modi** (die **Dimmstufe**, 5 bis 100 %, und die Farben von **Foto** und **Fisch**, mit **Auf Standard zurücksetzen**), **Uhr stellen** (die Zeitzone wird nur gesendet, wenn sie von der des Beckens abweicht), das Leseintervall und die Warnungen, alle standardmäßig eingeschaltet: **Leuchte antwortet nicht mehr**, **Übertemperatur-Warnung** (wenn **LED 1**, **LED 2** oder der Controller 60 °C erreicht) und **Uhr mehr als 5 Min. falsch** (die Minuten lassen sich von 1 bis 60 einstellen).

Eine Szene kann zu einem eingebauten oder gespeicherten Zeitplan wechseln, **Dimmen**, **Foto** oder **Fisch** für 1 bis 60 Minuten starten oder beenden, oder die Helligkeit einstellen, mit dem Schritt **Eine ATI-Straton-X-Leuchte steuern**. Cora Assistant kann die Leuchte lesen und nach deiner Bestätigung einen Modus starten oder beenden, zu einem eingebauten Zeitplan wechseln oder die Helligkeit einstellen. Aktionen erscheinen im [Aktivitätsprotokoll](/help/max-activity) unter **ATI**.

**Außerhalb von Cora geändert.** Führt die Leuchte einen anderen Zeitplan aus als Coras Kopie, etwa weil du ihn in ATI Reef Pilot geändert hast, übernimmt Cora Max den Zeitplan der Leuchte als Coras Zeitplan und sendet nichts an die Leuchte. Die Seite der Leuchte sagt „Außerhalb von Cora geändert 09:07: Cora zeigt jetzt den Zeitplan der Leuchte. Dein vorheriger ist unter Zeitpläne.“, und das [Aktivitätsprotokoll](/help/max-activity) listet „Der Zeitplan der Lampe wurde außerhalb von Cora geändert“. Cora Max wartet nach einem Speichern aus Cora 10 Minuten, bevor es das tut, weil die Leuchten den Zeitplan womöglich noch weitergeben.

**Als Zeitplan speichern.** Im ATI-Zeitplan-Editor fragt das Lesezeichen-Symbol (**Als Zeitplan speichern**) nach einem Namen (bis zu 60 Zeichen) und speichert die Punkte, die du bearbeitest, als Zeitplan unter **Zeitpläne**. Eine Meldung nennt den gespeicherten Zeitplan. An die Leuchten wird nichts gesendet. Ein gespeicherter Zeitplan lässt sich auf jeder ATI-Leuchte des Beckens verwenden.

So speicherst du den Zeitplan, den du gerade bearbeitest, als benannten Zeitplan:

1. Tippe auf der Seite der Leuchte auf **Zeitplan bearbeiten**.
2. Tippe auf das Lesezeichen-Symbol neben **Von anderer Leuchte laden**.
3. Gib einen Namen ein (er beginnt mit dem aktuellen Namen des Zeitplans) und tippe dann auf **Fertig**.

![Als Zeitplan speichern im ATI-Zeitplan-Editor auf Cora Max](img/max-ati-save-as.webp "Als Zeitplan speichern fragt nach einem Namen. An die Leuchten wird nichts gesendet.")

**Mondlicht.** Das Mond-Symbol (**Mondlicht und Jahreszeiten**) auf der Seite „Leuchten“ öffnet das Blatt **Mondlicht**. Solange Cora keine Mondlicht-Einstellung für das Becken hat, zeigt der Schalter, was die Leuchten ausführen, ein in ATI Reef Pilot eingeschaltetes Mondlicht steht also auf „an“. Das Anzeigen schreibt nichts, und eine Einstellung, die du in Cora vornimmst, gilt ab dann.

Cora koppelt die Leuchte nicht, setzt sie nicht zurück, aktualisiert ihre Firmware nicht und ändert ihre WLAN-Einstellungen nicht. Antwortet sie nicht, stell sicher, dass Reef Pilot auf jedem Handy geschlossen ist, die Leuchte Strom hat und das Cora Max in Bluetooth-Reichweite ist. Mehr unter [ATI-Straton-X-Leuchten](/help/mobile-straton).

## Hydor {#hydor}

Hydor Koralia Wi-Fi Pumpen fügst du hier mit **Gerät hinzufügen → Hydor** oder auf dem Handy hinzu und entfernst sie auf dem Handy. Das primäre Cora Max des Beckens schickt jeden Befehl über dein WLAN an die Pumpen, es muss also im selben Netzwerk sein wie sie. Die Pumpen empfangen nur Befehle und melden nichts zurück, deshalb zeigt die Seite, was Cora zuletzt gesendet hat. **Über diese Pumpe** erklärt das auf der Seite.

Ein zweites Cora Max am Becken, das nicht im WLAN der Pumpen ist, kann sie ebenfalls steuern: Seine Befehle laufen über Cora Cloud zum Cora Max im WLAN der Pumpen.

Öffne eine Pumpe unter **Geräte**, wo ihre Zeile zum Beispiel *Strömungspumpe · 60%* lautet. Um eine aufs Dashboard zu bringen, füg im [Dashboard-Editor](/help/max-dashboard-editing) eine Kachel **Strömungspumpe** hinzu und wähl die Pumpe. Die Kachel zeigt die Strömung und was die Pumpe fährt.

Ihr Status steht in der Titelzeile neben dem Namen der Pumpe, zum Beispiel *Online · von Cora gesetzt um 08:53*.

Die Seite der Pumpe ist wie die [Jecod-Seite](#jecod) aufgebaut:

- Den Ein/Aus-Schalter und das Muster, das gerade läuft. Die der beiden Karten darunter, **Manuell** oder **Zeitplan**, die läuft, hat einen Rahmen und einen Chip **Läuft**.
- **Füttern**: **5 Min.**, **10 Min.**, **15 Min.** oder **30 Min.** Die Pumpe stoppt für die Pause, danach stellt Cora wieder her, was sie vorher tat. Eine Hydor-Pumpe hält einen Stopp von sich aus nur etwa 10 bis 20 Minuten, deshalb sendet Cora Max ihn immer wieder, solange die Fütterung dauert, und die Pumpe bleibt die ganze Pause über stehen. Währenddessen zählt die obere Leiste herunter (*Füttern · noch 7:42*) und zeigt **Fütterung beenden**, womit du früher aufhörst.
- **Manuell**: tippe auf einen Modus (**Welle**, **Sanft**, **Konstant**, **Zufall** oder **Nacht**) und stelle **Strömung**, **Niedrige Strömung** und **Wellenperiode** ein. Cora speichert es als Ein-Plan-Programm auf der Pumpe, weil eine Live-Einstellung allein nach etwa 10 bis 20 Minuten zum gespeicherten Programm zurückfällt. Läuft auf der Pumpe vielleicht ein Zeitplan aus der Hydor-App, fragt Cora beim ersten Ausschalten oder Einstellen hier: *Zeitplan aus der Hydor-App ersetzen?*
- **Zeitplan**: tippe auf seine Kopfzeile, um ihn zu starten. Er zeigt die Tagesgrafik und die Liste der Pläne, mit **jetzt** beim aktuellen. **Erstellen** oder **Ändern** öffnet den Zeitplan-Editor, in dem du bis zu 48 Pläne zur vollen oder halben Stunde hinzufügst und dann auf **Anwenden** tippst. Vorher wird nichts gesendet. Pläne dürfen sich nicht überlappen. Hat ein Teil des Tages keinen Plan, sagt Cora es dir vor dem Speichern, und die Pumpe ist dann aus. Schließt du den Editor mit ungespeicherten Änderungen, fragt er zuerst nach.
- Das Menü des Zeitplans: **Zeitplan kopieren nach…**, **Zeitplan speichern als…**, **Gespeicherte Zeitpläne…** und **Kopieren von…**. Ein gespeicherter Zeitplan (**In den Editor laden**) oder ein kopierter öffnet sich im Zeitplan-Editor, und erst **Anwenden** sendet ihn. **Zeitplan kopieren nach…** und **Kopieren von…** funktionieren wie unter [Einen Zeitplan kopieren](#copying-a-schedule) beschrieben. Ein auf die Pumpe gespeicherter Zeitplan ersetzt ihren ganzen Tag.

Schlägt ein Befehl fehl, sagt eine Meldung warum, zum Beispiel *Die Pumpe hat nicht geantwortet. Prüfe, ob sie im WLAN ist.* Mehr unter [Hydor Koralia Wi-Fi Pumpen](/help/mobile-hydor).

Unter den Karten steht der Hinweis *Diese Pumpe empfängt nur Befehle und meldet nichts zurück. Daher zeigt die Hydor-App einen hier gesetzten Zeitplan nicht an.* Die Schaltfläche **(i)**, *Wie Cora mit dieser Pumpe spricht*, erklärt, warum.


Eine Meross-Steckdosenleiste funktioniert genauso: Der Cora Max findet sie in deinem Heimnetz und schaltet jede Steckdose als eigene Steckdose. Mehr in [Meross-Steckdosenleisten am Cora Max](/help/max-meross). Cora ist nicht mit Meross verbunden.

## Leuchtengruppen und die Lichtkarte {#light-groups-and-map}

### Leuchtengruppen {#max-light-groups}

Eine Leuchtengruppe ist eine benannte Gruppe von Leuchten des Beckens, von jeder Marke, die eine Dashboard-Kachel zeigt. Zum Anlegen fügst du im [Dashboard-Editor](/help/max-dashboard-editing) eine **Licht**-Kachel hinzu oder bearbeitest sie. Tippe in der Liste der Leuchten auf **Neue Leuchtengruppe**, gib einen **Gruppenname** ein (bis zu 40 Zeichen), hake die **Leuchten in dieser Gruppe** an (mindestens zwei, bis zu 24) und tippe auf **Gruppe speichern**. Ist auf der Kachel eine Gruppe von dir gewählt, benennt **Gruppe bearbeiten** sie um oder ändert ihre Leuchten, und **Gruppe löschen** löscht sie. Das Löschen einer Gruppe lässt ihre Leuchten unberührt.

ATI-Straton-X-Leuchten, die Reef Pilot gruppiert hat, stehen als **ATI Straton X Gruppe 1**, **ATI Straton X Gruppe 2** und so weiter in der Liste. Cora liest sie aus den Leuchten, du kannst sie in Cora also nicht bearbeiten. Enthält eine Gruppe von dir genau die Leuchten einer ATI-Gruppe, steht nur deine in der Liste.

Tippe auf eine Gruppenkachel, um die Seite „Leuchten“ nur mit den Leuchten der Gruppe zu öffnen, alle Marken auf einer Seite. **Ganzes Becken** wirkt dort auf die Leuchten der Gruppe gemeinsam. Mehr unter [Leuchtengruppen](/help/mobile-lights#light-groups).

### Die Lichtkarte {#max-light-map}

Tippe auf der Seite „Leuchten“ auf **Lichtkarte** (ein Würfel). Die **Lichtkarte** zeigt das geschätzte PAR und Spektrum des ganzen Beckens. Sie nutzt den Zeitplan jeder Leuchte zur angezeigten Uhrzeit, wo die Leuchten hängen und wie groß das Becken ist.

- Das Becken in 3D, mit dem PAR als Punktewolke im Wasser. **3D**, **Längsschnitt**, **Querschnitt** und **Von oben** stellen die Ansicht ein. Ein Schnitt geht durch den gewählten Punkt. Ziehe, um das Becken zu drehen. Zum Zoomen nimmst du zwei Finger, das Mausrad oder die Tasten + und −. **Ansicht zurücksetzen** oder ein Doppeltipp bringt die Ansicht zurück.
- Oben steht **Schätzung · nicht kalibriert**, **Schätzung · Lampenpositionen geschätzt** oder **Kalibriert am** mit Datum. **Zeigen, wo PAR mindestens** (**Alle**, **Weich**, **LPS**, **SPS** oder **Hoch**) blendet Punkte mit weniger PAR aus.
- **Punkt.** Tippe ins Becken oder bewege die Regler **Von links**, **Von hinten** und **Tiefe** (die Tasten − und + bewegen um einen Zentimeter). Cora zeigt dort das PAR, was jede Leuchte beiträgt, und das Spektrum.
- **Tag abspielen** lässt die Karte nach den Zeitplänen aller Leuchten durch den Tag laufen, mit einem Regler für die Uhrzeit.
- Sind die Positionen nur eine erste Annahme, sagt das der Hinweis oben. Lege sie mit **Lampenpositionen** fest.

Die obere Leiste hat **Mit PAR-Messgerät kalibrieren** und **Lampenpositionen**. Sie funktionieren wie auf dem Handy: siehe [Lampenpositionen](/help/mobile-lights#light-layout) und [Mit einem PAR-Messgerät kalibrieren](/help/mobile-lights#light-calibration). Der freie Abstand zwischen Leuchten wird zwischen den Kanten ihrer Unterseiten gemessen, nicht zwischen den Mitten. Schalte unter **Leuchten über diesem Becken** eine Leuchte aus, die nicht ins Becken leuchtet.

![Die Lichtkarte auf Cora Max, mit der PAR-Wolke und dem Spektrum an einem Punkt](img/max-light-map.webp "Die Lichtkarte um 13:55 (Tag abspielen): das PAR im Becken und das Spektrum am gewählten Punkt.")

![Anordnung der Leuchten auf Cora Max, mit zwei Leuchten über dem Becken und dem Abstand zwischen ihnen](img/max-light-layout.webp "Positionen der Leuchten festlegen: Hake die Leuchten über diesem Becken an und platziere dann jede einzelne. Der Abstand zwischen ihren Kanten wird angezeigt.")

![Mit einem PAR-Messgerät kalibrieren auf Cora Max](img/max-light-calibration.webp "Lege für jede Messung fest, wo du den Sensor gehalten hast und was er gezeigt hat, und tippe dann auf Messung hinzufügen.")

### Das Spektrum lesen {#max-reading-the-spectrum}

Das Spektrum auf der Seite einer Leuchte und auf der Lichtkarte wird **aus den Einstellungen deiner Leuchte geschätzt**. Es wird nichts gemessen, daher kann es weder eine ausgefallene LED noch eine gealterte Leuchte zeigen. Eine Leuchte, für die Cora kein Modell hat, zeigt kein Spektrum.

Das Diagramm zeigt benannte Farbbereiche. Tippe auf einen Bereich, um zu lesen, was er bewirkt.

- **Royalblau und Cyan** sind am besten belegt und fördern zusammen mit genügend Intensität die fluoreszierenden Farben.
- **Violett** lässt manche Pigmente für dein Auge leuchten. Es gibt keine guten Belege, dass es die Koralle selbst verändert.
- **Grün, Amber und Rot** verändern vor allem, wie das Becken für dich aussieht.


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
- Einen Jecod-Zeitplan kannst du von einem anderen Cora Max nur ändern, wenn das Cora Max am Becken die Pumpe in der letzten Stunde gelesen hat, und nie bei einer Pumpe, die nur über Bluetooth spricht. Ein **Anwenden** von dort schickt höchstens 12 Änderungen, schick eine größere Änderung also in Teilen.

## Was geändert wurde, und wodurch {#what-was-changed-and-by-what}

Jede Aktion wird zusammen mit ihrem Auslöser protokolliert. Mehr dazu unter [Aktivitätsprotokoll auf Cora Max](/help/max-activity).
