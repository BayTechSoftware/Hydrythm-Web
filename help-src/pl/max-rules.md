---
title: Automatyzacje na Cora Max
description: Twórz, włączaj, edytuj i usuwaj automatyzacje na Cora Max w Ustawienia, Automatyzacje: wyzwalacze, warunki, gałęzie, kroki, godziny i Historia uruchomień.
section: Cora Max
reviewed: 2026-12-22
order: 12
group: Alerts and automation
twin: mobile-automation
---

**Automatyzacja** to reguła, którą Cora wykonuje za Ciebie: *gdy stanie się to, sprawdź tamto, a potem zrób to.* Automatyzacje możesz tworzyć i edytować na Cora Max, tak samo jak na telefonie. To te same automatyzacje, wspólne dla całego konta: ta, którą utworzysz na Cora Max, pojawia się w Cora Mobile, i odwrotnie.

Automatyzacje to nie to samo co sceny. Scena to zapisany zestaw akcji, który uruchamiasz na żądanie albo według harmonogramu, i nie ma wyzwalacza. Automatyzacja ma wyzwalacze i może uruchomić scenę jako jeden ze swoich kroków. Sceny opisuje [Sceny na Cora Max](/help/max-automation). Strona o telefonie opisuje jedno i drugie: [Automatyzacje i sceny](/help/mobile-automation).

:::warning Reguły działają na prawdziwy sprzęt
Jeśli automatyzacja przełącza pompę, pompa przełączy się także wtedy, gdy nikt nie patrzy na ekran. Twórz automatyzacje po jednej i sprawdź w **Historii uruchomień**, co zrobiła, zanim dodasz następną.
:::

## Gdzie je znaleźć {#where-to-find-them}

Otwórz **Ustawienia** i dotknij kafelka **Automatyzacje**. Kafelek **Sceny** obok to osobna lista scen.

Lista pokazuje wszystkie automatyzacje wszystkich akwariów na Twoim koncie. Jeśli masz więcej niż jedno akwarium, jest chip filtra dla każdego z nich, a także **Wszystkie akwaria**.

Każdy wiersz pokazuje:

- nazwę automatyzacji
- jednolinijkowe podsumowanie pierwszego wyzwalacza, z **+2 więcej** (na przykład), gdy są kolejne
- **Ostatnio** z godziną albo **Jeszcze nie działała**
- przełącznik, który włącza lub wyłącza ją bez otwierania

Dotknij wiersza, żeby ją edytować. Gdy jeszcze nic nie ma, lista mówi *Brak automatyzacji. Automatyzacja sama wykonuje swoje kroki, gdy zadziała jeden z jej wyzwalaczy.*

Dotknij **Nowa automatyzacja**, żeby ją utworzyć. Jeśli masz więcej niż jedno akwarium i nie wybrano filtra akwarium, Cora Max najpierw zapyta **Dla którego akwarium są kroki?** Krok dla urządzenia i tak idzie za akwarium tego urządzenia, więc możesz używać urządzeń ze wszystkich akwariów na tym Cora Max.

## Tworzenie automatyzacji {#building}

Edytor nazywa się **Nowa automatyzacja**, a dla istniejącej **Edytuj automatyzację**. Od góry ma:

1. **Nazwa.** Dotknij pola nazwy (**Nazwij tę automatyzację**) i wpisz nazwę. Jest wymagana.
2. **Włączona.** Przełącznik. Wyłącz go, żeby zachować automatyzację bez jej uruchamiania.
3. **Kiedy.** Jeden albo więcej wyzwalaczy. *Każdy z nich uruchamia automatyzację.* Dotknij **Dodaj wyzwalacz**.
4. **Jeśli.** Pierwszy blok warunków i kroków. Dotknij **Dodaj w przeciwnym razie**, żeby pod nim dodać kolejny blok.
5. **Przerwa między uruchomieniami** i **Godziny aktywności**.

Dotknij **Zapisz** na dole. Cora Max mówi **Automatyzacja zapisana.** i wraca do listy. **Anuluj** wychodzi bez zapisu. Jeśli czegoś brakuje, Cora Max mówi czego: *Nadaj automatyzacji nazwę.*, *Dodaj co najmniej jeden wyzwalacz.* albo *Dodaj co najmniej jeden krok.*

## Co może obudzić automatyzację {#triggers}

Dotknij **Dodaj wyzwalacz**. Wybierz **Typ**, wypełnij jego pola i dotknij **Dodaj**. Możesz dodać kilka wyzwalaczy. Jeśli masz więcej niż jedno akwarium, wyzwalacz, który czyta akwarium, pyta też o **Akwarium**.

| Wyzwalacz | Działa, gdy |
|---|---|
| **Gdy zmieni się odczyt** | **Odczyt** przekroczy ustawioną wartość. Wybierz **Kierunek**: **Rośnie**, **Spada** albo **Każda zmiana** |
| **Gdy pojawi się alert** | Alert zostaje **Zgłoszony**, **Zakończony** albo jedno i drugie, ustawiane w **Gdy jest**. Wybierz, który alert, w **Alert**, jak pokazuje następna tabela |
| **O określonej godzinie** | **Godzina** dnia, w **Dni**, które wybierzesz (brak wyboru oznacza codziennie). Działa w Twojej strefie czasowej |
| **Gdy urządzenie Cora przejdzie w tryb offline lub online** | Urządzenie Cora (wybierz je w **Urządzenie**) przechodzi w tryb **Offline**, wraca **Online** albo jedno i drugie, ustawiane w **Gdy przejdzie w** |
| **Gdy gniazdo się włączy lub wyłączy** | Gniazdo się przełącza, niezależnie od tego, co je przełączyło. Wybierz **Gniazdo** (ze wszystkich akwariów na tym Cora Max) i **Zmiana**: **Włącza się**, **Wyłącza się** albo **Włącza się lub wyłącza** |
| **Gdy zaczyna się karmienie** | Na akwarium zaczyna się karmienie. Wybierz **Karmienie z**: **Dowolne karmienie**, **Cykl karmienia Neptune Apex**, **Karmienie pompy Jecod** albo **Karmienie uruchomione przez Cora** (z Cora Mobile, automatyzacji albo Cora Assistant). Użyj tego, żeby przy każdym karmieniu wyłączyć pompę albo odpieniacz |

**Gdy gniazdo się włączy lub wyłączy** działa, gdy Cora zobaczy zmianę gniazda, więc może nastąpić chwilę po przełączeniu. Przejście gniazda między trybem automatycznym a ręcznym bez przełączenia się nie liczy. Automatyzacja, która przełącza to samo gniazdo, które obserwuje, czeka co najmniej 2 minuty, zanim może zadziałać ponownie. Gdy nie ma czego wybrać, pojawia się *Brak gniazda do obserwowania.*
Działa też z gniazdkami Meross. Gniazda Apex są dostępne dla wszystkich.

:::tip Dowiedz się, gdy urządzenie Cora zniknie
Automatyzacja z **Gdy urządzenie Cora przejdzie w tryb offline lub online** i krokiem **Wyślij mi powiadomienie** powie Ci, gdy Cora Max, który odczytuje Twój sprzęt, straci zasilanie albo Wi-Fi. Dla sprzętu innej marki (Neptune Apex, Red Sea i tak dalej) wybierz **Gdy pojawi się alert**, a potem **Urządzenie przestaje raportować**.
:::

### Który alert {#which-alert}

Przy **Gdy pojawi się alert** lista **Alert** oferuje:

| Wybór | Co obejmuje |
|---|---|
| **Dowolny alert** | Każdy alert w akwarium |
| **Wyciek** | Alert o wycieku |
| **Próg** | Odczyt poza prawidłowym zakresem |
| **Tempo zmian** | Odczyt zmieniający się szybciej, niż pozwalasz |
| **Urządzenie przestaje raportować** | Urządzenie ucichło. Wybierz rodzaj urządzenia, na przykład Neptune Apex, Red Sea albo AquaWiz. Cora używa tego samego alertu *przestało raportować* co w [Alertach](/help/mobile-alerts#stopped-reporting), więc czas do jego uruchomienia to Twoje własne ustawienie alertu |
| **Dowolny problem z urządzeniem** | Dowolny z problemów z następnej listy |
| **Konkretny problem z urządzeniem** | Jeden problem wybrany z następnej listy |
| **Alert dotyczący jednego odczytu** | Alert dotyczący jednego wybranego odczytu |

Monitor odpieniacza dodaje dwa kolejne wybory: **Kubek odpieniacza pełny** i **Wydajność odpieniacza się zmieniła**. Przy **Urządzenie przestaje raportować** widzisz też EcoTech (sieć, lampa, dozownik), kamery, Inkbird, Hydor, GNC i ATI.

Problemy z urządzeniami, które możesz wybrać:

- **Usterka Trident** i **Usterka Trident NP**
- **Głowica DŌS wstrzymana**, **Pominięta dawka DŌS**, **Usterka dozowania DŌS** i **Podmiana wody DŌS: dopływ i odpływ się różnią**
- Usterka pompy cyrkulacyjnej Jecod
- **Usterka pompy AquaWiz**, **Poziom wody AquaWiz**, **Sonda pH AquaWiz uszkodzona** i **Sonda pH AquaWiz bliska końca żywotności**
- **Usterka ReefATO+**, **Usterka ReefMat**, **Usterka ReefDose** i **Usterka ReefRun**
- **Usterka urządzenia EcoTech**, **Lampa EcoTech za gorąca** i **Zegar EcoTech się rozjechał**
- **Lampa GNC za gorąca**
- **ATI Straton zbyt gorący** i **Zegar ATI Straton jest niedokładny**
- **Versa nadal wstrzymana po karmieniu**

## Warunki {#conditions}

Warunki decydują, czy kroki bloku się wykonają. Pod **Jeśli** (albo **W przeciwnym razie, jeśli**) dotknij **Dodaj warunek**, wybierz **Typ** i wypełnij go. W warunku dla urządzenia lub gniazda wybierasz samo urządzenie, ze wszystkich akwariów na tym Cora Max, wymienione pod nazwą każdego z nich. Jeśli któregoś akwarium nie da się odczytać, Cora Max mówi *Nie udało się sprawdzić: <akwarium>.* i pokazuje **Spróbuj ponownie**.

| Warunek | Sprawdza |
|---|---|
| **Odczyt powyżej lub poniżej wartości** | **Odczyt**, z **Porównanie** i **Wartość** |
| **Odczyt w zakresie lub poza nim** | **Odczyt** względem **Min** i **Maks**. Włącz **W zakresie** dla „pomiędzy”, wyłącz dla „poza”. Min musi być mniejsze niż Maks |
| **Alert aktywny lub zakończony** | Czy **Alert** jest teraz aktywny (**Jest aktywny**), czy nie |
| **Gniazdo Apex włączone lub wyłączone** | **Gniazdo** Apex, **Jest włączone** albo wyłączone |
| **Gniazdo Meross jest włączone lub wyłączone** | To gniazdo, włączone albo wyłączone |
| **Urządzenie Cora online lub offline** | **Urządzenie**, **Jest online** albo offline |
| **Urządzenie pracuje, uzupełnia, jest w trybie karmienia, wstrzymane lub w trybie** | Wybierz **Urządzenie i stan**, a potem czy jest w tym stanie, czy nie. Stany to **Pracuje**, **Uzupełnia**, **Tryb karmienia włączony** i **Wstrzymana**, każdy z przeciwieństwem. Urządzenie, które niedawno się nie zgłosiło, liczy się jako nieznane i warunek nie jest wtedy spełniony. Jeśli żadne urządzenie w akwarium nie zgłasza, co robi, lista mówi *Żadne urządzenie w tym akwarium nie zgłasza jeszcze, co robi.* |
| **Pora dnia** | Okno, **Od** i **Do**. Obie godziny muszą się różnić |

Gdy blok ma więcej niż jeden warunek, wybierz, jak się łączą: **Wszystkie** albo **Którykolwiek**.

Warunek stanu urządzenia obejmuje też kontroler ATI Straton w trybie czasowym (**W trybie czasowym**, albo **W trybie Dim**, **W trybie Photo** i tak dalej).

## Jeśli, W przeciwnym razie, jeśli i Zawsze {#branches}

Automatyzacja może robić różne rzeczy w różnych przypadkach. Jej pierwszy blok to **Jeśli**. Dotknij **Dodaj w przeciwnym razie**, żeby pod nim dodać kolejny blok. Cora wykonuje pierwszy blok, którego warunki są spełnione, i żadnego więcej.

- **Dodaj w przeciwnym razie** jest wyszarzone, dopóki **Jeśli** nie ma warunku: *Dodaj warunek do Jeśli, zanim dodasz kolejną gałąź.*
- Ostatni blok może nie mieć warunku. Nazywa się **W przeciwnym razie** i wykonuje się, gdy żaden blok powyżej nie pasował. Tylko ostatni blok może być bez warunku: *Tylko ostatnia gałąź może nie mieć warunku. Dodaj do niej warunek lub usuń gałęzie po niej.*
- Dotknij kosza na bloku, żeby go usunąć (**Usuń tę gałąź**). Bloku **Jeśli** nie można usunąć.
- Każdy blok z warunkami potrzebuje co najmniej jednego kroku: *Każda gałąź z warunkami potrzebuje kroku. Dodaj krok lub usuń gałąź.*

### Zawsze {#anytime}

Gdy automatyzacja ma tylko jeden blok, **Jeśli** pokazuje chip **Zawsze**. Wybierz go, a blok nie ma warunku: *Zawsze: bez warunku. Kroki uruchamiają się za każdym razem, gdy zadziała wyzwalacz.* Jeśli blok miał już warunki, Cora Max najpierw pyta **Usunąć warunki tej gałęzi?**, a przycisk **Usuń warunki** to potwierdza. Dotknij **Dodaj warunek**, żeby wrócić do zwykłego **Jeśli**.

## Kroki {#steps}

Pod **Wtedy** dotknij **Dodaj krok**, żeby wybrać, co robi automatyzacja. Krok robi jedną rzecz, a kroki wykonują się po kolei. Kroki są takie same jak w scenie i oferowane są tylko rodzaje sprzętu, które mają Twoje akwaria na tym Cora Max. Wszystkie wymienia [Sceny na Cora Max](/help/max-automation#building-a-scene).

Przy każdym kroku:

- Strzałki przesuwają go w górę lub w dół, a krzyżyk go usuwa.
- Ikona filtra to **Tylko gdy**. Dotknij jej, żeby nadać temu jednemu krokowi własny warunek. Krok pokazuje wtedy **Tylko gdy** i warunek. Bez warunku mówi **Działa zawsze**. W **Tylko gdy** kroku możesz też sprawdzić, jak poszedł wcześniejszy krok (**Wynik wcześniejszego kroku**, z **Udany**, **Nieudany** albo **Pominięty**): „spróbuj tego, a jeśli nie zadziała, zrób zamiast tego tamto”.

Krok utworzony na telefonie, którego Cora Max nie potrafi edytować, ma oznaczenie **Nieedytowalne tutaj**. Nadal się wykonuje. Edytuj go na telefonie.

:::warning Dawki nie da się cofnąć i ma limit
Dawki nie wyjmiesz z akwarium. Każda głowica dozująca ma własny dzienny limit dla automatyzacji, scen i Cora Assistant: **Dzienny limit dla automatyzacji i Asystenta** w głowicy Neptune DŌS (10 mL dziennie, chyba że zmienisz to w ustawieniach głowicy) oraz **Maksymalna dawka dzienna** w głowicy ReefDose. Krok, który przekroczyłby limit swojej głowicy, jest odrzucany przy wykonaniu. Nikt nie jest wtedy w pobliżu, żeby to potwierdzić, więc sprawdź limit, zanim utworzysz automatyzację dozującą.
:::

## Kiedy może działać {#when-it-may-run}

- **Przerwa między uruchomieniami** nie pozwala automatyzacji zadziałać ponownie za szybko. Dotknij jej i wpisz minuty między uruchomieniami, od 0 do 1440. Zaczyna się od 10 minut.
- **Godziny aktywności** ograniczają ją do okna czasowego, na przykład tylko w dzień. Dotknij, a potem wybierz początek i koniec (**Od** i **Do**). Muszą się różnić. Domyślnie jest **Cały dzień**. Krzyżyk obok przywraca **Cały dzień**.

Wyzwalacz, który zadziała w czasie przerwy albo poza godzinami aktywności, nie uruchamia kroków. Historia uruchomień zapisuje to jako *Nie uruchomiono: Cora ją wstrzymała*.

## Historia uruchomień {#run-history}

Otwórz automatyzację i dotknij ikony zegara na górnym pasku (**Historia uruchomień**), żeby zobaczyć, co zrobiła. Każde uruchomienie pokazuje:

- godzinę rozpoczęcia
- wynik: **3 wykonane, 0 nieudane, 1 pominięte** albo **Trwa teraz**, gdy jeszcze trwa
- **Gałąź 2** i tak dalej, gdy automatyzacja ma więcej niż jeden blok, żeby pokazać, który blok się wykonał
- dla pominiętego kroku, który krok i dlaczego (na przykład *jego warunek nie został spełniony*)

Uruchomienie, które wstrzymano, pokazuje **Nie uruchomiono: Cora ją wstrzymała**. Gdy jeszcze nie było uruchomień, widać **Brak uruchomień.** Jeśli nie da się wczytać, zobaczysz **Nie udało się wczytać historii.** i **Spróbuj ponownie**.

Krok, który się nie powiódł albo musiałby czekać, nie zostaje w zawieszeniu. Wygasa od razu, przebieg jest zapisany jako nieudany, a Ty dostajesz powiadomienie z nazwą automatyzacji, krokiem i przyczyną. Krok nie udaje się na przykład wtedy, gdy jego urządzenie jest offline, żaden Cora Max nie może go wykonać, urządzenie go odrzuca albo nie odpowiada, albo grzałka lub chłodziarka została przełączona chwilę temu. Każda akcja wykonana przez automatyzację jest zapisywana w [Dzienniku aktywności](/help/max-activity) z przyczyną **Reguła automatyzacji**.

## Wyłączanie automatyzacji i jej usuwanie {#turning-off-or-deleting}

Żeby ją wstrzymać, wyłącz jej przełącznik na liście albo **Włączona** w edytorze. Jej ustawienia zostają. Żeby ją usunąć, otwórz ją i dotknij kosza (**Usuń automatyzację**). Cora Max pyta **Usunąć tę automatyzację?** i mówi *Przestanie działać wszędzie. Tej operacji nie można cofnąć.*

## Automatyzacje, sceny i blokada rodzicielska {#scenes-and-child-lock}

- Automatyzacja może uruchomić scenę krokiem **Uruchom scenę** i włączyć lub wyłączyć inną automatyzację lub scenę krokiem **Włącz lub wyłącz automatyzację lub scenę**. Scena też może zawierać te dwa kroki. Cora nie uruchomi sceny, która wywołuje samą siebie.
- Gdy [Blokada rodzicielska](/help/max-settings#child-lock) zablokowała ekran, każde dotknięcie jest ignorowane, więc nie otworzysz, nie zmienisz ani nie przełączysz z niego automatyzacji, tak jak każdego innego elementu sterowania. Najpierw odblokuj. Automatyzacje działają dalej, gdy ekran jest zablokowany.
