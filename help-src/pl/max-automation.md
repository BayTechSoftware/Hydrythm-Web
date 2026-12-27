---
title: Sceny na Cora Max
description: Twórz, uruchamiaj, edytuj i usuwaj sceny na Cora Max, z Ustawienia, Sceny albo z kafelka sceny na panelu, ze wszystkimi rodzajami kroków, jakie scena może mieć.
section: Cora Max
reviewed: 2026-12-23
order: 11
group: Alerts and automation
twin: mobile-automation
---

**Scena** to zapisany zestaw akcji na sprzęcie, które działają razem, przez ustalony czas albo dopóki ich nie zatrzymasz. Na Cora Max możesz tworzyć, uruchamiać i edytować sceny. Sceny utworzone na telefonie i na Cora Max to te same sceny.

Scena nie ma wyzwalacza: uruchamiasz ją sam albo uruchamia ją automatyzacja. Reguła w rodzaju „gdy stanie się to, zrób tamto” to **automatyzacja** i te też możesz tworzyć na Cora Max. Znajdziesz je w [Automatyzacjach na Cora Max](/help/max-rules). Strona o telefonie opisuje jedno i drugie: [Automatyzacje i sceny](/help/mobile-automation).

![Lista Sceny na Cora Max, z chipem filtra dla każdego akwarium i przyciskiem Nowa scena](img/max-automation.webp "Lista Sceny filtrowana według akwarium. Gdy nie ma jeszcze scen, lista o tym mówi i proponuje Nowa scena.")

## Gdzie są sceny {#where-to-find-scenes}

**Ustawienia → Sceny** otwiera listę wszystkich scen ze wszystkich akwariów. Jeśli masz więcej niż jedno akwarium, jest chip filtra dla każdego z nich, a także **Wszystkie akwaria**. Obok jest kafelek **Automatyzacje**, czyli lista automatyzacji, a nie scen.

Dotknij sceny, żeby ją edytować, albo dotknij **Nowa scena**, żeby utworzyć nową. Jeśli masz więcej niż jedno akwarium i nie wybrano filtra, Cora Max zapyta **Dla którego akwarium jest ta scena?**

## Tworzenie sceny {#building-a-scene}

**Jak uruchomić Cora Assistant z automatyzacji?** Dodaj do sceny lub automatyzacji krok **Uruchom Cora Assistant**: uruchamia on sesję głosową na Twoim Cora Max.

![Pusty formularz Nowa scena na Cora Max](img/max-scene-builder.webp "Nowa scena: nazwa, Stałe albo Czasowe, Pytaj przed uruchomieniem, a potem Dodaj krok.")

1. Wpisz **Nazwę sceny**.
2. Dotknij **Dodaj krok** i wybierz, co robi ten krok. Widzisz rodzaje sprzętu, które ma którekolwiek akwarium na tym Cora Max. W kroku dla urządzenia wybierasz urządzenie ze wszystkich tych akwariów, wymienione pod nazwą każdego z nich, więc jedna scena może używać kilku akwariów. Jeśli któregoś akwarium nie da się odczytać, Cora Max mówi *Nie udało się sprawdzić: <akwarium>.* i pokazuje **Spróbuj ponownie**. Rodzaje kroków to:
   - **Steruj sprzętem Apex**: przełącz gniazdo Neptune Apex na **WŁ.**, **WYŁ.** albo **AUTO**.
   - **Steruj sprzętem Red Sea**: wybierz **Urządzenie Red Sea** i co **Wykonaj**. Zobacz listę niżej.
   - **Steruj pompą Jecod lub cyrkulacyjną**: ustaw przepływ, tryb fali albo częstotliwość pompy Jecod, włącz ją lub wyłącz albo **Wstrzymaj na czas karmienia**. Cora Max przy akwarium przywraca pompę, gdy karmienie się skończy. Pompy, która łączy się tylko przez Bluetooth, nie można użyć w scenie ani w automatyzacji.
   - **Rozpocznij lub zakończ cykl karmienia Apex**: wybierz **Cykl** (Karmienie A, B i tak dalej) i **Rozpocznij cykl karmienia** albo **Zakończ teraz cykl karmienia**. Timer karmienia prowadzi Apex i sam wznawia pracę.
   - **Uruchom test Trident**: alkaliczność, test łączony lub biogeny. Każde uruchomienie zużywa odczynnik.
   - **Dozuj z głowicy DŌS**: wybierz **Głowica DŌS** i **Co zrobić**: **Dozuj teraz** (z ilością), **Wstrzymaj harmonogram głowicy**, **Wznów harmonogram głowicy** albo **Ustaw objętość pojemnika** (objętość w pojemniku teraz i opcjonalnie jego rozmiar).
   - **Poczekaj przed następnym krokiem**: przerwa do 60 sekund. Scena może czekać łącznie 60 sekund.
   - **Wyślij mi powiadomienie**: powiadomienie do Ciebie, z opcjonalnym **Tytułem** i **Wiadomością**.
   - **Uruchom Cora Assistant**: uruchamia sesję głosową na **Każdy Cora Max w tym akwarium** albo na **Ten Cora Max**. Dostępne tylko w akwarium, które ma Cora Max, a Cora Max uruchamia ją tylko wtedy, gdy żądanie ma mniej niż 2 minuty.
   - **Odczytaj AquaWiz teraz**: prosi AquaWiz KH Controller o świeży odczyt, tak samo jak **Odczytaj teraz** na jego stronie. Odczytuje najwyżej raz na 15 minut na AquaWiz. Scena lub automatyzacja uruchomiona wcześniej pomija odczyt.
   - **Uruchom scenę**: uruchom z wnętrza tej sceny inną scenę.
   - **Włącz lub wyłącz automatyzację lub scenę**: włącz albo wyłącz inną automatyzację lub scenę.
   - **Utwórz zadanie konserwacyjne**: dodaj pracę do listy konserwacji akwarium. Podaj **Nazwę zadania** albo ustaw istniejące zadanie jako do wykonania.
   - **Steruj gniazdem Meross**: wybierz **Gniazdo** i ustaw je na **Wł.** albo **Wył.**. Nie ma trybu automatycznego.
   - **Steruj pompą cyrkulacyjną Hydor**: ustaw tryb i przepływ, wyłącz, uruchom zapisany program albo wstrzymaj na czas karmienia.
   - **Steruj urządzeniem EcoTech**: intensywność lub scena Radion, **Radion: światło księżyca wł. lub wył.**, dawka Versa, **Versa: pojemnik uzupełniony** (ustawia pozostałą ilość na pełny pojemnik i niczego nie dozuje, więc użyj tego w dniu uzupełnienia), **Versa: ustaw rozmiar pojemnika** albo powrót do harmonogramu.
   - **Steruj lampą GNC**: **GNC: uruchom burzę** (od 1 do 60 minut) lub **GNC: zatrzymaj burzę**.
   - **Steruj lampą ATI Straton X**: wybierz lampę, a potem **ATI: włącz Przyciemnienie, Zdjęcie lub Ryby** (od 1 do 60 minut), **ATI: wróć do harmonogramu**, **ATI: użyj harmonogramu** (wbudowany lub zapisany), **ATI: ustaw jasność** albo **ATI: ustaw jej zegar** (Cora Max ustawia lampie jej własny czas i strefę).
3. W ten sam sposób dodaj kolejne kroki. Możesz zmieniać ich kolejność albo je usuwać. Krok, którego ten ekran nie potrafi edytować, ma oznaczenie **Nieedytowalne tutaj**. Edytuj go na telefonie.
4. Wybierz, jak długo scena działa. **Czasowe** działa przez liczbę minut ustawioną w **Czas trwania (minuty)**, od 1 do 1440. **Stałe** działa, dopóki jej nie zatrzymasz. Gdy scena czasowa się kończy, Cora przełącza jej gniazda z powrotem do stanu sprzed sceny. *Na koniec przywracane są tylko kroki gniazd.*
5. Zostaw **Pytaj przed uruchomieniem** włączone, chyba że masz pewność, że scena nigdy nie dotyka niczego, co wymaga drugiego spojrzenia.
6. Dotknij **Zapisz**.

**Co może zrobić krok Red Sea.** Widać tylko to, co mają urządzenia w Twoim akwarium:

- **ReefDose:** **dozuj teraz**, **ustaw dawkę dzienną**, **harmonogram wł./wył.**, **ustaw objętość butelki**, **zresetuj głowicę** (reguła robi to najwyżej raz na 30 minut).
- **ReefRun:** **pompa wł./wył.**, **ustaw prędkość pompy** (5 do 100 %), **kontrola czujnika**, **nadmierne odpienianie i pełny kubek**, **zresetuj pompę po usterce** oraz **anuluj zatrzymanie awaryjne** (to ponownie uruchamia pompę, a reguła robi to najwyżej raz na 30 minut).
- **ReefMat:** **przewiń rolkę**, **automatyczne przewijanie**, **wznów po zacięciu**, **czujnik wyczyszczony**, **zaplanowane przewijanie**. Reguła wznawia ReefMat najwyżej raz na 30 minut.
- **ReefATO+:** **ATO: zacznij ręczne napełnianie**, **zatrzymaj napełnianie**, **automatyczne napełnianie**, **ustaw objętość zbiornika**, **usuń awarię / wznów** oraz **dolewka przez wybrany czas** (od 1 do 60 sekund, a Cora Max zatrzymuje pompę, gdy czas minie).


:::note Dawki w scenie
Głowica Neptune DŌS jest krokiem sceny: użyj **Dozuj z głowicy DŌS**. Krokiem jest też **ReefDose: dozuj teraz**, który ma własne pole **Maks. na dawkę (ml)**. Zostaw je puste, a limit wyniesie 10 mL. Dawka powyżej tego limitu jest odrzucana, nigdy zmniejszana.

Każda głowica dozująca ma też własny dzienny limit dla scen, automatyzacji i Cora Assistant, stosowany podczas uruchamiania sceny: **Dzienny limit dla automatyzacji i Asystenta** w głowicy DŌS (10 mL dziennie, chyba że zmienisz to w ustawieniach głowicy) oraz **Maksymalna dawka dzienna** w głowicy ReefDose. Krok, który przekroczyłby limit swojej głowicy, jest odrzucany. W każdej scenie, która dozuje, zostaw **Pytaj przed uruchomieniem** włączone.
:::


### Wstrzymanie wszystkiego na karmienie {#pause-for-feeding}

**Jak wstrzymać wszystko na czas karmienia?** Utwórz dwie sceny i przypisz je do karmienia.

1. Utwórz scenę na początek karmienia. Ustaw ją jako **Czasowe**, na kilka minut dłużej, niż zwykle potrzebujesz.
2. Dodaj kroki: przełącz pompy w tryb karmienia, ustaw odpieniacz i inne gniazda, które nie mają wtedy pracować, na **Wył.** i uruchom cykl karmienia Apex, jeśli masz Apex.
3. W **Pokaż w menu karmienia** wybierz **Start karmienia**.
4. Utwórz drugą scenę, która włącza wszystko z powrotem, i wybierz dla niej **Stop karmienia**.
5. Przesuń palcem w górę na panelu i dotknij sceny startowej. Po karmieniu dotknij sceny kończącej.

Scena może rozpocząć i zakończyć pauzę ReefRun (pompa wyłączona i włączona) oraz cykl karmienia Apex. To samo potrafi dla EcoTech i Hydor. Karmienie Jecod kończy się samo po ustawionym czasie.

:::warning Włącz z powrotem pompę powrotną i grzałkę
Jeśli **Start karmienia** wyłącza pompę powrotną lub grzałkę, **Stop karmienia** musi włączyć je z powrotem. Gniazdo Apex ustaw z powrotem na **Auto**. Scenę **Start karmienia** zostaw jako **Czasowe**: gdy czas minie, Cora sama przywraca gniazda. Pozostały sprzęt zostaje tak, jak zostawiła go scena, więc **Stop karmienia** i tak musi go ponownie uruchomić.
:::

## Uruchamianie sceny {#running-a-scene}

Sceny widać na panelu jako kafelki. Dotknij **Uruchom**, żeby uruchomić scenę.

Jeśli scena pyta przed uruchomieniem, Cora Max najpierw wymienia, co zamierza zrobić, po jednej linijce na krok. Przeczytaj to, a potem uruchom scenę albo anuluj.

Gdy działa scena czasowa, jej kafelek odlicza czas do końca i pokazuje **Zatrzymaj**, jeśli chcesz ją zakończyć wcześniej. Kafelek sceny stałej pokazuje, że działa, dopóki nie dotkniesz **Zatrzymaj**. Gdy scena się kończy albo ją zatrzymasz, kafelek pokazuje **Przywracanie…**, a Cora w tym czasie przywraca sprzęt.

Uruchomienie i zatrzymanie sceny idzie przez Cora Cloud, jak każde inne polecenie. Wynik znajdziesz w [Dzienniku aktywności](/help/max-activity).

Scenę możesz też uruchomić głosem: *"Uruchom scenę podmiana wody."* Blokada rodzicielska blokuje to jak każde inne sterowanie. Inaczej użyj kafelka, **Ustawienia → Sceny** albo telefonu.

Jeśli scena nie chce się uruchomić albo zatrzymać, zajrzyj do [Rozwiązywania problemów](/help/troubleshooting).

:::note Blokada rodzicielska obejmuje też sceny
Gdy [Blokada rodzicielska](/help/max-settings#child-lock) zablokowała ekran, nie uruchomisz z niego, nie zatrzymasz ani nie edytujesz sceny, tak jak każdego innego elementu sterowania.
:::

Krok, który się nie powiódł albo musiałby czekać, nie zostaje w zawieszeniu. Wygasa od razu, przebieg jest zapisany jako nieudany, a Ty dostajesz powiadomienie z nazwą automatyzacji, krokiem i przyczyną. Krok nie udaje się na przykład wtedy, gdy jego urządzenie jest offline, żaden Cora Max nie może go wykonać, urządzenie go odrzuca albo nie odpowiada, albo grzałka lub chłodziarka została przełączona chwilę temu. Dla kroku na usuniętym akwarium nie dostajesz powiadomienia.

## Edytowanie i usuwanie sceny {#editing-or-deleting-a-scene}

Żeby zmienić scenę, otwórz ją z **Ustawienia → Sceny** albo przytrzymaj jej kafelek na panelu. Zmień, co trzeba, i dotknij **Zapisz**. Żeby ją usunąć, dotknij **Usuń scenę**. Nie da się tego cofnąć.

:::note Starszy Cora Max uruchomi scenę, ale jej nie zmieni
Starsze wersje Cora Max nadal pokazują i uruchamiają każdą scenę, ale nie mogą jej zmienić. Zaktualizuj Cora Max ([Aktualizacje i odzyskiwanie](/help/max-updates)) albo edytuj scenę na telefonie.
:::
