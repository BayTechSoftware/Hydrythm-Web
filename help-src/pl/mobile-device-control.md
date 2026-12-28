---
title: Sterowanie sprzętem
description: Otwórz stronę urządzenia, żeby zobaczyć jego stan na żywo i przełączać gniazda, pompy, głowice dozujące i testery, marka po marce.
section: Cora Mobile
reviewed: 2026-12-27
order: 13
group: Equipment
twin: max-device-control
---

Na własnej stronie urządzenia zobaczysz jego stan na żywo i zmienisz to, co robi. Otworzysz ją z **Urządzenia** → dotknij urządzenia albo dotknij jego kafelka na panelu.

![Strona ReefATO+ w Cora Mobile](img/mobile-device-detail.webp "Stan, dzisiejsze odczyty i poziom wody, a pod nimi wyciek, dolewki i pompa.")

Każda strona urządzenia jest ułożona tak samo. Na górze są nazwa i szczegóły, potem rząd odczytów na żywo, stan, który zgłasza urządzenie, i jego elementy sterowania. Menu z trzema kropkami w prawym górnym rogu ma **Zmień nazwę**, **Alerty**, **Ustawienia** i **Usuń urządzenie**, pokazując tylko to, co urządzenie obsługuje. **Alerty** ustawiają progi alertów tego urządzenia, tak jak opisują [Materiały eksploatacyjne](/help/mobile-consumables). Akwarium, do którego należy, i jego połączenie są w **Ustawienia**. Jak w ogóle dodać urządzenie, opisuje [Podłączanie sprzętu](/help/mobile-connections).

Przejdź do swojego sprzętu: [Neptune Apex](#neptune-apex) · [Trident](#trident) · [DŌS](#dos) · [Red Sea](#red-sea) · [ReefDose](#reefdose) · [ReefRun](#reefrun) · [ReefMat](#reefmat) · [ReefATO+](#reefato) · [Alerty dozownika](#doser-alerts) · [Jecod](#jecod) · [AquaWiz](#aquawiz)

:::warning Te przyciski działają na pracujący sprzęt
Nie ma podglądu ani cofania. Niektóre elementy sterowania najpierw proszą o potwierdzenie.
:::

## Co się dzieje, gdy wysyłasz polecenie {#what-happens-when-you-send-a-command}

Polecenie nie zawsze przechodzi. Cora mówi, która z czterech rzeczy się stała:

| Wynik | Znaczenie |
|---|---|
| **Potwierdzono** | Sprzęt przyjął zmianę i zgłosił nowy stan |
| **Niepotwierdzone** | Polecenie wyszło, ale nic nie odpowiedziało. **Oznacza to „nie wiemy”. Nie oznacza, że zadziałało.** Sprawdź stan samego urządzenia |
| **Odmówiono** | Coś je odrzuciło (reguła bezpieczeństwa, blokada albo sam sprzęt) albo żadne urządzenie Cora nie przejęło go na czas. Zostało anulowane i nic się nie wykonało |
| **Bez zmian** | Sprzęt był już ustawiony tak, jak prosisz |

Każdy wynik jest zapisywany w [Dzienniku aktywności](/help/mobile-activity), razem z tym, co go spowodowało.

Bez Cora Max przy akwarium sprzęt Neptune Apex, Red Sea i Jecod działa tylko lokalnie: żeby wysłać polecenie, telefon musi być w tej samej sieci (albo w zasięgu Bluetooth). Z Cora Max przy akwarium Cora Mobile wysyła polecenie przez ten Cora Max, nawet gdy jesteś poza domem.

## Trwa teraz {#running-now}

Dopóki coś trwa, w nagłówku pulpitu widać plakietkę **Trwa teraz**: tryb karmienia, scenę z czasem albo dozowanie. Stuknij ją, żeby otworzyć arkusz z wierszem dla każdego trwającego zadania i jego zegarem. Tam, gdzie Cora potrafi zatrzymać taki rodzaj zadania, wiersz ma przycisk **Zatrzymaj**. Po stuknięciu zmienia się w **Zatrzymano**, a gdy urządzenie nie potwierdziło, w pomarańczowe **Niepotwierdzone**. Karmienie uruchomione poza Corą nie pokazuje plakietki.

## Neptune Apex {#neptune-apex}

![Strona Apex w Cora Mobile z jego stanem, modułami Trident i Mapowaniem parametrów](img/mobile-apex.webp "Strona Apex: Stan, Moduły i Mapowanie parametrów.")

Strona Apex pokazuje stan kontrolera, a potem **Moduły** i **Mapowanie parametrów**. Menu z trzema kropkami ma **Zmień nazwę**, **Ustawienia** i **Usuń urządzenie**.

- **Moduły** wymieniają każdy zamontowany Trident i DŌS. Dotknij jednego, żeby otworzyć jego stronę.
- W **Mapowaniu parametrów** wybierasz, co dostarcza każda sonda. Sondy zgłaszają się do Cory jako źródła, które możesz umieścić na panelu. Zobacz [Mapowanie parametrów i sondy](/help/mobile-probes).
- **Akwaria**, w **Ustawienia** w menu, pokazują, które akwaria obsługuje Apex. Dotknij **Zmień**, żeby je edytować.
- **Gniazda** przełączasz między **AUTO**, **WYŁ.** i **WŁ.** widżetem **Gniazdo** na panelu. AUTO oddaje sterowanie programowi Apex. Zobacz [Rodzaje widżetów](/help/mobile-widgets#outlet).
- **Wyłącz na N min.** W arkuszu gniazda **Wyłącz na 30 min** wyłącza gniazdo od razu, a Cora włącza je z powrotem, gdy czas minie. Wybierz 1, 5, 10, 15, 20, 30, 45, 60, 90 albo 120 minut przyciskami **Krócej** i **Dłużej**. Cora mówi *Wyłączone. Cora włączy je z powrotem za 30 min.* Jeśli nie udało się ustawić licznika albo żaden Cora Max online nie może włączyć gniazda z powrotem, mówi o tym, a Ty włączasz je samodzielnie. Przycisk nie jest oferowany, gdy gniazdo jest już wyłączone, a każde późniejsze polecenie dla gniazda anuluje licznik.

Twój Apex dalej realizuje własny program. Cora zmienia gniazdo tylko wtedy, gdy o to poprosisz.

## Trident {#trident}

Strona Trident pokazuje bieżący stan testu oraz poziom odczynników i wody odpadowej. Możesz stąd uruchomić test.

Możesz też ustawić alert dla pozostałych testów i dla butelki odpadów, żeby Cora ostrzegła Cię, zanim skończy się odczynnik albo butelka się zapełni. Zobacz [Materiały eksploatacyjne](/help/mobile-consumables).

## DŌS {#dos}

![Strona DŌS z informacją, że DŌS nie odpowiada na AquaBus, z ostatnim zapasem, dzisiejszą dawką i planem dziennym](img/mobile-dos.webp "DŌS poza AquaBus: strona pokazuje ostatnie znane wartości i kartę Wymaga uwagi.")

DŌS QD działa dokładnie tak jak DŌS i wszystko tutaj dotyczy obu. Gdy Cora Max odczytuje Twój Apex, głowice dozujące pojawiają się na stronie DŌS. Nigdy nie pojawiają się na liście gniazd.

Każda głowica dozująca pokazuje, co dozuje, swój harmonogram, ile dozowała dziś i ile zostało w pojemniku. Pokazuje też **Zasięg**, czyli na ile dni to wystarczy przy obecnym tempie.

Jeśli DŌS przestanie odpowiadać na AquaBus, jego strona pokazuje **Poza magistralą** i kartę **Wymaga uwagi**. Wartości na stronie to wtedy ostatnie zgłoszone, a nie to, co dzieje się teraz. Sprawdź kabel AquaBus modułu i Apex.

Dla każdej głowicy możesz:

- **Wstrzymaj** i **Wznów** jej harmonogram
- **Napełnij**, żeby powiedzieć Corze, że pojemnik znów jest pełny, albo ustawić, ile w nim jest (**Całkowita objętość** to rozmiar pojemnika, **Pozostała objętość** to to, co jest w nim teraz, a **Pełny** ustawia jedno na drugie)
- **Dozuj teraz**, żeby podać ręcznie odmierzoną dawkę

:::note Harmonogramy edytuj w Apex Fusion
Cora pokazuje harmonogram i śledzi, co zostało zdozowane, ale nie zmienia harmonogramu. Harmonogram, szybkość dozowania i liczbę dawek edytujesz w aplikacji Apex Fusion. Wstrzymywanie, napełnianie i dozowanie ręczne działają tutaj.
:::

:::note Zmierz głowicę, zanim zaczniesz dozować ręcznie
Cora nie zadozuje ręcznie z głowicy, dopóki nie zostanie zmierzona. **Zmierz, aby dozować** i **Zmierz ponownie** są na Cora Max, który dozuje dla tego akwarium. Cora uruchamia głowicę na dwadzieścia sekund, Ty mierzysz, ile wypłynęło, a Cora wylicza prawdziwe tempo głowicy. Jeden pomiar działa dla każdego Cora Max i Cora Mobile. Zmierz każdą głowicę raz i ponownie po wymianie wężyka.
:::

:::warning DŌS dozuje dalej, gdy pojemnik jest pusty
Urządzenie nie ma czujnika poziomu i samo się nie zatrzyma. Ustaw alert uzupełnienia dla każdej głowicy w **Alerty** w menu z trzema kropkami na stronie DŌS, żeby Cora ostrzegła Cię, zanim pojemnik wyschnie. Zobacz [Alerty dozownika](#doser-alerts).
:::

Sekcja **Zużycie** na stronie DŌS działa jak w ReefDose: **Użyj dozownika do śledzenia zużycia** to jeden przełącznik dla całego DŌS, a każda głowica ma własny produkt w **Liczy się jako**. Reef Buddy liczy dzienną objętość zaprogramowaną dla głowicy, a nie to, co podała dziś do tej pory. Głowica z wyłączonym harmonogramem albo używana do dolewki, podmian wody lub karmienia nie jest liczona. Zobacz [Zużycie](/help/mobile-dosing#consumption).

### Gdy głowica może nadal dozować {#dos-held-head}

Po ręcznym dozowaniu Cora Max zatrzymuje głowicę i sprawdza, czy się zatrzymała. Jeśli nie może tego potwierdzić, mówi o tym czerwony baner: *Cora nie mogła potwierdzić, że Jod zatrzymała się po ręcznym dozowaniu, więc może nadal dozować. Otwórz teraz Apex Fusion i ustaw głowicę z powrotem na Auto. Cora wciąż próbuje ją zatrzymać.* Dostajesz też jedno krytyczne powiadomienie, *Jod: może nadal dozować*. Otwórz Apex Fusion i ustaw głowicę z powrotem na Auto. Gdy nie jest już na Manual On, usuń ostrzeżenie przyciskiem na banerze i potwierdź **Usunąć ostrzeżenie dla Jod?** Cora przestaje wtedy próbować, a do Apexa nic nie jest wysyłane. W telefonie prośba idzie przez Cora Max akwarium: *Poproszono Cora Max o usunięcie ostrzeżenia. Zniknie tutaj, gdy Cora Max to zrobi.*

Poza siecią Apexa **Napełnij** oraz **Wstrzymaj** lub **Wznów** też idą przez Cora Max akwarium, a Cora odczytuje wynik z powrotem. Obok widać *Cora Max ostatnio odpowiedział o 14:05.* Gdy to dawno, dochodzi *Może teraz nie odpowiadać, więc zmiana wysłana teraz może poczekać lub zostać anulowana.*

### Do czego służy każda głowica {#dos-head-use}

Nadaj każdej głowicy przeznaczenie, żeby Cora wiedziała, co robi, i poprawnie o niej mówiła. Możliwości to **Suplement**, **Podmiana wody: nowa słona woda wchodzi**, **Podmiana wody: stara woda wychodzi**, **Kalkwasser**, **Reaktor wapniowy**, **Pokarm**, **Dolewka** i **Inne**. Ustaw to w **Używana do** w ustawieniach głowicy.

Dwa przeznaczenia do podmiany wody działają w **parach**. Ustaw **Sparowana głowica** jednej głowicy na głowicę, która przenosi wodę w drugą stronę, a Cora potraktuje je jako jedną parę do podmiany wody.

Pojemnik może mieć do 1000 L, przy każdym przeznaczeniu. Sam Apex liczy tylko do 150 L, więc powyżej tego Cora sama śledzi pojemnik na podstawie tego, co dozuje głowica. Wpisz **Całkowitą objętość** przy konfiguracji. Cora też od czasu do czasu zeruje własny licznik Apex, a Dziennik aktywności pokazuje to jako *Własny licznik Apex zresetowano do 150 L*.

Każda głowica poza Suplementem i Pokarmem ma też limit **Największa dawka ręczna**, żeby literówka nie zamieniła dawki ręcznej w coś znacznie większego, niż chodziło. Głowice Suplement i Pokarm zachowują zamiast tego mały, stały limit. Gdy ten limit jest ustawiony, głowica może mieć też **Dzienny limit dla automatyzacji i Asystenta**, który zastępuje domyślne 10 mL dziennie.

## Red Sea ReefBeat {#red-sea}

Każde urządzenie Red Sea ma stronę dopasowaną do tego, co robi:

| Urządzenie | Strona pokazuje | Możesz |
|---|---|---|
| [ReefDose](#reefdose) | Każdą głowicę, jej pojemnik i to, co dozowała | Dozować, zmienić dawkę dzienną |
| [ReefRun](#reefrun) | Prędkość i stan pompy powrotnej i pompy odpieniacza | Zmienić prędkość, przełączyć pompę |
| [ReefMat](#reefmat) | Pozostałą rolkę, w dniach i metrach | Przesunąć matę, ustawić **Ustawienia ReefMat**, zarejestrować nową rolkę |
| [ReefATO+](#reefato) | Poziom w zbiorniku i aktywność dolewki | Ustawić alert zbiornika |



Gdy jesteś poza siecią urządzenia, Cora Mobile wysyła polecenia Red Sea przez Cora Max przy akwarium. Jeśli żaden Cora Max nie może tego zrobić, strona o tym mówi i nic nie jest wysyłane.

## ReefDose {#reefdose}

![Strona ReefDose 4 w Cora Mobile](img/mobile-reefdose.webp "Stan, głowice i dzisiejsza suma, Używaj dozownika do zużycia, a pod nimi każda głowica dozująca.")

Dla każdej głowicy możesz ustawić **Dawka dzienna** i **Pozostało w butelce**, uruchomić **Dozuj teraz** i **Aktywuj harmonogram**. Alerty uzupełnienia ustawiasz dla każdej głowicy pozycją **Alerty** w menu z trzema kropkami, tak jak opisują [Alerty dozownika](#doser-alerts). Gdy głowica ma produkt w **Liczy się jako**, **Otwórz kartę produktu** przy głowicy prowadzi do strony tego produktu.

Każda głowica ma **Maksymalną dawkę dzienną**, na początku 300 mL na dobę. Ogranicza ona, ile mogą w ciągu doby dozować automatyzacje, Asystent, głos i ustawiona przez Ciebie dawka dzienna. Stuknij kafelek **Maksymalna dawka dzienna**, wpisz mL na dobę (więcej niż 0, do 10 000) i zapisz albo stuknij **Użyj domyślnej**. Powyżej limitu Cora mówi *40 mL przekracza maksymalną dawkę dzienną 30 mL tej głowicy. Najpierw podnieś maksymalną dawkę dzienną w ustawieniach tej głowicy.* Pozostałe dozowniki dzielą to ustawienie. Versa startuje od 500 mL. Neptune DŌS zachowuje własny **Dzienny limit dla automatyzacji i Asystenta**, na początku 10 mL.

Sekcja **Dozowanie** pokazuje **Nadchodzące dawki**, to, co każda głowica dozowała dziś (**Dozowano dziś do tej pory**), oraz **Dozowane na głowicę** za **Ostatnie 7 dni** albo **Łącznie**. Cora odczytuje to, gdy Cora Max albo Twój telefon jest w Twojej sieci domowej.


## ReefRun {#reefrun}

ReefRun steruje pompami powrotnymi i pompami odpieniaczy. To nie jest pompa cyrkulacyjna. Możesz zmienić prędkość pompy, włączyć ją albo wyłączyć i dostosować ustawienia odpieniacza.


## ReefMat {#reefmat}

Strona ReefMat pokazuje, ile zostało rolki, w dniach i metrach. Dotknij **Przewiń teraz**, żeby ręcznie przesunąć matę. Cora najpierw zapyta **Przewinąć matę teraz?** Możesz też ustawić alert uzupełnienia rolki.

Otwórz **Ustawienia** w menu z trzema kropkami i dotknij **Ustawienia ReefMat**:

- **Zaplanowane przewijanie** włącza przewijanie o stałych porach, niezależne od czujnika automatycznego przewijania, który już jest na stronie. Włącz go i ustaw, jak często i o ile ma przesuwać matę każde przewinięcie.
- **Model ReefMat** i **Pozycja silnika** (**Lewa** albo **Prawa**) mówią Corze, jakie masz urządzenie i w jakim ułożeniu.

Po założeniu nowej rolki daj znać Corze przez **Nowa rolka**: podaj jej grubość, a jeśli znasz, także średnicę zewnętrzną. **Przewiń teraz** przesuwa tylko już założoną matę.

## ReefATO+ {#reefato}

Strona ReefATO+ pokazuje poziom w zbiorniku i ostatnie dolewki. Alert zbiornika ustawisz pozycją **Alerty** w menu z trzema kropkami. Cora szacuje, na ile dni wystarczy zbiornik, na podstawie ostatniego zużycia na dolewkę, a o to też możesz zapytać Asystenta.

### Dolewka czasowa {#reefato-timed}

Obok **Uruchom dolewkę** i **Zatrzymaj dolewkę** jest dolewka czasowa. Ustaw od 1 do 60 sekund (na początku 10) i stuknij **Dolej przez 10 s**. Cora pyta **Uruchomić dolewkę czasową?**: *Woda RO/DI płynie do zbiornika przez 10 s, potem Cora Max zatrzymuje pompę.* Potem mówi *Dolewka przez 10 s. Cora Max zatrzyma pompę, gdy czas minie.* Dolewka czasowa zawsze idzie przez Cora Max akwarium i internet, więc jeden musi być online. Jeśli żadnego nie ma, Cora mówi *Dolewka czasowa działa przez internet, a Cora nie mogła się połączyć. Nic nie uruchomiono.* Gdy jedna trwa, druga mówi *Na tym ReefATO+ trwa już dolewka czasowa. Nic nowego nie uruchomiono.* Dziennik aktywności pokazuje **Dolewka czasowa**.

Strona wymienia też każdy odczyt, który podaje urządzenie, a każdy można użyć w regule. Surowy odczyt wycieku nazywa się **Surowy odczyt czujnika wycieku ATO** i nie jest traktowany jak czujnik wycieku.

## Gdy urządzenie Red Sea samo się zatrzyma {#red-sea-stops}

Urządzenie może samo się zatrzymać. Pompa ReefRun robi to na przykład wtedy, gdy kubek odpieniacza się zapełni. Wtedy strona mówi dlaczego i proponuje rozwiązanie:

| Urządzenie | Strona pokazuje | Dotknij |
|---|---|---|
| ReefRun | Która pompa stanęła i dlaczego, na przykład *Pełny kubek. Opróżnij go, a potem wznów.* | **Wznów** |
| ReefRun albo ReefMat | **Zatrzymanie awaryjne** | **Usuń stan awaryjny** |
| ReefMat | **Mata zablokowana**, **Błąd instalacji** albo **Błąd konfiguracji** | **Wznów** |
| ReefMat | *Załaduj nową rolkę, a potem potwierdź to w aplikacji Red Sea.* | **Nowa rolka już załadowana** |
| ReefMat | **Czujnik wymaga wyczyszczenia** | **Czujnik wyczyszczony** |
| ReefDose | **Awaria głowicy**, z nazwą głowicy | **Resetuj** |
| ReefATO+ | **Usuń awarię** | **Wznów** |

Niektóre z nich najpierw proszą o potwierdzenie. Poza siecią urządzenia idą przez Cora Max przy akwarium, tak jak opisuje [Red Sea ReefBeat](#red-sea).

## Alerty dozownika {#doser-alerts}

DŌS i ReefDose mają alerty na własnej stronie. Zakładka **Reguły** w [Progach alertów](/help/mobile-alerts) ma po jednym wierszu na dozownik, który ją otwiera, a przycisk **Otwórz dozownik** przy alercie dozownika też Cię tu przenosi.

Na stronie DŌS dotknij **Alerty** w menu z trzema kropkami. Arkusz wymienia każdą głowicę i dla każdej możesz ustawić:

- *[głowica] · pozostałe dni*, na przykład *Jod · pozostałe dni*: dostajesz alert, gdy zapasu jest na mniej dni niż ta liczba
- *[głowica] · pozostało*: dostajesz alert, gdy w pojemniku zostanie mniej niż ta ilość
- **Pozostałe miejsce w zbiorniku odpadów**, dla głowicy, która odbiera starą wodę: dostajesz alert, gdy zbiornik odpadów się zapełnia
- **Alerty o pominiętej dawce**: przełącznik, który informuje, gdy głowica pominie zaplanowaną dawkę

Każdy próg ma własny przełącznik, więc możesz jeden wyłączyć i zachować jego wartość. Gdy skończysz, dotknij **Zapisz**.

Na stronie ReefDose dotknij **Alerty** w menu z trzema kropkami. Każda głowica ma własny próg pozostałych dni i przełącznik.

Wartości domyślne i inne materiały eksploatacyjne opisują [Materiały eksploatacyjne](/help/mobile-consumables).

## Pompy Jecod / Jebao {#jecod}

Strona pompy pokazuje bieżący wzór fali (tryb) i intensywność, a Ty możesz zmienić oba. Każda strona pompy cyrkulacyjnej w Cora Mobile (Jecod i Hydor) ma ten sam układ: stan w wierszu tytułu, obok nazwy pompy, potem górna karta z przełącznikiem zasilania i **Karmienie**, a potem przełącznik z **Ręcznie** i **Harmonogram** oraz karta dla każdego z nich. Przełącznik oznacza działający tryb napisem *· działa*, a strona otwiera się na nim.

Każda zmiana harmonogramu przechodzi przez edytor harmonogramu i nic nie jest wysyłane, dopóki nie dotkniesz tam **Zastosuj**. Układanie programu dnia, jego kopiowanie z innych pomp lub na inne pompy, zapisywanie i udostępnianie opisują [Harmonogramy sprzętu](/help/mobile-schedules).

Jeśli pompa należy do grupy, strona pokazuje jej rolę, na przykład **Prowadzi grupę**, **Podąża: zgodnie** albo **Podąża: przemiennie**.

### Przerwa na karmienie {#jecod-feeding}

Przerwę na karmienie uruchomisz w **Karmienie** na stronie pompy: dotknij **5**, **10**, **15** lub **30** min. Niektóre pompy same kończą przerwę, a strona pokazuje wtedy *Pompa zakończy to sama.*

:::warning Podczas przerwy na karmienie nie zamykaj strony pompy
Niektóre pompy same nie kończą karmienia, a strona o tym mówi. Dla nich i dla każdej pompy na harmonogramie Cora Mobile przywraca wzór fali i harmonogram tylko wtedy, gdy strona pompy pozostaje otwarta. Jeśli wyjdziesz ze strony, pompa zostaje zatrzymana w trybie karmienia albo poza harmonogramem, dopóki znów czegoś nie zmienisz albo nie dotkniesz **Harmonogram**.
:::

Jeśli w Twoim domu jest Cora Max, to on kończy karmienie i przywraca pompę do jej programu po upływie czasu, nawet gdy Cora Mobile jest zamknięty. Ostrzeżenie powyżej dotyczy wtedy tylko sytuacji bez Cora Max.

Pompa Bluetooth musi być w zasięgu telefonu, żeby uruchomić karmienie, a pompa sieciowa musi być w Twojej sieci.

### Sprawdzanie awarii {#jecod-fault-checks}

**Sprawdzanie awarii** ustala, jak często Cora ponownie odczytuje pompę, żeby ostrzec Cię o awarii, na przykład zablokowanej pompie albo pracy na sucho. Jeśli to wyłączysz, te ostrzeżenia dla tej pompy przestaną przychodzić. Sprawdzanie awarii wymaga Cora Max przy akwarium. Twój wybór zostaje zapisany, a sprawdzanie zaczyna się, gdy taki Cora Max zostanie dodany. **Użyj tego dla każdej pompy w tym akwarium** kopiuje to ustawienie do wszystkich.

### Praca w przeciwfazie do innej pompy {#jecod-anti-sync}

W edytorze harmonogramu **Przeciwfaza z** wczytuje dzień innej pompy Jecod z tego samego akwarium do edytora tej pompy, z odwróconą każdą prędkością: 30 % tam staje się 70 % tutaj. Okresy zatrzymania i karmienia zostają bez zmian. Wybierz drugą pompę w **Przeciwnie do której pompy?** Do tej pompy nic nie jest wysyłane, dopóki nie stukniesz **Zastosuj**. Jeśli żadna inna pompa Jecod w akwarium nie ma harmonogramu, Cora mówi *Żadna inna pompa Jecod w tym akwarium nie ma harmonogramu do odwrócenia.*

Dozownik Jecod otwiera stronę, która pokazuje plan każdej głowicy (tylko do odczytu), i sekcję **Zużycie**: **Użyj dozownika do śledzenia zużycia** to jeden przełącznik dla dozownika, a każda głowica ma własny produkt w **Liczy się jako**. Reef Buddy liczy dzienną objętość harmonogramu głowicy, dopóki jej program jest włączony i dozuje ona codziennie. Zobacz [Zużycie](/help/mobile-dosing#consumption).

## AquaWiz {#aquawiz}

Karta AquaWiz pokazuje odczyty alkaliczności, a także pH, jeśli Twoje urządzenie je zgłasza. Cora nie może sterować AquaWiz, więc zmieniaj jego ustawienia w aplikacji AquaWiz.

W sekcji **Kontroler** na stronie urządzenia Cora pokazuje to, co zgłasza kontroler, każdy wiersz tylko wtedy, gdy kontroler go zgłasza:

- docelowe KH;
- ile suplementu alkaliczności zostało, wraz z poziomem ostrzegawczym ustawionym na kontrolerze (na przykład *niski poziom od 100 mL*);
- ile mL potrzeba na 1 dKH (na przykład *48 mL na dawkę dKH*);
- maksymalną dawkę na pomiar (*Do 20 mL na pomiar*);
- wersję oprogramowania.

Pod odczytami karta mówi, kiedy zrobiono ostatni pomiar (na przykład *Pomiar: 14:00*) i skąd pochodzi: **Co godzinę z Twojego Cora Max** albo **Z chmury AquaWiz, co 12 godzin**. Pokazuje też **zmianę pH**. Otwarcie strony prosi o świeży odczyt, a **Odczytaj teraz** prosi o niego jeszcze raz, najwyżej raz na 15 minut. Jeśli odczyt się nie zmienił, to normalne: urządzenie mierzy tylko od czasu do czasu.

Karta pokazuje też pompę i sondę pH, a Cora ostrzega Cię, gdy pompa zgłasza usterkę albo sonda pH uległa awarii lub kończy się jej żywotność. Działa to dla każdego AquaWiz, z Cora Max lub bez. Gdy Cora Max czyta urządzenie co godzinę, karta pokazuje także poziom w pojemniku z wodą, a Cora ostrzega Cię, gdy jest niski lub wysoki dłużej niż godzinę.

Jeśli Twoje urządzenie śledzi pojemnik, Cora ostrzega Cię, gdy kończy się suplement, przy poziomie ostrzegawczym ustawionym na kontrolerze. Nadal możesz go zmienić w jego regule w [Progach alertów](/help/mobile-alerts), a Twoja zmiana zostaje.

Reguła lub scena może poprosić o świeży odczyt krokiem **Odczytaj AquaWiz teraz**. Odczytuje najwyżej raz na 15 minut na AquaWiz, a reguła uruchomiona wcześniej pomija odczyt.


## EcoTech, GNC, ATI, Inkbird, Hydor i kamery {#ecotech-inkbird-cameras}

Mają własne strony:

- Lampy EcoTech Radion i dozowniki Versa: [Lampy i dozowniki EcoTech](/help/mobile-ecotech)
- Lampy GNC (BluRay X): [Lampy GNC](/help/mobile-gnc)
- Lampy ATI Straton X: [Lampy ATI Straton X](/help/mobile-straton)
- Pompy cyrkulacyjne Hydor Koralia Wi-Fi: [Pompy Hydor Koralia Wi-Fi](/help/mobile-hydor)
- Monitory powietrza w pomieszczeniu Inkbird tylko zgłaszają odczyty, więc nie ma czym sterować: [Podłączanie sprzętu](/help/mobile-connections#inkbird-room-air-monitor)
- Kamery i Monitor odpieniacza: [Kamery i Monitor odpieniacza](/help/mobile-cameras)


## Co się dzieje po zmianie {#what-happens-after-you-change-something}

Każda zmiana jest zapisywana w [Dzienniku aktywności](/help/mobile-activity), razem z miejscem, z którego przyszła. Jeśli urządzenie nie przyjmie zmiany, to też jest tam zapisane.
