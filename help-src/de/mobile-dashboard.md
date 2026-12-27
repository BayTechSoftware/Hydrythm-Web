---
title: Dein Dashboard lesen
description: So liest du das Dashboard von Cora: von den Schnellaktionen und den Karten für heute bis zu Messwertalter, Farben und allem rund um das Becken.
section: Cora Mobile
reviewed: 2026-12-22
order: 6
group: Your dashboard
---

Das Dashboard zeigt ein Becken. Oben stehen der Beckenname und vier Tasten, darunter deine Bereiche: die Karten für heute, deine **Widgets** und alles Weitere zum Becken. Jedes Widget ist eine Kachel. Was darauf kommt, entscheidest du, wie unter [Dein Dashboard bearbeiten](/help/mobile-dashboard-editing) beschrieben.

![Ein Dashboard in Cora Mobile](img/mobile-dashboard.webp "Die Beckenkopfzeile und die Reef Buddy-Karte, dann Anzeigen, Werte, Diagramme und Gerätekacheln.")

## Die Beckenkopfzeile {#the-tank-header}

Oben steht der Beckenname. Tippe darauf, um das Beckenmenü zu öffnen:

- Deine Becken unter **Becken wechseln**.
- **Umbenennen**, um den Namen des Beckens zu ändern.
- **Becken bearbeiten**, das [das Beckenprofil](/help/mobile-tank-profile) öffnet.

Hast du mehr als ein Becken, kannst du auch zur Seite wischen, um zwischen ihnen zu wechseln. Siehe [Deine Becken verwalten](/help/mobile-tanks).

Unter dem Namen sitzen vier Tasten:

- **Test eintragen**, um Testkit-Messwerte von Hand einzugeben.
- **Füttern** öffnet das Füttern-Menü, bei jedem Becken. Es zeigt deine Szenen, die als **Fütterung starten** und **Fütterung beenden** verknüpft sind, dann bei einem Becken mit Neptune Apex die Fütterungszyklen **A** bis **D** deines Apex, dann das **Fütterungsprotokoll**. Ist keine Szene verknüpft, legst du mit **Szene erstellen** eine an. **Bearbeiten** öffnet eine verknüpfte Szene, und eine laufende zeitgesteuerte Szene zeigt ihre Restzeit und **Stopp**. Bei den Apex-Zyklen entscheidet dein Apex, was pausiert und wann es zurückkommt, so wie du es dort eingerichtet hast. Während ein Zyklus läuft, zeigt die Taste, welcher es ist, zum Beispiel **Feed A**. Tippe darauf und wähl **Fütterung abbrechen**, um ihn vorzeitig zu beenden. Unterwegs schickt ein Cora Max am Becken den Apex-Befehl für dich. Das **Fütterungsprotokoll** hält eine Fütterung fest, die von deiner Routine abweicht. Siehe [Das Tagebuch](/help/mobile-journal) und [Alles zum Füttern pausieren](/help/mobile-automation#pause-for-feeding).
- **Wartung**, für die Aufgaben des Beckens.
- **Cora fragen**, das den [Assistant](/help/mobile-assistant) öffnet.

Läuft ein Futtermodus, eine Szene oder eine Dosierung, erscheint über den Tasten ein Banner mit dem Namen und einer Taste **Stopp**. Tippe auf das Banner, um **Läuft gerade** zu sehen, mit einer Zeile pro laufender Sache und ihrer Uhr. **Stopp** gibt es dort, wo Cora diese Art von Sache stoppen kann. Danach steht in der Zeile **Gestoppt** oder **Nicht bestätigt**, wenn das Gerät es nicht bestätigt hat. Ein Futtermodus, der außerhalb von Cora gestartet wurde, zeigt kein Banner.

## Heute {#today}

**Heute** enthält bis zu drei Karten. Die Überschrift erscheint nur, wenn es eine Karte gibt.

- **Warnungen.** Sie sagt, wie viele Warnungen aktiv sind, und nennt sie. Tippe darauf, um **Warnschwellen** zu öffnen. Ist nichts aktiv, steht dort **Keine Warnungen**.
- **Heute fällig.** Die älteste Wartungsaufgabe, die fällig oder überfällig ist, mit der Anzahl der weiteren. Tippe auf **Fertig**, um sie zu erledigen. Das kannst du gleich danach rückgängig machen.
- **Reef Buddy.** Das heutige Briefing, unten beschrieben.

Tippe auf **×**, um eine Karte wegzuräumen. Die Karten für Warnungen und **Heute fällig** kommen nach Mitternacht zurück, oder früher, wenn eine neue Warnung oder Aufgabe auftaucht. Eine Karte wegzuräumen löscht die Warnung nicht und erledigt die Aufgabe nicht. Du kannst den ganzen Bereich **Heute** unter **Dashboard bearbeiten** ausblenden.

## Die Reef Buddy-Karte {#the-reef-buddy-card}

Diese Zeile unter **Heute** zeigt die Schlagzeile des neuesten Briefings. Sie sagt auch, ob es Messwerte zu prüfen gibt, und nennt das Datum, wenn das Briefing nicht von heute ist. Tippe darauf, um das ganze Briefing zu öffnen, oder schließ sie mit **×** für diesen Tag. Öffnen kannst du es weiterhin über **Reef Buddy** unter **Mehr für dieses Becken**. Mehr dazu unter [Reef Buddy](/help/mobile-reef-buddy).

## Ein Wasserwert-Widget lesen {#how-to-read-a-parameter-widget}

Ein Widget für einen **gemessenen Wasserwert** zeigt den Messwert unter dem Namen des Wasserwerts. Geräte- und Steuerungskacheln, etwa eine Steckdose, eine Dosiereinheit oder eine Pumpe, zeigen stattdessen ihren eigenen Zustand.

Das Alter, etwa `1h` oder `2d`, erscheint, sobald ein Messwert älter als 15 Minuten ist. Es ist, wie lange es her ist, dass die Quelle diesen Wert zuletzt bestätigt hat, nicht wann der Bildschirm zuletzt aktualisiert hat. Bei einer Sonde ist das, wann ihr Gerät sich zuletzt gemeldet hat, ein gleichbleibender Messwert einer funktionierenden Sonde bleibt also frisch, auch wenn sich die Zahl nicht ändert. Bei einem Testkit- oder ICP-Ergebnis ist es, wann du den Test gemacht hast. Ein Alter, das bei einer Sonde immer weiter wächst, heißt, dass ihr Gerät sich nicht mehr meldet.

Bei Kacheln **Anzeige**, **Diagramm** und **Status** steht neben dem Alter ein kleines Quellenzeichen. Tippe auf ein beliebiges Wasserwert-Widget, um zu sehen, woher die Zahl kommt: von einer Sonde, einem Controller, einem Laborergebnis oder von dir mit einem Testkit.

Unter der Überschrift **Wasserwerte** sagt eine Zeile, wann die Messwerte zuletzt aktualisiert wurden. Endet sie auf **über Cora + Cora Cloud**, tippe darauf, um zu sehen, wie sie auf dein Handy gekommen sind.

:::note Warum das Alter wichtig ist
Ein perfekter Alkalinitäts-Messwert von vor vier Tagen ist nicht deine Alkalinität heute. Schau auf das Alter, bevor du nach einer Zahl handelst.
:::

## Farben {#colours}

Eine Kachel, deren Messwert im Bereich liegt, zeigt keine Warnung. Braucht etwas deinen Blick, wechselt die ganze Kachel die Farbe, zeigt ein kleines Warnzeichen und sagt, wo Platz ist, warum.

| Was du siehst | Bedeutung |
|---|---|
| Eine schlichte Kachel | Im Bereich für diesen Wasserwert, oder es gibt keinen Bereich zum Bewerten |
| Bernsteinfarbene Kachel: **Nahe Grenze** | **Noch innerhalb des Bereichs**, im letzten Zehntel davon |
| Bernsteinfarbene Kachel: **Über dem Ziel** oder **Unter dem Ziel** | Knapp jenseits eines Bereichs, den **Cora vorgibt** |
| Rote Kachel: **Über dem Ziel**, **Unter dem Ziel** oder **Außerhalb** | Jenseits deines Bereichs oder deutlich jenseits von Coras Bereich, und es lohnt sich zu handeln |

Die genauen Wörter hängen von der Kachel ab. Die Markierung auf einer Anzeige ist außerdem grün, solange der Messwert im Bereich liegt.

:::note Bernstein heißt meist "für jetzt in Ordnung, aber mit Drift"
Es gibt zwei Feinheiten.

**Ein Bereich, den du selbst festlegst, ist eine harte Grenze.** Überschreitest du ihn, wird die Kachel sofort rot. Ein Bereich, den **Cora vorgibt**, ist weicher. Wird er überschritten, zeigt sie für die ersten 10 % jenseits des Rands Bernstein und danach Rot.

**Eine einseitige Grenze**, etwa eine Obergrenze für einen Schadstoff oder eine Untergrenze für einen Nährstoff, wird nur auf dieser Seite bewertet.
:::

Um einen Bereich zu ändern, drück lange auf das Widget. Mehr dazu unter [Warnungen und Schwellenwerte](/help/mobile-alerts).

## Karten, die kommen und gehen {#cards-that-come-and-go}

Manche Karten erscheinen nur, wenn es etwas zu sagen gibt. Die meisten sitzen unter den vier Tasten, über deinen Bereichen.

| Karte | Wann sie erscheint | Worauf du tippst |
|---|---|---|
| **Neue Version** | Im App Store oder bei Google Play gibt es eine neuere Version von Cora. Die Zeile steht unter dem Logo, bei jedem Becken | **Aktualisieren**. Auf dem iPhone öffnet sich der App Store. Auf Android lädt das Update im Hintergrund, danach tippst du auf **Neu starten**. Das **X** blendet die Zeile eine Woche lang aus |
| **Trage deinen ersten Wassertest ein** | Keine Messwerte und keine verknüpfte Ausrüstung | Die Karte. Siehe [Cora Mobile einrichten](/help/mobile-setup#the-first-test-card) |
| **Startest du ein neues Becken?** | Bei einem Becken ganz ohne Messwerte. Hast du angefangen, wird daraus **Einfahren fortsetzen** | Die Karte, um das geführte Einfahren zu starten. Siehe [Geführte Journeys](/help/mobile-journeys) |
| **Laborergebnis von {lab} wartet auf dich.** | Ein Labor hat ein Ergebnis geschickt, und Cora muss wissen, für welches Becken es ist | **Becken wählen**. Siehe [ICP und Gesundheitsberichte](/help/mobile-icp-health) |
| Profilhinweis (**Schalte klügere Einblicke frei**) | Das Beckenprofil ist zu weniger als 80 % ausgefüllt | Die Karte, um mit dem Profil weiterzumachen |
| **Cora Advanced Testphase: noch 9 Tage** | Die letzten Tage deiner Testphase | Die Karte oder **Advanced behalten**. Siehe [Pläne und Abos](/help/mobile-plans) |
| **Wie fütterst du normalerweise?** | Du hast keine Fütterungsroutine festgelegt | **Routine einrichten** |
| *Die Red Sea-Messwerte werden nicht mehr aktualisiert.* | Nichts fragt die Red Sea-Geräte dieses Beckens ab | Siehe [Warnungen und Schwellenwerte](/help/mobile-alerts) |
| *Noch keine Messwerte* (unter **Wasserwerte**) | Das Becken hat noch keine Messwerte | **Becken konfigurieren** |
| *Deine Messwerte waren nicht erreichbar: Zeigt zwischengespeicherte Daten.* (unter **Wasserwerte**) | Cora kann die neuesten Messwerte nicht laden, oft ohne Verbindung | **Erneut versuchen** |

Ein Becken mit Kamera hat auch einen Bereich **Kameras**. Tippe auf **Live ansehen**, um das Bild zu sehen.

## Mehr für dieses Becken {#below-the-widgets}

![Der untere Teil des Dashboards in Cora Mobile](img/mobile-dashboard-foot.webp)

Dieser Bereich führt zu den übrigen Bildschirmen des Beckens, in vier Gruppen:

- **Steuerung**: **Szenen**, **Automationen** und **Aktivitätsprotokoll**.
- **Pflege**: **Wartung**, **Fütterungsprotokoll** und **Besatz**.
- **Aufzeichnungen**: **Tagebuch**, **Verlauf**, **Warnschwellen** und **Reef Buddy**. **Verlauf** öffnet den Verlauf jedes Wasserwerts mit Daten, auch eines ohne Widget. Siehe [Einen Wasserwert genauer ansehen](/help/mobile-metric-detail).
- **Becken**: **Geräte** (die Geräte dieses Beckens), **Becken bearbeiten**, **Einheiten** und **Momentaufnahme teilen**. Siehe [Dein Becken teilen](/help/mobile-sharing).

Du kannst **Mehr für dieses Becken** unter **Dashboard bearbeiten** verschieben, aber nicht ausschalten.

## Tippen und lange drücken {#tapping-through}

Tippe auf ein beliebiges Wasserwert-Widget, um seine Details zu öffnen. Du siehst den ganzen Verlauf als Diagramm, jede Quelle, die ihn gemeldet hat, und dein Warnband. Von dort kannst du Quellen vergleichen, einen falschen Messwert ausschließen oder Sondenpflege erfassen. Siehe [Einen Wasserwert genauer ansehen](/help/mobile-metric-detail).

**Drück lange** auf ein Wasserwert-Widget, um seinen Warnbereich direkt vom Dashboard aus festzulegen.

## Wenn ein Widget keinen Wert hat {#if-a-widget-has-no-value}

Ein Widget zeigt einen Wert, sobald es einen bekommt. Ist es leer, liegt es meist an einem davon:

- Das Gerät ist offline. Prüf den Tab **Geräte**.
- Der Wasserwert hat noch keine Quelle. Trag ihn von Hand ein oder verbinde Ausrüstung, die ihn meldet.
- Für den Wasserwert wurde noch nie etwas gemeldet oder eingetragen.

Ein alter Messwert verschwindet nicht, nur weil er älter ist als das Diagrammfenster. Er bleibt mit seinem Alter auf dem Widget, ein veralteter Wert sieht also veraltet aus und nicht fehlend.

Für alles andere siehe [Problembehebung](/help/troubleshooting#a-widget-shows-no-value).
