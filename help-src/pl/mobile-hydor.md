---
title: Pompy Hydor Koralia Wi-Fi
description: Dodaj pompę cyrkulacyjną Hydor Koralia Wi-Fi do Cory, ustaw jej przepływ lub dobowy harmonogram, wstrzymaj ją na czas karmienia i steruj nią z automatyzacji oraz głosem.
section: Cora Mobile
reviewed: 2026-12-23
order: 21
group: Equipment
twin: max-device-control
---

Na tej stronie dodasz pompę cyrkulacyjną Hydor Koralia Wi-Fi do Cory i będziesz nią sterować: przepływ na całą dobę, dobowy harmonogram albo przerwa na karmienie. Zacznij od **Urządzenia → Dodaj urządzenie → Hydor**.

## Czego potrzebujesz {#what-you-need}

- Cora Max w akwarium, w tej samej sieci Wi-Fi co pompa. Telefon nigdy nie rozmawia z pompą bezpośrednio. Każde polecenie trafia do tego Cora Max, który wysyła je do pompy przez domowe Wi-Fi. Bez Cora Max wiersz **Hydor** pokazuje **Wymaga Cora Max** i pozostaje wyszarzony.
- Pompy już skonfigurowanej w aplikacji Hydor i w Twoim Wi-Fi.
- Adresu e-mail i hasła do konta Hydor albo nazwy pompy lub jej adresu MAC z aplikacji Hydor.

## Jak Cora komunikuje się z pompą {#how-cora-talks-to-the-pump}

Pompy Koralia Wi-Fi tylko odbierają polecenia. Nie zgłaszają z powrotem swoich ustawień ani harmonogramu. Dlatego strona pompy pokazuje to, co Cora ostatnio do niej wysłała, a nie to, co pompa mówi, że robi. Przycisk **(i)** na stronie wyjaśnia to samo.

Harmonogram ustawiony w Corze nie pojawia się też w aplikacji Hydor. Jeśli zapiszesz harmonogram w aplikacji Hydor, zastąpi on harmonogram Cory w pompie, a Cora nie zobaczy tej zmiany.

Polecenia wysyła Cora Max w Wi-Fi pompy. W akwarium, którego głównym urządzeniem nie jest Cora Max, pracę Hydor wykonuje najniżej numerowany działający Cora Max w akwarium, więc nadal działa. Drugi Cora Max w akwarium, który nie jest w tym Wi-Fi, też może nią sterować: z innego Cora Max lub z aplikacji polecenia idą przez Cora Cloud do Cora Max w Wi-Fi pompy. Głos i automatyzacje idą tą samą drogą.

Pod kartami jest uwaga: *Ta pompa tylko odbiera polecenia i nic nie odsyła. Dlatego aplikacja Hydor nie pokaże harmonogramu ustawionego tutaj.* Przycisk **(i)**, *Jak Cora komunikuje się z tą pompą*, wyjaśnia dlaczego.

## Dodawanie pompy {#adding-a-pump}

1. Przejdź do **Urządzenia → Dodaj urządzenie → Hydor**. Otworzy się ekran **Dodaj pompę Hydor**.
2. Zaloguj się adresem e-mail i hasłem, których używasz w aplikacji Hydor, i dotknij **Połącz**. Cora używa Twojego hasła Hydor jeden raz, żeby odczytać Twoje pompy, i nigdy go nie zapisuje. Jeśli konto Hydor zostało założone w inny sposób i nie masz hasła, ustaw je przez **Nie pamiętam hasła** w aplikacji Hydor albo dotknij **Wpisz adres ręcznie**.
3. Cora Max szuka pomp Hydor w swojej sieci Wi-Fi. To potrwa kilka sekund. Pompa, której Cora Max w tej chwili nie widzi, jest oznaczona **Nie widać w Wi-Fi**. Nadal możesz ją dodać, ale sprawdź, czy jest włączona i w tym samym Wi-Fi.
4. Dotknij **Dodaj** przy swojej pompie. W **Dodaj tę pompę** nadaj jej **Nazwę**, wybierz **Akwarium** i dotknij **Dodaj pompę**.

Hydor przechowuje nazwy pomp we własnej chmurze, więc nazwa nadana tutaj obowiązuje tylko w Corze. Pompa należy naraz do jednego akwarium.

Jeśli Twojej pompy nie ma na liście, otwórz aplikację Hydor, dotknij **Sync** w jej menu, a potem dotknij **Spróbuj ponownie**.

**Wpisywanie adresu ręcznie.** Wpisz w **Adres pompy** nazwę pompy z aplikacji Hydor (wygląda tak: *Aqamai_KPM_a6:e5:7c:37:40:4d*) albo adres MAC pompy. Jeśli Cora nie potrafi na tej podstawie rozpoznać modelu, wybierz **Hydor Koralia Wi-Fi S** lub **M** w **Model**, a potem dotknij **Dodaj**.

## Strona pompy {#the-pumps-page}

Otwórz pompę na karcie **Urządzenia**. U góry zobaczysz, czy jest **Online**, czy **Offline**, oraz co Cora zrobiła ostatnio, na przykład **Ustawione przez Cora o 08:53**, **Działa według zapisanego programu** albo **Karmienie do 12:30**. Nowa pompa pokazuje **Jeszcze nie ustawiono przez Cora**.

Strona jest ułożona jak każda strona pompy cyrkulacyjnej w Cora Mobile. Górna karta ma przełącznik zasilania, bieżące ustawienie, takie jak *Fala · 20-80%*, i **Karmienie**. Jeśli ostatnie polecenie nie dotarło do pompy, zobaczysz tu dlaczego.

Pod nią wybierz między **Ręcznie** a **Harmonogram**, a każde z nich ma własną kartę. Strona, która działa, ma napis **Działa**. Wybranie **Harmonogram** uruchamia zapisany harmonogram pompy. Wybranie **Ręcznie** wraca do ostatniego ustawienia na całą dobę.

### Ręcznie {#same-all-day}

Dotknij trybu, aby działał przez całą dobę: **Fala**, **Płynny**, **Stały**, **Losowy** lub **Noc**. Potem ustaw:

- **Przepływ**, od 0 do 100%.
- **Niski przepływ**, niższy przepływ, do którego opada wzorzec **Fala**, **Płynny** lub **Losowy**.
- **Okres fali**, od 0,25 do 2,5 sekundy, tylko dla **Fala**.

Suwak wysyła nową wartość, gdy go puścisz.

Cora zapisuje **Ręcznie** w pompie jako program z jednym planem i robi tak samo, gdy wyłączasz pompę. Samo polecenie na żywo utrzymuje się tylko około 10 do 20 minut, potem pompa wraca do zapisanego programu, więc dopiero zapis sprawia, że zostaje. Twój własny harmonogram pozostaje zapisany w Cora, a **Harmonogram** go przywraca.

Jeśli pompa może uruchamiać harmonogram ustawiony w aplikacji Hydor, którego Cora nie może odczytać, przy pierwszym wyłączeniu albo ustawieniu **Ręcznie** tutaj Cora pyta: *Zastąpić harmonogram z aplikacji Hydor?* Dotknij **Kontynuuj**, aby go zastąpić, albo **Anuluj**, aby go zachować. Głos i automatyzacje nie pytają: wykonują polecenie.

### Pauza na czas karmienia {#feeding}

W **Karmienie** dotknij **5**, **10**, **15** lub **30** minut. Pompa zatrzymuje się na czas pauzy, a strona odlicza (*Karmienie · zostało 4:32*). Dotknij **Zakończ karmienie**, aby skończyć wcześniej. Sama pompa Hydor utrzymuje zatrzymanie tylko przez około 10 do 20 minut, więc Cora Max ponawia je przez cały czas karmienia i pompa stoi przez całą pauzę. Gdy pauza się kończy, Cora Max przywraca to, co pompa robiła, więc nie musisz trzymać strony otwartej.

### Harmonogram {#schedule}

Harmonogram to zestaw planów powtarzanych każdego dnia. Każdy plan ma godzinę początku i końca, tryb i jego przepływ. Plany zaczynają się i kończą o pełnej lub wpół do, najwyżej 48 na dobę. Plan może trwać przez noc.

Każda zmiana przechodzi przez edytor harmonogramu. **Edytuj**, dotknięcie planu i **Dodaj do harmonogramu** otwierają edytor z tym planem albo nowym, gotowym do zmiany. Nic nie jest wysyłane do pompy, dopóki nie dotkniesz **Zastosuj**, co wysyła całą dobę naraz (*Program zapisany i uruchomiony.*). Jeśli pompa może uruchamiać harmonogram ustawiony w aplikacji Hydor, Cora w tym momencie pyta: *Zastąpić harmonogram z aplikacji Hydor?* Jeśli zamykasz edytor przed zapisaniem, Cora najpierw pyta. Części doby bez planu są pokazane pod wykresem i pompa wtedy odpoczywa. Nowy plan, który nakłada się na istniejący, zastępuje te pół godziny.

Menu harmonogramu ma:

- **Skopiuj harmonogram do…**: zaznacz inne pompy w akwarium (Hydor, Jecod) i dotknij **Przejrzyj**. Każda pompa otwiera się we własnym edytorze ze skopiowaną dobą i jest zapisywana osobno. Zobacz [Harmonogramy sprzętu](/help/mobile-schedules#copying-a-program-between-pumps).
- **Kopiuj z…**: pobierz harmonogram innej pompy cyrkulacyjnej z dowolnego Twojego akwarium. Każdy plan dostaje najbliższy tryb Hydor, godziny przesuwają się do pełnych lub wpół do, a kopia otwiera się w edytorze z listą tego, co się zmieniło.
- **Zapisz harmonogram jako…**: zachowaj tę dobę pod nazwą, do 60 znaków.
- **Zapisane harmonogramy…**: wybierz zapisany harmonogram i dotknij **Wczytaj do edytora**. Zastąpi on całą dobę pompy, gdy go zapiszesz. Zapisane harmonogramy należą do akwarium, więc może ich używać każda pompa Hydor w nim.
- **Udostępnij ten harmonogram** i **Wklej kod harmonogramu…**: wklejony kod też otwiera się w edytorze i nic nie jest wysyłane, dopóki nie dotkniesz **Zastosuj**.

### Zmiana nazwy i usuwanie {#renaming-and-removing}

Menu z trzema kropkami w prawym górnym rogu ma **Zmień nazwę**, **Ustawienia** i **Usuń urządzenie**. Usunięcie pompy sprawia, że Cora przestaje nią sterować. Pompa zachowuje to, co w tej chwili robi, i nic w niej nie jest resetowane.

## Na panelu {#on-the-dashboard}

Kafelek Hydor możesz dodać w telefonie i w Cora Max. W telefonie dotknij **Dodaj kafelek** w edytorze panelu, wybierz **Pompa cyrkulacyjna** (*Dowolna pompa cyrkulacyjna lub gyre w tym akwarium*), a potem pompę. W Cora Max dodaj kafelek **Pompa cyrkulacyjna** w jego edytorze panelu i wybierz pompę. Kafelek pokazuje przepływ i to, co pompa uruchamia, a dotknięcie go otwiera stronę pompy. Więcej w [Sterowanie sprzętem z Cora Max](/help/max-device-control#hydor).

## Automatyzacje {#automations}

W **Ustawienia → Automatyzacje** dodaj akcję **Steruj pompą cyrkulacyjną Hydor**. Pojawia się w akwariach z pompą Hydor i działa z dowolnym wyzwalaczem.

Wybierz **Pompę**, a potem **Akcję**:

- **Ustaw tryb**: wybierz **Tryb**, potem **Przepływ**, a dla Fali, Płynny lub Losowy także **Niski przepływ**. Fala ma też **Okres fali**.
- **Wyłącz**.
- **Uruchom zapisany program**.
- **Zakończ pauzę karmienia**.
- **Wstrzymaj na czas karmienia**: 5, 10, 15 lub 30 minut.

Na liście pomp każda pompa ma nazwę nadaną w Cora, a jeśli jej nie nadano, model i ostatnie cztery znaki adresu MAC, na przykład *Hydor Koralia Wi-Fi M 404d*. Adres MAC jest w sekcji **Połączenie**, w **Ustawienia** w menu z trzema kropkami na stronie pompy. Na liście automatyzacji krok Hydor jest opisany słowami, na przykład *Wyłącz pompę Hydor* lub *Wstrzymaj pompę Hydor na 10 min*. Więcej o regułach w [Automatyzacje i sceny](/help/mobile-automation).

## Głos i Cora Assistant {#voice}

Możesz poprosić Corę o ustawienie trybu i przepływu, wyłączenie pompy, uruchomienie jej zapisanego programu albo rozpoczęcie lub zakończenie przerwy na karmienie, na przykład *„Ustaw Hydor na falę 70 procent."* Cora mówi, co zamierza zmienić, i czeka na Twoje „tak". Jeśli akwarium ma więcej niż jedną pompę Hydor, pyta, o którą chodzi. Cora mówi, że polecenie zostało wysłane, bo pompa nie może potwierdzić, że działa. Głos i automatyzacje nie mogą edytować harmonogramu. Więcej w [Pytania do Cory](/help/mobile-assistant). Cora może też wyłączyć pompę na 1 do 120 minut i włączyć ją z powrotem sama.

## Co działa poza domem {#away-from-home}

Wszystko na stronie działa z każdego miejsca, bo każde polecenie przechodzi przez Cora Max w domu. Ten Cora Max musi być włączony, online i w tym samym Wi-Fi co pompa. Polecenie, którego Cora Max nie odebrał w ciągu 45 sekund, jest odrzucane. Nic nie jest wysyłane z opóźnieniem, więc spróbuj ponownie.

## Alerty {#alerts}

Cora Max domyślnie sprawdza każdą pompę co 30 minut, tak samo jak pompę Jecod; możesz to zmienić dla każdej pompy w **Sprawdzanie połączenia** (5 lub 15 minut, 30 minut, 1, 3 lub 6 godzin albo Wyłączone). Cora Max sprawdza pompę także raz, gdy otwierasz jej stronę, a przycisk odświeżania sprawdza ją od razu. Pompa, która nie odpowie na sprawdzenie, jest po prostu sprawdzana ponownie w następnym interwale. Po trzech nieudanych sprawdzeniach (90 minut przy ustawieniu domyślnym) strona pokazuje pompę jako **Offline** i dostaniesz *przestało raportować*, a *znów raportuje*, gdy wróci. Pompa, która nigdy nie odpowiedziała, tego nie wywołuje. Więcej w [Alerty i progi](/help/mobile-alerts#stopped-reporting).

## W Dzienniku aktywności {#activity}

Polecenia Hydor pojawiają się w Dzienniku aktywności, w telefonie i w Cora Max, jako wiersze **Pompa cyrkulacyjna**: na przykład *Wyłączono*, *Ustawiono Płynny 35-45%*, *Uruchomiono harmonogram*, *Zmieniono harmonogram*, *Wstrzymano na czas karmienia (10 min)*, *Zakończono karmienie*. Każdy wiersz mówi też, co o nie poprosiło.

## Rozwiązywanie problemów {#troubleshooting}

- *Cora Max nie odpowiedział. Sprawdź, czy jest włączony i online.* Cora Max w akwarium nie odebrał polecenia. Sprawdź, czy jest włączony i połączony.
- *Pompa nie odpowiedziała. Sprawdź, czy jest w sieci Wi-Fi.* Polecenie dotarło do Cora Max, ale pompa nie zareagowała. Sprawdź, czy pompa ma zasilanie i jest w tym samym Wi-Fi co Cora Max.
- *Cora nie mogła tego wysłać do pompy.* Spróbuj ponownie. Jeśli to się powtarza, sprawdź pompę w aplikacji Hydor.
- *Hydor nie zaakceptował tego e-maila i hasła.* Użyj logowania z aplikacji Hydor albo wpisz adres ręcznie.
- *Ta pompa jest już powiązana z akwarium.* Najpierw usuń ją z drugiego akwarium.
- Pompa nie robi tego, co pokazuje Cora. Ktoś mógł zapisać harmonogram w aplikacji Hydor, który zastępuje harmonogram Cory. Wybierz ponownie **Harmonogram** lub ustawienie w Corze, aby go wysłać.

Ta sama pompa na ekranie ściennym jest opisana w [Sterowanie sprzętem z Cora Max](/help/max-device-control#hydor).
