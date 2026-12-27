---
title: Rodzaje widżetów
description: Każdy widżet na panelu Cora Mobile, od stylów liczbowych, wskaźników i wykresów po kafelki łączone, dozowania, gniazd i urządzeń.
section: Cora Mobile
reviewed: 2026-12-22
order: 9
group: Your dashboard
---

Widżet to jeden kafelek na panelu, który pokazuje jedną rzecz. Ta strona omawia każdy typ i to, co możesz w nim ustawić.

Widżety dodajesz i układasz w [edytorze panelu](/help/mobile-dashboard-editing). Dotknij tam widżetu, żeby otworzyć jego ustawienia: **Typ** i **Parametr** dla parametru, gniazdo albo urządzenie dla pozostałych, potem **Szerokość** i **Wysokość**, a dla wykresu **Zakres czasu**.

![Arkusz ustawień widżetu w Cora Mobile](img/mobile-widget-config.webp "Dolna połowa ustawień widżetu: parametr, szerokość, wysokość i zakres czasu, a pod nimi Usuń i Gotowe.")

## Typy widżetów {#the-widget-types}

| Typ | Co pokazuje |
|---|---|
| **Podstawowy**, **Zakres**, **Trend**, **Zmiana**, **Szczegółowy** | Jeden odczyt jako liczba, w pięciu stylach |
| **Wskaźnik** | Odczyt na skali |
| **Wykres** | Trend w wybranym zakresie czasu |
| **Stan** | Odczyt jako zwykły tekst |
| **Połączony** | Kilka odczytów w jednym kafelku |
| **Dozowanie** | Twoje głowice dozujące w jednym kafelku |
| **Gniazdo** | Przełącznik z trzema pozycjami: Auto, Wył., Wł. |
| **Meross** | Jedno gniazdko Meross: włączone lub wyłączone i jego najbliższy harmonogram |
| **ReefBeat** | Jedno urządzenie Red Sea z jego własnym podsumowaniem |
| **Moduł Apex** | Jeden zamontowany moduł Apex, na przykład Trident albo DŌS |
| **Jecod** | Jedną pompę Jecod z trybem i intensywnością |
| **Hydor** | Jedna pompa Hydor Koralia z tym, co Cora ustawiła ostatnio |
| **Radion** | Jedną lampę EcoTech Radion, połączoną sieć Radion, lampę GNC albo lampę ATI Straton X |
| **Versa** | Jeden dozownik EcoTech Versa z jego głowicami |
| **Kamera** | Podgląd na żywo z jednej z Twoich kamer, do trzech kolumn szerokości i dwóch rzędów wysokości |

Kafelki wymienione po **Gniazdo** to kafelki **urządzeń**. Każdy należy do konkretnego sprzętu, a nie do parametru, i pokazuje to, co zgłasza dane urządzenie. Cora Max ma też kafelek **Scena**, który dodajesz na Cora Max. Zobacz [Edytowanie panelu Cora Max](/help/max-dashboard-editing).

Te kafelki widzisz dopiero wtedy, gdy masz to urządzenie. Kafelki Radion, Versa, Hydor, GNC i ATI dodajesz w edytorze panelu z **Oświetlenie**, **Pompa cyrkulacyjna**, **Pompa**, **Odpieniacz** albo **Dozownik**. Gniazdko Meross dodajesz przez **Gniazdo**.

## Rozmiar {#sizing}

**Szerokość** i **Wysokość** mogą mieć wartość **1×** albo **2×**, więc widżet ma jedną albo dwie komórki szerokości i jedną albo dwie wysokości. Kafelki **Połączony** i **Dozowanie** mogą być tak szerokie jak panel. Kamera może mieć do **3×** szerokości. Wykresy i kafelki **Połączony** mają co najmniej dwie komórki szerokości.

## Co pokazuje widżet parametru {#what-a-parameter-widget-shows}

Kafelek parametru pokazuje nazwę parametru i ostatnią wartość. Odczyt w zakresie nie ma żadnego ostrzeżenia. Gdy coś wymaga uwagi, kafelek robi się pomarańczowy albo czerwony i mówi dlaczego, na przykład **Blisko granicy** albo **Powyżej celu**. Zobacz [Kolory](/help/mobile-dashboard#colours).

Gdy odczyt ma ponad 15 minut, kafelek pokazuje też jego wiek, na przykład `1g` albo `2d`. Więcej w [Jak czytać panel](/help/mobile-dashboard#how-to-read-a-parameter-widget).

Widżet parametru nie ma własnego ustawienia zakresu ani źródła. Zakres pochodzi z progów alertów akwarium (przytrzymaj widżet na panelu), a źródło z [Mapowania parametrów](/help/mobile-probes). Dotknij widżetu na panelu, żeby zobaczyć jego pełną historię, każde źródło, które go zgłasza, i pasmo alertu.

## Kafelki liczbowe {#value}

Kafelek liczbowy pokazuje odczyt dużymi znakami. Wybierz styl:

| Styl | Co dodaje do liczby |
|---|---|
| **Podstawowy** | Nic. Tylko wartość i ewentualne ostrzeżenie |
| **Zakres** | Pasek pokazujący, gdzie wartość leży względem celu |
| **Trend** | O ile się przesunęła i mały wykres |
| **Zmiana** | Zmianę dużymi znakami i wartość, od której się przesunęła |
| **Szczegółowy** | Większy wykres z minimum, maksimum, średnią i celem |

Wyniki testów kropelkowych i z laboratorium są porównywane z poprzednim testem. Sondy i automatyczne testery są porównywane z wartością sprzed 24 godzin.

Mały kafelek pokazuje mniej. **Szczegółowy** wymaga kafelka o dwóch komórkach szerokości i dwóch wysokości, a gdy brakuje miejsca, pokazuje się jako **Trend**. **Zakres** też pokazuje się jako **Trend**, gdy nie ma zakresu. Na wąskim kafelku, na przykład na panelu z 4 kolumnami, możesz widzieć tylko nazwę, wartość i jednostkę.

## Wskaźnik {#gauge}

Wskaźnik pokazuje, gdzie wartość leży na skali. Duży kafelek rysuje łuk z wartością w środku. Mały pokazuje wartość z wąskim paskiem pod spodem. Gdy wartość jest blisko granicy albo za nią, na końcu skali pojawiają się czerwone znaczniki. Bez zakresu nie ma znacznika.

Używaj go dla parametrów, którymi aktywnie zarządzasz, na przykład alkaliczności, pH, zasolenia albo temperatury.

## Wykres {#graph}

Wykres to mała linia trendu w wybranym zakresie czasu: 1h, 6h, 24h, 7d, 30d albo 1y. Zaznacza maksimum i minimum i podpisuje bieżącą wartość.

Dla parametru, który testujesz (Tridentem albo testem kropelkowym), linia łączy Twoje prawdziwe testy. Jeśli w tym okresie jest tylko jeden test, linia biegnie od testu sprzed niego i nie ma maksimum ani minimum. Jeśli w okresie nie ma testu albo pojedynczego testu nie ma z czym połączyć, kafelek pokazuje **Zbieranie…** zamiast linii.

Używaj go do wszystkiego, co się zmienia, na przykład pH w ciągu dnia, temperatury w upał albo alkaliczności między dawkami.

Wykres ma zawsze **co najmniej dwie komórki szerokości**. Linia ściśnięta w jedną komórkę nic nie mówi, więc edytor na to nie pozwala.

:::note Wybierz zakres pasujący do parametru
pH waha się w cyklu dobowym, więc 24 godziny pokazują jego wzorzec. Alkaliczność zmienia się w ciągu dni, więc 7 albo 30 dni powie znacznie więcej.
:::

## Stan {#status}

Pokazuje odczyt jako zwykły tekst. Gdy coś wymaga uwagi, mówi **Blisko granicy** albo **Poza zakresem**. Używaj go dla parametru, który nie ma przydatnego zakresu dla wskaźnika.

## Kafelek łączony {#combined}

Jeden kafelek dla kilku odczytów. Dotknij odczytu, żeby otworzyć jego historię.

- **Chemia wody**: alkaliczność, wapń i magnez.
- **Biogeny**: azotany i fosforany.
- **Temperatura**: ostatnie 24 godziny, z wierszem pod wykresem pokazującym, kiedy grzałka, chłodziarka lub wentylator były włączone. W **Ogrzewanie i chłodzenie** w ustawieniach kafelka sprawdź, czy każde gniazdo jest dobrze nazwane.
- **pH i CO₂ w pokoju**: oba na jednym wykresie. Dostępne, gdy akwarium mierzy CO₂ w pokoju.

## Dozowanie {#dosing-tile}

Jeden kafelek dla głowic dozujących w akwarium, z Apex DŌS, ReefDose albo dozowników Jecod.

- Pełny pasek to to, co pompa zgłasza jako podane.
- Czarny znacznik pokazuje, gdzie harmonogram powinien być do tej pory.
- Przerywany pusty pasek oznacza, że dozownik nie zgłasza podanych dawek. Zaplanowana dawka nigdy nie jest pokazana jako podana.

Niebieski oznacza zgodność z harmonogramem, pomarańczowy, że coś się kończy, a czerwony pominiętą dawkę, pusty pojemnik albo usterkę. Kafelek podaje powód. Pokazuje też następną dawkę i ile zostało, jeśli dozownik to zgłasza.

Kafelek pokazuje tylko to, co zgłasza dozownik. Nie wie, czy płyn naprawdę trafił do akwarium, więc jak zwykle sprawdzaj pojemniki i testuj wodę.

W ustawieniach kafelka możesz ułożyć głowice w kolejności i część ukryć.

## Gniazdo {#outlet}

To przełącznik z trzema pozycjami dla gniazda, na przykład gniazda Apex: **Auto**, **Wył.** i **Wł.** Wybierasz, którym gniazdem steruje.

- **Auto** oddaje gniazdo temu, co nim zwykle steruje. Może to być harmonogram, reguła albo kontroler, do którego należy.
- **Wył.** i **Wł.** to ręczne przełączenia. Obowiązują, dopóki ich nie zmienisz.

:::warning Ręczne przełączenia nie wygasają
Wył. oznacza wyłączone, dopóki nie ustawisz z powrotem Auto. Jeśli wyłączasz pompę powrotną na czas pracy w akwarium, po skończeniu ustaw ją z powrotem na Auto. Cora nie zrobi tego za Ciebie.
:::

## ReefBeat {#reefbeat}

To jeden kafelek dla całego urządzenia. Pokazuje jego własne podsumowanie zamiast pojedynczego parametru, na przykład stan ATO i zbiornika, głowice dozownika albo na ile dni wystarczy rolki maty. Wybierasz, które urządzenie pokazuje.

To, które urządzenia mogą mieć kafelek, zależy od tego, co podłączono. Zobacz [Podłączanie sprzętu](/help/mobile-connections).

## Kafelki dozowników {#doser-tiles}

Kafelek dozownika (Apex DŌS, EcoTech Versa albo ReefDose) pokazuje jeden wiersz na głowicę. Nazwa głowicy nigdy nie jest zmniejszana poniżej czytelnego rozmiaru. Na wysokim kafelku wiersz zajmuje dwie linie, z nazwą w pierwszej i tym, co zostało, w drugiej, na przykład *40d* i *2.8 L*. Na niskim kafelku linia ze szczegółami jest pomijana, a nazwa pozostaje czytelna.

To, co jest pierwsze, ustawiasz w **Pokaż pozostałe jako**: **Dni** albo **Mililitry (mL)**. Głowica ReefDose bez własnej nazwy jest pokazana jako nazwa urządzenia, a po niej „head” i jej numer. Kafelek dozownika Jecod jest tylko do odczytu i pokazuje plan dzienny, bo Jecod nie zgłasza, ile zostało w butelce.

Baza Versa z więcej niż jedną głowicą, na przykład VX-4, może być jednym kafelkiem, tak jak ReefDose. W edytorze, w sekcji **Dozownik**, wybierz pozycję z nazwą bazy i liczbą jej głowic, na przykład *Baza Versa (4 głowice)*. Kafelek pokazuje nazwę bazy i jeden wiersz na głowicę: ile zostało i ile głowica zadozowała dziś względem swojego celu, na przykład *5 / 12 mL*. Celem jest dzienny harmonogram samej głowicy. Plakietka obok nazwy liczy głowice, którym warto się przyjrzeć. Dotknij głowicy, aby otworzyć jej stronę.
