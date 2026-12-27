---
title: Grupy lamp, mapa światła i rozmieszczenie
description: Grupuj lampy każdej marki, zobacz PAR i widmo całego akwarium na mapie światła, ustaw, gdzie wisi każda lampa, i skalibruj szacunek miernikiem PAR.
section: Cora Mobile
reviewed: 2026-11-29
order: 23
group: Equipment
twin: max-device-control
---

Ta strona omawia cztery sprawy dotyczące lamp akwarium: grupy lamp, mapę światła, rozmieszczenie lamp i kalibrację miernikiem PAR. Każda marka ma własną stronę: [EcoTech](/help/mobile-ecotech#radion), [GNC](/help/mobile-gnc) i [ATI Straton X](/help/mobile-straton). Te same funkcje na ekranie ściennym opisano w [Sterowanie sprzętem z Cora Max](/help/max-device-control#light-groups-and-map).

## Grupy lamp {#light-groups}

Grupa lamp to nazwany zestaw lamp jednego akwarium. Lampy mogą być dowolnej marki, a grupa pojawia się na panelu jako jeden kafelek. Grupę tworzysz tam, gdzie wybierasz lampę dla kafelka.

### Tworzenie grupy {#make-a-light-group}

1. W edytorze panelu dotknij **Dodaj kafelek**, a potem **Oświetlenie** (zobacz [Edytowanie panelu](/help/mobile-dashboard-editing)).
2. Na górze listy dotknij **Nowa grupa lamp**.
3. Wpisz **Nazwa grupy**. Może mieć do 40 znaków.
4. W **Lampy w tej grupie** zaznacz lampy. Grupa wymaga co najmniej dwóch lamp i mieści do 24. Dopóki nie zaznaczysz dwóch, Cora mówi *Wybierz co najmniej dwie lampy.* Sieć Radion to jedna pozycja na liście.
5. Dotknij **Zapisz grupę**. Kafelek pokazuje wtedy grupę.

Jeśli zapis się nie uda, Cora mówi, że nie mogła zapisać grupy, i prosi o sprawdzenie połączenia i ponowną próbę.

### Zmiana nazwy, edycja i usuwanie grupy {#edit-a-light-group}

Gdy wybierasz lampę dla kafelka, grupy są na początku listy, każda z liczbą lamp, na przykład *Lampy rafy (4)*. Dotknij ołówka (**Edytuj grupę**) obok grupy, którą utworzyłeś, aby zmienić jej nazwę albo zaznaczyć i odznaczyć jej lampy. **Usuń grupę** jest w tym samym oknie. Usunięcie grupy nie rusza jej lamp. Kafelek, który nadal pokazuje usuniętą grupę, mówi *Ta grupa lamp została usunięta.* Usuń ten kafelek albo wybierz dla niego inną lampę.

Na Cora Max usunięcie grupy najpierw prosi o potwierdzenie, tak jak w telefonie.

### Grupy ATI odczytane z lamp {#ati-light-groups}

Reef Pilot potrafi grupować lampy ATI Straton X. Gdy dwie lub więcej lamp akwarium zgłasza tę samą grupę, Cora wymienia je jako **ATI Straton X, grupa 1**, **ATI Straton X, grupa 2** i tak dalej. Cora odczytuje te grupy z lamp, więc nie mają ołówka: w Corze nie możesz ich przemianować ani usunąć. Lampa ze starszym oprogramowaniem może nie zgłaszać swojej grupy. Utwórz wtedy własną grupę. Jeśli utworzona przez ciebie grupa zawiera dokładnie lampy grupy ATI, na liście jest tylko twoja.

### Co otwiera kafelek grupy {#light-group-tile}

Kafelek pokazuje nazwę grupy i liczbę jej lamp. Dotknij go, aby otworzyć stronę grupy.

- Grupa jednej marki otwiera stronę Lampy tej marki tylko z lampami grupy. **Całe akwarium** działa tam wyłącznie na grupę.
- Grupa z kilku marek otwiera stronę z nazwą grupy i jednym wierszem na markę, na przykład *ATI w tej grupie (2)*, *GNC w tej grupie (1)*. Wiersz otwiera stronę Lampy tej marki tylko z lampami grupy tej marki, a **Całe akwarium** działa tam na te lampy razem. Każda sieć Radion w grupie zachowuje własny wiersz.

## Mapa światła {#light-map}

Mapa światła szacuje PAR i widmo w dowolnym punkcie akwarium. Korzysta z harmonogramu każdej lampy o pokazanej godzinie, z miejsca, w którym wisi każda lampa, i z rozmiaru akwarium.

**Otworzysz ją** przyciskiem **Mapa światła** (sześcian) na stronie lampy Radion, GNC, ATI. Na telefonie widzisz akwarium w 3D.

Aby otworzyć mapę światła:

1. Otwórz **Urządzenia**, potem lampę Radion, GNC, ATI albo grupę lamp. W grupie kilku marek dotknij wiersza marki.
2. Dotknij **Mapa światła**.
3. Dotknij miejsca w akwarium albo użyj suwaków w części **Punkt**: **Od lewej**, **Od tyłu** i **Głębokość**.
4. Aby zobaczyć dzień, dotknij przycisku odtwarzania (**Odtwórz dzień**) lub przesuń suwak godziny. **Teraz** wraca do bieżącej godziny.

**Co pokazuje:**

- Etykietę u góry: **Szacunek · bez kalibracji**, **Szacunek · pozycje lamp przyjęte**, **Szacunek · zmiany po kalibracji**, **Szacunek · lampa w aklimatyzacji** albo **Skalibrowano** z datą (zobacz [Kalibruj miernikiem PAR](#light-calibration)).
- **Zbiornik** pokazuje rozmiar i szkło z ustawień akwarium. Dotknij, aby je tam zmienić. Poniżej są **Pozycje lamp** i **Kalibruj miernikiem PAR**.
- Akwarium w 3D, z PAR jako chmurą punktów w wodzie i lampami nad nim. Wybierz **3D**, **Przekrój wzdłuż**, **Przekrój w poprzek** lub **Z góry**. Przekrój przechodzi przez wybrany punkt. Przeciągnij, aby obrócić akwarium. Powiększaj dwoma palcami lub przyciskami + i −. **Przywróć widok** albo podwójne dotknięcie przywraca widok.
- **Intensywność.** Przesuń suwak, aby zobaczyć mapę przy innej intensywności. Przycisk **Harmonogram** wraca. Do lamp nic nie jest wysyłane.
- **Punkt.** PAR w tym miejscu, do czego się nadaje (**Słabe światło** poniżej 50, **Dobre dla korali miękkich** od 50, **Dobre dla korali miękkich i LPS** od 75, **Dobre dla LPS** od 150, **Dobre dla SPS** od 200), ile dodaje każda lampa i wykres widma. Dotknij **Pasma** pod wykresem, aby przeczytać, co robi każde pasmo barw. Jeśli lampa nie ma danych o widmie, Cora pisze *Brak danych widma dla ...: tylko PAR.*
- **Pokaż, gdzie PAR wynosi co najmniej.** Wybierz **Wszystko**, **Miękkie** (50), **LPS** (75), **SPS** (200) lub **Wysoki** (350). Punkty poniżej tego PAR są ukryte.
- **Twoje koralowce.** Koralowce zaznaczone na [mapie koralowców](/help/mobile-stocking#coral-map) są tu widoczne z nazwą i PAR.

Wartości to szacunki z opublikowanych danych lamp i z rozmieszczenia, a nie pomiary. Jeśli z akwarium nie połączono żadnej lampy, widzisz *Z tym akwarium nie połączono jeszcze żadnej lampy.* Dopóki nie ustawisz, gdzie wiszą lampy, Cora przyjmuje położenia i pokazuje **Szacunek · pozycje lamp przyjęte**. Liczą się tylko lampy nad akwarium (zobacz **Lampy nad tym akwarium** niżej).

![Mapa światła w Cora Mobile, z wybranym punktem i widokiem z boku poniżej](img/mobile-light-map.webp "Mapa światła o 14:16: szacowany PAR w akwarium i PAR w wybranym punkcie.")

## Jak czytać widmo {#reading-the-spectrum}

Widmo na stronie lampy i na mapie światła jest **szacowane na podstawie ustawień lampy**. Nic nie jest mierzone, więc nie pokaże uszkodzonej diody ani starzenia się lampy. Lampa, dla której Cora nie ma modelu, nie pokazuje widma.

Wykres pokazuje nazwane pasma barw. Stuknij pasmo, aby przeczytać, co robi.

- **Błękit królewski i cyjan** mają najlepsze potwierdzenie i razem z odpowiednią intensywnością wspierają barwy fluorescencyjne.
- **Fiolet** sprawia, że niektóre pigmenty świecą dla Twojego oka. Nie ma dobrych dowodów, że zmienia sam koralowiec.
- **Zieleń, bursztyn i czerwień** zmieniają głównie to, jak widzisz akwarium.


## Pozycje lamp {#light-layout}

Dotknij **Pozycje lamp** na mapie światła. Pozycje nic nie zmieniają w lampach. Po zakończeniu dotknij **Zastosuj** u góry. Jeśli się nie uda, Cora pisze *Nie udało się zapisać rozmieszczenia. Sprawdź połączenie i spróbuj ponownie.*

Od góry do dołu:

- **Zbiornik.** Rozmiar i szkło z ustawień akwarium. Dotknij, aby je tam zmienić.
- **Akwarium z góry**, tylna szyba u góry. Każda lampa to pole z nazwą. Przeciągnij pole, aby przesunąć lampę, albo dotknij, aby ją wybrać. Odległości między sąsiednimi lampami i do szyb są narysowane w cm. Dotknij ściany, aby przełączać między **Gołe szkło** i **Ciemna**. Gołe szkło odbija światło z powrotem do akwarium. Ściana pomalowana, czarna lub zasłonięta (na przykład tył półwyspu) tego nie robi. Ściana, której nie ustawiono, liczy się jako gołe szkło.
- **Lampy nad tym akwarium.** Po jednym przycisku dla każdej lampy połączonej z akwarium. Wyłącz lampę, która nie świeci do tego akwarium, na przykład lampę sumpa lub refugium. Mapa ją wtedy pomija. Lampa włączona ponownie, która nie ma jeszcze miejsca, zaczyna na środku akwarium.
- **Wybrana lampa.** Jej model i rozmiar (model wybierasz tylko wtedy, gdy Cora nie rozpoznaje lampy), **Od lewej** i **Od tyłu** (środek lampy, w cm), **Nad wodą** (od 0 do 60 cm) i **Obrót**, co 5 stopni. Suwaki mają przyciski − i +.
- **Odstęp.** Wolna przestrzeń między krawędziami sąsiednich lamp. Przesunięcie rozkłada lampy równo wzdłuż długości, w ich kolejności. Pojawia się, gdy w rzędzie wiszą co najmniej dwie lampy. **Wyśrodkuj i rozłóż równo** robi to w jednym kroku.

Rozmieszczenie mieści do 12 lamp.

## Kalibruj miernikiem PAR {#light-calibration}

Mapa zaczyna jako szacunek. Z miernikiem PAR możesz dopasować ją do swojego akwarium. Dotknij **Kalibruj miernikiem PAR** na mapie światła.

1. Zmierz PAR w wodzie w kilku punktach. Kółka na planie pokazują najlepsze miejsca.
2. W części **Gdzie mierzysz** dotknij na planie miejsca, w którym był czujnik.
3. **Zmierzono o** to godzina pomiaru. Zostaw **Teraz** albo ustaw ją przyciskami − i +. Cora korzysta z barw, jakie lampy miały o tej godzinie.
4. Ustaw **Głębokość czujnika** i w części **Twój miernik pokazuje** liczbę (przyciskami − i + albo dotknij, aby ją wpisać). Obok Cora pokazuje **Szacunek Cory tutaj**.
5. Dotknij **Dodaj pomiar**. Każdy pomiar zapisuje się przy dodaniu. W części **Pomiary** kolumny **Miernik**, **Przed**, **Po**, **Z innych** i **Błąd** porównują go z dopasowaniem. Kosz usuwa pomiar z dopasowania.
6. Sprawdź **Wynik**: jak bardzo dopasowanie odbiega i ile daje każda lampa w porównaniu z opublikowaną wartością. Przy 4 lub więcej pomiarach rozłożonych na boki Cora dopasowuje też kształt wiązki. Jeśli widzisz *To dopasowanie nie jest jeszcze wiarygodne*, sprawdź pomiary.
7. Dotknij **Zastosuj**. Cora pisze *Kalibracja zapisana.* i mapa pokazuje teraz **Skalibrowano** z datą.

**Usuń kalibrację** wraca do własnego szacunku Cory.
