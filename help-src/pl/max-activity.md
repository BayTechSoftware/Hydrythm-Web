---
title: Dziennik aktywności na Cora Max
description: Sprawdź na Cora Max, czy polecenie naprawdę dotarło do sprzętu, kto albo co o nie poprosiło i dlaczego zostało odrzucone.
section: Cora Max
reviewed: 2026-12-22
order: 14
group: Records
twin: mobile-activity
---

Dziennik aktywności to rejestr prób zmiany czegoś w Twoim sprzęcie, takich jak przełączenia gniazd, dawki, ustawienia pomp i lamp, harmonogramy, oraz tego, co się z każdą stało. To ten sam rejestr, który pokazuje telefon. Zajrzyj tu najpierw, gdy coś, o co prosisz, chyba się nie wykonało.

Otworzysz go z **menu akwarium** (dotknij nazwy akwarium na górnym pasku) albo przez **Ustawienia → [Twoje akwarium] → Dziennik aktywności**. Kafelek **Dziennik aktywności** na ekranie Ustawień pokazuje ten sam dziennik dla wszystkich akwariów, z filtrem **Wszystko**, **Dom** i każde akwarium.

![Rejestr aktywności na Cora Max](img/max-activity.webp "Legenda na górze wyjaśnia każdy wynik.")

## Co mówi każdy wpis {#what-each-entry-tells-you}

Każdy wiersz pokazuje sprzęt i to, o co poproszono, na przykład *Pompa powrotna: Wyłączono*, oraz godzinę. Jeśli jest wartość, głowica albo port, wiersz też je pokazuje. Mówi też dwie inne rzeczy.

Polecenia Hydor pojawiają się w Dzienniku aktywności, w telefonie i w Cora Max, jako wiersze **Pompa cyrkulacyjna**: na przykład *Wyłączono*, *Ustawiono Płynny 35-45%*, *Uruchomiono harmonogram*, *Zmieniono harmonogram*, *Wstrzymano na czas karmienia (10 min)*, *Zakończono karmienie*. Każdy wiersz mówi też, co o nie poprosiło.

Akcje lampy GNC też pokazują się w Dzienniku aktywności, w telefonie i w Cora Max: uruchomienie lub zatrzymanie burzy (z jej długością) oraz rozpoczęcie lub zakończenie kolorów ręcznych. Każdy wiersz mówi też, co o to poprosiło, na przykład Ty, automatyzacja albo Cora głosem.
Akcje lampy ATI Straton X pojawiają się też w Dzienniku aktywności, pod **ATI**, na telefonie i na Cora Max. Każdy wiersz mówi też, co je wywołało.


Aby zobaczyć, co zrobiła scena lub automatyzacja, dotknij **Dom** (albo **Wszystko**).

**Akwarium, Dom lub Wszystko.** Na górze są trzy chipy: nazwa Twojego akwarium, **Dom** i **Wszystko**. **Dom** wymienia działania, które nie należą do żadnego akwarium. Scena lub automatyzacja, która nie dotyczy żadnego akwarium albo dotyczy więcej niż jednego, zapisuje tu swój wiersz **Scena** (*Uruchomiono scenę*). **Wszystko** pokazuje razem akwarium i Dom, od najnowszych.

**Co o to poprosiło.** Na przykład **Dotknięcie na tym Cora**, **Głos na tym Cora**, **Aplikacja Cora**, **Głos w aplikacji Cora**, **Reguła automatyzacji**, **Wysłane z Cora Cloud** albo **Zmieniono na urządzeniu**.


**Jaką drogą poszło.** **LAN** oznacza, że polecenie poszło przez Twoją własną sieć. **PRZEZ CHMURĘ** oznacza, że poszło przez Cora Cloud. Jeśli masz więcej niż jedno Cora Max, wpis mówi też, które z nich je wykonało.

## Zmiany zrobione poza Corą {#outside-changes}

Gniazdo Neptune Apex albo pompa Red Sea ReefRun przełączona na urządzeniu lub w aplikacji producenta pojawia się jako **Zmieniono na urządzeniu**. Gniazdo Apex liczy się wtedy, gdy przełączono je ręcznie na włączone lub wyłączone. Tego, co program Apex robi w trybie Auto, dziennik nie zapisuje.
Tak samo jest z gniazdkami Meross.

Zapisywane jest tylko włączenie i wyłączenie, bez prędkości i trybów. Cora zauważa zmianę przy następnym odczycie, więc godzina w wierszu może być o kilka minut późniejsza. Pompy Jecod też są zapisywane. Są odczytywane rzadziej, co 30 minut, jeśli tego nie zmienisz, więc ich wiersz może pojawić się z takim opóźnieniem. Nic nie zostaje zapisane, jeśli przełączenie nastąpiło, gdy Cora nie odczytywała urządzenia, na przykład gdy ten Cora Max był wyłączony. Gdy Cora nie potrafi ustalić, kto przełączył, pomija wiersz.

## Cztery wyniki

Legenda na górze ekranu je powtarza.

| Wynik | Znaczenie |
|---|---|
| **Potwierdzono** | Sprzęt odpowiedział, że to wykonał |
| **Niepotwierdzone** | Wysłano, ale nic nie odpowiedziało. Nie wiemy, czy zadziałało |
| **Odmówiono** | Nie wykonano. Odrzuciła to reguła bezpieczeństwa, blokada albo sam sprzęt |
| **Bez zmian** | Sprzęt był już w stanie, o który prosisz |

Pod wpisem **Odmówiono** albo **Niepotwierdzone** jest linijka z powodem i z tym, co sprawdzić przed ponowną próbą. Na przykład: *Żadne urządzenie nie odpowiedziało na czas, więc MOGŁO się to jeszcze wykonać. Sprawdź sprzęt przed powtórzeniem.*

Czasowa dolewka ReefATO+ widnieje jako **Dolewka czasowa**. Jeśli Cora Max nie mogła potwierdzić, że głowica DŌS zatrzymała się po ręcznej dawce, wpis to mówi i prosi o otwarcie Apex Fusion i przestawienie głowicy na Auto.

## Gdy coś się nie wykonało

Na ekranie dotykowym polecenie wysłane, ale nigdy niepotwierdzone, wygląda tak samo jak polecenie, które zadziałało. Ten ekran pokazuje różnicę.

1. Znajdź wpis z tym, o co prosisz.
2. Jeśli to **Odmówiono**, przeczytaj powód pod spodem. Nic się nie wykonało.
3. Jeśli to **Niepotwierdzone**, sprawdź sam sprzęt przed ponowną próbą, żeby nie zrobić tego dwa razy.

Jeśli nadal coś się nie zgadza, zajrzyj do [Ustalania, dlaczego coś się zmieniło](/help/troubleshooting#establishing-why-something-changed).

## Dziennik aktywności i dziennik

Dziennik aktywności pokazuje, co zrobił system. [Dziennik](/help/max-records#journal) pokazuje, co robisz ręcznie. Razem wyjaśniają większość niespodzianek.
