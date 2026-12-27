---
title: Lampy GNC
description: Dodaj lampę GNC (BluRay X) do Cory, zobacz jej moc, temperatury i harmonogram, uruchom burzę lub ustaw kolory ręcznie oraz steruj burzą automatyzacją lub głosem.
section: Cora Mobile
reviewed: 2026-12-22
order: 19
group: Equipment
twin: max-device-control
---

Na tej stronie dodasz lampę GNC do Cory (model to **BluRay X**), zobaczysz, co robi, i uruchomisz burzę albo ustawisz kolory ręcznie. Zacznij od **Urządzenia → Dodaj urządzenie → GNC**.

## Czego potrzebujesz {#what-you-need}

- Cora Max w akwarium, blisko lampy. Cora Max odczytuje lampę przez Bluetooth i wysyła do niej Twoje polecenia. Bez niego wiersz **GNC** pokazuje **Wymaga Cora Max** i pozostaje wyszarzony.
- Telefonu blisko lampy podczas dodawania, z włączonym Bluetooth i uprawnieniem Bluetooth dla Cory. Pierwsze skanowanie robi Twój telefon.
- Aby zobaczyć i edytować harmonogram oraz programy lampy, konta GNC (tego, którego używasz w aplikacji GNC Neeos). Ta część jest opcjonalna.

## Dodawanie lampy {#adding-a-light}

1. Przejdź do **Urządzenia → Dodaj urządzenie → GNC**.
2. Telefon szuka pobliskich lamp przez Bluetooth, tak samo jak dla Radion. Każda znaleziona lampa pokazuje swoją nazwę i siłę sygnału. Jeśli nic się nie pojawi, zobaczysz *Nie znaleziono lampy GNC. Podejdź bliżej i wyszukaj ponownie.* Dotknij **Skanuj ponownie**.
3. Wybierz swoją lampę i dotknij **Połącz z…**, a potem wybierz akwarium w otwartym arkuszu.
4. Następnie jest krok konta GNC. Jeśli konto było już łączone, możesz dotknąć **Użyj** z jego adresem e-mail albo **Zaloguj się na inne konto GNC**. Możesz też dotknąć **Kontynuuj bez konta GNC**: wtedy używasz tylko Bluetooth, a lampa nadal działa przez Cora Max.
5. Nadaj jej nazwę w polu **Nazwij lampę** (nazwa jest opcjonalna) i dotknij **Dodaj**.

Lampa należy do jednego akwarium. Dodanie jej do innego akwarium usuwa ją z pierwszego. Dodanie lampy niczego w niej nie zapisuje.

Zanim lampa zostanie zapisana, Cora może sprawdzić, jak bardzo obciążony jest Bluetooth w Cora Max. Zobacz [Pojemność Bluetooth](/help/mobile-devices#bluetooth-capacity).

## Łączenie konta GNC {#linking-your-gnc-account}

Po połączeniu konta GNC Cora może pokazywać harmonogram lampy i nazwę programu, nawet gdy w pobliżu nie ma Cora Max. Robisz to w kroku konta podczas dodawania lampy albo później przez **Połącz konto GNC** na stronie lampy.

1. Zaloguj się adresem e-mail i hasłem, których używasz w aplikacji GNC Neeos, i dotknij **Połącz**.
2. Pod *Wybierz akwarium dla każdej lampy.* wybierz **Akwarium** dla każdej lampy z konta.
3. Zdecyduj o **Nie wylogowuj**. Na początku jest włączone. Gdy jest włączone, Cora przechowuje Twoje hasło GNC w postaci zaszyfrowanej i loguje się ponownie sama. Gdy jest wyłączone, Cora przechowuje tylko tymczasowe logowanie i wysyła Ci powiadomienie, gdy trzeba zalogować się ponownie.
4. Dotknij **Połącz z Cora**.

Cora sprawdza Twoje konto GNC co 15 minut. Jeśli GNC przestanie akceptować logowanie, dostaniesz powiadomienie **Połącz ponownie GNC**, a sekcja **Konto GNC** lampy pokaże **Wymagane logowanie**. Dotknij **Połącz ponownie**, aby zalogować się jeszcze raz.

**Odłącz konto** na stronie lampy sprawia, że Cora przestaje odczytywać harmonogram tej lampy z GNC i zapomina zapisane dla niej logowanie.

## Strona lampy {#the-lights-page}

Otwórz lampę na karcie **Urządzenia** albo dotknij jej kafelka na panelu (zobacz [Na panelu](#on-the-dashboard)). Od góry strona pokazuje:

- **Stan**: model, oprogramowanie i kiedy Cora ostatnio miała wiadomość od lampy.
- **Sterowanie**: **Burza** i **Kolory** (niżej). Pojawiają się dopiero, gdy lampę odczytuje Cora Max.
- **Harmonogram**: program, który uruchamia lampa, i wykres jej doby, a obok **Edytuj harmonogram** i **Programy** (zobacz [Programy](#programs)). Bez połączonego konta GNC pokazuje *Połącz konto GNC, aby edytować programy.* i przycisk **Połącz konto GNC**.
- **Aktualna moc światła**: co robi teraz każdy z siedmiu kanałów oraz szacowana moc lampy w watach, obliczona z jej znamionowych 140 W. Dla GNC nie ma wartości PAR.
- **Temperatura**: **LED 1**, **LED 2** i **Sterownik**, z ostrzeżeniem, gdy lampa się przegrzewa.
- **Efekty**: **Prawdopodobieństwo chmur**, **Księżyc zgodny z fazą księżyca**, dzisiejszy **Księżyc** i, gdy jest włączony, **Tryb ręczny**.
- **Połączenie**: stan **Wi-Fi** lampy i **Chmura GNC** oraz kiedy ostatnio ją widziano.
- **Konto GNC**: **Połączone**, **Wymagane logowanie**, **Wymagana aktualizacja** lub **Niepołączone**.
- **Usuń urządzenie**, w menu z trzema kropkami na stronie. To jedyne miejsce, w którym usuwa się lampę, zarówno dla telefonu, jak i dla Cora Max: Cora Max przestaje ją odczytywać, a historia pozostaje.

## Na panelu {#on-the-dashboard}

Lampa GNC może być na panelu w telefonie jako kafelek. W edytorze panelu dotknij **Dodaj kafelek**, wybierz **Oświetlenie** (*Dowolne oświetlenie w tym akwarium*), a potem lampę po nazwie. Dotknięcie kafelka otwiera stronę lampy GNC. Więcej w [Rodzaje widżetów](/help/mobile-widgets). Przy dwóch lub więcej lampach GNC w akwarium edytor oferuje też kafelek **Wszystkie lampy GNC**, który otwiera stronę **Wszystkie lampy GNC** (zobacz [Wszystkie lampy GNC](#all-gnc-lights)).

## Wszystkie lampy GNC {#all-gnc-lights}

Gdy akwarium ma kilka lamp GNC, dotknij wiersza grupy **GNC** w **Urządzeniach** albo kafelka **Wszystkie lampy GNC** na panelu, aby otworzyć stronę **Wszystkie lampy GNC**. Ma te same akcje co strona pojedynczej lampy. U góry chip **Całe akwarium** i po jednym chipie dla każdej lampy pozwalają działać na wszystkich lampach naraz albo na jednej. Gdy wybrano **Całe akwarium**, pierścień **Jasność**, **Edytuj harmonogram** i **Użyj tego programu** dotyczą każdej wybranej lampy, bo lampy w jednym akwarium GNC mają wspólny program.

## Jasność i tryby {#brightness-and-modes}

**Jasność** to pierścień na stronie lampy, jak pierścień intensywności w Radion. To najjaśniejszy kanał programu, jak w lampie ATI: pierścień skaluje cały program tak, aby jego najjaśniejszy kanał osiągnął ustawioną wartość. **100 %** to Twój program bez zmian. Przeciągnij go, a lampa od razu podąża, przez stojący obok Cora Max. Chwilę po puszczeniu Cora zapisuje przeskalowany program na Twoim koncie GNC, a lampa go wykonuje. Cora mówi *Jasność ustawiona na 60 %* i proponuje **Cofnij**. Twoje konto GNC musi być połączone. Bez niego pierścień o tym informuje. Gdy wybrano **Całe akwarium**, dotyczy każdej wybranej lampy.

**Historia jasności** w **Ustawieniach lampy** (**Ustawienia** w menu z trzema kropkami) wymienia każdą zmianę. **Przywróć** cofa lampę do stanu z tamtej chwili. Przed każdą zmianą programu Cora zachowuje też kopię poprzedniego programu. Znajdziesz ją w **Przed każdą zmianą** w **Programy**; dotknij **Przywróć**, aby do niej wrócić.

**Przyciemnienie**, **Zdjęcie** i **Ryby** to tryby. Wybierz jeden i czas jego trwania (1, 5, 15, 30 lub 60 minut). Potem lampa wraca do swojego programu, po około 5 sekundach od **Zatrzymaj Przyciemnienie** (albo Zdjęcie, albo Ryby), jeśli skończysz wcześniej. W **Ustawienia lampy → Tryby** **Poziom przyciemnienia** ustawia, jak bardzo lampa przygasa. Zdjęcie i Ryby ustawiają każdy część każdego koloru. **Zapisz** zachowuje Twoje wartości, a **Przywróć domyślne** przywraca standardowe. Ustawienia **Przyciemnienia**, **Zdjęcia** i **Ryb** są wspólne dla wszystkich lamp GNC w akwarium.

Jasność i tryby czekają, gdy trwa burza lub inny tryb: *Poczekaj na koniec burzy lub trybu*.

## Burza i Kolory {#storm-and-colours}

Są na Cora Max i w telefonie. Z telefonu polecenia idą do Cora Max stojącego obok lampy, więc działają także poza domem, o ile ten Cora Max jest włączony i online.

**Burza** pyta *Jak długo ma trwać burza?* Wybierz 1, 5, 15, 30 lub 60 minut. Gdy trwa, strona pokazuje, kiedy się skończy. Zaraz po uruchomieniu przycisk odlicza **Zatrzymaj za 10 s**, a potem zmienia się w **Zatrzymaj burzę**. Po zatrzymaniu lampa wraca do swojego programu po około 10 sekundach.

**Kolory** otwierają siedem pasków: UV 405, UV 420, Blue, White, Red, Moon W i Moon B. Przeciągnij pasek, a lampa za nim podąży. Ręczne kolory trwają do 30 minut, z odliczaniem (*Powrót do harmonogramu za 29:41*). Dotknij **Powrót do harmonogramu**, aby zakończyć wcześniej. Zamknięcie arkusza lub opuszczenie Cora Mobile też je kończy. Podczas burzy nie można ustawiać kolorów: **Kolory** otwierają się ponownie, gdy burza się skończy.

Jeśli polecenie nie może przejść, Cora mówi dlaczego, na przykład *Aby to wysłać, Cora Max w pobliżu tej lampy GNC musi być online.* albo *Cora Max nie mógł połączyć się z lampą GNC przez Bluetooth. Spróbuj ponownie.*

## Programy {#programs}

Po połączeniu konta GNC odczytujesz i zmieniasz programy lampy w części **Harmonogram** jej strony. Bez połączonego konta dotknij najpierw **Połącz konto GNC** (*Połącz konto GNC, aby edytować programy.*). Lampa zastosuje zmianę w ciągu kilku minut (*Zapisano. Lampa zastosuje to w ciągu kilku minut.*).

- **Edytuj harmonogram** otwiera edytor programu, który lampa uruchamia teraz. Zmień punkty na wykresie, a potem dotknij **Zapisz program**. Szablon GNC nigdy się nie zmienia: zapis tworzy Twoją własną kopię (do nazwy dodawane jest " (Cora)") i przekazuje ją lampie.
- **Programy** otwiera listę programów z Twojego konta GNC. Ten, który uruchamia lampa, jest oznaczony **W użyciu**, szablony GNC są oznaczone **Szablon GNC**, a każdy wiersz pokazuje swój opis i liczbę punktów. Dotknij wiersza, aby wybrać **Użyj tego programu**, **Edytuj program**, **Duplikuj** lub **Usuń program**. Szablon można tylko zduplikować (*Zduplikuj szablon i edytuj kopię.*), a programu w użyciu nie można usunąć, dopóki nie użyjesz innego. **Usuń program** prosi o potwierdzenie, a **Duplikuj** pyta o nazwę i opcjonalny opis kopii.
- **Nowy program**, przycisk na dole listy, zaczyna nowy program w edytorze.
- Menu w prawym górnym rogu ma **Przywróć domyślny GNC**, które po potwierdzeniu przywraca harmonogram lampy do ustawień fabrycznych GNC.

Na dole edytora **Ustawienia programu** zawierają: **Nazwa programu** (od 1 do 60 znaków), **Opis (opcjonalnie)** (do 1000 znaków), **Prawdopodobieństwo chmur**, **Światło księżycowe** (z **Księżyc niebieski** i **Księżyc biały**) oraz **Księżyc zgodny z fazą księżyca**, które wymaga włączonego światła księżycowego. Program ma od 3 do 48 punktów. Edytor ma ten sam pierścień **Jasność** co Radion (zobacz [EcoTech](/help/mobile-ecotech#radion)). Jeśli GNC nie przyjmie zmiany, Cora o tym mówi i nic się nie zmienia. Edytor ma też **Przesuń**, **Koniec** i **Wczytaj z innej lampy** (zobacz [Narzędzia edytora harmonogramu](/help/mobile-straton#editor-tools)).

## Mapa światła i grupy lamp {#light-map-and-groups}

Przycisk **Mapa światła** (sześcian) na stronie lampy otwiera mapę całego akwarium. Na mapie PAR jest szacunkiem z harmonogramu lampy, tak jak dla innych marek. Lampa GNC może też należeć do grupy lamp, z innymi lampami GNC albo z lampami innych marek. Zobacz [Grupy lamp, mapa światła i rozmieszczenie](/help/mobile-lights).

## Alerty {#alerts}

- **Alert przegrzania**, przełącznik na stronie lampy, jest na początku włączony. Powiadamia, gdy lampa zgłasza przegrzanie lub osiąga 60 °C, i ponownie, gdy wszystko wróci do normy. Sama strona pokazuje ostrzeżenie od 57 °C i stan krytyczny od 60 °C.
- Lampa jest pokazywana jako online, dopóki Cora miała od niej wieści w ciągu dłuższego z okresów: 60 minut lub trzy odstępy odczytu (około 90 minut przy zwykłym odstępie 30 minut). Jeśli milczy dłużej, dostaniesz alert *przestało raportować*. Lampa liczy się jako raportująca, jeśli Cora Max albo Twoje połączone konto GNC miało od niej wieści. Sprawdź jej zasilanie, zasięg Bluetooth i czy Cora Max jest włączony. Więcej w [Alertach i progach](/help/mobile-alerts#stopped-reporting).

Przełącznik **Lampa przestaje odpowiadać** na stronie lampy jest na początku włączony. Wyłącz go, a Cora nie wysyła już alertu *przestał raportować* dla tej lampy i usuwa otwarty. **Zmień efekty** w **Efekty** otwiera ustawienia programu, na przykład światło księżyca i śledzenie fazy księżyca.

## Automatyzacje, głos i Dziennik aktywności {#automations-voice-activity}

- **Automatyzacje.** W telefonie akcja **Steruj urządzeniem EcoTech, GNC lub ATI** wymienia Twoje lampy GNC. Lampa GNC ma dwa kroki: **Uruchom burzę** (z **Czas trwania burzy**, od 1 do 60 minut) i **Zatrzymaj burzę**. Sceny Cora Max mają te same dwa kroki w **Steruj lampą GNC**. Zobacz [Automatyzacje](/help/mobile-automation).
- **Głos.** Powiedz Cora Assistant albo Cora Max: *„Uruchom burzę na lampie rafowej na 10 minut.”* albo *„Zatrzymaj burzę.”* Cora prosi o Twoje „tak”, zanim to zrobi. Wymaga to Cora Max 0.28.192 lub nowszego albo aktualnej Cora Mobile. Kolorów i programów nie da się ustawić głosem.
- **Dziennik aktywności.** Uruchomienia i zatrzymania burzy oraz kolory ręczne pokazują się w [Dzienniku aktywności](/help/mobile-activity), w telefonie i na Cora Max.
- **Więcej reguł.** Problem urządzenia **Lampa GNC za gorąca** może uruchomić regułę. Jak karta Urządzenia ocenia lampę, która ucichła, opisano w [Urządzenia Bluetooth](/help/mobile-devices#devices-bluetooth).

## Co działa poza domem {#away-from-home}

- Z połączonym kontem GNC: harmonogram, nazwa programu, to, czy GNC widzi lampę, alerty temperatury oraz edytowanie programów.
- Z Cora Max obok lampy i online: **Burza**, **Kolory** oraz burze uruchomione automatyzacją lub głosem.
- Zawsze tylko do odczytu: bieżąca moc, efekty i stan Wi-Fi.

Zmiana Wi-Fi lampy z Cora Mobile nie jest możliwa, więc nie ma tam na to przycisku. Użyj aplikacji GNC Neeos. Cora Max pokazuje **Zmień Wi-Fi** w ustawieniach lampy, ale jest to wyłączone, dopóki nie zostanie przetestowane.

## Rozwiązywanie problemów {#troubleshooting}

- **Nie znaleziono lampy.** Podejdź bliżej lampy, sprawdź, czy Bluetooth jest włączony i Cora ma uprawnienie, a potem dotknij **Skanuj ponownie**.
- **Brak Burzy i Kolorów na stronie.** Żaden Cora Max jeszcze nie odczytuje lampy. Przysuń Cora Max bliżej lampy i sprawdź, czy jest włączony.
- *Żaden Cora Max nie odczytuje jeszcze tej lampy GNC. Umieść Cora Max w jej pobliżu i spróbuj ponownie. Nic nie zostało wysłane.* To samo rozwiązanie.
- *Zbyt wiele zmian w krótkim czasie, więc ta nie została wysłana.* Poczekaj chwilę i spróbuj ponownie.
- *GNC nie zaakceptował tego adresu e-mail i hasła.* Użyj logowania z aplikacji GNC Neeos. Jeśli strona mówi *Aktywuj konto GNC w aplikacji Neeos, a następnie połącz ponownie.*, zrób to najpierw.

Ta sama lampa na ekranie ściennym jest opisana w [Sterowanie sprzętem z Cora Max](/help/max-device-control#gnc).
