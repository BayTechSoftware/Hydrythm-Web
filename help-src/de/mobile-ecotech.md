---
title: EcoTech-Leuchten und -Dosierpumpen
description: EcoTech Radion-Leuchten und Versa-Dosierpumpen über Bluetooth mit Cora verknüpfen, und was du damit tun kannst.
section: Cora Mobile
reviewed: 2026-12-23
order: 18
group: Equipment
---

Auf dieser Seite verknüpfst du EcoTech Radion-Leuchten und Versa-Dosierpumpen mit Cora und steuerst sie. Fang bei **Geräte → Gerät hinzufügen → Mobius (EcoTech)** an. 

## Was du brauchst {#what-you-need}

- Ein Cora Max am Becken. Es übernimmt das Abfragen und schickt deine Befehle über Bluetooth an die Ausrüstung. Ohne eins zeigt die Zeile **Mobius (EcoTech)** **Erfordert Cora Max** und bleibt ausgegraut.
- Bluetooth auf deinem Handy eingeschaltet, mit Bluetooth-Berechtigung für Cora. Cora fragt danach, wenn du suchst.
- Ausrüstung, die eingeschaltet und in Reichweite des Cora Max ist.

## Verknüpfen {#linking-it}

1. Geh zu **Geräte → Gerät hinzufügen → Mobius (EcoTech)**.
2. Cora sucht nach Leuchten, Pumpen und Dosierpumpen in der Nähe. Leuchten, die schon mit der eigenen Mobius-App von EcoTech verbunden sind, erscheinen vielleicht nicht.
3. Ausrüstung im selben Bluetooth-Netzwerk wird als ein **Mobius-Becken** zusammengefasst. Tippe auf **Verknüpfen mit…** und wähl das Cora-Becken, zu dem sie gehört.
4. Gib der Gruppe einen Namen, wenn Cora danach fragt, und sie ist verknüpft.

Ein Gerät mit **Nur Anzeige** zeigt seine Messwerte, aber Cora kann es noch nicht steuern. Die Steuerung für dieses Modell kommt, nachdem es getestet wurde.

Hat dasselbe Bluetooth-Netzwerk auch Leuchten an einem anderen Becken, und werden die beiden Becken von verschiedenen Cora Max abgefragt, sagt Cora **Von einem Cora Max gelesen**. Ein Cora Max fragt dann das ganze Netzwerk für beide Becken ab.


Wird nichts gefunden, prüf, ob Bluetooth an ist und die Ausrüstung Strom hat, und tippe dann auf **Erneut suchen**.

### Jetzt suchen {#look-for-it-now}

Auf der Seite einer Radion oder einer Versa und auf der EcoTech-Karte am Handy bittet **Jetzt suchen** das Cora Max, sofort nach dem Gerät zu suchen. Cora sagt *Cora Max sucht Riffpumpe. Das dauert meist etwa 30 Sekunden.* Danach gibt es eine von drei Antworten:

- *Cora Max hat Riffpumpe gefunden und ausgelesen.*
- *Cora Max hört Riffpumpe, konnte es aber nicht auslesen. Sie versucht es in 5 Minuten erneut.*
- *Cora Max hört Riffpumpe gerade nicht. Das Gerät ist vielleicht außer Reichweite, ausgesteckt oder mit der Mobius-App verbunden.* Tippe auf **Bluetooth auf Cora Max neu starten und erneut suchen**, um das Bluetooth dieses Cora Max neu zu starten und noch einmal zu suchen. Das trennt für einen Moment jede Bluetooth-Verbindung dieses Cora Max.

Die Seite eines Geräts hält ihre Bluetooth-Verbindung, solange der Bildschirm an ist, lässt sie beim Abdunkeln los und verbindet sich beim Berühren wieder. Eine Automation kann auch einen Suchschritt ausführen, und Cora Assistant kann das Bluetooth eines Cora Max neu starten, wenn du Ja sagst. Ein einfaches „such es“ liest nur.

## Radion-Leuchten {#radion}

![Eine Radion-Seite in Cora Mobile](img/mobile-radion.webp "Status, die Leuchten in diesem Netzwerk (alle oder eine), dann Intensität und jeder Farbkanal.")

Die Seite der Leuchte hat einen Zeitplan-Editor und schnelle Szenen (**Zeitplan**, **Gewitter**, **Wolken**, **Farben**, **Füttern**, **Aus**). Du kannst auch Eingewöhnung, Lüfter, Mondzyklus und Uhr einstellen.

Wo Cora den Zeitplan schreibt, zeigt die Seite **Zeitplan wird von Cora verwaltet**. Siehe [Zeitpläne, die Cora verwaltet](/help/mobile-ecotech#managed-by-cora).

Im Zeitplan-Editor spielt **Tagesvorschau** den Tag im Schnelldurchlauf ab, damit du ihn siehst, ohne zu warten. **Vorschau stoppen** stellt die Leuchten zurück. **Rückgängig** und **Wiederholen** gehen durch deine Änderungen. Der Ring **Helligkeit** stellt alle leuchtenden Farben des ganzen Zeitplans zusammen höher oder niedriger und lässt das Mondlicht, wie es ist. **100 %** ist der Zeitplan, wie er war, als du den Ring zum ersten Mal gezogen hast. Nach jeder anderen Änderung gilt der Zeitplan, wie er dann ist, als neue 100 %. Erst mit dem Speichern kommt etwas bei der Leuchte an, und ein Ziehen am Ring ist ein Schritt bei **Rückgängig**.

Cora liest die Leuchten von Zeit zu Zeit ab. In den **Radion-Einstellungen** (**Einstellungen** im Drei-Punkte-Menü der Leuchtenseite) legt unter **Auslesen** die Einstellung **Leuchten auslesen alle** fest, wie oft. Seltener ist schonender für die Leuchten. Das Öffnen der Seite und jeder Befehl lesen die Leuchten trotzdem sofort.

Die **Radion-Einstellungen** haben außerdem:

- **Uhr stellen**, um die Uhr der Leuchte zu stellen.
- **Eingewöhnung**, für neue Korallen: Der ganze Zeitplan steigt über die Tage, die du festlegst, langsam an. Einschalten startet ihn wieder von der niedrigeren Stufe.
- **Warnungen**: **Leuchte antwortet nicht mehr**, **Fehler: Hitze, Lüfter oder LED**, **Uhr um 5 Min. abweichend** und **LED-Temperatur**. Schalte die ein, die du willst.

**Dimmen** dimmt das ganze Netzwerk zeitgesteuert von deinem Handy aus. Wähl 1, 5, 15, 30 oder 60 Minuten. Das Cora Max neben den Leuchten dimmt sie und stellt die Helligkeit wieder her, wenn die Zeit um ist. **Dimmen beenden** bricht früher ab.

Eine Regel oder Szene kann das Mondlicht einer Radion mit dem Schritt **Radion: Mondlicht an oder aus** ein- oder ausschalten, und Cora Assistant kann es nach deinem Ja tun.

Auf Cora Max hat der Radion-Zeitplaneditor neben **Rückgängig** auch **Wiederholen** und denselben Ring **Helligkeit**.

**Lichtkarte** (ein Würfel) auf einer Radion-Seite öffnet die Karte des ganzen Beckens. Ein Radion-Netz kann auch ein Eintrag in einer Leuchtengruppe sein. Siehe [Leuchtengruppen, Lichtkarte und Anordnung](/help/mobile-lights).


## Versa-Dosierpumpe {#versa}

Die Seite eines Versa zeigt Behälter, Dosierungen und Grenzen. Du kannst die Behältergröße einstellen, auf **Als nachgefüllt markieren** tippen, **Jetzt dosieren** ausführen, die Dosierung mit **Pause** bis Mitternacht anhalten und den Zeitplan bearbeiten. Cora führt für jeden Kopf einen Dosierverlauf. **Warnungen** im Drei-Punkte-Menü der Seite legt Nachfüllwarnungen in verbleibenden Tagen oder nach Füllstand des Behälters fest, wie unter [Verbrauchsmaterial und Nachfüllwarnungen](/help/mobile-consumables) beschrieben.

Die Karte **Verbrauch** im Tab **Gerät** eines Versa funktioniert wie die eines ReefDose: **Dosierpumpe für Verbrauch verwenden** ist ein einziger Schalter für das ganze Gerät, auch bei einem VX-4, und jeder Kopf hat sein eigenes Produkt unter **Zählt als**. Reef Buddy zählt die Tagesmenge des Zeitplans, den der Kopf ausführt, nicht das, was er heute bisher dosiert hat. Siehe [Verbrauch](/help/mobile-dosing#consumption).

Auf dem Dashboard kann eine Versa-Basis mit mehr als einem Kopf, etwa eine VX-4, eine einzige Kachel sein, die jeden Kopf zeigt, wie eine ReefDose-Kachel. Siehe [Dosierpumpen-Kacheln](/help/mobile-widgets#doser-tiles).

Zwei Schritte in Regeln, Szenen und im Assistenten kümmern sich um den Behälter. **Versa: Behälter aufgefüllt** setzt die Restmenge auf den vollen Behälter und dosiert nichts, nimm ihn also an dem Tag, an dem du auffüllst. **Versa: Behältergröße festlegen** (**Behältergröße (mL)**) setzt Größe und Restmenge auf dieselbe Zahl. Auch eine Versa hat eine **Maximale Tagesdosis**, anfangs 500 mL am Tag, wie in [Deine Ausrüstung steuern](/help/mobile-device-control#reefdose) beschrieben.

Im Versa-Zeitplaneditor hat jeder Block **Aufholen**. Es bringt die Dosis des Blocks zu Ende, wenn sie unterbrochen wird. Ein Block mit eingeschaltetem **Aufholen** zeigt in der Liste das Label **Aufholen**, und **Aufholen bei jedem Block** über der Liste schaltet es für alle Blöcke auf einmal ein oder aus.

**Zeitplan kopieren nach…**, im Menü der oberen Leiste des Zeitplaneditors: Wähle einen oder mehrere andere Köpfe derselben Basis, bestätige, und Cora schreibt diesen Zeitplan auf sie. Jeder Kopf behält sein eigenes Additiv. Bis du bestätigst, wird nichts gesendet.

Ein Versa-Kopf hat außerdem:

- **Farbe:** Im Tab **Gerät** des Kopfes öffnet **Ändern** eine Farbliste; **Additivfarbe** geht zurück zur eigenen Farbe des Additivs. Die Farbe ist die Farbe des Kopfes in Cora und in der EcoTech-App.
- **Pause beim Füttern**: Läuft auf dem Becken ein Füttern, pausiert die Cora Max des Beckens diesen Kopf und startet ihn wieder, wenn das Füttern endet.
- **Schlauch-Erinnerung:** **Erinnere mich alle** 30, 60, 90 (Standard), 120 oder 180 Tage; **Schlauch heute gewechselt** hält den Wechsel fest. Die Seite zeigt, wann der Schlauch zuletzt gewechselt wurde und wann der nächste Wechsel fällig ist. Die Erinnerung ist auch eine Aufgabe unter **Wartung**, du bekommst ihre Mitteilung also wie jede Wartungserinnerung.

:::warning Noch nicht an Hardware erprobt
Befehle an Versa-Dosierpumpen sind an echter Hardware noch nicht erprobt. Das Lesen funktioniert. Prüf bei den ersten Änderungen die Ausrüstung selbst und sag uns über [Ein Problem melden](/help/mobile-support), was du siehst.
:::

### Zeitpläne, die Cora verwaltet {#managed-by-cora}

Die Seiten von Radion und Versa zeigen **Zeitplan wird von Cora verwaltet**, wo Cora den Zeitplan schreibt; tipp darauf, um die Details zu öffnen. Die EcoTech-App behält ihre eigene, ältere Kopie des Zeitplans und zeigt diese, nicht das, was das Gerät ausführt. In der EcoTech-App:

- Drück auf dem Zeitplan-Bildschirm nicht auf **Save**.
- Nutze nicht **Settings → Troubleshoot → Verify Settings → Resolve**. Beide schreiben die alte Kopie über den Zeitplan von Cora zurück.
- **Verify Settings** gefolgt von **Cancel** ist sicher.
- Nutze dort nie **Remove from tank**: Es setzt das Gerät auf Werkseinstellungen zurück.

## Warnungen {#alerts}

Cora behandelt ein EcoTech-Gerät nach drei verpassten Messungen in seinem eigenen Messintervall als still. Ein Netzwerk nur mit Leuchten wird standardmäßig alle 30 Minuten gelesen, das dauert also mindestens 90 Minuten. Siehe [Warnungen und Schwellenwerte](/help/mobile-alerts). Radion-Leuchten haben außerdem ihre eigenen Warnungen in den **Radion-Einstellungen**, wie oben beschrieben.

Wie der Tab Geräte ein Bluetooth-Gerät beurteilt, das still geworden ist, steht unter [Bluetooth-Geräte](/help/mobile-devices#devices-bluetooth).

## Auf Cora Max {#on-cora-max}

Dieselbe Ausrüstung hat auf dem Wandbildschirm ihre eigenen Seiten. Mehr dazu unter [Ausrüstung mit Cora Max steuern](/help/max-device-control).
