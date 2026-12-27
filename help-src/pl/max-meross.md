---
title: Listwy zasilające Meross w Cora Max
description: Dodaj listwę zasilającą Meross z Cora Max, przełączaj każde gniazdko z jego kafelka na panelu, ustaw harmonogramy i napraw listwę, która przeszła offline.
section: Cora Max
reviewed: 2026-12-22
order: 8
group: Equipment
twin: mobile-meross
---

Twój Cora Max to jedyne urządzenie, które rozmawia z listwą zasilającą Meross. Trzyma połączenie z listwą, znajduje ją w sieci domowej i przełącza każde gniazdko. Każde gniazdko listwy jest w Cora osobnym gniazdkiem, porty USB to jedno gniazdko. **Wyłącz wszystkie** i **Włącz wszystkie** przełączają gniazdka po kolei i najpierw pytają. Wszystko z [Listwy zasilające Meross](/help/mobile-meross) obowiązuje też w Cora Max. Cora nie jest powiązana z Meross.

## Dodawanie listwy {#adding}

1. Przejdź do **Urządzenia → Dodaj urządzenie → Inne marki → Meross**.
2. Zaloguj się na konto Meross. Cora potrzebuje tego raz, żeby pobrać klucz, dzięki któremu Cora Max może rozmawiać z listwą. Twoje hasło nie jest zapisywane. Jeśli Meross poprosi o kod, wpisz go.
3. Wybierz listwę, którą Cora Max znajdzie w Twojej sieci. Nie wpisujesz żadnego adresu. Jeśli jej nie ma na liście, dotknij **Szukaj ponownie**.
4. Powiedz, co jest podłączone do każdego gniazdka (**Pompa powrotna**, **Grzałka**, **Oświetlenie**, **Odpieniacz** lub **Inne**) i nadaj mu nazwę. Gniazdka to od **Switch 1** do **Switch 6**, plus **USB**. Akwarium wybierasz raz dla całej listwy.
5. Gdy napisze, że listwa jest gotowa, każde gniazdko jest na liście gniazdek akwarium.

Jeśli listwa nie zostanie znaleziona, skonfiguruj ją najpierw w aplikacji Meross i sprawdź, czy jest w tej samej sieci 2.4 GHz co Cora Max.

## Przełączanie i odczyt {#switching}

Każde gniazdko jest osobnym gniazdkiem. Jego kafelek na panelu pokazuje **Włączone** lub **Wyłączone**, a nie waty, z najbliższym harmonogramem pod spodem (albo nazwą listwy, gdy harmonogramu nie ma). Przełącza je przycisk zasilania, dotknięcie kafelka otwiera stronę gniazdka, a przycisk harmonogramu otwiera jego harmonogramy. Na małym kafelku dotknij zamiast tego linijki pod **Włączone** lub **Wyłączone**. Jak dodać kafelek, opisuje [Edytowanie panelu Cora Max](/help/max-dashboard-editing#meross-tile).

Na Cora Max, który obsługuje listwę, przełączenie idzie bezpośrednio przez Twoją sieć domową, więc może działać, gdy nie masz internetu. Telefon, inne ekrany Cora Max, harmonogramy, sceny i automatyzacje potrzebują internetu. **Wstrzymaj na czas karmienia** (tylko pompa powrotna lub odpieniacz) wyłącza gniazdko na 10 minut, a Cora je ponownie włącza. Strona listwy pokazuje **Online**, **Model**, **Oprogramowanie** i **Adres IP** wraz z listą jej gniazdek. W **Urządzenia** listwa to jeden wiersz w **Zasilanie i gniazda**. Pod każdym gniazdkiem strona pokazuje jego najbliższy harmonogram, na przykład *Włączone o 10:00*.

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
