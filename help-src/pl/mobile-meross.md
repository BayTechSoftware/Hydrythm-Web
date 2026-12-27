---
title: Listwy zasilające Meross
description: Dodaj listwę zasilającą Meross, nazwij każde gniazdko, przełączaj je z Cora, ustaw harmonogramy z automatyzacjami i zobacz, czego listwa Meross nie oferuje.
section: Cora Mobile
reviewed: 2026-12-22
order: 22
group: Equipment
twin: max-meross
---

Listwa zasilająca Meross to listwa Wi-Fi, która działa z Twoim Cora Max w sieci domowej. Każde gniazdko staje się w Cora osobnym gniazdkiem. Porty USB liczą się jako jedno gniazdko, bo listwa przełącza je razem. **Wyłącz wszystkie** i **Włącz wszystkie** przełączają gniazdka po kolei i najpierw pytają, więc jedno dotknięcie nie wyłączy wszystkiego przez pomyłkę. Twój telefon nigdy nie rozmawia z listwą: każde polecenie z telefonu idzie przez Cora Cloud do Cora Max, który ją obsługuje i przełącza w Twojej sieci. Cora nie jest powiązana z Meross.

## Czego potrzebujesz {#what-you-need}

- Cora Max w akwarium, włączonego i online.
- Listwy najpierw skonfigurowanej w aplikacji Meross, w Wi-Fi 2.4 GHz, tej samej sieci, której używa Twój Cora Max. Model, który działa też z Apple Home, może być także w Apple Home. To nie szkodzi.
- E-maila i hasła do konta Meross.

## Dodawanie listwy {#adding}

1. Przejdź do **Urządzenia → Dodaj urządzenie → Inne marki → Meross**.
2. Zaloguj się na konto Meross. Cora potrzebuje tego raz, żeby pobrać klucz, dzięki któremu Twój Cora Max może rozmawiać z listwą. Twoje hasło nie jest zapisywane. Jeśli Meross poprosi o kod, wpisz go.
3. Wybierz listwę, którą znajdzie Cora. Twój Cora Max szuka jej sam w Twojej sieci, więc nie wpisujesz żadnego adresu. Jeśli jej nie ma na liście, dotknij **Szukaj ponownie**.
4. Powiedz, co jest podłączone do każdego gniazdka (**Pompa powrotna**, **Grzałka**, **Oświetlenie**, **Odpieniacz** lub **Inne**) i nadaj mu nazwę. Gniazdka to od **Switch 1** do **Switch 6**, plus **USB**. Akwarium wybierasz raz dla całej listwy.
5. Gdy napisze, że listwa jest gotowa, każde gniazdko jest na liście gniazdek akwarium.

## Przełączanie i odczyt {#switching}

Strona listwy pokazuje jej **Stan**: **Online**, **Model**, **Oprogramowanie** i **Adres IP**, oraz listę jej gniazdek z przełącznikiem włącz i wyłącz przy każdym. Dotknij gniazdka, by otworzyć jego stronę: **Włącz** lub **Wyłącz**, **Wstrzymaj na czas karmienia** (tylko pompa powrotna lub odpieniacz, gniazdko wyłącza się na 10 minut, a Cora je ponownie włącza) i **Co jest podłączone?**. Menu z trzema kropkami ma **Zmień nazwę**, **Ustawienia** (tam przenosisz gniazdko do innego akwarium) i **Usuń urządzenie** (całą listwę). Na pulpicie każde gniazdko ma własny kafelek **Gniazdko**, który pokazuje **Włączone** lub **Wyłączone**, a nie waty. W **Urządzenia** listwa to jeden wiersz w **Zasilanie i gniazda**. Pod każdym gniazdkiem strona pokazuje jego najbliższy harmonogram, na przykład *Włączone o 10:00*.

## Harmonogramy {#schedules}

Strona gniazdka ma kartę **Harmonogramy**. Harmonogram tam to automatyzacja Cora z wyzwalaczem czasowym, która **włącza** lub **wyłącza** to gniazdko o wybranej porze w wybrane dni. Pojawia się też w **Automatyzacje** i możesz go edytować w obu miejscach. Działa z Cora Cloud, więc o zaplanowanej porze musi być internet. Listwa nie ma własnego harmonogramu, z którego korzysta Cora.

## Czego ta listwa nie oferuje {#not-available}

- Brak odczytów mocy: bez watów, napięcia, natężenia i energii.
- Brak ochrony przed przetężeniem, ani od listwy, ani od Cora. Jeśli do gniazdka jest podłączona grzałka, daj jej własny termostat.
- Brak ustawienia **Po utracie zasilania**. Co gniazdko robi po powrocie prądu, decyduje listwa.
- Brak ustawień przycisku i światełka listwy oraz brak harmonogramów zapisanych na listwie.

## Gdy listwa jest offline {#offline}

Twój Cora Max regularnie pyta listwę o jej stan. Jeśli listwa nie zgłasza się przez 15 minut, Cora pokazuje ją jako offline i wywołuje *przestało się zgłaszać*. Gdy jest offline, jej elementy sterujące są wyszarzone, a polecenie jest odrzucane bez wysyłania czegokolwiek. Jeśli router da listwie nowy adres, Cora Max sam ją znajdzie ponownie i zapamięta nowy adres. Nie musisz nic robić.

## Automatyzacje i sceny {#automations}

Każde gniazdko jest osobnym gniazdkiem, więc możesz użyć go w regułach, scenach i Cora Assistant, ustawiając **Włączone** lub **Wyłączone**. Nie ma trybu automatycznego. Wyzwalaczem może być [włączenie lub wyłączenie gniazdka](/help/mobile-automation#triggers), a listwa, która przestaje się zgłaszać, wywołuje alert. Zobacz [Automatyzacje i sceny](/help/mobile-automation). Każde polecenie widać w Dzienniku aktywności.

## Rozwiązywanie problemów {#troubleshooting}

- *Listwa nie jest znajdowana.* Sprawdź, czy jest włączona, czy została najpierw skonfigurowana w aplikacji Meross i czy jest w tej samej sieci 2.4 GHz co Twój Cora Max. Potem dotknij **Szukaj ponownie**.
- *Logowanie się nie udaje.* Sprawdź e-mail i hasło, logując się w aplikacji Meross. Jeśli Meross poprosi o kod, wpisz go. Cora nie przechowuje Twojego hasła, więc możesz zalogować się ponownie w każdej chwili.
- *Polecenie jest odrzucane, gdy listwa jest offline.* Nic nie zostało wysłane. Sprawdź, czy listwa ma prąd i Wi-Fi oraz czy Twój Cora Max jest włączony i online. Listwa wraca sama, gdy znów się zgłosi.
- *Listwa zmieniła adres.* Nie musisz nic robić. Cora Max znajdzie ją ponownie.
