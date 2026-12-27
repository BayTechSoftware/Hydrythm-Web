---
title: Automatyzacje i sceny
description: Spraw, żeby Cora działała sama po zmianie odczytu, alercie, karmieniu, o ustalonej godzinie albo gdy urządzenie przejdzie offline, i łącz akcje w sceny.
section: Cora Mobile
reviewed: 2026-12-23
order: 26
group: Alerts and automation
twin: max-automation
---

Automatyzacja to reguła, którą Cora wykonuje za Ciebie: *gdy stanie się to, sprawdź tamto, a potem zrób to.* Scena łączy kilka akcji w jedną całość, którą uruchamiasz, kiedy chcesz.

Przejdź do **Ustawień** i dotknij kafelka **Automatyzacje**. Sceny mają własną stronę: dotknij kafelka **Sceny**. Obie są też na pulpicie, w **Więcej dla tego akwarium → Sterowanie**.

![Ekran Automatyzacje w Cora Mobile](img/mobile-automation.webp "Każda reguła ma własny przełącznik.")

**Automatyzacje** i **Sceny** to dwie osobne strony, z przyciskiem **Nowa automatyzacja** albo **Nowa scena**. Każda reguła pokazuje jednolinijkowe podsumowanie, przełącznik i menu z **Edytuj** albo **Usuń**. Reguła, która jeszcze nie zadziałała, mówi o tym.

:::warning Reguły działają na prawdziwy sprzęt
Jeśli reguła przełącza pompę, pompa przełączy się także wtedy, gdy nie patrzysz. Twórz reguły po jednej i sprawdź, czy każda robi to, czego się spodziewasz, zanim dodasz następną.
:::

## Budowa reguły {#shape}

Każda automatyzacja ma trzy części.

- Wyzwalacz ją budzi.
- Warunki muszą być dodatkowo spełnione.
- Akcje to to, co potem robi, po kolei.

![Pusty formularz Nowa automatyzacja w Cora Mobile](img/mobile-rule-builder.webp "Nowa automatyzacja: wyzwalacze, warunki Jeśli, akcje, Inaczej jeśli i Inaczej, a potem czas wstrzymania i okno czasowe.")

## Co może obudzić regułę {#triggers}

Dodaj jeden albo więcej wyzwalaczy w **Gdy: dowolny wyzwalacz**. Każdy z nich uruchamia regułę.

| Wyzwalacz | Działa, gdy |
|---|---|
| **Gdy parametr się zmienia** | Parametr przekroczy ustawioną wartość. Wybierz **Kierunek**: **Wzrost**, **Spadek** albo **Każda zmiana** |
| **Gdy alert się aktywuje** | Alert zostaje **Zgłoszony**, **Usunięty** albo jedno i drugie. Wybierz, który alert, w **Typ alertu**, jak pokazuje następna lista |
| **O określonej godzinie** | O godzinie dnia, w Twojej strefie czasowej |
| **Gdy urządzenie traci połączenie** | Urządzenie Cora (na przykład Twój Cora Max) przechodzi w tryb **Offline**, wraca **Online** albo jedno i drugie |
| **Gdy gniazdo się włączy lub wyłączy** | Gniazdo się przełącza, niezależnie od tego, co je przełączyło. Wybierz **Gniazdo** (wymienione są gniazda wszystkich Twoich akwariów) i **Gdy**: **włączy się**, **wyłączy się** albo **włączy lub wyłączy się** |
| **Gdy zaczyna się karmienie** | Na akwarium zaczyna się karmienie. Wybierz **Karmienie z**: **Dowolne karmienie**, **Cykl karmienia Neptune Apex**, **Karmienie pompy Jecod** albo **Karmienie uruchomione przez Cora** (z Cora Mobile, automatyzacji albo Cora Assistant). Użyj tego, żeby przy każdym karmieniu wyłączyć pompę albo odpieniacz |

**Gdy gniazdo się włączy lub wyłączy** działa, gdy Cora zobaczy zmianę gniazda, więc może nastąpić chwilę po przełączeniu. Przejście gniazda między trybem automatycznym a ręcznym bez przełączenia się nie liczy. Reguła, która przełącza to samo gniazdo, które obserwuje, czeka co najmniej 2 minuty, zanim może zadziałać ponownie. Gdy nie ma czego wybrać, pojawia się *Nie znaleziono jeszcze gniazda w Twoich zbiornikach.*
Działa też z gniazdkami Meross. Gniazda Apex są dostępne dla wszystkich.

Przy **Gdy alert się aktywuje** **Typ alertu** oferuje:

- **Każdy alert**, **Wyciek**, **Próg** i **Tempo zmiany**
- **Urządzenie przestaje raportować**: urządzenie ucichło. Wybierz rodzaj urządzenia, na przykład Neptune Apex, Red Sea albo AquaWiz. Używa tego samego alertu *przestało raportować* co w [Alertach](/help/mobile-alerts#stopped-reporting), więc czas do jego uruchomienia to Twoje własne ustawienie alertu
- **Dowolny problem z urządzeniem** albo **Konkretny problem z urządzeniem**, a potem ten, który chcesz, z listy niżej
- **Alert dotyczący jednego odczytu**, dla jednego wybranego odczytu
- **Kubek odpieniacza pełny** i **Wydajność odpieniacza zmieniona** (Monitor odpieniacza). Przy **Urządzenie przestaje raportować** widzisz też EcoTech (sieć, lampa, dozownik), kamery, Inkbird, Hydor, GNC i ATI.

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

:::tip Dowiedz się, gdy Cora Max zniknie
Reguła z **Gdy urządzenie traci połączenie** i **Wyślij mi powiadomienie** powie Ci, gdy Cora Max, który odczytuje Twój sprzęt, straci zasilanie albo Wi-Fi. Dla sprzętu innej marki użyj **Gdy alert się aktywuje**, a potem **Urządzenie przestaje raportować**.
:::

## Warunki {#conditions}

Warunki decydują, czy akcje się wykonają. Dotknij **Dodaj warunek** i wybierz typ. W warunku dla urządzenia lub gniazda wybierasz samo urządzenie, ze wszystkich akwariów, pogrupowane pod nazwą każdego z nich. Nie wybierasz najpierw akwarium. Odczyty, alerty i pora dnia nadal pytają o **Akwarium** tam, gdzie ma to znaczenie.

Jeśli Cora nie może odczytać urządzeń któregoś akwarium, mówi *Nie udało się sprawdzić: <akwarium>.* i pokazuje **Spróbuj ponownie**. Urządzenia pozostałych akwariów nadal są na liście.

Typy to:

- **Porównanie parametru**, czyli odczyt powyżej, poniżej albo równy wartości
- **Parametr w / poza zakresem**
- **Alert aktywny**
- **Gniazdo jest wł. / wył.**, dla gniazda Apex
- **Gniazdo Meross jest włączone lub wyłączone**
- **Urządzenie jest online / offline**: wybierz **Rodzaj urządzenia**, **Urządzenie Cora** albo **Inna marka przy zbiorniku**, a potem urządzenie
- **Urządzenie pracuje, uzupełnia, jest w trybie karmienia, wstrzymane lub w trybie**: wybierz **Urządzenie i stan**, a potem czy jest w tym stanie, czy nie. Stany to **Pracuje**, **Uzupełnia**, **Tryb karmienia włączony** i **Wstrzymana**, każdy z przeciwieństwem. Urządzenie, które niedawno się nie zgłosiło, liczy się jako nieznane i warunek nie jest wtedy spełniony. Jeśli żadne urządzenie w akwarium nie zgłasza, co robi, lista mówi *Żadne urządzenie w tym akwarium nie zgłasza jeszcze, co robi.*
- **Godzina dnia**, czyli okno, na przykład od 22:00 do 06:00
- **Jak przebiegł wcześniejszy krok**, który sprawdza, czy wcześniejszy krok poszedł **OK**, czy został **Pominięto**. Użyj go do „spróbuj tego, a jeśli nie zadziała, zrób zamiast tego tamto”
- **Światło czujnika obecności**: **Ciemno** albo **Jasno**. Czujnik aktualizuje światło tylko wtedy, gdy kogoś widzi, więc dopóki go nie ma, warunek nie jest spełniony
- **Ktoś przy czujniku obecności**: **W tej chwili**, czujnik wykrywa kogoś albo nikogo
- **Urządzenie jest wł. / wył.**, dla urządzenia IR, z **Tryb**. Cora sprawdza ostatnie wysłane polecenie, a nie samo urządzenie
- Lista stanów urządzeń obejmuje też kontroler ATI Straton w trybie czasowym (**W trybie czasowym**, albo **W trybie Dim**, **W trybie Photo** i tak dalej)

Przy kilku warunkach ustaw **Dopasowanie** na **Wszystkie (I)** albo **Którykolwiek (LUB)**.

## Gałęzie i warunki kroków {#branches}

Automatyzacja może robić różne rzeczy w różnych przypadkach. Jej pierwszy blok to **Jeśli**. Dotknij **Inaczej jeśli**, żeby dodać kolejny przypadek, albo dodaj blok **Inaczej** na wszystko inne. Cora wykonuje pierwszy blok, którego warunki są spełnione.

Gdy blok ma zawsze się wykonywać, wybierz **Zawsze**: *Bez warunku: akcje działają przy każdym wyzwoleniu.* Dodanie **Inaczej jeśli** po nim zamienia go z powrotem w **Jeśli**.

Możesz też uzależnić pojedynczą akcję. Dotknij **Tylko jeśli…** przy tym kroku i nadaj mu własny warunek. Bez warunku krok wykonuje się zawsze.

## Kiedy może działać {#when-it-may-run}

- **Czas wstrzymania między wykonaniami** nie pozwala regule zadziałać ponownie za szybko. Zaczyna się od 10 min.
- **Wykonuj tylko między** ogranicza regułę do okna czasowego, na przykład tylko w dzień.
- **Testuj z wartościami na żywo** sprawdza regułę na bieżących odczytach akwarium, nic nie robiąc. Mówi, co *by się wykonało* albo dlaczego nic by się nie wykonało.

## Co może zrobić reguła {#actions}

**Jak uruchomić Cora Assistant z automatyzacji?** Dodaj do reguły lub sceny akcję **Uruchom Cora Assistant**: uruchamia ona sesję głosową na Twoim Cora Max.

Akcja, która wymaga sprzętu, pojawia się, gdy któreś z Twoich akwariów go ma. Wybierasz urządzenie, a Cora bierze akwarium od niego. Jedna scena lub automatyzacja może używać urządzeń z kilku akwariów. Jeśli do wyboru jest coś, co nie jest urządzeniem, na przykład cykl karmienia albo zadanie konserwacji, Cora pyta o **Akwarium**, gdy pasuje więcej niż jedno.

| Akcja | Co robi |
|---|---|
| **Steruj sprzętem Apex** | Przełącza gniazdo |
| **Rozpocznij lub zakończ cykl karmienia Apex** | **Rozpocznij cykl karmienia** albo **Zakończ teraz cykl karmienia**. Timer karmienia prowadzi Apex i sam wznawia pracę |
| **Uruchom test Trident** | Zaczyna test. Każde uruchomienie zużywa odczynnik |
| **Dozuj z głowicy DŌS** | Podaje odmierzoną dawkę z głowicy DŌS, wstrzymuje lub wznawia jej harmonogram albo ustawia objętość pojemnika |
| **Steruj sprzętem Red Sea** | Steruje urządzeniem ReefBeat. Zobacz listę niżej |
| **Steruj pompą Jecod lub cyrkulacyjną** | Ustawia przepływ, tryb fali albo zasilanie pompy Jecod albo **Wstrzymaj na czas karmienia**. Cora Max przy akwarium przywraca pompę, gdy karmienie się skończy. Pompy, która łączy się tylko przez Bluetooth, nie można użyć: *Tylko Bluetooth: Cora nie może jej obsłużyć z automatyzacji* |
| **Odczytaj AquaWiz teraz** | Prosi AquaWiz KH Controller o świeży odczyt. Najwyżej raz na 15 minut na AquaWiz. Reguła uruchomiona wcześniej pomija odczyt |
| **Uruchom Cora Assistant** | Uruchamia sesję głosową na każdym Cora Max w tym akwarium albo na jednym z nich. Dostępne tylko w akwarium, które ma Cora Max. Cora Max uruchamia ją tylko wtedy, gdy żądanie ma mniej niż 2 minuty |
| **Steruj gniazdem Meross** | Przełącza gniazdko listwy Meross na **Wł.** albo **Wył.**. Nie ma trybu automatycznego |
| **Steruj pompą cyrkulacyjną Hydor** | Ustawia tryb i przepływ pompy Hydor, wyłącza ją, uruchamia jej zapisany program albo wstrzymuje ją na czas karmienia. Zobacz [Hydor](/help/mobile-hydor#automations) |
| **Steruj urządzeniem EcoTech, GNC lub ATI** | Ustawia intensywność albo scenę Radion albo **Światło księżyca wł. lub wył.**. Dozuje z Versa, oznacza **pojemnik uzupełniony** (ustawia pozostałą ilość na pełny pojemnik i niczego nie dozuje, więc użyj tego w dniu uzupełnienia) albo **ustawia rozmiar pojemnika**. Przywraca dowolne z nich do harmonogramu. Dla lampy GNC: **Uruchom burzę** (od 1 do 60 minut) lub **Zatrzymaj burzę**. Dla lampy ATI Straton X wybierz lampę w kroku: przełącz na wbudowany lub zapisany harmonogram, uruchom albo zakończ **Przyciemnienie**, **Zdjęcie** lub **Ryby** na 1 do 60 minut, ustaw jasność jako % harmonogramu albo **Ustaw jej zegar**. Zobacz [Lampy ATI Straton X](/help/mobile-straton#automations-voice-activity) |
| **Wyślij mi powiadomienie** | Wysyła Ci powiadomienie z własnym **Tytułem** i **Wiadomością** |
| **Poczekaj przed następnym krokiem** | Robi przerwę przed kontynuacją |
| **Uruchom scenę** | Uruchamia scenę z wnętrza tej reguły |
| **Włącz lub wyłącz automatyzację lub scenę** | Włącza albo wyłącza inną regułę lub scenę |
| **Utwórz zadanie konserwacyjne** | Dodaje pracę do listy [konserwacji](/help/mobile-maintenance) akwarium, na przykład wymianę wkładu skrubera CO2, gdy pH spadnie poniżej wartości |

**Co może zrobić krok Red Sea.** Widać tylko to, co mają urządzenia w Twoim akwarium:

- **ReefDose:** **dozuj teraz**, **ustaw dawkę dzienną**, **harmonogram wł./wył.**, **ustaw objętość butelki**, **zresetuj głowicę** (reguła robi to najwyżej raz na 30 minut).
- **ReefRun:** **pompa wł./wył.**, **ustaw prędkość pompy** (5 do 100 %), **kontrola czujnika**, **nadmierne odpienianie i pełny kubek**, **zresetuj pompę po usterce** oraz **anuluj zatrzymanie awaryjne** (to ponownie uruchamia pompę, a reguła robi to najwyżej raz na 30 minut).
- **ReefMat:** **przewiń rolkę**, **automatyczne przewijanie**, **wznów po zacięciu**, **czujnik wyczyszczony**, **zaplanowane przewijanie**. Reguła wznawia ReefMat najwyżej raz na 30 minut.
- **ReefATO+:** **ATO: zacznij ręczne napełnianie**, **zatrzymaj napełnianie**, **automatyczne napełnianie**, **ustaw objętość zbiornika**, **usuń awarię / wznów** oraz **dolewka przez wybrany czas** (od 1 do 60 sekund, a Cora Max zatrzymuje pompę, gdy czas minie).




:::warning Dawki nie da się cofnąć i ma limit
Dawki nie wyjmiesz z akwarium. Reguła może dozować tylko z głowicy, którą zmierzono funkcją **Zmierz, aby dozować** na Cora Max. Dawkę wykonuje Cora Max przy akwarium. Każda głowica ma własny dzienny limit dla reguł, scen i Cora Assistant: **Dzienny limit dla automatyzacji i Asystenta** w głowicy Neptune DŌS (10 mL dziennie, chyba że zmienisz to w ustawieniach głowicy) oraz **Maksymalna dawka dzienna** w głowicy ReefDose. Kreator pokazuje limit, gdy dodajesz krok, a krok, który przekroczyłby limit, jest odrzucany przy wykonaniu. Nikt nie jest wtedy w pobliżu, żeby to potwierdzić.
:::

:::note Co robi Utwórz zadanie konserwacyjne
Wybierz akwarium, a potem **Istniejące zadanie** (istniejące zadanie dostaje termin na teraz) albo **Nowe zadanie** (podaj **Nazwę zadania**). Nowe zadanie jest jednorazowe, z terminem od razu, a reguła nie tworzy go ponownie, dopóki jest otwarte. Dostajesz jedno powiadomienie, a jednorazowe zadanie znika z listy, gdy je wykonasz.
:::

:::note Czekanie jest krótkie
**Poczekaj przed następnym krokiem** robi przerwę do 60 sekund, a gałąź może czekać łącznie 60 sekund. Po przerwie następny krok widzi świeże odczyty. Do dłuższego wstrzymania, na przykład pompy powrotnej wyłączonej na 30 minut podczas podmiany wody, użyj sceny z **Działaj przez** (niżej).
:::


## Sceny {#scenes}

Scena to nazwana grupa akcji, na przykład „Podmiana wody”, „Tryb zdjęć” albo „Noc”. Otwórz stronę **Sceny** i dotknij **Nowa scena**. Scena nie ma wyzwalacza. Uruchamiasz ją przyciskiem **Uruchom teraz** na liście, z wnętrza reguły przez **Uruchom scenę** albo według harmonogramu przez regułę z **O określonej godzinie**.

**Działaj przez** ustala, jak długo trwa scena: liczbę minut albo godzin albo **Aż to zmienię**. Gdy czas minie, Cora przełącza gniazda sceny z powrotem do stanu sprzed sceny. Pozostały sprzęt zostaje taki, jakim zostawiła go scena. Gdy działa scena czasowa, lista pokazuje odliczanie i przycisk **Zatrzymaj**, który kończy ją wcześniej.

Jeśli scena przełącza ważne gniazdo, na przykład grzałkę, chłodziarkę, pompę powrotną albo dolewkę, Cora pyta przed jej uruchomieniem i wymienia te kroki. Możesz to wyłączyć przełącznikiem **Pytaj przed uruchomieniem** w scenie.

Scena może wywołać inną scenę, do 3 poziomów w głąb. Cora nie uruchomi sceny, która wywołuje samą siebie, bo mogłaby się zapętlić i ciągle działać na akwarium.

Po uruchomieniu sceny zobaczysz krok po kroku, co się stało, w tym wszystko, co się nie udało albo nie wykonało.

### Wstrzymanie wszystkiego na karmienie {#pause-for-feeding}

**Jak wstrzymać wszystko na czas karmienia?** Utwórz dwie sceny i przypisz je do karmienia.

1. Utwórz scenę na początek karmienia. Ustaw **Czas działania** na kilka minut więcej, niż zwykle potrzebujesz.
2. Dodaj kroki: przełącz pompy w tryb karmienia, ustaw odpieniacz i inne gniazda, które nie mają wtedy pracować, na **Wył.** i uruchom cykl karmienia Apex, jeśli masz Apex.
3. W **Pokaż w menu Karmienie** wybierz **Start karmienia**.
4. Utwórz drugą scenę, która włącza wszystko z powrotem, i wybierz dla niej **Stop karmienia**.
5. Dotknij **Karmienie** na pulpicie, a potem sceny startowej. Po karmieniu dotknij sceny kończącej.

Scena może rozpocząć i zakończyć pauzę ReefRun (pompa wyłączona i włączona) oraz cykl karmienia Apex. To samo potrafi dla EcoTech i Hydor. Karmienie Jecod kończy się samo po ustawionym czasie.

:::warning Włącz z powrotem pompę powrotną i grzałkę
Jeśli **Start karmienia** wyłącza pompę powrotną lub grzałkę, **Stop karmienia** musi włączyć je z powrotem. Gniazdo Apex ustaw z powrotem na **Auto**. Ustaw też **Czas działania** w scenie **Start karmienia**: gdy minie, Cora sama przywraca gniazda. Pozostały sprzęt zostaje tak, jak zostawiła go scena, więc **Stop karmienia** i tak musi go ponownie uruchomić.
:::

## Sceny i automatyzacje utworzone na Cora Max {#scenes-on-cora-max}

Sceny i automatyzacje możesz też tworzyć i edytować na Cora Max. Na Cora Max **Ustawienia → Sceny** to lista scen, a **Ustawienia → Automatyzacje** to lista automatyzacji, każda z przełącznikiem, edytorem i **Historią uruchomień**. To te same sceny i automatyzacje co w telefonie, wspólne dla całego konta. Starszy Cora Max nadal uruchomi scenę utworzoną w telefonie. Edycja na urządzeniu jest jednak nowsza, więc starszy Cora Max może pokazać scenę, ale nie pozwolić jej zmienić. Wtedy edytuj ją w telefonie. Więcej w [Scenach na Cora Max](/help/max-automation) i [Automatyzacjach na Cora Max](/help/max-rules).

## Wyłączanie reguły {#turning-a-rule-off}

Każda reguła ma przełącznik. Wyłączenie reguły zachowuje jej ustawienia, co przydaje się, gdy chcesz do niej wrócić w kolejnym sezonie.

## Co zrobiła reguła {#seeing-what-a-rule-did}

Każda akcja wykonana przez regułę jest zapisywana z przyczyną **Reguła automatyzacji**. Znajdziesz go w [Dzienniku aktywności](/help/mobile-activity). Na Cora Max **Historia uruchomień** każdej automatyzacji wymienia jej uruchomienia i ile kroków się udało, nie udało albo zostało pominiętych. Zobacz [Automatyzacje na Cora Max](/help/max-rules#run-history).

Krok, który się nie powiódł albo musiałby czekać, nie zostaje w zawieszeniu. Wygasa od razu, przebieg jest zapisany jako nieudany, a Ty dostajesz powiadomienie z nazwą automatyzacji, krokiem i przyczyną. Krok nie udaje się na przykład wtedy, gdy jego urządzenie jest offline, żaden Cora Max nie może go wykonać, urządzenie go odrzuca albo nie odpowiada, albo grzałka lub chłodziarka została przełączona chwilę temu. Dla kroku na usuniętym akwarium nie dostajesz powiadomienia.
