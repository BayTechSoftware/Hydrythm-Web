---
title: Leuchtengruppen, Lichtkarte und Anordnung
description: Gruppiere Leuchten jeder Marke, sieh PAR und Spektrum des Beckens auf der Lichtkarte, lege die Position jeder Leuchte fest und kalibriere mit einem PAR-Messgerät.
section: Cora Mobile
reviewed: 2026-11-29
order: 23
group: Equipment
twin: max-device-control
---

Diese Seite behandelt vier Dinge für die Leuchten eines Beckens: Leuchtengruppen, die Lichtkarte, die Anordnung der Leuchten und die Kalibrierung mit einem PAR-Messgerät. Jede Marke hat ihre eigene Seite: [EcoTech](/help/mobile-ecotech#radion), [GNC](/help/mobile-gnc) und [ATI Straton X](/help/mobile-straton). Dieselben Funktionen am Wandbildschirm stehen unter [Ausrüstung mit Cora Max steuern](/help/max-device-control#light-groups-and-map).

## Leuchtengruppen {#light-groups}

Eine Leuchtengruppe ist eine benannte Gruppe von Leuchten eines Beckens. Die Leuchten können von jeder Marke sein, und die Gruppe erscheint im Dashboard als eine Kachel. Eine Gruppe legst du an, wo du eine Leuchte für eine Kachel wählst.

### Eine Gruppe anlegen {#make-a-light-group}

1. Tippe im Dashboard-Editor auf **Kachel hinzufügen** und dann auf **Licht** (siehe [Dein Dashboard bearbeiten](/help/mobile-dashboard-editing)).
2. Tippe oben in der Liste auf **Neue Leuchtengruppe**.
3. Gib einen **Gruppenname** ein. Er darf bis zu 40 Zeichen haben.
4. Hake unter **Leuchten in dieser Gruppe** die Leuchten an. Eine Gruppe braucht mindestens zwei Leuchten und fasst bis zu 24. Solange nicht zwei angehakt sind, sagt Cora *Wähle mindestens zwei Leuchten.* Ein Radion-Netz ist ein Eintrag in der Liste.
5. Tippe auf **Gruppe speichern**. Die Kachel zeigt dann die Gruppe.

Schlägt das Speichern fehl, sagt Cora, dass die Gruppe nicht gespeichert werden konnte, und bittet dich, die Verbindung zu prüfen und es noch einmal zu versuchen.

### Eine Gruppe umbenennen, ändern oder löschen {#edit-a-light-group}

Wenn du eine Leuchte für eine Kachel wählst, stehen die Gruppen zuerst in der Liste, jede mit der Zahl ihrer Leuchten, zum Beispiel *Riffleuchten (4)*. Tippe auf den Stift (**Gruppe bearbeiten**) neben einer Gruppe, die du angelegt hast, um sie umzubenennen oder Leuchten an- und abzuhaken. **Gruppe löschen** steht im selben Fenster. Das Löschen einer Gruppe lässt ihre Leuchten unberührt. Eine Kachel, die noch eine gelöschte Gruppe zeigt, sagt *Diese Leuchtengruppe wurde gelöscht.* Entferne diese Kachel oder wähle eine andere Leuchte dafür.

Am Cora Max fragt das Löschen einer Gruppe zuerst nach deiner Bestätigung, genau wie am Handy.

### ATI-Gruppen, aus den Leuchten gelesen {#ati-light-groups}

Reef Pilot kann ATI-Straton-X-Leuchten gruppieren. Melden zwei oder mehr Leuchten des Beckens dieselbe Gruppe, listet Cora sie als **ATI Straton X Gruppe 1**, **ATI Straton X Gruppe 2** und so weiter. Cora liest diese Gruppen aus den Leuchten, deshalb haben sie keinen Stift: Du kannst sie in Cora nicht umbenennen oder löschen. Eine Leuchte mit älterer Firmware meldet ihre Gruppe vielleicht nicht. Lege dann eine eigene Gruppe an. Enthält eine Gruppe von dir genau die Leuchten einer ATI-Gruppe, steht nur deine in der Liste.

### Was eine Gruppenkachel öffnet {#light-group-tile}

Die Kachel zeigt den Namen der Gruppe und die Zahl ihrer Leuchten. Tippe darauf, um die Seite der Gruppe zu öffnen.

- Eine Gruppe aus einer Marke öffnet die Leuchten-Seite dieser Marke, nur mit den Leuchten der Gruppe. **Ganzes Becken** wirkt dort nur auf die Gruppe.
- Eine Gruppe mit mehreren Marken öffnet eine Seite mit dem Namen der Gruppe und einer Zeile je Marke, zum Beispiel *ATI in dieser Gruppe (2)*, *GNC in dieser Gruppe (1)*. Eine Zeile öffnet die Leuchten-Seite dieser Marke, nur mit den Leuchten der Gruppe von dieser Marke, und **Ganzes Becken** wirkt dort auf diese Leuchten gemeinsam. Jedes Radion-Netz der Gruppe behält seine eigene Zeile.

## Die Lichtkarte {#light-map}

Die Lichtkarte schätzt PAR und Spektrum an jedem Punkt des Beckens. Sie nutzt den Zeitplan jeder Leuchte zur angezeigten Uhrzeit, wo jede Leuchte hängt und wie groß das Becken ist.

**Öffnen** kannst du sie mit **Lichtkarte** (ein Würfel) auf der Seite einer Radion-, GNC-, ATI-Leuchte. Auf dem Handy siehst du das Becken in 3D.

So öffnest du die Lichtkarte:

1. Öffne **Geräte** und dann eine Radion-, GNC-, ATI-Leuchte oder eine Leuchtengruppe. Bei einer Gruppe mit mehreren Marken tippe auf die Zeile einer Marke.
2. Tippe auf **Lichtkarte**.
3. Tippe auf eine Stelle im Becken oder nutze die Regler unter **Punkt**: **Von links**, **Von hinten** und **Tiefe**.
4. Um den Tag zu sehen, tippe auf die Wiedergabetaste (**Tag abspielen**) oder ziehe den Zeitregler. **Jetzt** führt zur aktuellen Uhrzeit zurück.

**Was sie zeigt:**

- Oben ein Hinweis: **Schätzung · nicht kalibriert**, **Schätzung · Lampenpositionen geschätzt**, **Schätzung · seit der Kalibrierung geändert**, **Schätzung · eine Lampe wird eingewöhnt** oder **Kalibriert am** mit Datum (siehe [Mit einem PAR-Messgerät kalibrieren](#light-calibration)).
- **Becken** zeigt Größe und Glas aus den Einstellungen deines Beckens. Tippe darauf, um sie dort zu ändern. Darunter stehen **Lampenpositionen** und **Mit PAR-Messgerät kalibrieren**.
- Das Becken in 3D, mit dem PAR als Punktewolke im Wasser und den Leuchten darüber. Wähle **3D**, **Längsschnitt**, **Querschnitt** oder **Von oben**. Ein Schnitt geht durch den gewählten Punkt. Ziehe, um das Becken zu drehen. Zoome mit zwei Fingern oder mit + und −. **Ansicht zurücksetzen** oder ein Doppeltipp bringt die Ansicht zurück.
- **Intensität.** Bewege den Regler, um die Karte mit einer anderen Intensität zu sehen. Die Taste **Zeitplan** führt zurück. An die Leuchten wird nichts gesendet.
- **Der Punkt.** Das PAR dort, wofür es passt (**Wenig Licht** unter 50, **Gut für Weichkorallen** ab 50, **Gut für Weichkorallen und LPS** ab 75, **Gut für LPS** ab 150, **Gut für SPS** ab 200), was jede Leuchte beiträgt und ein Spektrum. Tippe unter dem Diagramm auf **Bänder**, um zu lesen, was jeder Farbbereich bewirkt. Hat eine Leuchte keine Spektrumdaten, sagt Cora *Keine Spektrumdaten für ...: nur PAR.*
- **Zeigen, wo PAR mindestens.** Wähle **Alle**, **Weich** (50), **LPS** (75), **SPS** (200) oder **Hoch** (350). Punkte mit weniger PAR werden ausgeblendet.
- **Deine Korallen.** Korallen, die du auf der [Korallenkarte](/help/mobile-stocking#coral-map) markiert hast, stehen hier mit Namen und PAR.

Die Werte sind Schätzungen aus den veröffentlichten Daten der Leuchten und der Anordnung, keine Messungen. Ist keine Leuchte mit dem Becken verbunden, siehst du *Mit diesem Becken sind noch keine Leuchten verbunden.* Solange du nicht festgelegt hast, wo die Leuchten hängen, nimmt Cora Positionen an und zeigt **Schätzung · Lampenpositionen geschätzt**. Es zählen nur Leuchten über dem Becken (siehe **Leuchten über diesem Becken** unten).

![Die Lichtkarte in Cora Mobile, mit einem gewählten Punkt und der Seitenansicht darunter](img/mobile-light-map.webp "Die Lichtkarte um 14:16: der geschätzte PAR-Wert im Becken, mit dem PAR-Wert am gewählten Punkt.")

## Das Spektrum lesen {#reading-the-spectrum}

Das Spektrum auf der Seite einer Leuchte und auf der Lichtkarte wird **aus den Einstellungen deiner Leuchte geschätzt**. Es wird nichts gemessen, daher kann es weder eine ausgefallene LED noch eine gealterte Leuchte zeigen. Eine Leuchte, für die Cora kein Modell hat, zeigt kein Spektrum.

Das Diagramm zeigt benannte Farbbereiche. Tippe auf einen Bereich, um zu lesen, was er bewirkt.

- **Royalblau und Cyan** sind am besten belegt und fördern zusammen mit genügend Intensität die fluoreszierenden Farben.
- **Violett** lässt manche Pigmente für dein Auge leuchten. Es gibt keine guten Belege, dass es die Koralle selbst verändert.
- **Grün, Amber und Rot** verändern vor allem, wie das Becken für dich aussieht.


## Lampenpositionen {#light-layout}

Tippe auf der Lichtkarte auf **Lampenpositionen**. Die Positionen ändern nichts an den Leuchten. Tippe oben auf **Übernehmen**, wenn du fertig bist. Schlägt es fehl, sagt Cora *Die Anordnung konnte nicht gespeichert werden. Prüfe die Verbindung und versuche es erneut.*

Von oben nach unten:

- **Becken.** Größe und Glas aus den Einstellungen deines Beckens. Tippe darauf, um sie dort zu ändern.
- **Das Becken von oben**, die Rückscheibe liegt oben. Jede Leuchte ist ein Kasten mit ihrem Namen. Ziehe einen Kasten, um die Leuchte zu verschieben, oder tippe darauf, um sie auszuwählen. Die Abstände zwischen benachbarten Leuchten und zum Glas sind in cm eingezeichnet. Tippe auf eine Wand, um zwischen **Blankes Glas** und **Dunkel** zu wechseln. Blankes Glas wirft Licht ins Becken zurück. Eine gestrichene, schwarze oder verdeckte Wand (etwa die Rückwand einer Halbinsel) tut das nicht. Eine Wand, die du nicht eingestellt hast, zählt als blankes Glas.
- **Leuchten über diesem Becken.** Ein Chip für jede mit dem Becken verbundene Leuchte. Schalte eine Leuchte aus, die nicht ins Becken leuchtet, etwa eine Technikbecken- oder Refugium-Leuchte. Die Karte lässt sie dann weg. Eine Leuchte, die du wieder einschaltest und die noch keinen Platz hat, beginnt in der Mitte des Beckens.
- **Die ausgewählte Leuchte.** Ihr Modell und ihre Größe (ein Modell wählst du nur, wenn Cora die Leuchte nicht erkennt), **Von links** und **Von hinten** (die Mitte der Leuchte, in cm), **Über Wasser** (0 bis 60 cm) und **Drehung** in Schritten von 5 Grad. Die Regler haben die Tasten − und +.
- **Abstand.** Der freie Abstand zwischen den Kanten benachbarter Leuchten. Verschieben verteilt die Leuchten gleichmäßig über die Länge, in ihrer Reihenfolge. Er erscheint, wenn zwei oder mehr Leuchten in einer Reihe hängen. **Zentrieren und gleichmäßig verteilen** ordnet sie in einem Schritt.

Eine Anordnung fasst bis zu 12 Leuchten.

## Mit einem PAR-Messgerät kalibrieren {#light-calibration}

Die Karte beginnt als Schätzung. Mit einem PAR-Messgerät kannst du sie an dein Becken anpassen. Tippe auf der Lichtkarte auf **Mit PAR-Messgerät kalibrieren**.

1. Miss das PAR im Wasser an einigen Punkten. Die Ringe im Plan zeigen die besten Stellen.
2. Tippe unter **Wo du misst** im Plan auf die Stelle, an der du den Sensor gehalten hast.
3. **Gemessen um** ist die Uhrzeit der Messung. Lass **Jetzt** stehen oder stelle sie mit − und + ein. Cora nutzt die Farben, die deine Leuchten zu dieser Zeit hatten.
4. Stelle die **Sensortiefe** ein und unter **Dein Messgerät zeigt** den Wert (mit − und + oder antippen und eingeben). Daneben zeigt Cora **Coras Schätzung hier**.
5. Tippe auf **Messung hinzufügen**. Jede Messung wird beim Hinzufügen gespeichert. Unter **Messungen** vergleichen die Spalten **Messgerät**, **Vorher**, **Nachher**, **Aus anderen** und **Fehler** sie mit dem Abgleich. Der Papierkorb nimmt eine Messung aus dem Abgleich.
6. Prüfe **Ergebnis**: wie weit der Abgleich abweicht und was jede Leuchte im Vergleich zu ihrem veröffentlichten Wert abgibt. Bei 4 oder mehr seitlich verteilten Messungen passt Cora auch die Abstrahlform an. Siehst du *Diese Anpassung ist noch nicht zuverlässig*, prüfe deine Messungen.
7. Tippe auf **Übernehmen**. Cora sagt *Kalibrierung gespeichert.* und die Karte zeigt nun **Kalibriert am** mit dem Datum.

**Kalibrierung entfernen** geht zurück zu Coras eigener Schätzung.
