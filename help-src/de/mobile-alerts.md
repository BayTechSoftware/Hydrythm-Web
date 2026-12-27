---
title: Warnungen und Schwellenwerte
description: Den gesunden Bereich für jeden Messwert festlegen, bestimmen, wie oft eine Warnung dich benachrichtigen darf, und herausfinden, warum ein Gerät "sich nicht mehr meldet".
section: Cora Mobile
reviewed: 2026-12-22
order: 24
group: Alerts and automation
twin: max-alerts
---

Du bekommst eine Warnung, wenn ein Messwert den Bereich verlässt, den du dafür festgelegt hast. Auf dieser Seite geht es darum, diese Bereiche festzulegen, was passiert, wenn eine Warnung ausgelöst wird, und wie lange Cora wartet, bevor es sagt, dass ein Gerät sich nicht mehr meldet.

Um die Seite **Warnschwellen** zu öffnen, tippe auf dem Dashboard unter **Mehr für dieses Becken → Aufzeichnungen** auf **Warnschwellen**. Die Warnbereiche findest du auch unter Einstellungen → dein Becken → **Warnschwellen**.

![Der Tab Aktiv der Seite Warnschwellen in Cora Mobile](img/mobile-alerts.webp "Aktive Warnungen, jede mit ihrem Schweregrad, was sie ausgelöst hat und wann, dazu Regel ansehen und Diese Warnung erklären.")

## Die Seite Warnschwellen {#alert-center}

Sie hat zwei Tabs. **Aktiv** listet die Warnungen auf, die gerade bestehen, mit einer Zahl daneben. **Regeln** enthält die Regeln, die sie auslösen.

Jede aktive Warnung zeigt den Wasserwert und das Becken, den Messwert, der sie ausgelöst hat, eine kurze Erklärung, einen Chip für den Schweregrad, die Art der Regel, die ausgelöst hat (**Schwellenwert** oder **Änderungsrate**), und wann sie ausgelöst hat. Sie hat zwei Tasten:

- **Regel ansehen** öffnet die Regel dahinter, damit du den Bereich anpassen kannst. Bei einer Dosierpumpen-Warnung, etwa einem DŌS- oder ReefDose-Kopf, der zur Neige geht, oder einer verpassten Dosierung, heißt diese Taste stattdessen **Dosierpumpe öffnen**. Sie öffnet die Seite dieser Dosierpumpe mit ihren Warnungen.
- **Diese Warnung erklären** öffnet Cora Assistant mit einer fertigen Frage zur Warnung. Prüf sie, ändere sie, wenn du willst, und schick sie dann ab.

## Der Tab Regeln {#rules}

![Der Tab Regeln](img/mobile-alert-rules.webp "Regeln nach Wasserwert gruppiert, jede mit ihrem eigenen Schalter.")

Die Regeln sind nach Wasserwert gruppiert. Jede Regel hat in ihrer Zeile einen eigenen Schalter, du kannst sie also ausschalten, ohne sie zu öffnen. Eine Zeile zeigt außerdem **Löst gerade aus**, solange ihre Warnung besteht, oder wann sie zuletzt ausgelöst hat (oder **Nie ausgelöst**).

Die Regeln eines Dosierkopfs heißen nach dem Kopf und dem, was sie überwachen, zum Beispiel *Jod · Tage übrig* oder *Jod · verbleibend*. Eine verpasste Dosierung erscheint als *Jod · Dosierung verpasst*. Jeder DŌS und jeder ReefDose hat hier eine eigene Zeile, und die Warnungen seiner Köpfe werden nicht einzeln aufgelistet. Tippe auf die Zeile, um die Seite dieser Dosierpumpe zu öffnen. Siehe [Dosierpumpen-Warnungen](/help/mobile-device-control#doser-alerts).

Ganz unten:

- **Empfohlene Regeln hinzufügen** fügt die empfohlenen Regeln von Cora hinzu, die fehlen. Einen Wasserwert, der schon eine Regel hat, überspringt es. Bei einem Becken ganz ohne Regeln heißt diese Taste **Standardregeln hinzufügen**.
- **Eigene Regel hinzufügen** richtet eine eigene Regel ein. Wähl den Wasserwert und den **Regeltyp**, **Schwellenwert** oder **Änderungsrate**. Die Taste **Regel hinzufügen** unten rechts tut dasselbe.

### Eine Regel bearbeiten {#editing-a-rule}

Tippe auf die Zeile einer Regel, um sie zu öffnen. Du findest dort:

- **Warnuntergrenze** und **Warnobergrenze**, den Bereich selbst. Lass eins leer für eine Obergrenze oder eine Untergrenze.
- **Empfohlen**, das den von Cora vorgeschlagenen Bereich zurückholt.
- **Anzeigebereich (Cora-Anzeige)**, mit **Anzeige-Min.** und **Anzeige-Max.** Diese legen nur die Skala der Anzeige auf Cora Max fest. Sie lösen nie eine Warnung aus.
- **Abklingzeit zwischen Warnungen**, erklärt [weiter unten](#cooldowns).
- **Aktiviert** und eine Taste zum Löschen.

Eine Regel für einen Gerätefehler, etwa ein Trident ohne Reagenz, hat keinen Bereich. Du wählst nur ihre Abklingzeit.

## Einen Bereich festlegen {#setting-a-range}

Wasserwerte, die Cora bewerten kann, haben einen Zielbereich. Die Standardwerte kommen aus Beckentyp und Alter, die du beim Einrichten des Beckens angegeben hast, und sind ein sinnvoller Anfang. Hat ein Wasserwert keinen brauchbaren Bereich, bewertet Cora ihn nicht, und sein Widget bleibt neutral grau.

Am schnellsten änderst du einen Bereich, indem du auf dem Dashboard lange auf das Widget des Wasserwerts drückst. Das öffnet seine Schwellenwerte. Ein normales Tippen öffnet stattdessen die Ansicht des Wasserwerts.

![Das Fenster Schwellenwert bearbeiten für pH in Cora Mobile](img/mobile-threshold-sheet.webp "Warnuntergrenze und -obergrenze, der Anzeigebereich für Cora Max und die Abklingzeit zwischen Warnungen.")

Hat der Wasserwert noch keine Regel, starten die Felder mit dem Standard von Cora, und ein Hinweis darunter sagt das. Ändere einen beliebigen Wert, um deinen eigenen festzulegen.

Du kannst festlegen:

- einen Bereich, mit Unter- und Obergrenze, für Dinge wie Alkalinität oder Temperatur
- eine Obergrenze, nur mit einem Höchstwert, für Dinge, bei denen niedrig in Ordnung ist, wie Nitrat oder Phosphat
- eine Untergrenze, nur mit einem Mindestwert

:::tip Stell den Bereich ein, in dem dein Becken wirklich läuft
Die Standardwerte sind nur ein Ausgangspunkt. Ein nährstoffarmes Becken mit 6 dKH ist nicht "falsch", nur weil in einer Tabelle 8–9 steht. Stell den Bereich ein, in dem du fährst, und Cora sagt dir, wenn *du* abdriftest.
:::

## Was eine Warnung auslöst {#what-triggers-an-alert}

Eine Warnung löst aus, wenn ein Messwert einen Schwellenwert überschreitet. Cora prüft jeden Messwert, sobald er ankommt. Bei einem Gerät, das ständig meldet, etwa einem Controller oder einer Sonde, braucht eine neue Warnung zwei Messwerte hintereinander außerhalb deines Bereichs auf derselben Seite, ein einzelner Ausreißer löst also keine aus. Ein von dir erfasster Test, ein ICP-Ergebnis oder ein AquaWiz-Messwert zählt sofort, weil jeder ein eigener Test ist.

Eine Regel für die Änderungsrate achtet darauf, wie schnell sich ein Wasserwert bewegt, statt darauf, wo er steht. Nimm sie, wenn das Tempo einer Änderung wichtiger ist als die Zahl.

Ist eine Warnung aktiv, benachrichtigt sie dich nicht ständig wegen derselben Sache. Die [Abklingzeit](#cooldowns) der Regel entscheidet, wann sie dich wieder benachrichtigen darf.

## Wo Warnungen erscheinen

- Die Glocke oben rechts in den Haupt-Tabs bewahrt deinen Verlauf auf. Die Zahl zeigt, wie viele du noch nicht gelesen hast. Mehr dazu unter [Benachrichtigungen](/help/mobile-notifications).
- Eine Push-Benachrichtigung erreicht dein Handy, wenn diese Kategorie eingeschaltet ist.
- Das Widget auf dem Dashboard wird bernsteinfarben oder rot.
- Cora Max zeigt dieselben Warnungen auf seinem Bildschirm.

## Wenn Ausrüstung Aufmerksamkeit braucht {#equipment-faults}

Manche Warnungen betreffen Ausrüstung, keinen Messwert. Meldet ein Gerät wie ein Trident oder eine Jecod-Pumpe einen Fehler, schickt Cora eine Benachrichtigung mit dem Becken und dem Gerät, zum Beispiel *"Hauptbecken: Rückförderpumpe braucht Aufmerksamkeit"*. Sie sagt auch, was los ist, etwa ein blockierter Rotor. Ist der Fehler behoben, bekommst du eine zweite: *"Hauptbecken: Rückförderpumpe ist wieder in Ordnung"*. Beide fallen unter **Gerätefehler** in **Einstellungen → Benachrichtigungen**.

Ein AquaWiz KH Controller löst dieselbe Art Warnung aus, bei jedem AquaWiz und ohne Cora Max, wenn:

- seine Dosierpumpe einen Fehler meldet;
- seine pH-Sonde ausgefallen ist oder bald am Ende ihrer Lebensdauer ist.

Geht der Alkalinitäts-Zusatz zur Neige, nutzt die Warnung die Warnstufe, die du am Controller eingestellt hast. Du kannst sie weiterhin auf der Seite **Warnschwellen** ändern. Bleibt der Füllstand der Wasserbox länger als eine Stunde zu niedrig oder zu hoch, gibt es ebenfalls eine Warnung, dafür braucht es aber das stündliche Auslesen durch das Cora Max (siehe [Ausrüstung mit Cora Max steuern](/help/max-device-control#aquawiz-hourly)): Die 12-Stunden-Messung aus der AquaWiz-Cloud enthält ihn nicht.

Kann Cora Max nach einer manuellen Dosierung nicht bestätigen, dass ein DŌS-Kopf gestoppt hat, bekommst du einmal eine kritische Benachrichtigung, *„[Kopf]: dosiert möglicherweise noch“*. Ein roter Banner auf der Seite dieses Kopfes, auf dem Handy und auf Cora Max, sagt dir, dass du Apex Fusion öffnen und den Kopf wieder auf Auto setzen sollst, und Cora versucht weiter, ihn zu stoppen. Hast du den Kopf in Apex Fusion geprüft, tippe im Banner auf **Ich habe den Kopf in Fusion geprüft** und bestätige. Auf dem Handy läuft die Anfrage über das Cora Max des Beckens, und das Handy meldet *„Cora Max wurde gebeten, die Warnung zu löschen. Sie verschwindet hier, sobald Cora Max es erledigt hat.“*


Eine EcoTech-Radion-Leuchte kann dieselbe Art Warnung auslösen: einen Fehler (Hitze, Lüfter oder LED), eine Uhr, die mehr als 5 Minuten abweicht, oder eine heiße LED. Wähl unter **Warnungen** in den **Radion-Einstellungen**, welche du willst (siehe [EcoTech](/help/mobile-ecotech#radion)). Die Nachfüll-Warnungen einer Versa-Dosierpumpe stehen unter [Verbrauchsmaterial](/help/mobile-consumables).


## Dein Antwortgerät hört nicht mehr zu {#not-listening}

Ein Cora Max bei dir zu Hause, das **Antwortgerät**, hört auf „Hey Cora“. Ist es online, hat aber seit mehr als 15 Minuten nicht zugehört, bekommst du *"[Name]: hört nicht auf „Hey Cora“"*. Starte dieses Cora Max neu oder wähl ein anderes unter **Einstellungen → Cora Assistant**. Sobald es wieder zuhört, bekommst du *"[Name]: hört wieder zu"*. Diese Warnung bekommst du nicht, wenn der Schalter **Weckwort** aus ist. Sie fällt unter **Gerätefehler** in **Einstellungen → Benachrichtigungen**. Für ein Cora Max, das offline ist, gibt es eine eigene Warnung.

## Ein Gerät meldet sich nicht mehr {#stopped-reporting}

Wird ein verbundenes Gerät still, schickt Cora *"[Gerät]: meldet sich nicht mehr"*. Das heißt nicht, dass das Gerät kaputt ist, nur, dass Cora eine Weile nichts von ihm gehört hat. Du bekommst eine zweite Benachrichtigung, *"[Gerät]: meldet sich wieder"*, wenn es zurückkommt.

Wie lange Cora wartet, hängt vom Gerät ab:

| Gerät | Cora wartet |
|---|---|
| Neptune Apex | Etwa 30 Minuten ohne Update |
| Red Sea ReefBeat | Etwa 30 Minuten |
| AquaWiz | Etwa 25 Stunden, weil AquaWiz Cora nur alle 12 Stunden die Cloud abfragen lässt |
| Jecod-Pumpen | Drei verpasste Messungen in Folge, im Messintervall der Pumpe (90 Minuten beim Standard von 30) |
| Hydor | Drei verpasste Prüfungen in Folge, im Prüfintervall der Pumpe (90 Minuten beim Standardwert 30) |
| EcoTech Radion und Versa | Drei verpasste Messungen in Folge, im Messintervall des Netzwerks (90 Minuten beim Standard von 30). Stellst du unter **Leuchte antwortet nicht mehr** eine längere Zeit ein, wartet Cora so lange |
| Kamera | Cora Max prüft jede Kamera in deinem Netzwerk alle 5 Minuten. Antwortet sie 15 Minuten lang nicht, löst das die Warnung aus, mit dem Namen der Kamera, und sie verschwindet von selbst, sobald die Kamera wieder antwortet. Eine Kamera wird erst überwacht, wenn das Cora Max sie mindestens einmal erreicht hat |
| GNC | Drei verpasste Messungen in Folge, im Messintervall der Leuchte und nie weniger als eine Stunde (90 Minuten beim Standard von 30). Es zählt, wenn entweder das Cora Max oder dein verknüpftes GNC-Konto von der Leuchte hört |
| ATI Straton X | **Leuchte antwortet nicht mehr**: drei verpasste Messungen hintereinander, im Ausleseintervall der Leuchte, und nie weniger als eine Stunde. In den Einstellungen der Leuchte gibt es außerdem die **Übertemperatur-Warnung** (LED 1, LED 2 oder der Controller bei 60 °C; sie endet, sobald alle unter 57 °C liegen) und die Uhr-Warnung (**Uhr mehr als 5 Min. falsch**; die Minuten stellst du ein). Alle drei sind standardmäßig eingeschaltet |
| Inkbird-Raumluftmonitor | Drei verpasste Messungen in Folge, im eigenen Intervall des Monitors (15 Minuten beim Standard von 5) |

Was du prüfst, hängt davon ab, wie Cora das Gerät liest.

- Apex, ReefBeat, Hydor und Jecod werden von einem Cora Max über WLAN abgefragt. Prüf Strom und WLAN des Geräts und ob das Cora Max, das es abfragt, eingeschaltet und online ist.

- EcoTech, GNC, ATI und Inkbird werden von einem Cora Max über Bluetooth abgefragt. Prüf den Strom, ob das Gerät in Bluetooth-Reichweite des Cora Max ist und ob das Cora Max eingeschaltet ist.

- AquaWiz wird über dein Konto beim Hersteller abgefragt. Prüf die Kontoverbindung auf der Seite des Geräts in Cora Mobile.


Diese Benachrichtigungen fallen unter **Gerätefehler** in **Einstellungen → Benachrichtigungen**.


Ein Red Sea-Becken kann außerdem einen Banner zeigen, *"Die Red Sea-Messwerte werden nicht mehr aktualisiert"*, wenn kein Handy und kein Cora Max seine ReefBeat-Ausrüstung abfragt. Tippe darauf, um ein **Primäres Cora Max** zu wählen. Die vollständige Lösung steht in der [Problembehebung](/help/troubleshooting#red-sea-readings-have-stopped-updating).

## Wählen, was dich erreicht {#choosing-what-reaches-you}

Unter **Einstellungen → Benachrichtigungen** wählst du, welche Kategorien dir eine Push-Nachricht schicken dürfen. Siehe [Benachrichtigungen](/help/mobile-notifications), wo es auch darum geht, [die Nächte ruhig zu halten](/help/mobile-notifications#quiet-at-night).

Reef Buddy hat keinen eigenen Schalter. Seine Uhrzeit ist die Zeile **Briefing-Zeit**, direkt unter Benachrichtigungen in den Einstellungen. Im kostenlosen Abo gibt es keine Briefing-Benachrichtigung.

:::note Cora bleibt still, außer es hat sich etwas geändert
Das tägliche Briefing ist eine Push-Nachricht pro Becken und Tag. An einem Tag, an dem nichts dich braucht, bleibt es meist still, statt dir zu sagen, dass alles gut ist. Schickt Cora etwas, hat sich etwas geändert.
:::

## Abklingzeiten: wie oft dieselbe Warnung dich benachrichtigen darf {#cooldowns}

Jede Regel hat ihre eigene **Abklingzeit zwischen Warnungen**. Du stellst sie ein, wenn du die Regel hinzufügst oder bearbeitest. Eine Regel, die nie eine hatte, nutzt 1 Std.

Die Abklingzeit versteckt die Warnung nicht. Sie begrenzt nur, wie oft Cora dazu eine Push-Nachricht schickt. Der Messwert wird weiter bewertet, und die Warnung bleibt die ganze Zeit auf dem Widget und unter der Glocke.

Du kannst 15 Min., 30 Min., 1 Std., 2 Std., 4 Std., 8 Std., 1 Tag, 3 Tage oder 1 Woche wählen.

Eine kurze Abklingzeit passt zu einem schnell schwankenden Messwert wie der Temperatur. Eine lange, bis zu einer Woche, passt zu etwas, das tagelang falsch bleibt, während du auf ein Teil wartest, etwa ein Trident ohne Reagenz oder ein leerer Dosierbehälter.

:::note Verschieben gibt es auf Cora Max
Cora Mobile hat bei einer aktiven Warnung keine Taste zum Verschieben. Verschieben gibt es auf dem Cora Max-Bildschirm am Becken, und es macht die Warnung für die Abklingzeit still, die du hier gewählt hast. Auf dem Handy änderst du mit der Abklingzeit der Regel, wie oft du von etwas hörst.
:::

## Eine Warnung beenden {#clearing-an-alert}

Eine Warnung verschwindet von selbst, sobald der Messwert um eine kleine Spanne wieder im Bereich liegt, zum Beispiel 0,05 bei pH oder 0,2 °C (0,36 °F) bei der Temperatur. So löst ein Messwert, der genau auf der Grenze sitzt, die Warnung nicht immer wieder aus und beendet sie wieder. Du musst nichts wegklicken. Du bekommst dann eine Benachrichtigung, zum Beispiel *„Hauptbecken: Alkalinität wieder normal“*. Kommt das Problem später zurück, bekommst du eine neue Warnung.

:::note Ein einzelner Ausreißer bleibt still
Ein Gerät, das ständig meldet, braucht zwei Messwerte hintereinander außerhalb des Bereichs, bevor eine neue Warnung auslöst, ein einzelner Ausschlag wird also ignoriert. Eine Sonde, die dauernd ausschlägt, löst trotzdem eine aus. Ist eine Quelle unzuverlässig, kalibriere sie neu oder stell das Widget auf eine andere Quelle. Mach den Schwellenwert nicht weiter.
:::

Manchmal ist der Messwert falsch und das Becken in Ordnung, etwa wenn eine Sonde kalibriert werden muss. Kümmere dich in dem Fall um die Quelle. Machst du einen Schwellenwert weiter, um eine schlechte Sonde ruhigzustellen, verpasst du auch das nächste echte Problem.

## Eine Warnung ausschalten {#turning-an-alert-off}

Schalte den Schalter in der Zeile der Regel im Tab **Regeln** aus. Cora behält die Regel und ihren Bereich, du kannst sie also wieder einschalten, ohne sie neu einzurichten.

Solange eine Regel aus ist, bewertet Cora diesen Messwert nicht. Sein Widget bleibt neutral grau und löst nie eine Warnung aus.

:::warning Schalte einen Wasserwert aus, ohne seinen Bereich zu löschen
Eine Regel zu löschen, hält Cora nicht immer davon ab, diesen Messwert zu bewerten. Standard-Referenzbereiche färben den Wert weiter ein und können weiter ins Briefing einfließen. Nimm den Schalter der Regel.
:::
