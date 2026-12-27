---
title: Ausrüstung planen
description: Einen Zeitplan für eine Jecod-Pumpe im Editor bauen, von oder auf andere Pumpen kopieren, speichern, teilen und prüfen, ob die Pumpe ihn übernommen hat.
section: Cora Mobile
reviewed: 2026-12-23
order: 14
group: Equipment
---

Auf dieser Seite gibst du einer Jecod-Pumpe einen **Zeitplan**: eine Folge von Zeiträumen mit jeweils eigener Intensität, die sich jeden Tag wiederholt. Öffne ihn über **Geräte** → auf die Pumpe tippen.

Leuchten und Pumpen anderer Marken haben ihre Zeitpläne auf ihren eigenen Seiten: [EcoTech](/help/mobile-ecotech), [Hydor](/help/mobile-hydor) und ReefDose von Red Sea unter [Deine Ausrüstung steuern](/help/mobile-device-control#red-sea).

![Eine Jecod-Pumpenseite in Cora Mobile mit ihrem Zeitplan](img/mobile-schedules.webp "Fütterungsmodus und Manueller Modus, was die Pumpe gerade tut, dann ihr Zeitplan mit dem Tagesgraphen.")

## Manuell oder Zeitplan {#same-all-day-or-schedule}

Die Pumpenseite hat oben zwei Tasten, **Fütterungsmodus** (*10 Min.*) und **Manueller Modus** (*Welle und Leistung wählen*). Darunter kommt die Karte **Gerade jetzt**: der Ein-Schalter, ein Leistungsring, was gerade läuft, bis wann, was danach kommt, und **Leistung einstellen**. Dann folgt die Karte **Zeitplan**: ein Status wie **Läuft**, eine Taste zum Aktualisieren, **Zeitpläne** und **Zeitplan bearbeiten**, der Tagesgraph und eine Kachel für jeden Block.

Eine Pumpe läuft in einem von zwei Modi:

- **Manuell** läuft die ganze Zeit mit einer Intensität.
- **Zeitplan** folgt einer Folge von Zeiträumen.

Zum Umschalten tippst du auf **Manueller Modus** und wählst oben im Blatt **Manuell** oder **Zeitplan**. Der laufende ist mit *· läuft* markiert. Die Regler für Welle und Leistung stehen unter **Manuell**. Solange Manuell läuft, zeigt die Karte Zeitplan **Manueller Modus · Zeitplan pausiert**, und **Zurück zum Zeitplan** dort bringt dich zum Zeitplan zurück.

Während der Zeitplan läuft, zeigt der Ring die Leistung seines stärksten Blocks, und der Text daneben den Block, der gerade läuft. Im manuellen Betrieb zeigt der Ring die Leistung, mit der die Pumpe läuft.

**Leistung einstellen** ändert den ganzen Zeitplan, auch während Manuell läuft. Du stellst die Leistung des stärksten Blocks ein, und die anderen Blöcke werden im gleichen Verhältnis angepasst, in dem Bereich, den die Pumpe fahren kann. Tippe auf **Übernehmen**, und Cora schreibt den neuen Zeitplan in die Pumpe.

Cora schickt deine Wahl direkt an die Pumpe, wenn dein Handy in ihrem Netzwerk ist. Ist es das nicht, läuft sie über das Cora Max am Becken. Eine Bluetooth-Pumpe muss in Reichweite sein. Bis sie es ist, ändert deine Wahl nur, was du auf dem Bildschirm siehst.

Eine Futterpause nimmt die Pumpe eine Weile aus ihrem Zeitplan, und auf dem Handy kommt der Zeitplan nur zurück, solange die Seite der Pumpe offen bleibt. Siehe [Futterpause](/help/mobile-device-control#jecod-feeding).

## Der Zeitplan-Editor

Um den Zeitplan einer Jecod-Pumpe (Jebao) zu ändern, öffne ihre Seite und tippe auf der Karte Zeitplan auf **Zeitplan bearbeiten**. Ein Tipp auf eine Block-Kachel öffnet den Editor direkt bei diesem Block.

Der Editor hat diese Teile.

Oben sind die Taste zum Schließen, **Rückgängig**, **Wiederholen** und das ⋮-Menü.

Der Tagesgraph zeigt den ganzen Tag von 0 bis 24 Uhr. Die Höhe eines Blocks ist seine Intensität, und du kannst seine Ränder ziehen.

Darunter steht der gewählte Block. Du gehst zum vorigen oder nächsten Block, fügst einen hinzu oder löschst ihn und stellst Beginn und Ende ein. Darunter wählst du seine Welle und Einstellungen.

Tippe unten auf **Anwenden**, um den Zeitplan an die Pumpe zu senden. Cora schreibt den ganzen Tag auf einmal. Klappt das nicht, sagt der Editor warum und behält deine Änderungen. Schließt du den Editor vorher, fragt Cora zuerst *Diese Änderungen verwerfen?*

Das ⋮-Menü hat **Von einer anderen Pumpe kopieren**, **Gegenlauf von**, **Auf andere Pumpen kopieren**, **Laden…** und **Speichern unter…**.


Eine Hydor-Koralia-Wi-Fi-Pumpe nutzt denselben Editor, mit Plänen zur vollen oder halben Stunde, die sich täglich wiederholen. Die Pumpe empfängt nur Befehle, ihre Seite zeigt also den Zeitplan, den Cora zuletzt gesendet hat, nicht das, was die Pumpe meldet. Siehe [Hydor-Pumpen](/help/mobile-hydor#schedule).

:::warning Anwenden schreibt den Zeitplan aufs Gerät
Wenn du im Editor oder bei **Leistung einstellen** auf **Anwenden** tippst, schickt Cora das Programm an die Ausrüstung, und die Ausrüstung führt es nach ihrer eigenen Uhr aus. Es läuft weiter, ob Cora sie erreichen kann oder nicht.
:::

## Ein Programm zwischen Pumpen kopieren {#copying-a-program-between-pumps}

Hast du mehrere Pumpen, die sich gleich verhalten sollen, bau ein Programm und kopier es. Du kannst in beide Richtungen kopieren, und nichts wird gesendet, bis du auf **Anwenden** tippst.

- **Kopieren von…** (unter **Zeitpläne**; im ⋮-Menü des Editors heißt es **Von einer anderen Pumpe kopieren**) übernimmt den Zeitplan einer anderen Strömungspumpe an einem deiner Becken: einer Jecod- oder Hydor-Pumpe. Jeder Zeitraum bekommt den ähnlichsten Modus, den diese Pumpe hat, die Geschwindigkeiten bleiben in dem Bereich, den sie fahren kann, und **Was sich an dieser Pumpe ändert** listet jede Änderung auf. **In den Editor laden** legt die Kopie in den Editor dieser Pumpe, wo du sie anpassen und dann auf **Anwenden** tippen kannst. Eine Pumpe, deren Zeitplan Cora noch nicht gelesen hat, ist ausgegraut, und der Grund steht dabei.
- **Zeitplan kopieren nach…** gibt den Tag dieser Pumpe an andere Pumpen an jedem deiner Becken weiter (Jecod oder Hydor), jede als *Becken · Pumpe* aufgeführt. Hake die Pumpen an und tippe auf **Prüfen**. Noch wird nichts gesendet. **Kopien prüfen** listet jede Pumpe mit ihrem Zustand, **Nicht gespeichert**, **Auf Pumpe gespeichert** oder **Fehlgeschlagen** mit dem Grund, und wie viele Änderungen sie bekommt. **Editor öffnen** öffnet den eigenen Editor dieser Pumpe mit dem kopierten Tag, mit einer eigenen Taste **Anwenden**, die ihn nur an diese Pumpe sendet. Schlägt ein Speichern fehl, bleibt der Entwurf erhalten, damit du es noch einmal versuchen kannst. Verlässt du die Seite, solange einige Pumpen nicht gespeichert sind, fragt Cora zuerst *Nicht gespeicherte Kopien verwerfen?*

## Einen Zeitplan behalten und teilen

Hast du einen Zeitplan, der dir gefällt, musst du ihn nicht noch einmal bauen.

- **Zeitplan speichern als…** behält ihn unter einem Namen. **Gespeicherte Zeitpläne…** holt ihn später zurück: **In den Editor laden** öffnet ihn im Editor, und **Anwenden** sendet ihn. Im ⋮-Menü des Editors heißen diese beiden **Speichern unter…** und **Laden…**.
- **Diesen Zeitplan teilen** macht daraus einen kurzen Code. **Zeitplan-Code einfügen…** lädt einen Code, den dir jemand geschickt hat, in den Editor, und nichts wird gesendet, bis du auf **Anwenden** tippst. Das ist eine Funktion von Cora Mobile. Der Code enthält nur den Zeitplan. Er gibt niemandem Zugang zu deinem Konto.

## Außerhalb des Netzwerks der Pumpe

Ist dein Handy nicht im Netzwerk der Pumpe, geht Cora Mobile über das Cora Max am Becken. Ein paar Dinge funktionieren dann anders.

- Im Blatt **Manueller Modus** schalten **Manuell** und **Zeitplan** die Pumpe über dieses Cora Max um.
- Eine Änderung am Zeitplan, die du sendest, kommt nur durch, wenn dieses Cora Max die Pumpe in der letzten Stunde erreicht hat. Hat es das nicht, sagt dir der Zeitplan das, und du kannst ihn von dort, wo du bist, nicht ändern.
- **Zeitplan kopieren nach…**, **Zeitplan speichern als…**, **Gespeicherte Zeitpläne…**, **Diesen Zeitplan teilen**, **Zeitplan-Code einfügen…** und **Kopieren von…** brauchen dein Handy im Netzwerk der Pumpe. Bis dahin sind sie ausgegraut, und das Menü sagt dir, warum.

Ohne Cora Max am Becken kannst du eine Pumpe nur ändern, solange dein Handy in ihrem Netzwerk ist. Mehr dazu unter [Deine Ausrüstung verbinden](/help/mobile-connections#local-only).

Eine Bluetooth-Pumpe erreichst du nur von einem Handy in ihrer Nähe. Stell dich in Reichweite, um sie zu schalten, ihren Zeitplan zu ändern oder einen dieser Menüpunkte zu nutzen.

## Ein Programm anwenden

Du kannst einer Pumpe einen gespeicherten Zeitplan in einem Schritt geben, ohne die Zeiträume neu zu bauen. Öffne die Pumpe, tippe auf der Karte **Zeitplan** auf **Zeitpläne** und wähl **Gespeicherte Zeitpläne…**. Die Liste enthält jeden Zeitplan, der an diesem Becken gespeichert ist, auch solche, die du an einer anderen Pumpe gebaut hast. Wähl einen und tippe auf **In den Editor laden**. Prüf ihn im Editor und tippe dann auf **Anwenden**. Er ersetzt den ganzen Tag der Pumpe.

## Prüfen, ob es angekommen ist

Nach dem Anwenden zeigt die Geräteseite das Programm, das die Pumpe ausführt. Passt es nicht zu dem, was du gespeichert hast, ist die Änderung nicht durchgekommen. Prüf, ob das Gerät erreichbar ist, und versuch es noch einmal.
