---
title: Szenen auf Cora Max
description: Szenen auf Cora Max anlegen, starten, bearbeiten und löschen, über Einstellungen, Szenen oder eine Szenen-Kachel, mit allen Schrittarten.
section: Cora Max
reviewed: 2026-12-23
order: 11
group: Alerts and automation
twin: mobile-automation
---

Eine **Szene** ist eine gespeicherte Gruppe von Aktionen für deine Ausrüstung, die zusammen ablaufen, entweder eine feste Zeit lang oder bis du sie stoppst. Du kannst Szenen auf Cora Max anlegen, starten und bearbeiten. Szenen, die du auf dem Handy und auf Cora Max anlegst, sind dieselben Szenen.

Eine Szene hat keinen Auslöser: Du startest sie selbst, oder eine Automation startet sie. Die Regeln der Art "wenn das passiert, tu das" sind **Automationen**, und auch die kannst du auf Cora Max anlegen. Du findest sie unter [Automationen auf Cora Max](/help/max-rules). Die Handy-Seite behandelt beides: [Automationen und Szenen](/help/mobile-automation).

![Die Szenenliste auf Cora Max, mit einem Filter-Chip für jedes Becken und einer Taste Neue Szene](img/max-automation.webp "Die Szenenliste, nach Becken gefiltert. Gibt es noch keine Szenen, steht das dort, und Neue Szene wird angeboten.")

## Wo du Szenen findest {#where-to-find-scenes}

**Einstellungen → Szenen** öffnet die Liste aller Szenen für alle deine Becken. Hast du mehr als ein Becken, gibt es für jedes einen Filter-Chip und dazu **Alle Becken**. Daneben liegt die Kachel **Automationen**, das ist die Liste der Automationen, nicht der Szenen.

Tippe auf eine Szene, um sie zu bearbeiten, oder auf **Neue Szene**, um eine anzulegen. Hast du mehr als ein Becken und ist kein Filter gewählt, fragt Cora Max **Für welches Becken ist diese Szene?**

## Eine Szene anlegen {#building-a-scene}

**Wie starte ich Cora Assistant aus einer Automation?** Füge der Szene oder Automation den Schritt **Cora Assistant starten** hinzu: Er startet eine Sprachsitzung auf deinem Cora Max.

![Ein leeres Formular Neue Szene auf Cora Max](img/max-scene-builder.webp "Eine neue Szene: ein Name, Dauerhaft oder Zeitgesteuert, Vor der Ausführung fragen, dann Schritt hinzufügen.")

1. Gib einen **Szenenname** ein.
2. Tippe auf **Schritt hinzufügen** und wähl, was der Schritt tut. Du siehst die Arten von Ausrüstung, die irgendein Becken auf diesem Cora Max hat. Für einen Geräteschritt wählst du das Gerät aus all diesen Becken, aufgelistet unter dem Namen jedes Beckens, eine Szene kann also mehrere Becken nutzen. Kann ein Becken nicht gelesen werden, sagt Cora Max *<Becken> konnte nicht geprüft werden.* und zeigt **Erneut versuchen**. Diese Arten von Schritten gibt es:
   - **Apex-Gerät steuern**: eine Neptune Apex-Steckdose auf **EIN**, **AUS** oder **AUTO** schalten.
   - **Ein Red-Sea-Gerät steuern**: wähl ein **Red-Sea-Gerät** und eine **Aktion**. Siehe die Liste unten.
   - **Eine Jecod-Pumpe oder Strömungspumpe steuern**: Strömung, Wellenmodus oder Frequenz einer Jecod-Pumpe einstellen, sie ein- oder ausschalten oder **Für Fütterung pausieren**. Das Cora Max am Becken stellt die Pumpe zurück, wenn die Fütterung endet. Eine Pumpe, die nur über Bluetooth spricht, lässt sich nicht aus einer Szene oder Automation nutzen.
   - **Einen Apex-Fütterungszyklus starten oder beenden**: wähl den **Zyklus** (Fütterung A, B und so weiter) und **Fütterungszyklus starten** oder **Fütterungszyklus jetzt beenden**. Der Apex führt den Fütterungstimer selbst und macht danach allein weiter.
   - **Einen Trident-Test starten**: Alkalinität, kombiniert oder Nährstoffe. Jeder Lauf verbraucht Reagenz.
   - **Einen DŌS-Kopf dosieren**: wähl den **DŌS-Kopf** und **Was tun**: **Jetzt dosieren** (mit einer Menge), **Zeitplan des Kopfs pausieren**, **Zeitplan des Kopfs fortsetzen** oder **Behältervolumen setzen** (das Volumen jetzt im Behälter und optional seine Größe).
   - **Vor dem nächsten Schritt warten**: bis zu 60 Sekunden pausieren. Eine Szene darf insgesamt 60 Sekunden warten.
   - **Mir eine Benachrichtigung senden**: eine Push-Nachricht an dich, mit optionalem **Titel** und optionaler **Nachricht**.
   - **Cora Assistant starten**: startet eine Sprachsitzung auf **Jeder Cora Max an diesem Becken** oder auf **Dieser Cora Max**. Das gibt es nur an einem Becken mit einem Cora Max, und das Cora Max startet sie nur, wenn die Anfrage jünger als 2 Minuten ist.
   - **AquaWiz jetzt auslesen**: bittet den AquaWiz KH Controller um einen frischen Messwert, genauso wie **Jetzt auslesen** auf seiner Seite. Er liest höchstens einmal alle 15 Minuten pro AquaWiz. Läuft eine Szene oder Automation früher, wird das Auslesen übersprungen.
   - **Eine Szene starten**: eine andere Szene aus dieser heraus starten.
   - **Eine Automation oder Szene ein- oder ausschalten**: eine andere Automation oder Szene ein- oder ausschalten.
   - **Eine Wartungsaufgabe anlegen**: eine Aufgabe auf die Wartungsliste des Beckens setzen. Gib ihr einen **Name der Aufgabe**, oder stell eine bestehende Aufgabe fällig.
   - **Eine Meross-Steckdose steuern**: die **Steckdose** wählen und auf **Ein** oder **Aus** setzen. Es gibt keinen Automatikmodus.
   - **Eine Hydor-Strömungspumpe steuern**: einen Modus mit Strömung einstellen, ausschalten, das gespeicherte Programm ausführen oder für die Fütterung pausieren.
   - **Ein EcoTech-Gerät steuern**: die Intensität oder Szene einer Radion, **Radion: Mondlicht an oder aus**, eine Versa-Dosis, **Versa: Behälter aufgefüllt** (setzt die Restmenge auf den vollen Behälter und dosiert nichts, nutze es also an dem Tag, an dem du auffüllst), **Versa: Behältergröße festlegen** oder zurück zum Zeitplan.
   - **Eine GNC-Leuchte steuern**: **GNC: Gewitter starten** (1 bis 60 Minuten) oder **GNC: Gewitter beenden**.
   - **Eine ATI-Straton-X-Leuchte steuern**: wähle die Leuchte, dann **ATI: Dimmen, Foto oder Fisch starten** (1 bis 60 Minuten), **ATI: zurück zum Zeitplan**, **ATI: Zeitplan verwenden** (ein eingebauter oder gespeicherter), **ATI: Helligkeit einstellen** oder **ATI: Uhr stellen** (Cora Max stellt die Leuchte auf ihre eigene Zeit und Zone).
3. Füg auf dieselbe Weise weitere Schritte hinzu. Du kannst sie umsortieren oder entfernen. Ein Schritt, den dieser Bildschirm nicht bearbeiten kann, zeigt **Hier nicht bearbeitbar**. Bearbeite ihn auf dem Handy.
4. Wähl, wie lange sie läuft. **Zeitgesteuert** läuft so viele Minuten, wie du unter **Laufzeit (Minuten)** festlegst, von 1 bis 1440. **Dauerhaft** läuft, bis du sie stoppst. Wenn eine zeitgesteuerte Szene endet, schaltet Cora ihre Steckdosen zurück, wie sie waren. *Nur Steckdosen-Schritte werden am Ende wiederhergestellt.*
5. Lass **Vor der Ausführung fragen** eingeschaltet, außer du bist sicher, dass die Szene nie etwas berührt, das einen zweiten Blick braucht.
6. Tippe auf **Speichern**.

**Was ein Red-Sea-Schritt kann.** Aufgelistet ist nur, was die Geräte an deinem Becken haben:

- **ReefDose:** **jetzt dosieren**, **Tagesdosis einstellen**, **Zeitplan ein/aus**, **Flaschenvolumen einstellen**, **Kopf zurücksetzen** (eine Regel macht das höchstens einmal alle 30 Minuten).
- **ReefRun:** **Pumpe ein/aus**, **Pumpengeschwindigkeit einstellen** (5 bis 100 %), **Sensorsteuerung**, **Überschäumen und voller Becher**, **Pumpe nach einer Störung zurücksetzen** und **Notstopp aufheben** (das startet die Pumpe neu, und eine Regel hebt ihn höchstens einmal alle 30 Minuten auf).
- **ReefMat:** **Rolle weiterspulen**, **automatischer Vorschub**, **nach einem Stau fortsetzen**, **Sensor gereinigt**, **geplanter Vorschub**. Eine Regel setzt die ReefMat höchstens einmal alle 30 Minuten fort.
- **ReefATO+:** **ATO: manuelle Befüllung starten**, **Befüllung stoppen**, **automatische Befüllung**, **Behältervolumen einstellen**, **Fehler löschen / fortsetzen** und **für eine bestimmte Zeit nachfüllen** (1 bis 60 Sekunden, und Cora Max stoppt die Pumpe, wenn die Zeit um ist).


:::note Dosierungen in einer Szene
Ein Neptune DŌS-Kopf ist ein Szenenschritt: Nimm **Einen DŌS-Kopf dosieren**. Ein Schritt **ReefDose: jetzt dosieren** ist es auch, und er hat sein eigenes **Max. pro Dosis (ml)**. Lass es leer für 10 ml. Eine Dosierung über dieser Obergrenze wird abgelehnt, nie verkleinert.

Jeder Dosierkopf hat außerdem sein eigenes Tageslimit für Szenen, Automationen und Cora Assistant, das beim Ausführen der Szene gilt: **Tageslimit für Automationen und den Assistant** an einem DŌS-Kopf (10 mL am Tag, solange du es nicht in den Einstellungen des Kopfes änderst) und **Maximale Tagesdosis** an einem ReefDose-Kopf. Ein Schritt, der das Limit seines Kopfes überschreiten würde, wird abgelehnt. Lass **Vor der Ausführung fragen** bei jeder Szene eingeschaltet, die dosiert.
:::


### Alles zum Füttern pausieren {#pause-for-feeding}

**Wie pausiere ich alles, während ich füttere?** Leg zwei Szenen an und verknüpf sie mit dem Füttern.

1. Leg eine Szene für den Beginn der Fütterung an. Mach sie **Zeitgesteuert**, ein paar Minuten länger, als du normalerweise brauchst.
2. Füg die Schritte hinzu: Stell deine Pumpen auf Fütterung, schalte den Abschäumer und andere Steckdosen, die nicht laufen sollen, auf **Aus** und starte einen Apex-Fütterungszyklus, wenn du einen Apex hast.
3. Wähl unter **Im Fütterungsmenü zeigen** die Option **Fütterung starten**.
4. Leg eine zweite Szene an, die alles wieder zurückstellt, und wähl für sie **Fütterung beenden**.
5. Wisch auf dem Dashboard nach oben und tippe auf deine Startszene. Tippe auf deine Stoppszene, wenn du fertig bist.

Eine Szene kann eine ReefRun-Pause (Pumpe aus und ein) und einen Apex-Fütterungszyklus starten und beenden. Das geht auch für EcoTech und Hydor. Eine Jecod-Fütterung endet nach der eingestellten Zeit von selbst.

:::warning Schalte Rückförderpumpe und Heizer wieder ein
Schaltet **Fütterung starten** die Rückförderpumpe oder den Heizer aus, muss **Fütterung beenden** sie wieder einschalten. Eine Apex-Steckdose stellst du zurück auf **Auto**. Lass die Szene **Fütterung starten** **Zeitgesteuert**: Ist die Zeit um, stellt Cora Steckdosen von selbst zurück. Andere Ausrüstung bleibt so, wie die Szene sie hinterlassen hat, deshalb muss **Fütterung beenden** sie trotzdem neu starten.
:::

## Eine Szene starten {#running-a-scene}

Szenen erscheinen als Kacheln auf dem Dashboard. Tippe auf **Ausführen**, um eine zu starten.

Fragt die Szene vor der Ausführung, listet Cora Max zuerst auf, was gleich passiert, eine Zeile pro Schritt. Lies es und starte sie dann oder brich ab.

Während eine zeitgesteuerte Szene läuft, zählt ihre Kachel bis zum Ende herunter und zeigt **Stopp**, falls du sie früher beenden willst. Die Kachel einer dauerhaften Szene zeigt sie als laufend, bis du auf **Stopp** tippst. Wenn eine Szene endet oder du sie stoppst, zeigt die Kachel **Wird wiederhergestellt…**, während Cora die Ausrüstung zurückstellt.

Das Starten oder Stoppen einer Szene läuft wie jeder andere Befehl über Cora Cloud. Das Ergebnis findest du unter [Aktivitätsprotokoll](/help/max-activity).

Du kannst eine Szene auch per Sprache starten: *"Starte die Szene Wasserwechsel."* Die Kindersicherung blockiert das wie jede andere Steuerung. Sonst nutze die Kachel, **Einstellungen → Szenen** oder dein Handy.

Lässt sich eine Szene nicht starten oder nicht stoppen, schau in die [Problembehebung](/help/troubleshooting).

:::note Die Kindersicherung gilt auch für Szenen
Solange die [Kindersicherung](/help/max-settings#child-lock) den Bildschirm gesperrt hat, kannst du dort keine Szene starten, stoppen oder bearbeiten, genau wie bei jeder anderen Steuerung.
:::

Ein Schritt, der fehlschlägt oder warten müsste, bleibt nicht offen. Er verfällt sofort, der Lauf wird als fehlgeschlagen festgehalten, und du bekommst eine Benachrichtigung, die die Automation, den Schritt und den Grund nennt. Ein Schritt scheitert zum Beispiel, wenn sein Gerät offline ist, kein Cora Max ihn ausführen kann, das Gerät ihn ablehnt oder nicht antwortet oder ein Heizer oder Kühler gerade erst geschaltet wurde. Für einen Schritt in einem entfernten Becken bekommst du keine Benachrichtigung.

## Eine Szene bearbeiten oder löschen {#editing-or-deleting-a-scene}

Um eine Szene zu ändern, öffne sie über **Einstellungen → Szenen** oder drück lange auf ihre Kachel auf dem Dashboard. Ändere, was du brauchst, und tippe auf **Speichern**. Um sie zu entfernen, tippe auf **Szene löschen**. Das lässt sich nicht rückgängig machen.

:::note Ein älteres Cora Max kann eine Szene starten, aber nicht bearbeiten
Ältere Cora Max-Versionen zeigen und starten weiterhin jede Szene, können aber keine ändern. Aktualisiere Cora Max ([Updates und Wiederherstellung](/help/max-updates)) oder bearbeite die Szene auf dem Handy.
:::
