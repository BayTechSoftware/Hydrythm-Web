---
title: Dodawanie, edytowanie i usuwanie urządzeń
description: Zobacz każde urządzenie według tego, co robi, filtruj po akwarium, marce lub problemach, sprawdzaj jego stan, dodawaj sprzęt, przypisuj, zmieniaj nazwy i usuwaj.
section: Cora Mobile
reviewed: 2026-11-29
order: 11
group: Equipment
twin: max-devices
---

Na karcie **Urządzenia** dodajesz, przypisujesz, zmieniasz nazwy, sprawdzasz i usuwasz każdy element sprzętu. Karta jest podzielona na sekcje według tego, co urządzenie robi, a każda sekcja startuje zwinięta.

![Karta Urządzenia](img/mobile-devices.webp "Wiersz stanu, filtry Akwarium, Marka i Pokaż, a potem jedna zwinięta karta na każdy rodzaj urządzeń.")

## Strona Urządzenia {#the-devices-page}

### Wiersz stanu {#devices-health-line}

Pod tytułem jeden wiersz podsumowuje Twój sprzęt: na zielono **18 urządzeń · Wszystko działa** albo na pomarańczowo **18 urządzeń · 2 wymagają uwagi**. Robi się czerwony, gdy w grę wchodzi woda lub usterka. Stuknij część o uwadze, a **Pokaż** przełączy się na **Wymaga uwagi**. Wiersz liczy tylko urządzenia, a te, które od dawna są nieaktywne, nie są liczone. Jest ukryty, gdy lista się wczytuje i gdy nie masz urządzeń.

### Filtry {#devices-filters}

Pod wierszem stanu są trzy selektory. Przy dużej czcionce przechodzą do drugiego wiersza.

- **Akwarium**: **Wszystkie** albo jedno akwarium. Pojawia się tylko wtedy, gdy masz więcej niż jedno akwarium.
- **Marka**: **Wszystkie marki** albo jedna marka. Wszystko, co robi Cora, liczy się jako jedna marka, **Cora**, i stoi w menu na początku, a po niej pozostałe marki od A do Z. Pojawia się tylko wtedy, gdy masz więcej niż jedną markę.
- **Pokaż**: **Wszystkie** albo **Wymaga uwagi**.

Telefon pamięta Twój wybór, dopóki Cora Mobile jest otwarta.

### Sekcje {#devices-sections}

Sekcja pojawia się tylko wtedy, gdy masz urządzenie tego rodzaju. Zawsze idą w tej kolejności:

| Sekcja | Co w niej jest |
|---|---|
| **Huby i sterowniki** | Cora Max i Neptune Apex |
| **Zasilanie i gniazda** | Gniazda, które możesz przełączać |
| **Czujniki** | Sondy i czujniki, które podają odczyt, takie jak temperatura, pH, zasolenie czy TDS, a także monitory powietrza Inkbird |
| **Pompy i przepływ** | Pompy falujące i pompy powrotne, takie jak Jecod i ReefRun, a także pompy Hydor |

| **Oświetlenie** | Każde oświetlenie, którym steruje Cora |

| **Dozowanie** | ReefDose, DŌS i karmniki Jecod, a także dozowniki Versa |
| **Dolewka (ATO)** | ReefATO+ |
| **Testery** | AquaWiz i Trident |

| **Kamery** | Twoje kamery |


Każda sekcja to karta z ikoną, nazwą, licznikiem, notatką o stanie po prawej i strzałką. Stuknij kartę, żeby ją otworzyć. Zwinięta karta pokazuje wiersz podglądu z nazwami urządzeń, pierwsze trzy, a dla reszty **+5**, na przykład *Pompa powrotna, Odpieniacz, Grzałka +5*.

Sekcja z wykrytą wodą lub usterką otwiera się sama i zostaje otwarta, dopóki jej nie zamkniesz. Przy włączonym **Wymaga uwagi** otwarte są wszystkie sekcje z problemem.

Notatka o stanie mówi na zielono **Wszystko OK**, gdy wiadomo, że działa co najmniej jedno urządzenie. W przeciwnym razie wymienia problemy, najpoważniejszy pierwszy, najwyżej dwa, a potem **+2**: **Wykryto wodę** albo **2 wycieki**, **1 usterka**, **3 offline**, **1 słaba bateria**. Obok stoi przygaszone **Nieaktywne: 1**.

W sekcji najpierw jest urządzenie z wodą lub usterką, potem te, które wymagają uwagi, a potem reszta od A do Z. Urządzenie offline od ponad tygodnia trafia na koniec i jest przygaszone.

### Wiersz urządzenia {#device-rows}

Wiersz pokazuje ikonę urządzenia z małym znacznikiem stanu w rogu, nazwę (do dwóch linijek), jedną linijkę prostymi słowami, w razie potrzeby plakietkę akwarium i strzałkę. Stuknij go, żeby otworzyć stronę urządzenia.

Linijka mówi, co urządzenie odczytuje albo co robi, na przykład *Temperatura 25,1 °C*, *Sucho*, *Wykryto wodę*, *Bateria 15 %* albo *Online*. Odczyty mają proste nazwy: **Temp. powietrza**, **Temperatura**, **Wilgotność**, **CO₂**, **TDS**, **pH**, **ORP**, **Zasolenie**, **Czujnik wycieku**. Wiersze nie pokazują kodów modeli ani numerów seryjnych. Urządzenie, które ucichło, mówi **Ostatnio widziano 3 godz. temu**, a po tygodniu **Offline od 21 lip**.


Sekcja **Huby i sterowniki** zawsze wymienia Cora Max akwarium jako **To urządzenie**. Wiersz Neptune Apex pojawia się tylko wtedy, gdy naprawdę go masz.

### Do którego akwarium należy urządzenie {#devices-tank-badge}

Przy **Wszystkie** akwariach każde fizyczne urządzenie jest na liście tylko raz, nawet jeśli obsługuje kilka akwariów. Jego plakietka je wymienia: **RS**, potem **RS · WB100**, potem **RS +2** powyżej dwóch. Dwa takie same urządzenia są numerowane w całym domu, na przykład Cora Max 1 i Cora Max 2.

Urządzenie, które nie należy do żadnego akwarium, pokazuje **Brak akwarium**. Zostaje na liście przy każdym filtrze akwarium, żeby można było je znaleźć i przypisać.

### Nieaktywne urządzenia {#devices-inactive}

Urządzenie offline od ponad 7 dni jest nieaktywne. Jest przygaszone, stoi na końcu swojej sekcji, mówi **Offline od 21 lip** i nie liczy się jako wymagające uwagi. Sekcja pokazuje zamiast tego przygaszone **Nieaktywne: 1**. Czujnik wycieku, który zgłosił wodę lub usterkę, nadal się liczy.

### Co wymaga uwagi {#devices-needs-attention}

Urządzenie wymaga uwagi, gdy zgłasza wyciek lub usterkę, gdy jest offline albo gdy ma słabą baterię. Urządzenie, którego Cora nie może sprawdzić, nigdy nie liczy się jako sprawne ani jako problem.

### Urządzenia Bluetooth {#devices-bluetooth}

Cora Max odczytuje urządzenia EcoTech, GNC, ATI Straton i Inkbird przez Bluetooth według harmonogramu, więc nie są oceniane jak urządzenie stale połączone. Po dwóch pominiętych odczytach plus 5 minutach (około 65 minut przy zwykłym odczycie co 30 minut) wiersz robi się pomarańczowy i mówi **Brak odczytu od 1 godz.**. Jeszcze nie liczy się jako wymagające uwagi. Po 6 godzinach jest offline: czerwony, liczony, i pisze **Offline od 14:20** (dziś) albo **Offline od 21 lip**. Dozownik Versa jest surowszy. Spóźnia się po jednym pominiętym odczycie plus 5 minutach (około 35 minut), a offline jest po 2 godzinach. Gdy każdy Cora Max, który odczytuje urządzenie, sam jest offline, wiersz jest szary, mówi **Nieznany, Cora Max jest offline** i nie jest liczony. Co jest nie tak, mówi wiersz tego Cora Max.

### Sterowanie urządzeniem z daleka {#remote-control}

Strona urządzenia mówi, czy możesz nim sterować z daleka przez Cora Max akwarium: **Sterowanie zdalne: gotowe** albo **Sterowanie zdalne: niedostępne** z powodem. Powody to *żadne urządzenie Cora przy tym zbiorniku nie obsługuje go teraz* i *urządzenie Cora, które to obsługuje, od jakiegoś czasu się nie zgłasza*. Więcej w [Więcej niż jedno urządzenie Cora](/help/mobile-multi-device).


## Dodawanie sprzętu {#adding-equipment}

1. W zakładce **Urządzenia** dotknij **+** (**Dodaj urządzenie**) u góry. Gdy na liście nie ma jeszcze nic, strona ma też przycisk **Dodaj urządzenie**.
2. Wybierz **Produkty Cora** dla urządzeń Cora albo **Inne marki** dla reszty: **Neptune Apex**, **Red Sea**, **Jecod** lub **AquaWiz**. W **Inne marki** są też **Mobius (EcoTech)**, **GNC**, **ATI**, **Inkbird**, **Hydor**, **Meross** i **Kamera**.
3. Wykonaj kroki dla danej marki. W zależności od marki to skanowanie sieci, adres IP, logowanie albo klucz urządzenia. [Podłączanie sprzętu](/help/mobile-connections) opisuje kroki dla każdej marki.
4. Wybierz akwarium, do którego należy.

![Lista marek w Dodaj urządzenie](img/mobile-add-device-brands.webp "Wybierz markę dodawanego urządzenia.")


Wiersz, który wymaga Cora Max w akwarium (EcoTech, GNC, ATI, Inkbird, Hydor i Kamera), jest wyszarzony i pokazuje **Wymaga Cora Max**, dopóki akwarium go nie ma.

:::note Bez Cora Max część sprzętu działa tylko lokalnie
Ze sprzętem Neptune Apex, Red Sea i Jecod łączysz się przez sieć domową albo Bluetooth. Bez Cora Max ekran dodawania pokazuje *Bez Cora Max ta integracja działa tylko lokalnie w aplikacji Mobile.* Telefon odczytuje go i nim steruje tylko wtedy, gdy jest w tej samej sieci (albo w zasięgu Bluetooth). Poza domem widzisz ostatnie odczyty zapisane przez telefon i nie możesz nim sterować. Cora Max przy akwarium odczytuje go przez całą dobę i przekazuje Twoje polecenia. Więcej w [Podłączaniu sprzętu](/help/mobile-connections#local-only).
:::

Gdy dodajesz sprzęt ze swojej sieci, telefon musi być w tej samej sieci co sprzęt.

### Pojemność Bluetooth {#bluetooth-capacity}

Cora Max dzieli swój Bluetooth między cały sprzęt, który odczytuje, więc nadąży tylko z ograniczoną liczbą urządzeń. Gdy dodajesz sieć EcoTech, lampę GNC, lampę ATI, monitor Inkbird albo pompę Jecod łączącą się przez Bluetooth, Cora najpierw sprawdza, jak bardzo obciążony jest Cora Max akwarium. Zwykle nic nie widzisz. W przeciwnym razie pojawia się jeden z dwóch komunikatów:

- **Bluetooth robi się zajęty**: *Ten Cora Max zbliża się do limitu Bluetooth. Więcej urządzeń może aktualizować się rzadziej. Dodaj drugi Cora Max, jeśli planujesz dodać więcej.* Dotknij **Dalej**, aby mimo to dodać urządzenie, albo **Anuluj**.
- **Osiągnięto limit Bluetooth**: *Ten Cora Max osiągnął limit Bluetooth. Dodaj drugi Cora Max dla tych urządzeń.* Urządzenie nie zostaje dodane. Dotknij **OK**.

Cora sprawdza główny Cora Max akwarium albo, jeśli żaden nie jest wybrany, Cora Max z największym zapasem. Więcej w [Więcej niż jedno urządzenie Cora](/help/mobile-multi-device#primary-cora-max).

## Parowanie Cora Max {#pairing-a-cora-max}

![Ekran Dodaj swoje Cora w Cora Mobile, szukający urządzeń](img/mobile-add-device.webp "Dodaj urządzenie, potem Cora. Cora Mobile szuka w Twojej sieci Wi-Fi i przez Bluetooth, a niżej jest Wpisz adres IP ręcznie.")

**Cora** służy do parowania nowego Cora Max. Znajduje urządzenia już podłączone do Twojej sieci Wi-Fi albo pobliskie przez Bluetooth. Jeśli nie może znaleźć Twojego, użyj **Wpisz adres IP ręcznie** na tym samym ekranie. Pełny opis jest w [Konfiguracji Cora Max](/help/max-setup).

## Strona urządzenia {#a-devices-page}

Dotknij dowolnego urządzenia na liście, żeby otworzyć jego stronę. Jego elementy sterowania są na stronie. Menu z trzema kropkami w prawym górnym rogu ma **Zmień nazwę**, **Alerty**, **Ustawienia** i **Usuń urządzenie**, pokazując tylko to, co urządzenie obsługuje.

- **Stan** pokazuje stan urządzenia, **Model** i **Oprogramowanie** oraz, gdy urządzenie nie działa normalnie, to, kiedy Cora ostatnio miała z nim kontakt (**Ostatnio widziano**). Numer seryjny i inne identyfikatory (ID urządzenia, ID sprzętowy, adres MAC) są ukryte, dopóki nie dotkniesz **Pokaż szczegóły**. Dotknij **Ukryj szczegóły**, aby je ponownie schować.
- **Akwaria**, w **Ustawienia** w menu, pokazuje, do którego akwarium (lub akwariów) jest przypisane, albo **Brak przypisanego akwarium**. Stuknij **Zmień**, żeby przypisać je od nowa.
- **Połączenie**, także w **Ustawienia**, to miejsce, w którym edytujesz jego adres IP, dane logowania albo klucz urządzenia.
- **Usuń urządzenie** jest w menu.

Cora Max i Neptune Apex mogą obsługiwać więcej niż jedno akwarium, więc ich wybór akwarium to lista z polami wyboru. Cora Max można przypisać do maksymalnie czterech. Zobacz [Więcej niż jedno urządzenie Cora](/help/mobile-multi-device). Wszystko inne obsługuje jedno akwarium naraz. Wybranie innego przenosi tam urządzenie i zdejmuje je ze starego.

:::warning Przypisz akwarium, zanim zaczniesz polegać na odczytach
Urządzenie bez akwarium nadal raportuje, ale jego liczby nie mają gdzie trafić. Jeśli właśnie dodane urządzenie nie pokazuje się na panelu, najpierw sprawdź to.
:::

Co robią elementy sterowania każdej marki, opisuje [Sterowanie sprzętem](/help/mobile-device-control). To, który parametr zasila każdy odczyt urządzenia, ustawia się w [Mapowaniu parametrów](/help/mobile-probes).

## Zmiana nazwy {#renaming}

Otwórz urządzenie i dotknij **Zmień nazwę** w menu z trzema kropkami. Użyj nazwy, której używasz na co dzień, na przykład „Powrotna”, „Lewy gyre” albo „Grzałka w sumpie”. Nazwa pojawia się na widżetach, w alertach i we wszystkim, o co pytasz Corę.

Nazwa może mieć do 40 znaków. Zostaw ją pustą, żeby wrócić do własnej nazwy urządzenia. Jeśli dwa urządzenia tego samego rodzaju nie mają nazwy, Cora odróżnia je krótkim kodem po nazwie. Cora nigdy nie używa numeru seryjnego jako nazwy. Wszędzie tam, gdzie urządzenie jest wymienione, na przykład w Mapowaniu parametrów albo w edytorze panelu Cora Max, widnieje pod nazwą, którą mu nadano; jego numer seryjny lub ID są tylko za przyciskiem **Pokaż szczegóły** na jego stronie.

Nowa nazwa obowiązuje tylko w Corze. Nie zmienia nazwy w aplikacji producenta.

## Sprawdzanie, czy urządzenie jest w porządku {#health}

Zacznij od góry karty Urządzenia. Wiersz stanu mówi **Wszystko działa** albo ile urządzeń wymaga uwagi, a notatka każdej sekcji podpowiada, gdzie patrzeć. Każdy wiersz ma na ikonie mały znacznik stanu:

| Znacznik | Co oznacza |
|---|---|
| Szary | Cora jeszcze nie wie |
| Zielony | Zgłasza się normalnie |
| Pomarańczowy | Wymaga uwagi, na przykład słaba bateria albo spóźnione urządzenie Bluetooth |
| Czerwony | Offline albo alarm, taki jak woda lub usterka |

Więcej zobaczysz po otwarciu urządzenia. Jego sekcja **Stan** pokazuje, kiedy Cora ostatnio miała z nim kontakt. Dobrze, gdy czas jest niedawny i nie ma ostrzeżenia.

| Co widzisz | Co oznacza |
|---|---|
| Niedawny czas aktualizacji | Działa normalnie |
| „Zaktualizowano 3 godz. temu” przy czymś, co raportuje tylko co kilka godzin | Wszystko w porządku |
| „Nie udało się połączyć…” | Problem z siecią albo urządzenie jest wyłączone |
| „…odmówiło logowania” | Konto producenta trzeba połączyć ponownie. Otwórz urządzenie i zaloguj się jeszcze raz |
| „Czeka na Cora Max” | Właśnie dodany monitor Inkbird: pojawi się, gdy odczyta go Cora Max |
| Starsze odczyty, gdy jesteś poza domem | Normalne dla Apex, Red Sea i Jecod bez Cora Max przy akwarium (zobacz wyżej) |
| Nic | Urządzenie nigdy nie raportowało. Sprawdź przypisanie do akwarium i połączenie |

Gdy urządzenie przestanie raportować, Cora może Cię o tym powiadomić. Czasy opisują [Alerty i progi](/help/mobile-alerts). W innych sprawach zobacz [Rozwiązywanie problemów](/help/troubleshooting).

## Usuwanie urządzenia {#removing-a-device}

Otwórz urządzenie i dotknij **Usuń urządzenie** w menu z trzema kropkami albo przesuń jego wiersz w lewo w zakładce Urządzenia. Cora poprosi o potwierdzenie: *„{name} zostanie usunięty z Cora. Samo urządzenie nie jest resetowane ani zmieniane.”*

**Twoje odczyty zostają.** Usunięcie urządzenia sprawia, że Cora przestaje zbierać z niego nowe dane. Zebrana już historia zostaje przy akwarium, a każdy widżet, który z niego korzystał, zachowuje wcześniejsze odczyty.

Tracisz połączenie na żywo. Jeśli urządzenie łączyło się przez konto producenta, tracisz też zapisane dane logowania, więc po ponownym dodaniu trzeba będzie znów się zalogować.

:::tip Wycisz uciążliwe urządzenie bez usuwania
Jeśli urządzenie działa dobrze, ale za często wywołuje alerty, zmień jego progi albo ustawienia powiadomień w [Alertach i progach](/help/mobile-alerts). Zachowasz połączenie i dane, a hałas ustanie.
:::
