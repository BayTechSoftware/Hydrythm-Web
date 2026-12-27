---
title: Geräte hinzufügen, bearbeiten und entfernen
description: Jedes Gerät nach seiner Aufgabe sehen, nach Becken, Marke oder Problemen filtern, den Zustand prüfen, Ausrüstung hinzufügen, zuweisen, umbenennen und entfernen.
section: Cora Mobile
reviewed: 2026-11-29
order: 11
group: Equipment
twin: max-devices
---

Im Tab **Geräte** fügst du jedes Stück Ausrüstung hinzu, weist es zu, benennst es um, prüfst es und entfernst es. Er ist nach der Aufgabe eines Geräts in Bereiche gegliedert, und jeder Bereich ist zunächst zugeklappt.

![Der Tab Geräte](img/mobile-devices.webp "Die Gesundheitszeile, die Filter Becken, Marke und Anzeigen, dann eine zugeklappte Karte für jede Geräteart.")

## Die Geräteseite {#the-devices-page}

### Die Gesundheitszeile {#devices-health-line}

Unter dem Titel fasst eine Zeile deine Ausrüstung zusammen: **18 Geräte · Alles in Ordnung** in Grün oder **18 Geräte · 2 brauchen Aufmerksamkeit** in Orange. Sie wird rot, wenn Wasser oder eine Störung im Spiel ist. Tippe auf den Teil mit der Aufmerksamkeit, dann springt **Anzeigen** auf **Braucht Aufmerksamkeit**. Die Zeile zählt nur Geräte, und Geräte, die schon länger inaktiv sind, zählen nicht mit. Sie bleibt ausgeblendet, solange die Liste lädt und wenn du keine Geräte hast.

### Filter {#devices-filters}

Drei Auswahlfelder sitzen unter der Gesundheitszeile. Bei großer Schrift rutschen sie in eine zweite Zeile.

- **Becken**: **Alle** oder ein Becken. Es erscheint nur, wenn du mehr als ein Becken hast.
- **Marke**: **Alle Marken** oder eine Marke. Alles, was Cora baut, zählt als eine Marke, **Cora**, und steht im Menü zuerst, danach die übrigen Marken von A bis Z. Es erscheint nur, wenn du mehr als eine Marke hast.
- **Anzeigen**: **Alle** oder **Braucht Aufmerksamkeit**.

Das Handy merkt sich deine Auswahl, solange Cora Mobile offen ist.

### Bereiche {#devices-sections}

Ein Bereich erscheint nur, wenn du ein Gerät dieser Art hast. Die Reihenfolge ist immer diese:

| Bereich | Was dazugehört |
|---|---|
| **Hubs & Controller** | Cora Max und Neptune Apex |
| **Strom & Steckdosen** | Schaltbare Steckdosen |
| **Sensoren** | Sonden und Sensoren, die einen Messwert melden, etwa Temperatur, pH, Salinität oder TDS, dazu Inkbird-Raumluftmonitore |
| **Pumpen & Strömung** | Wellenpumpen und Rücklaufpumpen, etwa Jecod und ReefRun, dazu Hydor-Pumpen |

| **Beleuchtung** | Jede Leuchte, die Cora steuert |

| **Dosierung** | ReefDose, DŌS und Jecod-Futterautomaten, dazu Versa-Dosierer |
| **Nachfüllung (ATO)** | ReefATO+ |
| **Tester** | AquaWiz und Trident |

| **Kameras** | Deine Kameras |


Jeder Bereich ist eine Karte mit Symbol, Name, Anzahl, einem Statushinweis rechts und einem Pfeil. Tippe auf die Karte, um sie zu öffnen. Eine zugeklappte Karte zeigt eine Vorschauzeile mit Gerätenamen, die ersten drei und dann **+5** für den Rest, zum Beispiel *Rücklaufpumpe, Abschäumer, Heizer +5*.

Ein Bereich mit erkanntem Wasser oder einer Störung öffnet sich von selbst und bleibt offen, bis du ihn schließt. Bei **Braucht Aufmerksamkeit** sind alle Bereiche mit einem Problem offen.

Der Statushinweis sagt grün **Alles OK**, wenn mindestens ein Gerät nachweislich funktioniert. Sonst listet er die Probleme auf, das schwerste zuerst, bis zu zwei und dann **+2**: **Wasser erkannt** oder **2 Lecks**, **1 Störung**, **3 offline**, **1 Akku schwach**. Daneben steht gedämpft **1 inaktiv**.

Innerhalb eines Bereichs kommt zuerst ein Gerät mit Wasser oder einer Störung, dann Geräte, die Aufmerksamkeit brauchen, dann der Rest von A bis Z. Ein Gerät, das länger als eine Woche offline ist, steht ganz hinten und ist abgedunkelt.

### Eine Gerätezeile {#device-rows}

Eine Zeile zeigt das Symbol des Geräts mit einem kleinen Statuspunkt in der Ecke, den Namen (bis zu zwei Zeilen), eine Zeile in einfachen Worten, bei Bedarf ein Becken-Abzeichen und einen Pfeil. Tippe darauf, um die Seite des Geräts zu öffnen.

Die Zeile sagt, was das Gerät misst oder tut, zum Beispiel *Temperatur 25,1 °C*, *Trocken*, *Wasser erkannt*, *Akku 15 %* oder *Online*. Messwerte stehen in einfachen Worten: **Lufttemp.**, **Temperatur**, **Luftfeuchte**, **CO₂**, **TDS**, **pH**, **ORP**, **Salinität**, **Lecksensor**. Zeilen zeigen keine Modellcodes und keine Seriennummern. Ein Gerät, das still geworden ist, sagt **Zuletzt gesehen vor 3 Std.**, nach einer Woche **Offline seit 21. Jul.**.


Der Bereich **Hubs & Controller** listet das Cora Max des Beckens immer als **Dieses Cora Max** auf. Eine Neptune-Apex-Zeile erscheint nur, wenn du wirklich einen hast.

### Zu welchem Becken ein Gerät gehört {#devices-tank-badge}

Bei **Alle** Becken wird jedes physische Gerät nur einmal aufgeführt, auch wenn es mehrere Becken versorgt. Sein Abzeichen nennt sie: **RS**, dann **RS · WB100**, dann **RS +2** ab drei. Zwei gleiche Geräte werden im ganzen Haushalt durchnummeriert, etwa Cora Max 1 und Cora Max 2.

Ein Gerät ohne Becken zeigt **Kein Becken**. Es bleibt bei jedem Beckenfilter in der Liste, damit du es findest und zuweisen kannst.

### Inaktive Geräte {#devices-inactive}

Ein Gerät, das länger als 7 Tage offline ist, gilt als inaktiv. Es ist abgedunkelt, steht in seinem Bereich ganz hinten, sagt **Offline seit 21. Jul.** und zählt nicht als Gerät, das Aufmerksamkeit braucht. Der Bereich zeigt stattdessen gedämpft **1 inaktiv**. Ein Lecksensor, der Wasser oder eine Störung gemeldet hat, zählt weiter.

### Was Aufmerksamkeit braucht {#devices-needs-attention}

Ein Gerät braucht Aufmerksamkeit, wenn es ein Leck oder eine Störung meldet, wenn es offline ist oder wenn sein Akku schwach ist. Ein Gerät, das Cora nicht prüfen kann, gilt nie als in Ordnung und nie als Problem.

### Bluetooth-Geräte {#devices-bluetooth}

Ein Cora Max liest EcoTech-, GNC-, ATI-Straton- und Inkbird-Geräte nach einem Zeitplan per Bluetooth, deshalb werden sie nicht wie ein Gerät beurteilt, das ständig verbunden ist. Nach zwei verpassten Abfragen plus 5 Minuten (etwa 65 Minuten bei der üblichen Abfrage alle 30 Minuten) wird die Zeile orange und sagt **Seit 1 Std. nicht gehört**. Sie zählt noch nicht als Gerät, das Aufmerksamkeit braucht. Nach 6 Stunden ist es offline: rot, gezählt, und die Zeile sagt **Offline seit 14:20** (heute) oder **Offline seit 21. Jul.**. Ein Versa-Dosierer ist strenger. Er ist nach einer verpassten Abfrage plus 5 Minuten (etwa 35 Minuten) spät dran und nach 2 Stunden offline. Ist jedes Cora Max, das das Gerät liest, selbst offline, ist die Zeile grau, sagt **Unbekannt, Cora Max ist offline** und wird nicht gezählt. Was los ist, steht in der Zeile dieses Cora Max.

### Ein Gerät von unterwegs steuern {#remote-control}

Auf der Seite eines Geräts steht, ob du es von unterwegs über das Cora Max des Beckens steuern kannst: **Fernsteuerung: bereit** oder **Fernsteuerung: nicht verfügbar** mit einem Grund. Die Gründe sind *kein Cora-Gerät an diesem Becken führt es gerade aus* und *das Cora-Gerät, das es ausführt, hat sich länger nicht gemeldet*. Mehr dazu unter [Mehr als ein Cora-Gerät](/help/mobile-multi-device).


## Ausrüstung hinzufügen {#adding-equipment}

1. Tippe im Tab **Geräte** oben auf **+** (**Gerät hinzufügen**). Ist noch nichts aufgelistet, hat die Seite auch eine Taste **Gerät hinzufügen**.
2. Wähl **Cora-Produkte** für Cora-eigene Geräte oder **Andere Marken** für den Rest: **Neptune Apex**, **Red Sea**, **Jecod** oder **AquaWiz**. Unter **Andere Marken** stehen auch **Mobius (EcoTech)**, **GNC**, **ATI**, **Inkbird**, **Hydor**, **Meross** und **Kamera**.
3. Folge den Schritten der Marke. Je nach Marke ist das ein Netzwerkscan, eine IP-Adresse, eine Anmeldung oder ein Geräteschlüssel. [Deine Ausrüstung verbinden](/help/mobile-connections) hat die Schritte für jede Marke.
4. Wähl das Becken, zu dem es gehört.

![Die Markenliste unter Gerät hinzufügen](img/mobile-add-device-brands.webp "Wähle die Marke des Geräts, das du hinzufügst.")


Eine Zeile, die ein Cora Max am Becken braucht (EcoTech, GNC, ATI, Inkbird, Hydor und Kamera), ist ausgegraut und zeigt **Erfordert Cora Max**, bis das Becken eins hat.

:::note Ohne Cora Max ist manche Ausrüstung nur lokal
Neptune Apex-, Red Sea- und Jecod-Ausrüstung wird über dein Heimnetz oder Bluetooth erreicht. Ohne Cora Max sagt der Bildschirm zum Hinzufügen *Diese Integration funktioniert ohne Cora Max nur lokal in der Mobile-App.* Dein Handy liest und steuert sie nur, solange es im selben Netzwerk (oder in Bluetooth-Reichweite) ist. Unterwegs siehst du die letzten Messwerte, die dein Handy gespeichert hat, und kannst sie nicht steuern. Ein Cora Max am Becken fragt sie rund um die Uhr ab und leitet deine Befehle weiter. Mehr dazu unter [Deine Ausrüstung verbinden](/help/mobile-connections#local-only).
:::

Fügst du Ausrüstung aus deinem Netzwerk hinzu, muss dein Handy im selben Netzwerk sein wie die Ausrüstung.

### Bluetooth-Kapazität {#bluetooth-capacity}

Ein Cora Max teilt sein Bluetooth unter der gesamten Ausrüstung auf, die es liest, und kommt daher nur bis zu einer Grenze mit. Wenn du ein EcoTech-Netzwerk, eine GNC-Leuchte, eine ATI-Leuchte, einen Inkbird-Monitor oder eine Jecod-Pumpe hinzufügst, die über Bluetooth verbunden ist, prüft Cora zuerst, wie ausgelastet das Cora Max des Beckens ist. Meist siehst du nichts. Sonst erscheint eine von zwei Meldungen:

- **Bluetooth wird stark ausgelastet**: *Dieses Cora Max nähert sich seinem Bluetooth-Limit. Weitere Geräte werden möglicherweise seltener aktualisiert. Füge ein zweites Cora Max hinzu, wenn du mehr Geräte hinzufügen möchtest.* Tippe auf **Weiter**, um das Gerät trotzdem hinzuzufügen, oder auf **Abbrechen**.
- **Bluetooth-Limit erreicht**: *Dieses Cora Max hat sein Bluetooth-Limit erreicht. Füge für diese Geräte ein zweites Cora Max hinzu.* Das Gerät wird nicht hinzugefügt. Tippe auf **OK**.

Cora prüft das primäre Cora Max des Beckens oder, wenn keins gewählt ist, das Cora Max mit dem meisten Platz. Mehr unter [Mehr als ein Cora-Gerät](/help/mobile-multi-device#primary-cora-max).

## Ein Cora Max koppeln {#pairing-a-cora-max}

![Der Bildschirm Füge dein Cora hinzu in Cora Mobile, der nach Geräten sucht](img/mobile-add-device.webp "Gerät hinzufügen, dann Cora. Cora Mobile sucht in deinem WLAN und über Bluetooth, darunter IP-Adresse manuell eingeben.")

Über **Cora** koppelst du ein neues Cora Max. Es findet Geräte, die schon in deinem WLAN sind, oder Geräte in der Nähe über Bluetooth. Findet es deins nicht, nutze **IP-Adresse manuell eingeben** auf demselben Bildschirm. Die vollständige Anleitung steht unter [Cora Max einrichten](/help/max-setup).

## Die Seite eines Geräts {#a-devices-page}

Tippe auf ein beliebiges Gerät in der Liste, um seine Seite zu öffnen. Seine Steuerungen stehen auf der Seite. Ein Drei-Punkte-Menü oben rechts hat **Umbenennen**, **Warnungen**, **Einstellungen** und **Gerät entfernen**, jeweils nur, was das Gerät unterstützt.

- **Status** zeigt den Zustand, **Modell** und **Firmware** und, wenn das Gerät nicht normal arbeitet, wann Cora zuletzt von ihm gehört hat (**Zuletzt gesehen**). Seriennummer und andere Kennungen (Geräte-ID, Hardware-ID, MAC-Adresse) bleiben verborgen, bis du auf **Details anzeigen** tippst. Mit **Details ausblenden** schließt du sie wieder.
- **Becken**, unter **Einstellungen** im Menü, zeigt, welchem Becken (oder welchen Becken) es zugewiesen ist, oder **Kein Becken zugewiesen**. Tippe auf **Ändern**, um es neu zuzuweisen.
- **Verbindung**, ebenfalls unter **Einstellungen**, ist, wo du seine IP-Adresse, Anmeldung oder seinen Geräteschlüssel bearbeitest.
- **Gerät entfernen** steht im Menü.

Cora Max und Neptune Apex können mehr als ein Becken versorgen, deshalb ist ihre Beckenauswahl eine Checkliste. Cora Max kann bis zu vier zugewiesen bekommen. Siehe [Mehr als ein Cora-Gerät](/help/mobile-multi-device). Alles andere versorgt immer ein Becken. Wählst du ein anderes, wandert das Gerät dorthin und verschwindet beim alten.

:::warning Weise das Becken zu, bevor du dich auf die Messwerte verlässt
Ein Gerät ohne Becken meldet trotzdem, aber seine Zahlen landen nirgends. Erscheint ein Gerät, das du gerade hinzugefügt hast, auf keinem Dashboard, prüf das zuerst.
:::

Was die Steuerungen jeder Marke tun, steht unter [Deine Ausrüstung steuern](/help/mobile-device-control). Welchen Parameter die Messwerte eines Geräts speisen, legst du in der [Parameterzuordnung](/help/mobile-probes) fest.

## Umbenennen {#renaming}

Öffne das Gerät und tippe in seinem Drei-Punkte-Menü auf **Umbenennen**. Nimm den Namen, den du im Alltag benutzt, etwa "Rückförderung", "Gyre links" oder "Heizer Technikbecken". Der Name erscheint auf Widgets, in Warnungen und in allem, was du Cora fragst.

Namen können bis zu 40 Zeichen lang sein. Lass den Namen leer, um zum eigenen Namen des Geräts zurückzukehren. Haben zwei Geräte derselben Art keinen Namen, unterscheidet Cora sie mit einem kurzen Code hinter dem Namen. Eine Seriennummer nutzt Cora nie als Namen. Überall, wo ein Gerät aufgelistet ist, etwa in der Parameterzuordnung oder im Dashboard-Editor von Cora Max, steht es unter dem Namen, den du ihm gegeben hast; Seriennummer oder ID stehen nur hinter **Details anzeigen** auf seiner Seite.

Der neue Name gilt nur in Cora. Den Namen in der eigenen App des Herstellers ändert er nicht.

## Prüfen, ob ein Gerät in Ordnung ist {#health}

Fang oben im Tab Geräte an. Die Gesundheitszeile sagt **Alles in Ordnung** oder wie viele Geräte Aufmerksamkeit brauchen, und der Hinweis jedes Bereichs zeigt, wo du nachsehen musst. Jede Zeile hat auf ihrem Symbol einen kleinen Statuspunkt:

| Punkt | Was er bedeutet |
|---|---|
| Grau | Cora weiß es noch nicht |
| Grün | Meldet sich normal |
| Orange | Braucht Aufmerksamkeit, etwa ein schwacher Akku oder ein Bluetooth-Gerät, das spät dran ist |
| Rot | Offline oder ein Alarm wie Wasser oder eine Störung |

Für mehr öffne das Gerät. Sein Bereich **Status** zeigt, wann Cora zuletzt von ihm gehört hat. Du willst eine aktuelle Zeit und keine Warnung.

| Was du siehst | Was es bedeutet |
|---|---|
| Eine aktuelle Aktualisierungszeit | Läuft normal |
| "Vor 3 Std. aktualisiert" bei etwas, das nur alle paar Stunden meldet | In Ordnung |
| "… nicht erreichbar" oder "… konnte nicht erreicht werden" | Ein Netzwerkproblem, oder das Gerät ist aus |
| "… hat die Anmeldung abgelehnt" | Das Konto beim Hersteller muss neu verbunden werden. Öffne das Gerät und melde dich erneut an |
| "Wartet auf Cora Max" | Ein Inkbird-Monitor, den du gerade hinzugefügt hast: Er erscheint, sobald ein Cora Max ihn gelesen hat |
| Ältere Messwerte, während du unterwegs bist | Normal für Apex, Red Sea und Jecod ohne Cora Max am Becken (siehe oben) |
| Gar nichts | Es hat nie gemeldet. Prüf die Beckenzuweisung und die Verbindung |

Meldet sich ein Gerät nicht mehr, kann Cora dich warnen. Die Zeiten stehen unter [Warnungen und Schwellenwerte](/help/mobile-alerts). Für alles andere siehe [Problembehebung](/help/troubleshooting).

## Ein Gerät entfernen {#removing-a-device}

Öffne das Gerät und tippe im Drei-Punkte-Menü auf **Gerät entfernen**, oder wisch seine Zeile im Tab Geräte nach links. Cora bittet um Bestätigung: *"{name} wird aus Cora entfernt. Das Gerät selbst wird dabei nicht zurückgesetzt oder verändert."*

**Deine Messwerte bleiben erhalten.** Ein Gerät zu entfernen beendet, dass Cora neue Daten von ihm sammelt. Der Verlauf, den es schon gesammelt hat, bleibt beim Becken, und jedes Widget, das es genutzt hat, behält seine vergangenen Messwerte.

Du verlierst die Live-Verbindung. War das Gerät über ein Konto beim Hersteller verbunden, verlierst du auch die gespeicherte Anmeldung, du musst dich also neu anmelden, wenn du es wieder hinzufügst.

:::tip Ein lautes Gerät beruhigen, ohne es zu entfernen
Funktioniert ein Gerät gut, warnt aber zu oft, ändere seine Schwellenwerte oder Benachrichtigungseinstellungen unter [Warnungen und Schwellenwerte](/help/mobile-alerts). Du behältst die Verbindung und die Daten, und der Lärm hört auf.
:::
