---
title: Kameras und Skimmer-Wächter
description: Füge eine Wyze-, Tapo-, Sonoff- oder andere RTSP-Kamera hinzu, sieh dein Becken live und lass dich warnen, bevor der Abschäumerbecher überläuft.
section: Cora Mobile
reviewed: 2026-11-29
order: 17
group: Equipment
---

Füg eine Kamera hinzu, um dein Becken in Cora zu sehen, auf dem Handy und auf Cora Max, und damit der Skimmer-Wächter den Abschäumerbecher im Auge behält. Fang bei **Geräte → Gerät hinzufügen → Kamera** an. Eine Kamera braucht ein Cora Max am Becken, deshalb zeigt die Zeile **Kamera** **Erfordert Cora Max**, bis das Becken eins hat. Auf einem Becken, dessen Hauptgerät kein Cora Max ist, übernimmt das Cora Max mit der niedrigsten Nummer, das auf dem Becken live ist, die Kamera-Arbeit (Kamerabilder, Skimmer-Wächter und Kameraprüfung), sodass sie weiter funktioniert.

## Eine Kamera hinzufügen {#adding-a-camera}

1. Geh zu **Geräte → Gerät hinzufügen → Kamera** und dann zu **Kamera hinzufügen**.
2. Wähl den Typ: Wyze, Tapo, Sonoff oder **Andere Kamera (RTSP)**.
3. Folge den Schritten, die Cora für diesen Typ zeigt. Sie sagen dir, was du zuerst in der eigenen App der Kamera einschalten musst.
4. Trag Name, Stream-Adresse, Benutzername, Passwort und Becken ein und tippe auf **Verbindung testen**. Antwortet die Kamera, tippe auf **Kamera hinzufügen**.

Dein Handy muss beim Hinzufügen im selben WLAN sein wie die Kamera. Die Adresse muss in deinem Heimnetz liegen, und Benutzername und Passwort gibst du in ihren eigenen Feldern ein, nicht in der Adresse.

Ein Becken kann bis zu 4 Kameras haben. Cora Max zeigt beim Hinzufügen *1 von 4 Kameras an diesem Becken* und an der Grenze *4 von 4 Kameras. Dieses Becken ist voll: Entferne eine Kamera, um eine neue hinzuzufügen.* Dein Handy zeigt dieselbe Zahl.

Kameras von Wyze, Tapo und Sonoff wurden getestet (Wyze Cam v4, Tapo C120 und Sonoff Cam S3W). Andere Kameras mit RTSP funktionieren vielleicht auch.

| Kamera | Das zuerst einschalten |
|---|---|
| Wyze | Öffne in der Wyze-App die Kamera, dann Einstellungen, Erweiterte Einstellungen, RTSP. Schalte RTSP ein, wähl einen Benutzernamen und ein Passwort und starte die Kamera dann neu. Die Kamera braucht Firmware 4.52.17 oder neuer. |
| Tapo | Öffne in der Tapo-App Einstellungen, Erweiterte Einstellungen, Kamerakonto und leg einen Benutzernamen und ein Passwort an. Das ist nicht dein TP-Link-Konto. Eine Tapo-Kamera kann von Tapo Care, Aufnahme auf SD-Karte und Streaming an andere Apps nur zwei gleichzeitig. |
| Sonoff | Schalte in eWeLink RTSP für die Kamera ein und leg ihr Konto fest. Cora füllt dir eine Vorgabe **Sonoff-Adresse** aus. |
| Andere Kamera (RTSP) | Schalte RTSP oder ONVIF in der App der Kamera ein, leg ein Kamera-Login fest und gib die Stream-Adresse aus ihrer Anleitung ein. Lass das Login leer, wenn deine Kamera keins hat. |

**Halte die Adresse der Kamera fest.** Dein Router kann einer Kamera eine neue Adresse geben, zum Beispiel nach einem Stromausfall. Dann erreicht Cora sie nicht mehr und zeigt **Video nicht verfügbar**, während die eigene App der Kamera weiter funktioniert. Der letzte Einrichtungsschritt jedes Typs sagt, wie du das verhinderst: bei einer Tapo-Kamera Einstellungen, Erweiterte Einstellungen, Netzwerkeinstellungen, Static IP (manche älteren und Akku-Modelle haben das nicht); bei einer Wyze-Kamera, die keine feste IP kennt, reservierst du die Adresse in deinem Router (oft DHCP-Reservierung genannt); bei anderen Kameras stellst du in ihrer App eine feste IP ein oder reservierst die Adresse im Router. Hat sich die Adresse schon geändert, öffnet die Warnung, dass die Kamera nichts mehr meldet, die Kamera, und **Adressen bearbeiten** nimmt die neue auf. Verpasst eine Kamera zwei Prüfungen hintereinander, sucht Cora Max sie in deinem Heimnetz und übernimmt ihre neue Adresse selbst, sofern sie sicher ist, dieselbe Kamera gefunden zu haben.

## Eine Kamera ändern {#changing-a-camera}

Öffne die Kamera und nutze ihr Menü: **Umbenennen**, **Adressen bearbeiten**, **Passwort ändern** oder **Gerät entfernen**. Beim Entfernen wird auch ihr gespeichertes Passwort gelöscht.

## Zuschauen {#watching-it}

![Eine Kameraseite](img/mobile-camera.webp "Die Kameraseite, oben das Bild, darunter die Karte Skimmer-Wächter.")

Eine Kamera kann eine Kachel auf deinem Dashboard sein, bis zu 3×2 groß. Siehe [Dein Dashboard bearbeiten](/help/mobile-dashboard-editing). Öffne sie für **Vollbild** und **Drehen**.

Zu Hause, mit deinem Handy im WLAN der Kamera, spielt Cora **Live-Video** direkt von der Kamera ab. Unterwegs, oder wenn du **Standbilder** wählst, nimmt dein Cora Max Standbilder von der Kamera auf, und Cora zeigt sie fast live, alle paar Sekunden aktualisiert. Schickt Cora Max keine Bilder, sagt das die Kachel.

## Skimmer-Wächter {#skimmer-watch}

:::note
Der Skimmer-Wächter weiß noch nicht, wo der Becher ist. Tippe auf **Becher markieren** und zieh den Rahmen darüber.
:::

Der Skimmer-Wächter beobachtet den Auffangbecher des Abschäumers über eine Kamera und warnt dich, bevor er überläuft. Er sitzt auf der Seite der Kamera, in der Karte **Skimmer-Wächter**.

![Den Becher markieren](img/mobile-camera-mark-cup.webp "Zieh den Rahmen über den Becher: untere Kante knapp über den Sockelring des Bechers, obere Kante knapp unter den Rand.")

1. Richte die Kamera auf den Becher und schalte **Becher überwachen** ein.
2. Tippe auf **Becher markieren**. Zieh den Rahmen über den Becher und pass ihn an den Ecken an: die untere Kante knapp über den Sockelring des Bechers, wo die Flüssigkeit im leeren Becher steht, die obere Kante knapp unter den Rand, dort, wo der Becher voll ist. Lass den Sockelring außerhalb des Rahmens: Cora Max könnte ihn sonst für den Flüssigkeitsstand halten. Später heißt die Taste **Becherrahmen anpassen**.
3. Leer den Becher und tippe auf **Becher ist jetzt leer**. Cora macht ein Bild des leeren Bechers zum Vergleich. Das dauert etwa 10 Sekunden. Bewegst du die Kamera oder den Rahmen, mach das noch einmal.
4. Zieh den Schieberegler **Warnung bei** auf den Füllstand, bei dem du gewarnt werden willst. Lass etwas Spielraum, denn Cora prüft alle 15 Minuten.

![Die Karte Skimmer-Wächter auf einer Kameraseite](img/mobile-skimmer-watch.webp "Becher ist jetzt leer, der letzte Messwert, die letzten 24 Stunden, Jetzt prüfen und die Kamera-Tipps.")

Cora Max prüft den Becher alle 15 Minuten. Die Karte zeigt den letzten Messwert und wie lange er her ist, und die Kamerakachel auf deinem Dashboard zeigt den Füllstand ebenfalls. **Jetzt prüfen** prüft den Becher sofort, das dauert etwa 10 Sekunden. **Letzte 24 Stunden** zeigt, wie sich der Becher über den Tag gefüllt hat.

Unter dem Diagramm zeigt die Karte, wie schnell sich der Becher gerade füllt, zum Beispiel **Füllt sich mit +5,2 %/h**. Darunter ist **Becher pro Tag** ein Balkendiagramm der letzten 30 Tage. Ein Becher pro Tag heißt, dass sich der Becher einmal von leer bis voll gefüllt hat. Volle Balken sind vollständige Tage. Graue Balken sind Tage mit Lücken in den Messungen oder mit einem Becher, der voll stehen blieb, die Menge ist dort also zu niedrig angesetzt. Der umrandete Balken ist der heutige Tag bisher. Das Diagramm bleibt leer, bis es einen Tag mit Messwerten gibt.

Jede Prüfung liefert einen Messwert, und Cora zeigt den mittleren Wert der letzten fünf Prüfungen. So verschiebt ein einzelnes seltsames Bild den Füllstand nicht. Eine echte Änderung zeigt sich nach etwa drei Prüfungen (30 bis 45 Minuten). **Jetzt prüfen** fügt sofort einen Messwert hinzu. Nachdem du den Becher markiert oder **Becher ist jetzt leer** getippt hast, beginnt die Zählung neu. Eine Leerung zählt nur, wenn der Becher mindestens zu 40 % voll war. Ein Becher, der nach einer Lesung „Becher fehlt“ wieder eingesetzt wurde, zählt nur dann als geleert, wenn er mindestens 10 Punkte unter dem Tageshöchstwert und unter 30 % liegt. Ein einzelnes Bild „kein Becher“ zwischen normalen Bildern startet die Zählung nicht neu, zwei hintereinander schon. Ein defektes Videobild zählt gar nicht als Bild.

Erreicht der Becher deinen Wert unter **Warnung bei**, bekommst du eine Benachrichtigung. Sie kommt nur, wenn der Becher wirklich auf diesem Stand ist, ein frisch geleerter Becher löst sie also nicht aus. Sie kommt unter **Gerätefehler**, lass diese Kategorie unter [Benachrichtigungen](/help/mobile-notifications) also eingeschaltet. Sobald du den Becher geleert hast, kann die Warnung wieder auslösen.

### Weitere Warnungen des Skimmer-Wächters {#skimmer-watch-output}

Der Skimmer-Wächter meldet sich auch, wenn sich der Abschäumer selbst verändert. Dafür gilt derselbe Schalter **Gerätefehler** wie für die Becherwarnung.

| Benachrichtigung | Kommt, wenn |
|---|---|
| **Abschäumer fördert nichts mehr** | Der Becher ist 12 Stunden lang nicht gestiegen, obwohl er nicht voll ist (24 Stunden, wenn der Becher leer gelesen wird, weil die Kamera die erste dünne Schicht nicht sieht). Braucht 3 Tage Verlauf |
| **Abschäumatmenge gesunken** | Zwei volle Tage hintereinander unter der Hälfte der üblichen Becher pro Tag. Braucht 7 Tage Verlauf |
| **Abschäumatmenge stark gestiegen** | Ein Tag mit mehr als dem 2,5-Fachen der üblichen Becher pro Tag. Braucht 7 Tage Verlauf |

Der Titel beginnt mit dem Namen des Beckens, und die Nachricht sagt, was du prüfen solltest, zum Beispiel Abschäumerpumpe, Wasserstand und Luftzufuhr. Um etwas auszuschalten, wenn der Becher voll ist, nimm den Auslöser **Abschäumerbecher voll** in den [Automationen](/help/mobile-automation).

### Cora den Füllstand beibringen {#skimmer-watch-teach}

Stimmt der Füllstand nicht, den Cora zeigt, zeig ihr, wo die Flüssigkeit wirklich steht. Cora Max behält, was du beibringst, und nutzt es bei den nächsten Prüfungen dieses Bechers.

- **Füllstand festlegen** öffnet das neueste vermessene Bild des Bechers mit einer Prozentskala (100 % am oberen Rand des Rahmens, 0 % am unteren Rand). Zieh die Linie auf die Oberfläche der Flüssigkeit im Becher: nicht auf den Schaum darüber und nicht auf Ablagerungen an der Wand. **Linie 1 % höher** und **Linie 1 % tiefer** verschieben sie in kleinen Schritten. Tippe auf **Speichern**. Danach prüft Cora Max den Becher gleich noch einmal (*Gespeichert. Cora Max prüft den Becher jetzt noch einmal.*). Gibt es noch kein vermessenes Bild, steht dort *Es gibt noch kein vermessenes Bild des Bechers. Warte auf die nächste Prüfung des Bechers und versuch es dann noch einmal.* Ein so gesetzter Füllstand ist eine Korrektur: Er setzt den Höchstwert auf deinen Stand und zählt keinen Anstieg, kein Leeren und keine Zeit.
- **Stimmt N %?** Die Karte fragt das zum gerade gemessenen Wert, mit **Ja** und **Anpassen**, bis du ihr 3 Füllstände beigebracht hast, und danach immer, wenn Cora Max nicht sicher ist. **Ja** bringt diesen Füllstand bei (*Danke, Cora Max lernt daraus.*), und **Anpassen** öffnet **Füllstand festlegen**.
- **N Füllstände beigebracht** unter den Tasten zählt die Füllstände, die du beigebracht hast.
- **Nicht sicher (N %)** heißt: Cora Max sieht einen zweiten Füllstand, der fast so wahrscheinlich ist wie der erste, und zeigt deshalb vielleicht weiter den früheren Füllstand (N %), statt zu wechseln. Bring ihr mit **Füllstand festlegen** den richtigen bei.

Beibringen ist freiwillig: Der Skimmer-Wächter funktioniert auch ohne.

### Wenn der Messwert falsch aussieht {#skimmer-watch-problems}

| Die Karte sagt | Was du tust |
|---|---|
| **Licht hinter dem Becher zu hell** | Schalte das Licht hinter dem Becher aus oder stell es um. Siehe die Kamera-Tipps unten |
| **Nicht sicher (geringe Sicherheit)** | Das Bild war schwer zu lesen. Prüf die Kamera-Tipps und tippe dann auf **Jetzt prüfen** |
| **Nicht sicher (N %)** | Cora Max sieht einen zweiten, fast ebenso wahrscheinlichen Füllstand. Tippe auf **Füllstand festlegen** und zieh die Linie auf die Oberfläche der Flüssigkeit. Siehe [Cora den Füllstand beibringen](#skimmer-watch-teach) |
| **Markiere zuerst den Becher** | Tippe auf **Becher markieren** und zeichne den Rahmen |
| **Nicht kalibriert: Becher leeren und auf Becher ist jetzt leer tippen** | Leer den Becher und tippe dann auf **Becher ist jetzt leer** |
| **Rahmen verschoben: erneut kalibrieren** | Du hast den Rahmen verschoben. Leer den Becher und tippe noch einmal auf **Becher ist jetzt leer** |
| **Cora Max konnte kein Bild der Kamera abrufen.** | Prüf, ob die Kamera an ist und ob das Cora Max des Beckens online ist |
| **Die letzte Prüfung ist fehlgeschlagen.** | Tippe auf **Jetzt prüfen**. Schlägt es weiter fehl, siehe [Problembehebung](/help/troubleshooting) |
| **Noch keine Messung. Cora Max prüft alle 15 Minuten.** | Warte auf die erste Prüfung oder tippe auf **Jetzt prüfen** |

### Kamera-Tipps {#camera-tips}

**Kamera-Tipps** auf der Karte gibt dir denselben Rat wie hier.

- Stell die Nachtsicht der Kamera auf An (immer Infrarot), nicht auf Auto, damit jedes Bild bei Tag und Nacht gleich aussieht.
- Stell das Spotlight der Kamera auf Manuell und lass es aus. Blasen und Wasser im Technikbecken zählen als Bewegung und schalten es ständig ein.
- Lass kein starkes Licht von hinter dem Becher direkt auf die Kamera scheinen.

### Auf Cora Max {#skimmer-watch-on-cora-max}

![Kamerakacheln auf Cora Max, eine zeigt den Füllstand des Abschäumerbechers](img/max-skimmer-watch.webp "Auf Cora Max zeigt die Kamerakachel den Füllstand des Bechers und wie alt er ist.")

Auf Cora Max zeigen die Kamerakachel und die Vollbild-Kamera **Becher** mit dem Füllstand und wie alt der Messwert ist. Der Chip wird bernsteinfarben, wenn der Becher bis auf 10 Punkte an deine Warnschwelle herankommt, und rot, wenn er ihn erreicht. In der Vollbild-Kamera öffnet die Taste **Warnung bei** das Fenster **Warnung für den Abschäumerbecher**, wo du die Schwelle ebenfalls ändern kannst. Während eine Prüfung läuft, kann das Live-Bild ein paar Sekunden anhalten. Mehr dazu unter [Ausrüstung mit Cora Max steuern](/help/max-device-control).

Der Chip zeigt auch, wie lange es voraussichtlich dauert, bis der Becher voll ist, zum Beispiel *Becher 36 % · vor 5 Min. · Voll in ~6 Std.* Das ist die gerundete Zahl der Stunden, bis der Becher 100 % erreichen sollte, und nie weniger als 1 Std. Sie wird bei jeder Messung aus den letzten 2 Stunden Füllung neu berechnet und ausgeblendet, solange sich der Becher nicht füllt, kurz vor dem Rand (ab 95 %) oder wenn der Messwert alt ist. Auf der kleinen Kamerakachel steht sie als dritte Zeile, **Voll in ~6 Std.** Cora Mobile zeigt denselben Chip auf dem Kamerabild und auf der Dashboard-Kachel und ergänzt die Stunden nur dort, wo die ganze Zeile passt.

## Was mit den Bildern passiert {#pictures}

Zu Hause wird das Video direkt von der Kamera abgespielt und nicht aufgezeichnet. Unterwegs wird pro Kamera nur ein Standbild behalten, und jedes neue ersetzt das letzte. Der Skimmer-Wächter behält das neueste Bild des markierten Bechers, die Füllstände der letzten 24 Stunden (nur Zahlen) und ein kleines Bild des leeren Bechers. Sie werden gelöscht, wenn du die Kamera entfernst oder dein Konto löschst. Alle Details stehen in der [Datenschutzerklärung](/privacy-policy.html).
