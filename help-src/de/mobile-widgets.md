---
title: Widget-Referenz
description: Jedes Widget auf dem Dashboard von Cora Mobile, von Zahlenstilen, Anzeigen und Diagrammen bis zu kombinierten, Dosier-, Steckdosen- und Gerätekacheln.
section: Cora Mobile
reviewed: 2026-12-22
order: 9
group: Your dashboard
---

Ein Widget ist eine Kachel auf deinem Dashboard, und es zeigt eine Sache. Diese Seite geht jeden Typ durch und was du daran einstellen kannst.

Widgets fügst du im [Dashboard-Editor](/help/mobile-dashboard-editing) hinzu und ordnest sie dort an. Tippe dort auf ein Widget, um seine Einstellungen zu öffnen: **Typ** und **Wasserwert** bei einem Wasserwert, die Steckdose oder das Gerät bei den anderen, dann **Breite** und **Höhe** und **Zeitraum** bei einem Diagramm.

![Das Einstellungsfenster eines Widgets in Cora Mobile](img/mobile-widget-config.webp "Die untere Hälfte der Einstellungen eines Widgets: der Wasserwert, Breite, Höhe und Zeitraum, dann Entfernen und Fertig.")

## Die Widget-Typen {#the-widget-types}

| Typ | Zeigt |
|---|---|
| **Kompakt**, **Zielbereich**, **Trend**, **Änderung**, **Detailliert** | Einen Messwert als Zahl, in fünf Stilen |
| **Anzeige** | Den Messwert auf einer Skala |
| **Diagramm** | Einen Trend über einen Zeitraum, den du wählst |
| **Status** | Den Messwert als einfachen Text |
| **Kombiniert** | Mehrere Messwerte in einer Kachel |
| **Dosierung** | Deine Dosierköpfe in einer Kachel |
| **Steckdose** | Eine Steuerung mit drei Stellungen: Auto, Aus, Ein |
| **Meross** | Eine Meross-Steckdose: Ein oder Aus und ihr nächster Zeitplan |
| **ReefBeat** | Ein Red Sea-Gerät, mit seiner eigenen Zusammenfassung |
| **Apex-Modul** | Ein eingebautes Apex-Modul, etwa ein Trident oder DŌS |
| **Jecod** | Eine Jecod-Pumpe, mit Modus und Intensität |
| **Hydor** | Eine Hydor-Koralia-Pumpe, mit dem, was Cora zuletzt eingestellt hat |
| **Radion** | Eine EcoTech Radion-Leuchte, ein verknüpftes Radion-Netz, eine GNC-Leuchte oder eine ATI-Straton-X-Leuchte |
| **Versa** | Eine EcoTech Versa-Dosierpumpe, mit ihren Köpfen |
| **Kamera** | Eine Live-Ansicht einer deiner Kameras, bis zu drei Spalten breit und zwei Zeilen hoch |

Die nach **Steckdose** aufgeführten Kacheln sind **Gerätekacheln**. Jede gehört zu einem Stück Ausrüstung statt zu einem Wasserwert und zeigt, was dieses Gerät meldet. Cora Max hat außerdem eine Kachel **Szene**, die du auf Cora Max hinzufügst. Siehe [Das Cora Max-Dashboard bearbeiten](/help/max-dashboard-editing).

Diese Kacheln siehst du erst, wenn du das Gerät hast. Kacheln für Radion, Versa, Hydor, GNC und ATI fügst du im Dashboard-Editor über **Licht**, **Strömungspumpe**, **Pumpe**, **Abschäumer** oder **Dosierpumpe** hinzu. Eine Meross-Steckdose fügst du mit **Steckdose** hinzu.

## Größe {#sizing}

**Breite** und **Höhe** können jeweils **1×** oder **2×** sein, ein Widget ist also eine oder zwei Zellen breit und eine oder zwei Zellen hoch. Kacheln **Kombiniert** und **Dosierung** können so breit wie das Dashboard sein. Eine Kamera kann bis zu **3×** breit sein. Diagramme und kombinierte Kacheln sind mindestens zwei Zellen breit.

## Was ein Wasserwert-Widget zeigt {#what-a-parameter-widget-shows}

Eine Wasserwert-Kachel zeigt den Namen des Wasserwerts und den neuesten Wert. Ein Messwert im Bereich zeigt keine Warnung. Braucht einer deinen Blick, wird die Kachel bernsteinfarben oder rot und sagt warum, etwa **Nahe Grenze** oder **Über dem Ziel**. Siehe [Farben](/help/mobile-dashboard#colours).

Sobald ein Messwert älter als 15 Minuten ist, zeigt die Kachel auch sein Alter, etwa `1h` oder `2d`. Mehr dazu unter [Dein Dashboard lesen](/help/mobile-dashboard#how-to-read-a-parameter-widget).

Ein Wasserwert-Widget hat keine eigene Einstellung für Bereich oder Quelle. Der Bereich kommt aus den Warnschwellen des Beckens (drück auf dem Dashboard lange auf das Widget) und die Quelle aus der [Parameterzuordnung](/help/mobile-probes). Tippe auf dem Dashboard auf das Widget, um seinen ganzen Verlauf, jede Quelle, die ihn meldet, und dein Warnband zu sehen.

## Zahlenkacheln {#value}

Eine Zahlenkachel zeigt den Messwert in großer Schrift. Wähl einen Stil:

| Stil | Ergänzt zur Zahl |
|---|---|
| **Kompakt** | Nichts. Nur den Wert und gegebenenfalls eine Warnung |
| **Zielbereich** | Einen Balken, der zeigt, wo der Wert im Vergleich zu deinem Ziel liegt |
| **Trend** | Wie weit er sich bewegt hat, und ein kleines Diagramm |
| **Änderung** | Die Änderung in großer Schrift und den Wert, von dem aus er sich bewegt hat |
| **Detailliert** | Ein größeres Diagramm mit Tiefstwert, Höchstwert, Durchschnitt und Ziel |

Testkit- und Laborergebnisse werden mit dem Test davor verglichen. Sonden und automatische Tester werden mit dem Stand vor 24 Stunden verglichen.

Eine kleine Kachel zeigt weniger. **Detailliert** braucht eine Kachel, die zwei Zellen breit und zwei hoch ist, und erscheint als **Trend**, wo kein Platz ist. **Zielbereich** erscheint auch als **Trend**, wenn es keinen Bereich gibt. Auf einer schmalen Kachel, etwa auf einem Dashboard mit 4 Spalten, siehst du vielleicht nur Name, Wert und Einheit.

## Anzeige {#gauge}

Eine Anzeige zeigt, wo der Wert auf einer Skala liegt. Eine große Kachel zeichnet einen Bogen mit dem Wert in der Mitte. Eine kleine Kachel zeigt den Wert mit einem schmalen Balken darunter. Rote Markierungen erscheinen am Ende der Skala, wenn der Wert nah an dieser Grenze oder darüber hinaus ist. Ohne Bereich gibt es keine Markierung.

Nimm sie für die Wasserwerte, die du aktiv steuerst, etwa Alkalinität, pH, Salinität oder Temperatur.

## Diagramm {#graph}

Ein Diagramm ist eine kleine Verlaufskurve über einen Zeitraum, den du wählst: 1h, 6h, 24h, 7d, 30d oder 1y. Es markiert Höchst- und Tiefstwert und beschriftet den aktuellen Wert.

Bei einem Wasserwert, den du testest (mit einem Trident oder einem Testkit), verbindet die Linie deine echten Tests. Gibt es im Zeitraum nur einen Test, kommt die Linie vom Test davor, und es gibt keinen Höchst- oder Tiefstwert. Gibt es im Zeitraum keinen Test oder nichts Früheres, mit dem sich ein einzelner Test verbinden ließe, zeigt die Kachel **Wird gesammelt…** statt einer Linie.

Nimm es für alles, was sich bewegt, etwa pH im Tagesverlauf, Temperatur in einer Hitzewelle oder Alkalinität zwischen Dosierungen.

Ein Diagramm ist immer **mindestens zwei Zellen breit**. Eine Verlaufskurve, die in eine Zelle gequetscht ist, sagt dir nichts, deshalb lässt der Editor das nicht zu.

:::note Wähl den Zeitraum, der zum Wasserwert passt
pH schwankt im Tagesrhythmus, 24 Stunden zeigen dir also das Muster. Alkalinität bewegt sich über Tage, 7 oder 30 Tage sagen dir also viel mehr.
:::

## Status {#status}

Das zeigt den Messwert als einfachen Text. Braucht er deinen Blick, steht dort **Nahe Grenze** oder **Außerhalb**. Nimm es für einen Wasserwert, der keinen sinnvollen Bereich für eine Anzeige hat.

## Kombiniert {#combined}

Eine Kachel für mehrere Messwerte. Tippe auf einen Messwert, um seinen Verlauf zu öffnen.

- **Wasserchemie**: Alkalinität, Calcium und Magnesium.
- **Nährstoffe**: Nitrat und Phosphat.
- **Temperatur**: die letzten 24 Stunden, mit einer Zeile unter dem Diagramm, die zeigt, wann Heizung, Kühler oder Lüfter an waren. Prüf in den Einstellungen der Kachel unter **Heizung und Kühlung**, ob jede Steckdose richtig benannt ist.
- **pH und Raum-CO₂**: beide in einem Diagramm. Es wird angeboten, wenn das Becken das Raum-CO₂ misst.

## Dosierung {#dosing-tile}

Eine Kachel für die Dosierköpfe des Beckens, von deinem Apex DŌS, deiner ReefDose oder deinen Jecod-Dosierpumpen.

- Ein voller Balken ist das, was die Pumpe als abgegeben meldet.
- Eine schwarze Markierung zeigt, wo der Zeitplan inzwischen sein sollte.
- Ein gestrichelter leerer Balken heißt, dass die Dosierpumpe keine Abgaben meldet. Eine geplante Dosis wird nie als abgegeben gezeigt.

Blau heißt im Plan, Bernstein heißt, es wird knapp, und Rot heißt eine verpasste Dosis, ein leerer Behälter oder ein Fehler. Die Kachel schreibt den Grund dazu. Sie zeigt auch die nächste Dosis und was übrig ist, wo die Dosierpumpe das meldet.

Die Kachel zeigt nur, was die Dosierpumpe meldet. Sie kann nicht feststellen, ob wirklich Flüssigkeit im Becken angekommen ist. Prüf also wie gewohnt deine Behälter und teste dein Wasser.

In den Einstellungen der Kachel kannst du die Köpfe ordnen und einige ausblenden.

## Steckdose {#outlet}

Das ist ein Schalter mit drei Stellungen für eine Steckdose, etwa eine Apex-Steckdose: **Auto**, **Aus** und **Ein**. Du wählst, welche Steckdose er steuert.

- **Auto** gibt die Steckdose an das zurück, was sie normalerweise steuert. Das kann ein Zeitplan sein, eine Regel oder der Controller, zu dem sie gehört.
- **Aus** und **Ein** sind manuelle Übersteuerungen. Sie bleiben, bis du sie zurückstellst.

:::warning Manuelle Übersteuerungen laufen nicht ab
Aus heißt aus, bis du es zurück auf Auto stellst. Schaltest du eine Rückförderpumpe aus, um im Becken zu arbeiten, stell sie danach zurück auf Auto. Cora tut das nicht für dich.
:::

## ReefBeat {#reefbeat}

Das ist eine Kachel für ein ganzes Stück Ausrüstung. Sie zeigt die eigene Zusammenfassung des Geräts statt eines einzelnen Wasserwerts, etwa Status und Nachfüllbehälter einer Nachfüllanlage, die Köpfe einer Dosierpumpe oder wie viele Tage ein Mattenroller noch hat. Du wählst, welches Gerät sie zeigt.

Welche Geräte eine Kachel haben können, hängt davon ab, was du verbunden hast. Siehe [Deine Ausrüstung verbinden](/help/mobile-connections).

## Dosierpumpen-Kacheln {#doser-tiles}

Eine Kachel für eine Dosierpumpe (ein Apex DŌS, ein EcoTech Versa oder ein ReefDose) zeigt eine Zeile pro Kopf. Ein Kopfname wird nie unter eine lesbare Größe verkleinert. Auf einer hohen Kachel nimmt die Zeile zwei Zeilen ein, mit dem Namen in der ersten und dem, was übrig ist, in der zweiten, zum Beispiel *40d* und *2.8 L*. Auf einer niedrigen Kachel fällt die Detailzeile weg, und der Name bleibt lesbar.

Leg mit **Restmenge anzeigen als** fest, was zuerst kommt: **Tage** oder **Milliliter (mL)**. Ein ReefDose-Kopf ohne eigenen Namen wird als Gerätename, gefolgt von "Kopf" und seiner Nummer, angezeigt. Eine Jecod-Dosierpumpen-Kachel ist nur zum Lesen und zeigt den Tagesplan, weil Jecod nicht meldet, wie viel noch in der Flasche ist.

Eine Versa-Basis mit mehr als einem Kopf, etwa eine VX-4, kann eine einzige Kachel sein, wie ein ReefDose. Wähl im Editor unter **Dosierpumpe** den Eintrag mit dem Namen der Basis und der Zahl ihrer Köpfe, zum Beispiel *Versa-Basis (4 Köpfe)*. Die Kachel zeigt den Namen der Basis und eine Zeile pro Kopf: was übrig ist und was der Kopf heute dosiert hat, gemessen an seinem Ziel, zum Beispiel *5 / 12 mL*. Das Ziel ist der eigene Tagesplan des Kopfes. Ein Abzeichen neben dem Namen zählt die Köpfe, die du dir ansehen solltest. Tipp auf einen Kopf, um seine Seite zu öffnen.
