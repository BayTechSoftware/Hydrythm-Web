---
title: Jak czytać panel
description: Jak czytać panel Cory: szybkie akcje i karty na dziś, wiek odczytów, kolory i wszystko, co dotyczy akwarium.
section: Cora Mobile
reviewed: 2026-12-22
order: 6
group: Your dashboard
---

Panel pokazuje jedno akwarium. Na górze są nazwa akwarium i cztery przyciski, potem Twoje sekcje: karty na dziś, Twoje **widżety** i wszystko inne dla akwarium. Każdy widżet to jeden kafelek. Ty decydujesz, co na nim jest, tak jak opisuje [Edytowanie panelu](/help/mobile-dashboard-editing).

![Pulpit Cora Mobile](img/mobile-dashboard.webp "Nagłówek akwarium i karta Reef Buddy, a pod nimi wskaźniki, wartości, wykresy i kafelki urządzeń.")

## Nagłówek akwarium {#the-tank-header}

Nazwa akwarium jest na górze. Dotknij jej, żeby otworzyć menu akwarium:

- Twoje akwaria, pod **Zmień akwarium**.
- **Zmień nazwę**, żeby zmienić nazwę akwarium.
- **Edytuj akwarium**, które otwiera [profil akwarium](/help/mobile-tank-profile).

Jeśli masz więcej niż jedno akwarium, możesz też przesuwać palcem w bok, żeby się między nimi przełączać. Zobacz [Zarządzanie akwariami](/help/mobile-tanks).

Pod nazwą są cztery przyciski:

- **Zapisz test**, do ręcznego wpisywania wyników testów kropelkowych.
- **Karmienie** otwiera menu karmienia przy każdym akwarium. Pokazuje Twoje sceny oznaczone jako **Start karmienia** i **Stop karmienia**, potem, przy akwarium z Neptune Apex, cykle karmienia Apex od **A** do **D**, a na końcu **Dziennik karmienia**. Gdy żadna scena nie jest przypisana, **Utwórz scenę** ją tworzy. **Edytuj** otwiera przypisaną scenę, a działająca scena czasowa pokazuje pozostały czas i **Zatrzymaj**. W cyklach Apex to Twój Apex decyduje, co się wstrzymuje i kiedy wraca, tak jak to w nim ustawiono. Gdy cykl działa, przycisk pokazuje, który, na przykład **Karmienie A**. Dotknij go i wybierz **Odwołaj karmienie**, żeby zakończyć go wcześniej. Poza domem polecenie Apex wysyła za Ciebie Cora Max przy akwarium. **Dziennik karmienia** zapisuje karmienie, które odbiega od planu. Zobacz [Dziennik](/help/mobile-journal) i [Wstrzymanie wszystkiego na karmienie](/help/mobile-automation#pause-for-feeding).
- **Konserwacja**, czyli zadania akwarium.
- **Zapytaj Corę**, które otwiera [Asystenta](/help/mobile-assistant).

Gdy trwa tryb karmienia, scena albo dawka, nad przyciskami pojawia się baner z nazwą i przyciskiem **Zatrzymaj**. Dotknij banera, żeby zobaczyć **Trwa teraz**, z jednym wierszem na każdą trwającą rzecz i jej zegarem. **Zatrzymaj** jest tam, gdzie Cora może zatrzymać taki rodzaj. Potem wiersz mówi **Zatrzymano** albo **Niepotwierdzone**, jeśli urządzenie tego nie potwierdziło. Karmienie rozpoczęte poza Corą nie pokazuje banera.

## Dziś {#today}

Sekcja **Dziś** mieści do trzech kart. Nagłówek widać tylko wtedy, gdy jest jakaś karta.

- **Alerty.** Mówi, ile alertów jest aktywnych, i je wymienia. Dotknij, żeby otworzyć **Progi alertów**. Gdy nic nie jest aktywne, jest tam linijka **Brak alertów**.
- **Na dziś.** Najstarsze zadanie konserwacji z dzisiejszym lub minionym terminem, z liczbą pozostałych. Dotknij **Gotowe**, żeby je odhaczyć. Możesz to od razu cofnąć.
- **Reef Buddy.** Dzisiejsze podsumowanie, opisane niżej.

Dotknij **×**, żeby schować kartę. Karty alertów i **Na dziś** wracają po północy albo wcześniej, gdy pojawi się nowy alert lub zadanie. Schowanie karty nie usuwa alertu ani nie kończy zadania. Całą sekcję **Dziś** możesz ukryć w **Edytuj panel**.

## Karta Reef Buddy {#the-reef-buddy-card}

Ta linijka w sekcji **Dziś** pokazuje nagłówek ostatniego podsumowania. Mówi też, czy są odczyty do sprawdzenia, i podaje datę, gdy podsumowanie nie jest z dzisiaj. Dotknij jej, żeby otworzyć całe podsumowanie, albo zamknij ją na ten dzień przyciskiem **×**. Nadal otworzysz je z **Reef Buddy** w **Więcej dla tego akwarium**. Więcej w [Reef Buddy](/help/mobile-reef-buddy).

## Jak czytać widżet parametru {#how-to-read-a-parameter-widget}

Widżet **zmierzonego parametru** pokazuje odczyt pod nazwą parametru. Kafelki urządzeń i sterowania, takie jak gniazdo, dozownik albo pompa, pokazują zamiast tego swój stan.

Wiek, na przykład `1g` albo `2d`, pojawia się, gdy odczyt ma ponad 15 minut. Mówi, jak dawno źródło ostatnio potwierdziło tę wartość, a nie kiedy ostatnio odświeżył się ekran. Dla sondy to chwila, gdy jej urządzenie ostatnio się zgłosiło, więc stały odczyt z działającej sondy pozostaje świeży, nawet gdy liczba się nie zmienia. Dla wyniku testu kropelkowego albo ICP to chwila wykonania testu. Wiek, który przy sondzie ciągle rośnie, oznacza, że jej urządzenie przestało raportować.

Na kafelkach **Wskaźnik**, **Wykres** i **Stan** obok wieku jest mały znaczek źródła. Dotknij dowolnego widżetu parametru, żeby zobaczyć, skąd pochodzi liczba: z sondy, kontrolera, wyniku z laboratorium czy od Ciebie z testu kropelkowego.

Pod nagłówkiem **Parametry** linijka mówi, kiedy odczyty ostatnio się zaktualizowały. Jeśli kończy się na **przez Cora + Cora Cloud**, dotknij jej, żeby zobaczyć, jak dotarły na Twój telefon.

:::note Dlaczego wiek ma znaczenie
Idealny odczyt alkaliczności sprzed czterech dni nie jest Twoją alkalicznością dzisiaj. Zanim zareagujesz na liczbę, sprawdź jej wiek.
:::

## Kolory {#colours}

Kafelek z odczytem w zakresie nie ma żadnego ostrzeżenia. Gdy coś wymaga uwagi, cały kafelek zmienia kolor, pokazuje mały znak ostrzegawczy i, gdy jest miejsce, mówi dlaczego.

| Co widzisz | Znaczenie |
|---|---|
| Zwykły kafelek | W zakresie dla tego parametru albo brak zakresu, według którego można go ocenić |
| Pomarańczowy kafelek: **Blisko granicy** | **Nadal w zakresie**, w jego ostatniej dziesiątej części |
| Pomarańczowy kafelek: **Powyżej celu** albo **Poniżej celu** | Tuż za zakresem **podanym przez Corę** |
| Czerwony kafelek: **Powyżej celu**, **Poniżej celu** albo **Poza zakresem** | Poza Twoim zakresem albo daleko poza zakresem Cory. Warto zareagować |

Dokładne słowa zależą od kafelka. Znacznik na wskaźniku też jest zielony, gdy odczyt jest w zakresie.

:::note Pomarańczowy zwykle znaczy „na razie dobrze, ale coś dryfuje”
Są dwa doprecyzowania.

**Zakres ustawiony przez Ciebie to twarda granica.** Po jej przekroczeniu kafelek od razu robi się czerwony. Zakres **podany przez Corę** jest łagodniejszy. Przez pierwsze 10% poza granicą kafelek jest pomarańczowy, a dalej czerwony.

**Limit jednostronny**, na przykład górna granica dla zanieczyszczenia albo dolna dla biogenu, jest oceniany tylko z tej jednej strony.
:::

Żeby zmienić zakres, przytrzymaj widżet. Więcej w [Alertach i progach](/help/mobile-alerts).

## Karty, które pojawiają się i znikają {#cards-that-come-and-go}

Niektóre karty pojawiają się tylko wtedy, gdy jest coś do powiedzenia. Większość z nich jest pod czterema przyciskami, nad Twoimi sekcjami.

| Karta | Kiedy się pojawia | Co dotknąć |
|---|---|---|
| **Nowa wersja** | W App Store lub Google Play jest nowsza wersja aplikacji Cora. Wiersz znajduje się pod logo, przy każdym akwarium | **Zaktualizuj**. Na iPhonie otwiera się App Store. Na Androidzie aktualizacja pobiera się w tle, potem dotknij **Uruchom ponownie**. **X** ukrywa wiersz na tydzień |
| **Zapisz pierwszy test wody** | Brak odczytów i podłączonego sprzętu | Kartę. Zobacz [Konfiguracja Cora Mobile](/help/mobile-setup#the-first-test-card) |
| **Zaczynasz nowe akwarium?** | Przy akwarium bez żadnych odczytów. Po rozpoczęciu zmienia się w **Kontynuuj cyklowanie** | Kartę, żeby zacząć cyklowanie z przewodnikiem. Zobacz [Ścieżki z przewodnikiem](/help/mobile-journeys) |
| **Wynik laboratoryjny od {lab} czeka na Ciebie.** | Laboratorium przysłało wynik, a Cora musi wiedzieć, do którego akwarium należy | **Wybierz akwarium**. Zobacz [ICP i raporty zdrowia](/help/mobile-icp-health) |
| Zachęta do profilu (**Odblokuj lepsze spostrzeżenia**) | Profil akwarium jest wypełniony w mniej niż 80% | Kartę, żeby dalej wypełniać profil |
| **Okres próbny Cora Advanced: pozostało 9 dni** | Ostatnie dni okresu próbnego | Kartę albo **Zachowaj Advanced**. Zobacz [Plany i subskrypcje](/help/mobile-plans) |
| **Jak zwykle karmisz?** | Nie ustawiono planu karmienia | **Ustaw plan karmienia** |
| *Odczyty Red Sea przestały się aktualizować.* | Nic nie odczytuje urządzeń Red Sea tego akwarium | Zobacz [Alerty i progi](/help/mobile-alerts) |
| *Jeszcze brak odczytów* (pod **Parametry**) | Akwarium nie ma jeszcze odczytów | **Skonfiguruj akwarium** |
| *Nie udało się połączyć z Twoimi odczytami: wyświetlanie danych z pamięci podręcznej.* (pod **Parametry**) | Cora nie może wczytać najnowszych odczytów, często z braku połączenia | **Spróbuj ponownie** |

Akwarium z kamerą ma też sekcję **Kamery**. Dotknij **Oglądaj na żywo**, żeby zobaczyć obraz.

## Więcej dla tego akwarium {#below-the-widgets}

![Dół panelu w Cora Mobile](img/mobile-dashboard-foot.webp)

Ta sekcja prowadzi do pozostałych ekranów akwarium, w czterech grupach:

- **Sterowanie**: **Sceny**, **Automatyzacje** i **Dziennik aktywności**.
- **Opieka**: **Konserwacja**, **Dziennik karmienia** i **Obsada**.
- **Zapisy**: **Dziennik**, **Historia**, **Progi alertów** i **Reef Buddy**. **Historia** otwiera historię dowolnego parametru, który ma dane, nawet takiego bez widżetu. Zobacz [Szczegóły parametru](/help/mobile-metric-detail).
- **Akwarium**: **Urządzenia** (urządzenia tego akwarium), **Edytuj akwarium**, **Jednostki** i **Udostępnij migawkę**. Zobacz [Udostępnianie akwarium](/help/mobile-sharing).

Możesz przesunąć **Więcej dla tego akwarium** w **Edytuj panel**, ale nie możesz go wyłączyć.

## Dotknięcie i przytrzymanie {#tapping-through}

Dotknij widżetu parametru, żeby otworzyć jego szczegóły. Zobaczysz pełną historię na wykresie, każde źródło, które go zgłaszało, i pasmo alertu. Stamtąd porównasz źródła, wykluczysz błędny odczyt albo zapiszesz konserwację sondy. Zobacz [Szczegóły parametru](/help/mobile-metric-detail).

**Przytrzymaj** pojedynczy widżet parametru, żeby ustawić jego zakres alertu prosto z panelu.

## Gdy widżet nie ma wartości {#if-a-widget-has-no-value}

Widżet pokazuje wartość, gdy ją dostanie. Jeśli jest pusty, zwykle chodzi o jedno z tych:

- Urządzenie jest offline. Sprawdź zakładkę **Urządzenia**.
- Parametr nie ma jeszcze źródła. Zapisz go ręcznie albo podłącz sprzęt, który go zgłasza.
- Dla tego parametru nigdy niczego nie zgłoszono ani nie zapisano.

Stary odczyt nie znika tylko dlatego, że jest starszy niż okno wykresu. Zostaje na widżecie razem z wiekiem, więc nieaktualna wartość wygląda na nieaktualną, a nie na brakującą.

W innych sprawach zajrzyj do [Rozwiązywania problemów](/help/troubleshooting#a-widget-shows-no-value).
