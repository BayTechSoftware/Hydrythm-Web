---
title: Deine Ausrüstung verbinden
description: So verbindest du ein Neptune Apex-, Red Sea ReefBeat-, Jecod- oder AquaWiz-Gerät mit Cora.
section: Cora Mobile
reviewed: 2026-12-22
order: 12
group: Equipment
---

Diese Seite zeigt, wie du jede Marke mit Cora verbindest und was jede Verbindung braucht. Alle fangen gleich an: **Geräte → Gerät hinzufügen**, dann wählst du **Cora-Produkte** oder **Andere Marken** und danach die Marke.

![Die Markenliste unter Gerät hinzufügen](img/mobile-add-device-brands.webp "Die Markenliste.")


| Marke | Öffnet | Ohne Cora Max |
|---|---|---|
| Cora | Einen Scan nach einem neuen Cora Max, über WLAN oder Bluetooth | |
| Neptune Apex | Einen Netzwerkscan oder seine IP-Adresse, dann die Becken, die er versorgt | Nur lokal |
| Red Sea | Einen Scan in deinem Netzwerk, dann das Becken, zu dem jedes Gerät gehört | Nur lokal |
| Jecod / Jebao | Einen Scan in deinem Netzwerk oder Bluetooth | Nur lokal |
| AquaWiz | Deine AquaWiz-Anmeldung | Funktioniert |
| EcoTech | Einen Bluetooth-Scan nach Radion-Leuchten und Versa-Dosierpumpen. Siehe [EcoTech-Leuchten und -Dosierpumpen](/help/mobile-ecotech) | **Erfordert Cora Max** |
| GNC | Einen Bluetooth-Scan nach der Leuchte, dann die Wahl eines GNC-Kontos (optional). Siehe [GNC-Leuchten](/help/mobile-gnc) | **Erfordert Cora Max** |
| ATI | Ein Bluetooth-Scan nach der Leuchte, bei geschlossener App Reef Pilot. Siehe [ATI-Straton-X-Leuchten](/help/mobile-straton) | **Erfordert Cora Max** |
| Inkbird | Einen Bluetooth-Scan nach deinem Raumluftmonitor | **Erfordert Cora Max** |
| Hydor | Deine Hydor-Anmeldung oder die Adresse der Pumpe, dann ein Scan durch das Cora Max in seinem WLAN. Siehe [Hydor Koralia Wi-Fi Pumpen](/help/mobile-hydor) | **Erfordert Cora Max** |
| Kamera | Wyze, Tapo, Sonoff oder eine andere RTSP-Kamera. Siehe [Kameras und Skimmer-Wächter](/help/mobile-cameras) | **Erfordert Cora Max** |

## Ohne Cora Max: nur lokal {#local-only}

Neptune Apex-, Red Sea- und Jecod-Ausrüstung ist in deinem Heimnetz (oder über Bluetooth erreichbar). Hast du kein Cora Max (oder keins an dem Becken, zu dem du hinzufügst), sagt der Bildschirm zum Hinzufügen bei diesen Marken *Diese Integration funktioniert ohne Cora Max nur lokal in der Mobile-App.* Das heißt:

- Dein Handy liest und steuert die Ausrüstung, solange Cora Mobile im selben Netzwerk geöffnet ist oder in Bluetooth-Reichweite.
- Unterwegs siehst du die letzten Messwerte, die dein Handy gespeichert hat, und kannst sie nicht steuern.

Ein Cora Max am Becken fragt diese Ausrüstung rund um die Uhr ab und leitet deine Befehle weiter, wenn du unterwegs bist. AquaWiz wird über den eigenen Dienst des Herstellers erreicht und funktioniert also überall ohne Cora Max. Zeilen mit **Erfordert Cora Max** sind ausgegraut, bis das Becken eins hat. Mehr dazu unter [Mehr als ein Cora-Gerät](/help/mobile-multi-device).

## Neptune Apex {#neptune-apex}

Cora liest deinen Apex über dein lokales Netzwerk, mit Sonden, Steckdosen und allen Erweiterungsmodulen, die du eingebaut hast.

1. Geh zu **Geräte → Gerät hinzufügen → Neptune Apex**.
2. Tippe auf **Netzwerk nach APEX durchsuchen** und wähl deinen Apex, oder gib seine Adresse unter **Oder gib die IP manuell ein:** ein.
3. Füll **Apex-Anmeldung (nur wenn du eine am Apex eingerichtet hast):** aus. Lass das Passwort leer, wenn du keins festgelegt hast.
4. Tippe auf **Wasserwerte von APEX laden** und hak unter **Zu verfolgende Wasserwerte** die an, die du willst.
5. Stell die **Abfragehäufigkeit** ein. Lass sie nicht auf aus: Ohne Abfrage liest niemand den Apex, und seine Messwerte veralten.
6. Tippe auf **Weiter**. Cora testet zuerst die Anmeldung. Antwortet der Apex und lehnt sie ab, steht in einer Meldung **Der Apex hat diese Anmeldung abgelehnt**: Tippe auf **Abbrechen**, um Benutzernamen oder Passwort zu korrigieren, oder auf **Trotzdem speichern**, um weiterzumachen. Erreicht Cora den Apex nicht (etwa weil du nicht zu Hause bist), überspringt sie den Test. Hak dann unter **Welche Becken versorgt dieser Apex?** jedes Becken an und tippe auf **Speichern**. Ein Apex kann mehr als ein Becken versorgen.

Findet der Scan nichts, prüf, ob dein Handy im selben WLAN ist wie der Apex, oder gib die IP-Adresse selbst ein.

Nutzt die Weboberfläche deines Apex einen anderen Port als 80 (**Network Setup** am Apex, **HTTP Port**), probiert der Scan auch die Ports 81, 8080, 8000, 8081 und 88, und Cora speichert den Port mit der Adresse. Gibst du sie selbst ein, setz den Port mit einem Doppelpunkt dahinter, zum Beispiel `192.168.1.50:81`.

Sobald er verbunden ist, wird jede Sonde, die dein Apex meldet, zu einer Quelle, die du auf ein Dashboard legen kannst. Steckdosen erscheinen als Steuerungen, und jedes eingebaute Erweiterungsmodul bekommt seine eigene Gerätekachel. Deine eigene Apex-Programmierung läuft genau so weiter, wie du sie eingerichtet hast. Was du steuern kannst, steht unter [Deine Ausrüstung steuern](/help/mobile-device-control#neptune-apex).

## Red Sea ReefBeat {#red-sea-reefbeat}

Cora spricht mit ReefBeat-Ausrüstung in deinem lokalen Netzwerk. Unterstützt werden **ReefDose**, **ReefATO+**, **ReefMat** und **ReefRun**.

1. Richte das Gerät zuerst in der ReefBeat-App von Red Sea ein und prüf, ob es im selben Netzwerk ist wie dein Handy.
2. Geh zu **Geräte → Gerät hinzufügen → Red Sea**. Cora durchsucht dein Netzwerk.
3. Wähl, zu welchem Becken jedes Gerät gehört.

Ein Red Sea-Gerät versorgt ein Becken. Wählst du ein anderes, wandert es dorthin.

Jedes Gerät bekommt seine eigene Geräteseite, und seine Messwerte werden zu Quellen. ReefDose meldet seine Köpfe und Behälter, ReefATO+ seinen Nachfüllbehälter und seine Befüllungen, ReefMat die Tage, die es noch hat, und ReefRun den Zustand seiner Pumpe. Was jede Seite dich tun lässt, steht unter [Deine Ausrüstung steuern](/help/mobile-device-control#red-sea).


## Meross-Steckdosenleisten {#meross}

Cora kann die Steckdosen einer Meross-Steckdosenleiste über deinen Cora Max schalten. Richte die Leiste zuerst in der Meross-App ein, gehe dann zu **Geräte → Gerät hinzufügen → Andere Marken → Meross** und melde dich mit deinem Meross-Konto an. Siehe [Meross-Steckdosenleisten](/help/mobile-meross). Cora ist nicht mit Meross verbunden.


## Jecod / Jebao {#jecod}

Cora verbindet sich mit Jecod-Pumpen und kann sie lesen und steuern. Füg eine über **Geräte → Gerät hinzufügen → Jecod** hinzu. Eine Jecod-Pumpe erreicht Cora auf einem von zwei Wegen, und das entscheidet, was du mit ihr tun kannst.

![Der Bildschirm zum Hinzufügen einer Pumpe in Cora Mobile, noch ohne gefundene Pumpen](img/mobile-connections.webp "Noch keine gesehen: Der Scan erklärt, was er braucht und warum eine Pumpe einen Durchgang verpassen kann.")

**Über dein Netzwerk.** Der Scan findet Pumpen, die sich selbst melden, du musst also keine Adresse eingeben. Eine Netzwerkpumpe kannst du lesen und steuern, solange sie Strom hat und erreichbar ist. Das heißt, dein Handy ist im selben Netzwerk, oder ein Cora Max in diesem Netzwerk leitet deine Befehle weiter. Bist du unterwegs und gibt es vor Ort kein Cora Max, kannst du eine Netzwerkpumpe sehen, aber nicht steuern.

:::note Eine Pumpe verpasst oft den ersten Scan
Pumpen antworten auf einen Scan und verpassen den nächsten. Steht deine nicht in der Liste, scanne noch einmal, bevor du entscheidest, dass sie nicht erreichbar ist.
:::

Findet eine Suche nichts, zeigt das Ergebnis die Adressen, die über WLAN geprüft wurden. Zeigt die Jebao-App eine andere Adresse für deine Pumpe, ist dein Handy in einem anderen Netzwerk. Ein Gast- oder IoT-Netzwerk oder ein reines 5-GHz-Band sieht diese Pumpen nicht. Auf dem iPhone braucht Cora außerdem Zugriff auf das lokale Netzwerk, um Pumpen in deinem WLAN zu sehen. Ohne ihn bleibt die Liste leer, ohne Fehlermeldung, deshalb erklärt das Ergebnis das und bietet **Einstellungen öffnen** an, um ihn wieder einzuschalten. Du kommst auch jederzeit über **Einstellungen → Gerätezugriff** dorthin, beschrieben unter [Cora Mobile-Einstellungen](/help/mobile-settings).

**Über Bluetooth.** Manche Pumpen lassen sich nur von einem Handy erreichen, das in ihrer Nähe steht. Die Seite der Pumpe sagt das und zeigt die letzten Einstellungen, die sie gelesen hat, und wie alt sie sind. Cora braucht dafür die Bluetooth-Berechtigung. Erteil sie, bevor du eine Bluetooth-Pumpe hinzufügst, sonst findet Cora die Pumpe gar nicht.

:::warning Du musst in der Nähe einer Bluetooth-Pumpe sein
Ihre Seite zeigt die letzten Einstellungen, die Cora gelesen hat, und wie lange das her ist. Etwas zu ändern, auch eine Futterpause zu starten, braucht die Pumpe in Reichweite. Stell dich in ihre Nähe und öffne die Seite noch einmal.
:::

Über beide Verbindungen bekommst du Live-Zustand, Modus und Intensität, eine Futterpause und ein Zeitplan. Eine Futterpause, die du auf dem Handy startest, braucht bei manchen Pumpen die geöffnete Seite der Pumpe. Die Details stehen unter [Deine Ausrüstung steuern](/help/mobile-device-control#jecod), und [Ausrüstung planen](/help/mobile-schedules) behandelt den Zeitplan.

## AquaWiz KH Controller {#aquawiz-kh-controller}

Cora liest die Alkalinität eines AquaWiz KH Controllers über die Cloud von AquaWiz, das funktioniert also auch unterwegs und braucht kein Cora Max. Ein Cora Max bringt stündliche Messwerte dazu: siehe [Wie Cora deinen AquaWiz liest](#how-cora-reads-aquawiz).

1. Geh zu **Geräte → Gerät hinzufügen → AquaWiz**.
2. Melde dich mit dem AquaWiz-Konto an, das du auch in der AquaWiz-App nutzt, und tippe auf **Verbinden**.
3. Wähl das Becken, prüf **Auch pH-Wert lesen** (es ist bei einem Gerät, das den pH-Wert meldet, zuerst eingeschaltet), und tippe auf **Mit Cora verknüpfen**.

Du meldest dich nur einmal an, damit Cora deine Controller findet. Danach behält Cora nur deinen AquaWiz-Benutzernamen: kein Passwort und kein Anmelde-Token. Es gibt nichts zu erneuern, deshalb bittet dich Cora nie, dich erneut anzumelden, und es gibt keinen Schalter **Automatisch verbunden bleiben**. Meldet AquaWiz später, dass der Benutzername den Controller nicht mehr besitzt, wird seine Karte orange und sagt dir, dass du ihn erneut verknüpfen sollst: Öffne **AquaWiz hinzufügen** und melde dich noch einmal an.

Du bekommst die Alkalinität als Quelle, und auch den pH-Wert, wenn dein Gerät ihn meldet und **Auch pH-Wert lesen** an ist. Dein erster Messwert kommt, sobald du verknüpfst, zusammen mit den letzten 6 Stunden Verlauf. Danach schickt der Cora-Dienst von AquaWiz alle 12 Stunden einen Messwert, das ist das Limit von AquaWiz. Ein Messwert von dort kann also bis zu etwa einen halben Tag alt sein. Ein Cora Max am Becken kann den Controller auch selbst jede Stunde auslesen, wenn er ihn erreicht. Öffne die Seite des Geräts, um zu sehen, wann jeder Messwert gemessen wurde und woher er kam, und tippe auf **Jetzt auslesen** für einen frischen (höchstens alle 15 Minuten). Was die AquaWiz-Karte zeigt und welche Warnungen es gibt, steht unter [Deine Ausrüstung steuern](/help/mobile-device-control#aquawiz).

Um den Controller einem anderen Becken zuzuordnen, öffne seine Seite unter **Geräte** tippe im Drei-Punkte-Menü auf **Einstellungen** und dann unter **Becken** auf **Ändern**. Du musst dich dafür nicht erneut bei AquaWiz anmelden.

:::note Cora behält nur deinen Benutzernamen
Cora braucht dein Passwort nur einmal beim Verknüpfen und speichert es nicht. Ein geändertes AquaWiz-Passwort trennt Cora nicht. Das Trennen der Verknüpfung beendet das Lesen des Controllers, und Cora vergisst deinen Benutzernamen; du wirst dadurch nicht in der AquaWiz-App abgemeldet. Deine bisherigen Messwerte bleiben erhalten.
:::

### Wie Cora deinen AquaWiz liest {#how-cora-reads-aquawiz}

Cora erreicht einen AquaWiz auf bis zu drei Wegen, und sie arbeiten zusammen.

| Weg | Was Cora bekommt | Wie oft |
| --- | --- | --- |
| Deine AquaWiz-Anmeldung | Wird nur einmal beim Verknüpfen genutzt, um deine Controller zu finden. Danach behält Cora nur deinen Benutzernamen. | Einmal |
| Der Cora-Dienst von AquaWiz | Der neueste KH- und pH-Messwert, die letzten 6 Stunden Verlauf und die Einstellungen des Controllers (Ziel-KH, Dosierstärke, Zusatz-Rest, Status von Pumpe und pH-Sonde, Firmware). | Beim Verknüpfen, danach alle 12 Stunden (AquaWiz-Limit) und wenn du die Geräteseite öffnest oder auf **Jetzt auslesen** tippst (höchstens alle 15 Minuten) |
| Ein Cora Max am Becken | Liest den Controller direkt über dessen eigenes WLAN und bringt Warnungen zum Wasserbox-Füllstand. | Jede Stunde |

Ohne Cora Max kommen die Messwerte alle 12 Stunden, das ist das Limit von AquaWiz, ein Messwert kann also bis zu etwa einen halben Tag alt sein. **Stündliche Messwerte gewünscht? Stell ein Cora Max an dein Becken.** [Cora Max ansehen](https://coraiq.tech/de/#max) und [einrichten](/help/max-setup). Es braucht den Controller in WLAN-Reichweite des Cora Max und eine Controller-Firmware mit lokalem Zugriff. Die Einzelheiten stehen unter [Stündliches Auslesen durch Cora Max](/help/max-device-control#aquawiz-hourly).

Die Gerätekarte zeigt, woher jeder Messwert kam: **Stündlich von deinem Cora Max** oder **Aus der AquaWiz-Cloud, alle 12 Stunden**.

Cora behält den vollständigen stündlichen Verlauf deines Controllers. Beim Verknüpfen füllt Cora bis zu 30 Tage rückwirkend auf, deine Diagramme beginnen also nicht leer.


## Inkbird-Raumluftmonitor {#inkbird-room-air-monitor}

Cora liest einen Inkbird-Raumluftmonitor IAM-T1 oder IAM-T2. Ein Cora Max am Becken liest ihn über Bluetooth, und Cora schreibt nie etwas auf den Monitor. Die Zeile zeigt **Erfordert Cora Max**, bis das Becken eins hat.

1. Geh zu **Geräte → Gerät hinzufügen → Inkbird**. Cora sucht nach Monitoren in der Nähe. Bluetooth muss eingeschaltet sein, mit Berechtigung für Cora.
2. Wähl deinen und tippe auf **Mit Becken verknüpfen**. Erscheint keiner, geh näher heran und tippe auf **Erneut suchen**.

Die Seite des Monitors zeigt seinen letzten Messwert. **Messintervall** legt fest, wie oft ein Cora Max ihn liest. Bis ein Cora Max ihn gelesen hat, steht auf der Seite **Warte auf Cora Max**. Wird er still, zeigt sie **Meldet sich nicht**, und Cora warnt dich. Raumwerte fließen auch in [Reef Buddy](/help/mobile-reef-buddy) ein. Um aufzuhören, tippe im Drei-Punkte-Menü auf **Gerät entfernen**. Cora Max liest ihn dann nicht mehr, und der Verlauf bleibt.

## Von Hand eintragen {#logging-by-hand}

Manche Wasserwerte kommen von einem Testkit, nicht von Ausrüstung. Um ein Ergebnis einzutragen, tippe auf dem Dashboard unter dem Beckennamen auf **Test eintragen**.

Von Hand eingetragene Messwerte zählen genauso viel wie alle anderen. Sie erscheinen auf Widgets mit ihrer eigenen Quelle und ihrem eigenen Alter und fließen in Reef Buddy ein. Cora prüft auch deine Sonden gegen sie, wenn es dir sagt, dass sich zwei Quellen widersprechen.

## Wenn eine Verbindung nicht mehr funktioniert {#if-a-connection-stops-working}

Die Gerätezeile sagt dir, welche Art von Problem es ist. Schlag es in der Tabelle unter [Geräte hinzufügen, bearbeiten und entfernen](/help/mobile-devices#health) nach. Für alles, was dort nicht steht, siehe [Problembehebung](/help/troubleshooting).
