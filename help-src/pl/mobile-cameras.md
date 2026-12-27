---
title: Kamery i Monitor odpieniacza
description: Dodaj do Cory kamerę Wyze, Tapo, Sonoff lub inną RTSP, oglądaj akwarium na żywo i dostań ostrzeżenie, zanim kubek odpieniacza się przepełni.
section: Cora Mobile
reviewed: 2026-11-29
order: 17
group: Equipment
---

Dodaj kamerę, żeby widzieć akwarium w Corze, w telefonie i na Cora Max, i żeby Monitor odpieniacza pilnował kubka odpieniacza. Zacznij od **Urządzenia → Dodaj urządzenie → Kamera**. Kamera wymaga Cora Max w akwarium, więc wiersz **Kamera** pokazuje **Wymaga Cora Max**, dopóki akwarium go nie ma. W akwarium, którego głównym urządzeniem nie jest Cora Max, pracę kamer (zdjęcia, Monitor odpieniacza i sprawdzanie kamer) wykonuje najniżej numerowany działający Cora Max w akwarium, więc nadal działa.

## Dodawanie kamery {#adding-a-camera}

1. Przejdź do **Urządzenia → Dodaj urządzenie → Kamera**, a potem **Dodaj kamerę**.
2. Wybierz typ: Wyze, Tapo, Sonoff albo **Inna kamera (RTSP)**.
3. Wykonaj kroki, które Cora pokazuje dla tego typu. Mówią, co najpierw włączyć we własnej aplikacji kamery.
4. Wpisz nazwę, adres strumienia, nazwę użytkownika, hasło i akwarium, a potem dotknij **Testuj połączenie**. Gdy kamera odpowie, dotknij **Dodaj kamerę**.

Podczas dodawania telefon musi być w tej samej sieci Wi-Fi co kamera. Adres musi być w Twojej sieci domowej, a nazwę użytkownika i hasło wpisujesz w osobnych polach, a nie w adresie.

Akwarium może mieć do 4 kamer. Cora Max pokazuje *1 z 4 kamer przy tym akwarium*, gdy jedną dodajesz, a przy limicie *4 z 4 kamer. To akwarium jest pełne: usuń kamerę, aby dodać kolejną.* Telefon pokazuje ten sam licznik.

Kamery Wyze, Tapo i Sonoff zostały przetestowane (Wyze Cam v4, Tapo C120 i Sonoff Cam S3W). Inne kamery z RTSP też mogą działać.

| Kamera | Co najpierw włączyć |
|---|---|
| Wyze | W aplikacji Wyze otwórz kamerę, potem Settings, Advanced Settings, RTSP. Włącz RTSP, wybierz nazwę użytkownika i hasło, a potem uruchom kamerę ponownie. Kamera potrzebuje oprogramowania 4.52.17 albo nowszego. |
| Tapo | W aplikacji Tapo otwórz Ustawienia, Ustawienia zaawansowane, Konto kamery i utwórz nazwę użytkownika i hasło. To nie jest Twoje konto TP-Link. Kamera Tapo może jednocześnie obsługiwać tylko dwie z tych rzeczy: Tapo Care, nagrywanie na kartę SD i przesyłanie obrazu do innych aplikacji. |
| Sonoff | W eWeLink włącz RTSP dla kamery i ustaw jej konto. Cora wypełnia za Ciebie gotowe ustawienie **Adres Sonoff**. |
| Inna kamera (RTSP) | Włącz RTSP albo ONVIF w aplikacji kamery, ustaw login kamery i wpisz adres strumienia z jej instrukcji. Zostaw login pusty, jeśli kamera go nie ma. |

**Utrzymuj stały adres kamery.** Router może nadać kamerze nowy adres, na przykład po przerwie w zasilaniu. Wtedy Cora nie może się z nią połączyć i pokazuje **Wideo niedostępne**, a własna aplikacja kamery nadal działa. Ostatni krok konfiguracji każdego typu mówi, jak temu zapobiec: w kamerze Tapo Ustawienia, Ustawienia zaawansowane, Ustawienia sieci, Static IP (niektóre starsze i bateryjne modele tego nie mają); w kamerze Wyze, która nie ma ustawienia stałego IP, zarezerwuj adres w routerze (często nazywa się to rezerwacją DHCP); w innych kamerach ustaw stałe IP w ich aplikacji albo zarezerwuj adres w routerze. Jeśli adres już się zmienił, alert, że kamera przestała się zgłaszać, otwiera kamerę, a **Edytuj adresy** przyjmuje nowy. Gdy kamera nie odpowie na dwa kolejne sprawdzenia, Cora Max szuka jej w sieci domowej i sama przechodzi na jej nowy adres, o ile ma pewność, że znalazła tę samą kamerę.

## Zmiana kamery {#changing-a-camera}

Otwórz kamerę i użyj jej menu: **Zmień nazwę**, **Edytuj adresy**, **Zmień hasło** albo **Usuń urządzenie**. Usunięcie kamery kasuje też jej zapisane hasło.

## Oglądanie {#watching-it}

![Strona kamery](img/mobile-camera.webp "Strona kamery, z obrazem na górze i kartą Czuwanie skimmera pod spodem.")

Kamera może być kafelkiem na panelu, o rozmiarze do 3×2. Zobacz [Edytowanie panelu](/help/mobile-dashboard-editing). Otwórz ją, żeby użyć **Pełny ekran** i **Obróć**.

W domu, gdy telefon jest w sieci Wi-Fi kamery, Cora odtwarza **Wideo na żywo** prosto z kamery. Poza domem albo gdy wybierzesz **Zdjęcia**, Twój Cora Max robi zdjęcia z kamery, a Cora pokazuje je prawie na żywo, odświeżane co kilka sekund. Jeśli Cora Max nie wysyła obrazów, kafelek o tym mówi.

## Monitor odpieniacza {#skimmer-watch}

:::note
Monitor odpieniacza jeszcze nie wie, gdzie jest kubek. Dotknij **Zaznacz kubek** i przeciągnij na niego ramkę.
:::

Monitor odpieniacza obserwuje kubek odpieniacza przez kamerę i ostrzega Cię, zanim się przepełni. Jest na stronie kamery, na karcie **Monitor odpieniacza**.

![Zaznaczanie kubka](img/mobile-camera-mark-cup.webp "Przeciągnij ramkę na kubek: dolna krawędź tuż nad pierścieniem podstawy kubka, górna tuż pod brzegiem.")

1. Skieruj kamerę na kubek i włącz **Obserwuj kubek**.
2. Dotknij **Zaznacz kubek**. Przeciągnij ramkę na kubek i dopasuj rogi: dolna krawędź tuż nad pierścieniem podstawy kubka, tam gdzie stoi płyn w pustym kubku, górna tuż pod brzegiem, tam, gdzie kubek jest pełny. Zostaw pierścień podstawy poza ramką: Cora Max mogłaby wziąć go za poziom płynu. Później przycisk ma nazwę **Przesuń ramkę kubka**.
3. Opróżnij kubek i dotknij **Kubek jest teraz pusty**. Cora robi zdjęcie pustego kubka do porównań. Trwa to około 10 sekund. Jeśli przesuniesz kamerę albo ramkę, zrób to ponownie.
4. Przeciągnij suwak **Alert przy** do poziomu napełnienia, przy którym chcesz dostać ostrzeżenie. Zostaw trochę zapasu, bo Cora sprawdza co 15 minut.

![Karta Monitor odpieniacza na stronie kamery](img/mobile-skimmer-watch.webp "Kubek jest teraz pusty, ostatni odczyt, ostatnie 24 godziny, Sprawdź teraz i wskazówki dla kamery.")

Cora Max sprawdza kubek co 15 minut. Karta pokazuje ostatni odczyt i to, jak dawno był, a kafelek kamery na panelu też pokazuje poziom w kubku. **Sprawdź teraz** sprawdza kubek od razu, co trwa około 10 sekund. **Ostatnie 24 godziny** pokazuje, jak kubek napełniał się w ciągu dnia.

Pod wykresem karta pokazuje, jak szybko kubek napełnia się w tej chwili, na przykład **Napełnia się +5,2 %/h**. Niżej **Kubki na dobę** to wykres słupkowy z ostatnich 30 dni. Jeden kubek na dobę oznacza, że kubek napełnił się raz od pustego do pełnego. Pełne słupki to pełne dni. Szare słupki to dni z lukami w odczytach albo z kubkiem, który stał pełny, więc produkcja jest tam zaniżona. Słupek z obrysem to dzisiaj do tej pory. Wykres jest pusty, dopóki nie będzie dnia z odczytami.

Każde sprawdzenie daje odczyt, a poziom, który pokazuje Cora, to środkowa wartość z ostatnich pięciu sprawdzeń, więc jedno dziwne zdjęcie go nie przesunie. Prawdziwą zmianę widać po około trzech sprawdzeniach (od 30 do 45 minut). **Sprawdź teraz** od razu dodaje odczyt. Po zaznaczeniu kubka albo dotknięciu **Kubek jest teraz pusty** liczenie zaczyna się od nowa. Opróżnienie liczy się tylko wtedy, gdy kubek był pełny co najmniej w 40 %. Kubek odstawiony z powrotem po odczycie „brak kubka” liczy się jako opróżniony tylko wtedy, gdy odczyt jest co najmniej 10 punktów poniżej szczytu dnia i poniżej 30 %. Jeden obraz „brak kubka” między normalnymi obrazami nie zaczyna liczenia od nowa, dwa pod rząd tak. Uszkodzona klatka wideo w ogóle nie liczy się jako obraz.

Gdy kubek dojdzie do poziomu **Alert przy**, dostaniesz jedno powiadomienie. Przychodzi tylko wtedy, gdy kubek naprawdę jest na tym poziomie, więc świeżo opróżniony kubek go nie wywoła. Jest wysyłane w kategorii **Awarie sprzętu**, więc nie wyłączaj jej w [Powiadomieniach](/help/mobile-notifications). Po opróżnieniu kubka alert jest gotowy, żeby zadziałać ponownie.

### Inne ostrzeżenia Monitora odpieniacza {#skimmer-watch-output}

Monitor odpieniacza ostrzega Cię też, gdy zmienia się sam odpieniacz. Te powiadomienia używają tego samego przełącznika **Awarie sprzętu** co alert kubka.

| Powiadomienie | Przychodzi, gdy |
|---|---|
| **Odpieniacz przestał produkować** | Kubek nie podniósł się od 12 godzin, choć nie jest pełny (24 godziny, gdy kubek odczytuje się jako pusty, bo kamera nie widzi pierwszej cienkiej warstwy). Potrzebuje 3 dni historii |
| **Spadła produkcja odpieniacza** | Dwa pełne dni z rzędu poniżej połowy zwykłej liczby kubków na dobę. Potrzebuje 7 dni historii |
| **Wzrosła produkcja odpieniacza** | Dzień z ponad 2,5 raza większą liczbą kubków na dobę niż zwykle. Potrzebuje 7 dni historii |

Tytuł zaczyna się od nazwy akwarium, a wiadomość mówi, co sprawdzić, na przykład pompę odpieniacza, poziom wody i dopływ powietrza. Żeby coś wyłączyć, gdy kubek jest pełny, użyj wyzwalacza **Kubek odpieniacza pełny** w [Automatyzacjach](/help/mobile-automation).

### Nauczenie Cory poziomu {#skimmer-watch-teach}

Jeśli poziom, który pokazuje Cora, jest nietrafiony, pokaż jej, gdzie naprawdę jest ciecz. Cora Max zapamiętuje to, czego ją uczysz, i używa tego przy kolejnych sprawdzeniach tego kubka.

- **Ustaw poziom** otwiera najnowszy zmierzony obraz kubka ze skalą procentową (100% przy górnej krawędzi ramki, 0% przy dolnej). Przeciągnij linię na powierzchnię cieczy w kubku: nie na pianę nad nią i nie na osad na ściance. **Linia o 1% wyżej** i **Linia o 1% niżej** przesuwają ją małymi krokami. Dotknij **Zapisz**. Cora Max od razu sprawdza kubek ponownie (*Zapisano. Cora Max sprawdza teraz kubek ponownie.*). Jeśli nie ma jeszcze zmierzonego obrazu, pokazuje *Nie ma jeszcze zmierzonego obrazu kubka. Poczekaj na następne sprawdzenie kubka, potem spróbuj ponownie.* Poziom ustawiony w ten sposób jest korektą: ustawia szczyt na Twój poziom i nie liczy wzrostu, opróżnienia ani czasu.
- **Czy N% się zgadza?** Karta pyta o to przy odczycie, który właśnie zrobiła, z przyciskami **Tak** i **Popraw**, dopóki nie nauczysz jej 3 poziomów, a potem za każdym razem, gdy odczyt jest niepewny. **Tak** uczy tego poziomu (*Dziękujemy, Cora Max się na tym uczy.*), a **Popraw** otwiera **Ustaw poziom**.
- **Nauczone poziomy: N**, pod przyciskami, liczy nauczone poziomy.
- **Niepewne (N%)** oznacza, że Cora Max widzi drugi poziom prawie tak samo prawdopodobny jak pierwszy, więc może dalej pokazywać poprzedni poziom (N%) zamiast się przełączyć. Naucz właściwego poziomu przez **Ustaw poziom**.

Uczenie jest opcjonalne: Monitor odpieniacza działa także bez niego.

### Gdy odczyt wygląda źle {#skimmer-watch-problems}

| Karta pokazuje | Co zrobić |
|---|---|
| **Zbyt jasne światło za kubkiem** | Wyłącz albo przestaw światło za kubkiem. Zobacz wskazówki dla kamery niżej |
| **Niepewne (niska pewność)** | Obraz był trudny do odczytania. Sprawdź wskazówki dla kamery, a potem dotknij **Sprawdź teraz** |
| **Niepewne (N%)** | Cora Max widzi drugi, prawie tak samo prawdopodobny poziom. Dotknij **Ustaw poziom** i przeciągnij linię na powierzchnię cieczy. Zobacz [Nauczenie Cory poziomu](#skimmer-watch-teach) |
| **Najpierw zaznacz kubek** | Dotknij **Zaznacz kubek** i narysuj ramkę |
| **Brak kalibracji: opróżnij kubek i dotknij Kubek jest teraz pusty** | Opróżnij kubek, a potem dotknij **Kubek jest teraz pusty** |
| **Ramka przesunięta: skalibruj ponownie** | Przesunięto ramkę. Opróżnij kubek i znów dotknij **Kubek jest teraz pusty** |
| **Cora Max nie mógł pobrać obrazu z kamery.** | Sprawdź, czy kamera jest włączona, a Cora Max akwarium jest online |
| **Ostatnie sprawdzenie nie powiodło się.** | Dotknij **Sprawdź teraz**. Jeśli błąd się powtarza, zobacz [Rozwiązywanie problemów](/help/troubleshooting) |
| **Brak odczytu. Cora Max sprawdza co 15 minut.** | Poczekaj na pierwsze sprawdzenie albo dotknij **Sprawdź teraz** |

### Wskazówki dla kamery {#camera-tips}

**Wskazówki dla kamery** na karcie dają te same rady co tutaj.

- Ustaw widzenie nocne kamery na Włączone (zawsze podczerwień), a nie Auto, żeby każdy obraz wyglądał tak samo w dzień i w nocy.
- Ustaw reflektor kamery na Ręczny i zostaw go wyłączony. Bąbelki i woda w sumpie liczą się jako ruch i ciągle go włączają.
- Nie pozwól, żeby silne światło świeciło prosto w kamerę zza kubka.

### Na Cora Max {#skimmer-watch-on-cora-max}

![Kafelki kamer na Cora Max, jeden z poziomem w kubku odpieniacza](img/max-skimmer-watch.webp "Na Cora Max kafelek kamery pokazuje poziom w kubku i wiek odczytu.")

Na Cora Max kafelek kamery i kamera na pełnym ekranie pokazują **Kubek** z poziomem napełnienia i wiekiem odczytu. Chip robi się pomarańczowy, gdy kubek jest w granicach 10 punktów od Twojego poziomu alertu, i czerwony, gdy go osiągnie. Na kamerze na pełnym ekranie przycisk **Alarm przy** otwiera **Alarm kubka odpieniacza**, gdzie też możesz zmienić poziom. Podczas sprawdzania obraz na żywo może zatrzymać się na kilka sekund. Więcej w [Sterowaniu sprzętem z Cora Max](/help/max-device-control).

Chip pokazuje też, za ile godzin kubek ma być pełny, na przykład *Kubek 36% · 5 min temu · Pełny za ~6 godz.* To liczba godzin, po których kubek powinien dojść do 100 %, zaokrąglona i nigdy mniejsza niż 1 godz. Jest liczona na nowo przy każdym odczycie z ostatnich 2 godzin napełniania i ukrywana, gdy kubek się nie napełnia, jest blisko góry (95 % lub więcej) albo odczyt jest stary. Na małym kafelku kamery to trzecia linia, **Pełny za ~6 godz.** Cora Mobile pokazuje ten sam chip na obrazie z kamery i na kafelku panelu, a godziny dodaje tylko tam, gdzie mieści się cała linia.

## Co dzieje się ze zdjęciami {#pictures}

W domu wideo jest odtwarzane prosto z kamery i nie jest nagrywane. Poza domem dla każdej kamery przechowywane jest tylko jedno zdjęcie, a każde nowe zastępuje poprzednie. Monitor odpieniacza przechowuje ostatnie zdjęcie zaznaczonego kubka, odczyty napełnienia z ostatnich 24 godzin (same liczby) i jedno małe zdjęcie pustego kubka. Są usuwane, gdy usuniesz kamerę albo konto. Pełne szczegóły są w [polityce prywatności](/privacy-policy.html).
