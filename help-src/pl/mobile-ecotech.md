---
title: Lampy i dozowniki EcoTech
description: Połącz z Corą lampy EcoTech Radion i dozowniki Versa przez Bluetooth i zobacz, co możesz z nimi zrobić.
section: Cora Mobile
reviewed: 2026-12-23
order: 18
group: Equipment
---

Na tej stronie połączysz z Corą lampy EcoTech Radion i dozowniki Versa i nauczysz się nimi sterować. Zacznij od **Urządzenia → Dodaj urządzenie → Mobius (EcoTech)**. 

## Czego potrzebujesz {#what-you-need}

- Cora Max w akwarium. To on wykonuje odczyt i wysyła Twoje polecenia do sprzętu przez Bluetooth. Bez niego wiersz **Mobius (EcoTech)** pokazuje **Wymaga Cora Max** i pozostaje wyszarzony.
- Włączonego Bluetooth w telefonie, z uprawnieniem Bluetooth dla Cory. Cora prosi o nie przy skanowaniu.
- Włączonego sprzętu w zasięgu Cora Max.

## Łączenie {#linking-it}

1. Przejdź do **Urządzenia → Dodaj urządzenie → Mobius (EcoTech)**.
2. Cora skanuje pobliskie lampy, pompy i dozowniki. Lampy połączone już z własną aplikacją EcoTech Mobius mogą się nie pokazać.
3. Sprzęt z tej samej sieci Bluetooth jest zgrupowany jako jeden **Zbiornik Mobius**. Dotknij **Połącz z…** i wybierz akwarium Cora, do którego należy.
4. Nazwij grupę, gdy Cora o to poprosi, i gotowe.

Urządzenie oznaczone **Tylko odczyt** pokazuje swoje odczyty, ale Cora nie może jeszcze nim sterować. Sterowanie tym modelem pojawi się, gdy zostanie przetestowane.

Jeśli w tej samej sieci Bluetooth są też lampy innego akwarium, a oba akwaria odczytują różne Cora Max, Cora pokaże **Odczytywane przez jeden Cora Max**. Jeden Cora Max odczytuje wtedy całą sieć dla obu akwariów.


Jeśli nic nie znaleziono, sprawdź, czy Bluetooth jest włączony, a sprzęt zasilony, i dotknij **Skanuj ponownie**.

### Szukaj teraz {#look-for-it-now}

Na stronie Radion lub Versa i na karcie EcoTech w telefonie **Szukaj teraz** prosi Cora Max, żeby od razu poszukał urządzenia. Cora mówi *Cora Max szuka urządzenia Pompa rafowa. Zwykle trwa to około 30 sekund.* Potem przychodzi jedna z trzech odpowiedzi:

- *Cora Max znalazła urządzenie Pompa rafowa i je odczytała.*
- *Cora Max słyszy urządzenie Pompa rafowa, ale nie mogła go odczytać. Spróbuje ponownie za 5 minut.*
- *Cora Max nie słyszy teraz urządzenia Pompa rafowa. Może być poza zasięgiem, odłączone od prądu lub połączone z aplikacją Mobius.* Stuknij **Uruchom ponownie Bluetooth na Cora Max i szukaj jeszcze raz**, żeby zrestartować Bluetooth tego Cora Max i szukać jeszcze raz. To na chwilę przerywa każde połączenie Bluetooth tego Cora Max.

Strona urządzenia trzyma połączenie Bluetooth, dopóki ekran jest włączony, puszcza je, gdy ekran przygasa, i łączy się znowu, gdy go dotkniesz. Automatyzacja może też wykonać krok natychmiastowego szukania, a Cora Assistant może zrestartować Bluetooth Cora Max, jeśli powiesz tak. Zwykłe „poszukaj go” tylko odczytuje.

## Lampy Radion {#radion}

![Strona Radion w Cora Mobile](img/mobile-radion.webp "Stan, lampy w tej sieci (wszystkie albo jedna), a pod nimi intensywność i każdy kanał koloru.")

Strona lampy ma edytor harmonogramu i szybkie sceny (**Harmonogram**, **Burza**, **Chmury**, **Kolory**, **Karmienie**, **Wyłączone**). Możesz też ustawić aklimatyzację, wentylator, cykl księżycowy i zegar.

Tam, gdzie Cora zapisuje harmonogram, strona pokazuje **Harmonogram zarządzany przez Corę**. Zobacz [Harmonogramy zarządzane przez Corę](/help/mobile-ecotech#managed-by-cora).

W edytorze harmonogramu **Podgląd dnia** odtwarza cały dzień w przyspieszeniu, więc zobaczysz go bez czekania. **Zatrzymaj podgląd** przywraca lampy. **Cofnij** i **Ponów** przechodzą przez Twoje zmiany. Pierścień **Jasność** podnosi lub obniża razem wszystkie świecące kolory całego harmonogramu i zostawia światło księżycowe bez zmian. **100%** to harmonogram taki, jaki był przy pierwszym przeciągnięciu pierścienia, a po każdej innej zmianie nowym 100% staje się harmonogram taki, jaki jest wtedy. Nic nie trafia do lampy, dopóki nie zapiszesz, a jedno przeciągnięcie pierścienia to jeden krok **Cofnij**.

Cora odczytuje lampy co jakiś czas. W **Ustawieniach Radion** (**Ustawienia** w menu z trzema kropkami na stronie lampy), w sekcji **Odczyt**, pole **Odczytuj lampy co** ustawia, jak często. Rzadziej jest łagodniej dla lamp. Otwarcie strony i każde polecenie nadal odczytują lampy od razu.

**Ustawienia Radion** mają też:

- **Ustaw zegar**, do ustawienia zegara lampy.
- **Aklimatyzacja**, dla nowych korali: cały harmonogram rośnie stopniowo przez ustawioną liczbę dni. Włączenie jej zaczyna ją od nowa od niższego poziomu.
- **Alerty**: **Lampa przestaje odpowiadać**, **Usterka: ciepło, wentylator lub LED**, **Zegar przesunięty o 5 min** i **Temperatura LED**. Włącz te, które chcesz.

**Przyciemnienie** ustawia z telefonu czasowe przyciemnienie całej sieci. Wybierz 1, 5, 15, 30 lub 60 minut. Cora Max obok lamp przyciemnia je i przywraca jasność po upływie czasu. **Zatrzymaj Przyciemnienie** kończy je wcześniej.

Reguła lub scena może włączyć albo wyłączyć światło księżyca Radion krokiem **Radion: światło księżyca wł. lub wył.**, a Cora Assistant może to zrobić po Twoim tak.

Na Cora Max edytor harmonogramu Radion ma **Ponów** obok **Cofnij** i ten sam pierścień **Jasność**.

Przycisk **Mapa światła** (sześcian) na stronie Radion otwiera mapę całego akwarium. Sieć Radion może też być jedną pozycją w grupie lamp. Zobacz [Grupy lamp, mapa światła i rozmieszczenie](/help/mobile-lights).


## Dozowniki Versa {#versa}

Strona Versy pokazuje jej pojemnik, dawki i limity. Możesz ustawić rozmiar pojemnika, dotknąć **Oznacz jako uzupełniony**, użyć **Dozuj teraz**, **Wstrzymaj** dozowanie do północy i edytować harmonogram. Cora przechowuje historię dawek każdej głowicy. **Alerty** w menu z trzema kropkami na stronie ustawiają alerty uzupełnienia w pozostałych dniach albo w tym, jak pełny jest pojemnik, tak jak opisują [Materiały eksploatacyjne](/help/mobile-consumables).

Sekcja **Zużycie** na karcie **Urządzenie** Versy działa jak w ReefDose: **Użyj dozownika do śledzenia zużycia** to jeden przełącznik dla całego urządzenia, także dla VX-4, a każda głowica ma własny produkt w **Liczy się jako**. Reef Buddy liczy dzienną objętość harmonogramu, który głowica wykonuje, a nie to, co podała dziś do tej pory. Zobacz [Zużycie](/help/mobile-dosing#consumption).

Na pulpicie baza Versa z więcej niż jedną głowicą, na przykład VX-4, może być jednym kafelkiem, który pokazuje każdą głowicę, tak jak kafelek ReefDose. Zobacz [Kafelki dozowników](/help/mobile-widgets#doser-tiles).

Dwa kroki w regułach, scenach i Asystencie dbają o pojemnik. **Versa: pojemnik uzupełniony** ustawia pozostałą ilość na pełny pojemnik i niczego nie dozuje, więc użyj go w dniu uzupełnienia. **Versa: ustaw pojemność pojemnika** (**Pojemność pojemnika (mL)**) ustawia pojemność i pozostałą ilość na tę samą liczbę. Versa ma też **Maksymalną dawkę dzienną**, na początku 500 mL na dobę, jak opisano w [Sterowanie sprzętem](/help/mobile-device-control#reefdose).

W edytorze harmonogramu Versy każdy blok ma **Nadrabianie**. Kończy dawkę bloku, jeśli zostanie przerwana. Blok z włączonym **Nadrabianiem** pokazuje na liście znacznik **Nadrabianie**, a **Nadrabianie w każdym bloku** nad listą włącza je lub wyłącza we wszystkich blokach naraz.

**Skopiuj harmonogram do…**, w menu górnego paska edytora harmonogramu: wybierz jedną lub więcej innych głowic tej samej bazy, potwierdź, a Cora zapisze na nich ten harmonogram. Każda głowica zachowuje własny dodatek. Nic nie jest wysyłane, dopóki nie potwierdzisz.

Głowica Versa ma też:

- **Kolor:** na karcie **Urządzenie** głowicy **Zmień** otwiera listę kolorów; **Kolor dodatku** wraca do własnego koloru dodatku. Ten kolor jest kolorem głowicy w Corze i w aplikacji EcoTech.
- **Pauza podczas karmienia**: gdy w akwarium trwa karmienie, Cora Max akwarium wstrzymuje tę głowicę i uruchamia ją ponownie, gdy karmienie się skończy.
- **Przypomnienie o wężyku:** **Przypominaj co** 30, 60, 90 (domyślnie), 120 lub 180 dni; **Wężyk wymieniony dzisiaj** zapisuje wymianę. Strona pokazuje, kiedy wężyk wymieniono ostatnio i kiedy przypada następna wymiana. Przypomnienie jest też zadaniem w **Konserwacja**, więc powiadomienie o nim dostajesz jak o każdym przypomnieniu o konserwacji.

:::warning Jeszcze niesprawdzone na sprzęcie
Polecenia dla dozowników Versa nie zostały jeszcze sprawdzone na prawdziwym sprzęcie. Odczyt działa. Przy pierwszych zmianach sprawdzaj sam sprzęt i daj nam znać, co widzisz, przez [Zgłaszanie problemu](/help/mobile-support).
:::

### Harmonogramy zarządzane przez Corę {#managed-by-cora}

Strony Radion i Versa pokazują **Harmonogram zarządzany przez Corę** tam, gdzie Cora zapisuje harmonogram; dotknij go, aby otworzyć szczegóły. Aplikacja EcoTech trzyma własną, starszą kopię harmonogramu i pokazuje ją, a nie to, co urządzenie faktycznie wykonuje. W aplikacji EcoTech:

- Nie naciskaj **Save** na ekranie harmonogramu.
- Nie używaj **Settings → Troubleshoot → Verify Settings → Resolve**. Oba zapisują starą kopię z powrotem na harmonogram Cory.
- **Verify Settings**, a potem **Cancel** jest bezpieczne.
- Nigdy nie używaj tam **Remove from tank**: przywraca urządzenie do ustawień fabrycznych.

## Alerty {#alerts}

Cora uznaje urządzenie EcoTech za ciche po trzech brakujących odczytach, liczonych według jego własnego interwału odczytu. Sieć z samymi lampami jest domyślnie odczytywana co 30 minut, więc trwa to co najmniej 90 minut. Zobacz [Alerty i progi](/help/mobile-alerts). Lampy Radion mają też własne alerty w **Ustawieniach Radion**, opisane wyżej.

Jak karta Urządzenia ocenia urządzenie Bluetooth, które ucichło, opisano w [Urządzenia Bluetooth](/help/mobile-devices#devices-bluetooth).

## Na Cora Max {#on-cora-max}

Ten sam sprzęt ma własne strony na ekranie na ścianie. Więcej w [Sterowaniu sprzętem z Cora Max](/help/max-device-control).
