---
title: Dziennik aktywności i oś czasu
description: Zobacz każdą zmianę wysłaną do sprzętu, kto albo co o nią poprosiło i czy zadziałała, oraz przeczytaj oś czasu akwarium wokół danej daty.
section: Cora Mobile
reviewed: 2026-12-22
order: 32
group: Records
twin: max-activity
---

Dziennik aktywności to lista prób zmiany czegoś w Twoim sprzęcie: przełączeń gniazd, cykli karmienia, dawek, ustawień pomp i lamp, harmonogramów i wszystkiego, co zrobiła scena albo automatyzacja. Każdy wiersz pokazuje, co o to poprosiło i co działo się dalej, także przy żądaniach, które nie zadziałały. Jeśli jest wartość, głowica albo port, wiersz też je pokazuje.

Polecenia Hydor pojawiają się w Dzienniku aktywności, w telefonie i w Cora Max, jako wiersze **Pompa cyrkulacyjna**: na przykład *Wyłączono*, *Ustawiono Płynny 35-45%*, *Uruchomiono harmonogram*, *Zmieniono harmonogram*, *Wstrzymano na czas karmienia (10 min)*, *Zakończono karmienie*. Każdy wiersz mówi też, co o nie poprosiło.

Akcje lampy GNC też pokazują się w Dzienniku aktywności, w telefonie i w Cora Max: uruchomienie lub zatrzymanie burzy (z jej długością) oraz rozpoczęcie lub zakończenie kolorów ręcznych. Każdy wiersz mówi też, co o to poprosiło, na przykład Ty, automatyzacja albo Cora głosem.
Akcje lampy ATI Straton X pojawiają się też w Dzienniku aktywności, pod **ATI**, na telefonie i na Cora Max. Każdy wiersz mówi też, co je wywołało.


Przejdź do **Ustawień** i dotknij kafelka **Dziennik aktywności** albo otwórz pulpit i dotknij **Dziennik aktywności** w **Więcej dla tego akwarium → Sterowanie**. Z pulpitu dziennik otwiera się dla tego akwarium. Wybierz, co pokazać, chipami na górze: **Wszystko**, **Dom** albo jedno z Twoich akwariów (zobacz [Wszystko, Dom i akwaria](#scopes)).

Czasowa dolewka ReefATO+ widnieje jako **Dolewka czasowa**. Jeśli Cora Max nie mogła potwierdzić, że głowica DŌS zatrzymała się po ręcznej dawce, szczegóły wiersza to mówią i proszą o otwarcie Apex Fusion i przestawienie głowicy na Auto.

![Dziennik aktywności w Cora Mobile](img/mobile-activity.webp "Legenda wyników na górze, a pod nią każda akcja z wynikiem, przyczyną i trasą.")

## Wszystko, Dom i akwaria {#scopes}

Aby zobaczyć, co zrobiła scena lub automatyzacja, otwórz **Dziennik aktywności** i dotknij **Dom** (albo **Wszystko**).

- **Chip akwarium** wymienia, co działo się w tym akwarium.
- **Dom** wymienia działania, które nie należą do żadnego akwarium. Scena lub automatyzacja, która nie dotyczy żadnego akwarium albo dotyczy więcej niż jednego, zapisuje tu swój wiersz **Scena**.
- **Wszystko** pokazuje razem wszystkie akwaria i Dom, od najnowszych. Podpis każdego wiersza zaczyna się od nazwy akwarium albo od **Dom**.

Gdy nie masz żadnego akwarium, Dom jest jedyną listą i chipy się nie pokazują.


## Zmiany zrobione poza Corą {#outside-changes}

Część sprzętu można przełączyć także na samym urządzeniu lub w aplikacji producenta. Dla gniazd Neptune Apex i pomp Red Sea ReefRun Cora zapisuje również to, jako **Zmieniono na urządzeniu**. Gniazdo Apex liczy się wtedy, gdy przełączono je ręcznie na włączone lub wyłączone. Tego, co program Apex robi w trybie Auto, dziennik nie zapisuje.
Tak samo jest z gniazdkami Meross.

Zapisywane jest tylko włączenie i wyłączenie, bez prędkości i trybów. Cora zauważa zmianę przy następnym odczycie, więc godzina w wierszu może być o kilka minut późniejsza. Pompy Jecod też są zapisywane. Są odczytywane rzadziej, co 30 minut, jeśli tego nie zmienisz, więc ich wiersz może pojawić się z takim opóźnieniem. Nic nie zostaje zapisane, jeśli przełączenie nastąpiło, gdy Cora nie odczytywała urządzenia, na przykład gdy Cora Max był wyłączony. Gdy Cora nie potrafi ustalić, kto przełączył, pomija wiersz.

## Co oznaczają wyniki {#outcomes}

Każdy wiersz ma wynik. Ta sama legenda jest na górze ekranu w **CO OZNACZAJĄ WYNIKI**.

| Wynik | Znaczenie |
|---|---|
| **Potwierdzono** | Urządzenie odpowiedziało, że to wykonało |
| **Niepotwierdzone** | Wysłano, ale nic nie odpowiedziało. Może dotarło do urządzenia, a może nie |
| **Odmówiono** | Odrzucono i nie wykonano. Z wiersza dowiesz się dlaczego |
| **Bez zmian** | Sprzęt był już w tym stanie, więc niczego nie wysłano |

Jedna odmowa jest inna. *Żadne urządzenie nie odpowiedziało na czas* oznacza, że żądanie mogło się jednak wykonać. Sprawdź sprzęt przed ponowną próbą.

Polecenie, które po cichu nic nie zrobiło, to dokładnie to, czego tu szukasz, dlatego żądania nieudane i bez zmian są zapisywane razem z tymi, które zadziałały.

## Co to spowodowało {#causes}

Każdy wiersz podaje przyczynę:

| Przyczyna | Znaczenie |
|---|---|
| **Ta aplikacja** | Dotknięcie w Cora Mobile |
| **Głos w tej aplikacji** | Prośba głosowa na tym telefonie |
| **Dotknięcie na Cora** | Ktoś użył ekranu Cora Max. Wiersz podaje którego |
| **Głos na Cora Max** | Ktoś mówił do Cora Max |
| **Cora Assistant** | Prośba do Cora Assistant w czacie |
| **Reguła automatyzacji** | Zrobiła to [automatyzacja albo scena](/help/mobile-automation). Uruchomienie sceny lub automatyzacji pokazuje się jako jeden wiersz **Scena**, *Uruchomiono scenę*, z jej nazwą |
| **Wysłane z Cora Cloud** | Przyszło z Twojego konta przez Cora Cloud |
| **Zmieniono na urządzeniu** | Przełączone poza Corą. Zobacz [Zmiany zrobione poza Corą](#outside-changes) |
| **Nieznane źródło** | Zapisano, zanim Cora potrafiła ustalić, skąd przyszło |

## Jaką drogą dotarło {#route}

Każdy wiersz ma też chip trasy. Gdy coś pójdzie nie tak, droga, którą żądanie dotarło do sprzętu, często wyjaśnia dlaczego.

| Chip | Znaczenie |
|---|---|
| **LAN** | Wysłano przez Twoją własną sieć, prosto do sprzętu |
| **PRZEZ CHMURĘ** | Wysłano przez Twoje konto, dla sprzętu, do którego Cora nie dociera bezpośrednio |
| **TRASA ?** | Zapisano, zanim zaczęto śledzić trasy, więc trasa jest nieznana |

Jeśli masz więcej niż jedno Cora Max, wiersz podaje też, które z nich wykonało żądanie.

## Oś czasu akwarium {#tank-timeline}

Dziennik aktywności dotyczy sprzętu. Oś czasu akwarium, na ekranie nazwana **Historia akwarium**, dotyczy akwarium. Układa w kolejności dat wpisy w dzienniku, konserwację, zmiany obsady, testy wody i alerty, z kamieniami milowymi po drodze.

Żeby ją otworzyć, przejdź do [dziennika](/help/mobile-journal) i dotknij ikony **Historia akwarium** na górze. Chipami na górze pokażesz tylko **Dziennik**, **Konserwacja**, **Obsada**, **Testy wody** albo **Alerty**, albo **Wszystkie**. **Wczytaj starszą historię** sięga dalej wstecz. Stąd też możesz dodać **Nowy wpis** albo go podyktować.

Do Dziennika aktywności zaglądaj, gdy chcesz wiedzieć *„co coś zrobiło?”*. Do osi czasu, gdy chcesz wiedzieć *„co się działo w okolicach tej daty?”*.

:::note Czytaj oś czasu razem z dziennikiem
Oś czasu zbiera to, co zapisała Cora. W dzienniku jest to, co robisz i dlaczego. Czytane obok siebie pokazują przyczynę i skutek w okolicach danej daty.
:::

### Co się działo w [twoje akwarium] {#tank-story}

Ta karta jest na górze osi czasu. Obejmuje ostatnie 32 dni: krzywą jednego parametru wody, na przykład zasadowości albo wapnia, oraz to, co zapisano w tych dniach, na przykład wpisy w dzienniku, polecenia dla urządzeń, zwierzęta, dozowanie i konserwację. Bliskość w czasie nie dowodzi przyczyny.

Na Cora Max otwórz **Dziennik** i dotknij **Co się działo w [twoje akwarium]** na górze.

