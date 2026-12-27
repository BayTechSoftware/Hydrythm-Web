---
title: Urządzenia i ich stan
description: Przeczytaj stronę Urządzenia, od wiersza stanu i filtrów po sekcje i wiersze, zmień nazwę urządzenia, dodaj sprzęt i napraw akwarium, które ucichło.
section: Cora Max
reviewed: 2026-12-22
order: 7
group: Equipment
twin: mobile-devices
---

**Ustawienia → Urządzenia** na Cora Max wymienia sprzęt, który widzi, i stan każdego urządzenia. Ikona urządzeń na górnym pasku otwiera tę samą listę, przefiltrowaną do akwarium widocznego na ekranie.

## Lista urządzeń {#the-device-list}

![Lista urządzeń na Cora Max, podzielona na sekcje](img/max-devices.webp "Wiersz stanu, filtry Akwarium, Marka i Pokaż, a potem jedna zwinięta karta na każdy rodzaj urządzeń.")

Cora Max widzi ten sam sprzęt co Twój telefon, bo oba czytają to samo konto. Lista jest podzielona na sekcje według tego, co urządzenie robi, a każda sekcja startuje zwinięta.

### Wiersz stanu {#devices-health-line}

Pod tytułem jeden wiersz podsumowuje Twój sprzęt: na zielono **18 urządzeń · Wszystko działa** albo na pomarańczowo **18 urządzeń · 2 wymagają uwagi**. Robi się czerwony, gdy w grę wchodzi woda lub usterka. Stuknij część o uwadze, a **Pokaż** przełączy się na **Wymaga uwagi**. Wiersz liczy tylko urządzenia, a te, które od dawna są nieaktywne, nie są liczone. Jest ukryty, gdy lista się wczytuje i gdy nie masz urządzeń.

### Filtry {#devices-filters}

Pod wierszem stanu są trzy selektory. Cora Max nie pamięta Twojego wyboru.

- **Akwarium**: **Wszystkie akwaria** albo jedno akwarium. Pojawia się tylko wtedy, gdy masz więcej niż jedno akwarium.
- **Marka**: **Wszystkie marki** albo jedna marka. Wszystko, co robi Cora, liczy się jako jedna marka, **Cora**, i stoi w menu na początku, a po niej pozostałe marki od A do Z. Pojawia się tylko wtedy, gdy masz więcej niż jedną markę.
- **Pokaż**: **Wszystkie** albo **Wymaga uwagi**.

### Sekcje {#devices-sections}

Sekcja pojawia się tylko wtedy, gdy masz urządzenie tego rodzaju. Zawsze idą w tej kolejności:

| Sekcja | Co w niej jest |
|---|---|
| **Huby i sterowniki** | Cora Max i Neptune Apex |
| **Zasilanie i gniazda** | Gniazda, które możesz przełączać |
| **Czujniki** | Sondy i czujniki, które podają odczyt, takie jak temperatura, pH, zasolenie czy TDS, a także monitory powietrza Inkbird |
| **Pompy i cyrkulacja** | Pompy falujące i pompy powrotne, takie jak Jecod i ReefRun, a także pompy Hydor |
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

Wiersz pokazuje ikonę urządzenia z małym znacznikiem stanu w rogu: zielonym, gdy się zgłasza, pomarańczowym, gdy wymaga uwagi, czerwonym, gdy jest offline albo daje alarm, szarym, gdy Cora jeszcze nie może tego wiedzieć. Dalej są nazwa (do dwóch linijek), jedna linijka prostymi słowami, w razie potrzeby plakietka akwarium i strzałka. Wiersze nie mają ołówka ani przełącznika.

Linijka mówi, co urządzenie odczytuje albo co robi, na przykład *Temperatura 25,1 °C*, *Sucho*, *Wykryto wodę*, *Bateria 15 %* albo *Online*. Odczyty mają proste nazwy: **Temp. powietrza**, **Temperatura**, **Wilgotność**, **CO₂**, **TDS**, **pH**, **ORP**, **Zasolenie**, **Czujnik wycieku**. Wiersze nie pokazują kodów modeli ani numerów seryjnych. Urządzenie, które ucichło, mówi **Ostatnio widziano 3 godz. temu**, a po tygodniu **Offline od 21 lip**.


Sekcja **Huby i sterowniki** zawsze wymienia ten Cora Max jako **To urządzenie**. Wiersz Neptune Apex pojawia się tylko wtedy, gdy naprawdę go masz.

### Do którego akwarium należy urządzenie {#devices-tank-badge}

Przy **Wszystkie akwaria** każde fizyczne urządzenie jest na liście tylko raz, nawet jeśli obsługuje kilka akwariów. Jego plakietka je wymienia: **RS**, potem **RS · WB100**, potem **RS +2** powyżej dwóch. Dwa takie same urządzenia są numerowane w całym domu, na przykład Cora Max 1 i Cora Max 2.

Urządzenie, które nie należy do żadnego akwarium, pokazuje **Brak akwarium**. Zostaje na liście przy każdym filtrze akwarium, żeby można było je znaleźć i powiązać.

### Nieaktywne urządzenia {#devices-inactive}

Urządzenie offline od ponad 7 dni jest nieaktywne. Jest przygaszone, stoi na końcu swojej sekcji, mówi **Offline od 21 lip** i nie liczy się jako wymagające uwagi. Sekcja pokazuje zamiast tego przygaszone **Nieaktywne: 1**. Czujnik wycieku, który zgłosił wodę lub usterkę, nadal się liczy.

### Co wymaga uwagi {#devices-needs-attention}

Urządzenie wymaga uwagi, gdy zgłasza wyciek lub usterkę, gdy jest offline albo gdy ma słabą baterię. Urządzenie, którego Cora nie może sprawdzić, nigdy nie liczy się jako sprawne ani jako problem.

### Urządzenia Bluetooth {#devices-bluetooth}

Cora Max odczytuje urządzenia EcoTech, GNC, ATI Straton i Inkbird przez Bluetooth według harmonogramu, więc nie są oceniane jak urządzenie stale połączone. Po dwóch pominiętych odczytach plus 5 minutach (około 65 minut przy zwykłym odczycie co 30 minut) wiersz robi się pomarańczowy i mówi **Brak odczytu od 1 godz.**. Jeszcze nie liczy się jako wymagające uwagi. Po 6 godzinach jest offline: czerwony, liczony, i pisze **Offline od 14:20** (dziś) albo **Offline od 21 lip**. Dozownik Versa jest surowszy. Spóźnia się po jednym pominiętym odczycie plus 5 minutach (około 35 minut), a offline jest po 2 godzinach. Gdy każdy Cora Max, który odczytuje urządzenie, sam jest offline, wiersz jest szary, mówi **Nieznany, Cora Max jest offline** i nie jest liczony. Co jest nie tak, mówi wiersz tego Cora Max.

### Otwieranie urządzenia {#device-sheet}

Stuknij wiersz, żeby otworzyć arkusz urządzenia. Pokazuje stan urządzenia, akwarium lub akwaria, do których należy (albo **Nieprzypisane do akwarium**), jego własne sterowanie i **Zmień nazwę**. Urządzenie, do którego Cora Max sięga tylko przez bramkę, pokazuje **przez** i nazwę bramki. **Otwórz** pojawia się przy urządzeniach, które mają własną stronę. Co potrafi każda strona, opisuje [Sterowanie sprzętem z Cora Max](/help/max-device-control).

W arkuszu jest też linijka mówiąca, czy możesz sterować urządzeniem z daleka przez Cora Max akwarium: **Sterowanie zdalne: gotowe** albo **Sterowanie zdalne: niedostępne** z powodem. Powody to *żadne urządzenie Cora przy tym zbiorniku nie obsługuje go teraz* i *urządzenie Cora, które to obsługuje, od jakiegoś czasu się nie zgłasza*.

Jeśli lista pisze **Wciąż wczytywanie części urządzeń: ta lista może być niekompletna.**, daj jej chwilę.



### Zmiana nazwy urządzenia {#renaming-a-device}

Stuknij wiersz urządzenia, potem **Zmień nazwę** w jego arkuszu i wpisz nową nazwę. Na własnej stronie urządzenia to samo robi **Zmień nazwę** w menu z trzema kropkami. Zostaw nazwę pustą, żeby wrócić do własnej nazwy urządzenia. Nazwa jest wspólna z Twoim telefonem, więc tam też się zmieni.

### Dodawanie i usuwanie urządzeń {#adding-and-removing-devices}

Urządzenia dodajesz tutaj albo w telefonie. W telefonie nadal przenosisz lub odłączasz urządzenie, które jest już w akwarium, i dodajesz urządzenia, do których ten ekran odsyła cię na telefon. Cora Max pokazuje każde urządzenie i nim steruje. **Dodaj urządzenie** u góry tego ekranu otwiera najpierw **Produkty Cora**, a jego ostatni kafelek, **Inne marki**, wymienia wszystkie pozostałe marki. Każdą markę dodajesz tutaj, jak opisano niżej. W przypadku lamp ATI Straton X stuknij **ATI**, trzymaj lampę w zasięgu Bluetooth tego Cora Max i zamknij Reef Pilot, a potem wybierz znalezione lampy i akwarium. Od tej chwili Cora Max je odczytuje i nimi steruje. Lampę, która jest już w akwarium, przenosisz w telefonie. Lampy GNC działają tak samo: stuknij **GNC**, a potem wybierz znalezione lampy i akwarium. Jeśli masz już połączone konto GNC, Cora Max zaproponuje je potem dla nowych lamp, bez hasła. Aby połączyć inne konto GNC, stuknij **Zaloguj się na inne konto GNC** i wpisz jego e-mail i hasło. **Kontynuuj bez konta GNC** zostawia lampę tylko na Bluetooth. Pompy Hydor Koralia Wi-Fi również: stuknij **Hydor** i zaloguj się e-mailem i hasłem konta Hydor. Ten Cora Max odczytuje pompy z Hydor, używa hasła tylko raz i niczego nie zachowuje, a potem szuka ich w swojej sieci Wi-Fi: pompa, której nie widzi, pokazuje **Nie widać w Wi-Fi**. Wybierz pompy i akwarium. Jeśli brakuje pompy, otwórz aplikację Hydor, dotknij Sync w jej menu i spróbuj ponownie. Konto Hydor bez hasła i pompę, która jest już w akwarium, obsłużysz w Cora Mobile na telefonie. Cora nie jest powiązana z Hydor. Sterowniki KH AquaWiz też dodasz tutaj: stuknij **AquaWiz**, zaloguj się nazwą użytkownika i hasłem konta AquaWiz, a potem wybierz sterowniki i akwarium. Cora używa hasła tylko raz i zachowuje jedynie nazwę użytkownika. Sterownik, który jest już w akwarium, przenosisz na telefonie. Cora nie jest powiązana z AquaWiz. Monitory powietrza Inkbird również: stuknij **Inkbird**, a potem wybierz znalezione monitory i akwarium. Monitor z napisem **Przybliż go do tego Cora Max i wyszukaj ponownie** nie podał jeszcze swojego identyfikatora. Monitor, który jest już w akwarium, przenosisz w telefonie. Lampy EcoTech Radion i dozowniki Versa również: stuknij **Mobius (EcoTech)**, a potem wybierz znalezione urządzenia, pogrupowane według sieci, i akwarium. Urządzenie, którego nie widać (niektóre nigdy się nie ogłaszają), dodajesz w Cora Mobile na telefonie, tak samo jak urządzenie, które jest już w akwarium. Tu dodasz też pompy i cyrkulatory Jecod z Wi-Fi: stuknij **Jecod**, a potem **Szukaj**. Cora Max szuka ich w swojej sieci domowej. Jeśli którejś brakuje, wyszukaj ponownie: lista zachowuje to, co już znalazła. Wybierz pompy i akwarium. Pompę tylko z Bluetooth też dodasz tutaj: trzymaj ją blisko tego Cora Max i stuknij **Szukaj przez Bluetooth**. Cora Max raz odczytuje ją przez Bluetooth, zanim ją doda. Cora nie jest powiązana z Jecod ani Jebao. Tu dodasz też urządzenia Red Sea ReefBeat: stuknij **Red Sea**, a potem **Szukaj**. Cora Max szuka ich w swojej sieci domowej, więc muszą być w tej samej sieci Wi-Fi. Wybierz znalezione urządzenia i akwarium. Urządzenie, które jest już w akwarium, przenosisz w telefonie. Cora nie jest powiązana z Red Sea. Tu dodasz też Neptune Apex: stuknij **Neptune Apex**, wpisz jego adres lub stuknij **Szukaj** i wybierz go, podaj login do jego strony i stuknij **Dalej**. Cora Max raz sprawdza login, zanim cokolwiek doda, a potem wybierasz akwarium. Akwarium, które ma już sterownik, zmieniasz w Cora Mobile w telefonie. Cora nie jest powiązana z Neptune Systems. Także kamery: stuknij **Kamera**, wybierz Wyze, Tapo lub **Inna kamera (RTSP)**, wpisz nazwę, adres strumienia i login kamery, a potem stuknij **Dalej**. Cora Max sprawdza, czy kamera odpowiada, a potem wybierasz akwarium. Do akwarium, które ma już cztery kamery, kolejne dodasz w Cora Mobile w telefonie. Cora nie jest powiązana z Wyze, TP-Link ani Sonoff. Gdy nie ma jeszcze żadnych urządzeń, ten ekran pokazuje **Stuknij Dodaj urządzenie, aby dodać pierwsze.** Więcej w [Dodawaniu, edytowaniu i usuwaniu urządzeń](/help/mobile-devices).

## Główne Cora Max: które urządzenie łączy się ze sprzętem {#primary-cora-max}

**Główne Cora Max** to Cora Max (albo inne urządzenie Cora), który odczytuje kontroler akwarium i pozostały sprzęt dla całego konta. Każde akwarium potrzebuje tylko jednego takiego urządzenia. Każdy inny ekran pokazuje to, co ono odczytuje.

Żeby to sprawdzić albo zmienić, otwórz **Ustawienia → [Twoje akwarium] → Główne Cora Max**. Masz dwie możliwości.

- **Każde aktywne (automatycznie)** oznacza, że pracą dzieli się każde urządzenie Cora online, które może połączyć się ze sprzętem tego akwarium, a wygrywa najnowszy zapis. Używaj tego, chyba że masz powód, żeby przypiąć jedno urządzenie.
- Przypnij jedno urządzenie, żeby tylko ono odczytywało sprzęt. Jeśli przejdzie w tryb offline, żaden inny Cora Max go nie zastąpi. Sprzęt odczytuje wtedy tylko Cora Mobile otwarta w tej samej sieci Wi-Fi, dopóki nie przypniesz innego urządzenia albo nie wrócisz do **Każde aktywne (automatycznie)**.

Pompy Hydor, zdjęcia z kamer, Monitor odpieniacza i sprawdzanie kamer działają inaczej. W akwarium, którego głównym urządzeniem nie jest Cora Max, tę pracę wykonuje najniżej numerowany działający Cora Max w akwarium, więc nadal działają.

Ustawiasz to raz dla akwarium i działa na każdym ekranie Cora. Możesz to zmienić na każdym Cora Max, który pokazuje to akwarium, albo w Cora Mobile (**Ustaw jako główne Cora Max** na stronie Cora Max). Więcej w [Więcej niż jedno urządzenie Cora](/help/mobile-multi-device).

:::note Główne Cora Max i Urządzenie odpowiadające to dwa osobne ustawienia
Główne Cora Max decyduje, które urządzenie **odczytuje Twój sprzęt**. **Urządzenie odpowiadające** w Cora Mobile decyduje, które **odpowiada na „Hey Cora”**. Jeśli masz więcej niż jeden Cora Max, możesz ustawić je osobno. Więcej w [Rozmowie z Corą](/help/max-voice).
:::

## Gdy odczyty akwarium przestają napływać {#if-a-tanks-readings-stop}

Jeśli odczyty jednego akwarium przestały napływać, a inne akwarium na tym samym ekranie dalej się aktualizuje, zacznij tutaj.

1. Otwórz **Ustawienia → [to akwarium] → Główne Cora Max**. Sprawdź, czy przypisano urządzenie i czy jest online.
2. Jeśli inny Cora Max tego akwarium pokazuje na górnym pasku **Główne Cora offline**, główne urządzenie straciło połączenie. Co oznacza etykieta stanu, wyjaśnia [Ekran główny Cora Max](/help/max-tour#what-the-status-pill-means).
3. **Ustawienia → Ten ekran → Wi-Fi i aktualizacje → Odpytywanie urządzeń** pokazuje, jak często ten Cora Max odczytuje Twoje urządzenia. Tutaj możesz to tylko podejrzeć. Ustawia się to w Cora Mobile.
4. Sprawdź **Ustawienia → Ten ekran → Stan**. Pokazuje dla każdego akwarium stan odpytywania, czas ostatniego odpytania i ostatni zapis do chmury, niczego nie zmieniając.

Jeśli to nie pomoże, zajrzyj do [Rozwiązywania problemów](/help/troubleshooting).

## Zarządzanie Cora Max z telefonu {#managing-a-cora-max-from-your-phone}

Otwórz zakładkę **Urządzenia** w telefonie i dotknij Cora Max. Górna karta pokazuje jego wariant, oprogramowanie i czas ostatniego widzenia. Stamtąd możesz zmienić jego nazwę, a gdy jest nowa wersja, dotknąć **Zaktualizuj do v…**, żeby zainstalować ją od razu. Tuż pod nią jest karta **PIN odzyskiwania**.

![Strona Cora Max w Cora Mobile z Blokadą rodzicielską, Odpytywaniem urządzenia, Strefą czasową i Przypisanymi akwariami](img/max-from-phone.webp "Własne ustawienia jednego Cora Max w telefonie: Blokada rodzicielska, Odpytywanie urządzenia i Strefa czasowa, a pod nimi jego akwaria.")

Te ustawienia dotyczą tylko **tego jednego ekranu**, tak jakby zmienić je przy ścianie:

| Sekcja | Ustawienia |
|---|---|
| **Ekran** | **Jasność**, **Przygaszaj po** |
| **Dźwięk i głos** | **Dźwięk alertu** włącza albo wyłącza dźwięk alertu na tym ekranie, a **Głośność alertów** ustawia jego głośność. Alerty nadal pokazują się na ekranie, a historia alertów i powiadomienia push się nie zmieniają |
| **Blokada rodzicielska** | **Blokada rodzicielska** blokuje ekran dotykowy tego ekranu i nie pozwala mu przełączać sprzętu głosem |
| **Sieć i aktualizacje** | **Odpytywanie urządzenia** (jak często odczytuje Twój sprzęt) i **Strefa czasowa** (używana do nocnego przygaszania i okna aktualizacji) |

W **Akwaria** każde akwarium, które pokazuje ten Cora Max, ma kartę z **Układ panelu**, **Edytuj akwarium** i urządzeniem odpytującym. **Dodaj akwarium** i ikona usuwania zmieniają, które akwaria pokazuje, a te zmiany dotyczą całego konta. Możesz je wprowadzić tylko w telefonie. Kroki opisuje [Konfiguracja Cora Max](/help/max-setup#changing-which-tanks-it-shows). To, które urządzenie jest Głównym Cora Max akwarium, możesz zmienić w telefonie albo na Cora Max.

W **Reset** przycisk **Zresetuj wyświetlacz** przywraca ekran do ekranu parowania. Zostaje on w Twojej sieci Wi-Fi, więc możesz sparować go ponownie przez Bluetooth, a dane akwarium zostają zachowane. **Usuń urządzenie**, w menu z trzema kropkami na stronie, usuwa go z Twojego konta. Odczyty akwarium zostają zachowane, a później możesz go sparować ponownie.
