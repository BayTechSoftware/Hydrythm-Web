---
title: Harmonogramy sprzętu
description: Ułóż harmonogram dla pompy Jecod w edytorze, skopiuj program z innych pomp lub na inne pompy, zapisz i udostępnij oraz sprawdź, czy pompa go przyjęła.
section: Cora Mobile
reviewed: 2026-12-23
order: 14
group: Equipment
---

Na tej stronie nadasz pompie Jecod **harmonogram**: zestaw okresów, każdy z własną intensywnością, powtarzany codziennie. Otwórz go z **Urządzenia** → dotknij pompy.

Lampy i pompy innych marek mają harmonogramy na własnych stronach: [EcoTech](/help/mobile-ecotech), [Hydor](/help/mobile-hydor), a ReefDose od Red Sea w [Sterowaniu sprzętem](/help/mobile-device-control#red-sea).

![Strona pompy Jecod w Cora Mobile z jej harmonogramem](img/mobile-schedules.webp "Tryb karmienia i Tryb ręczny, co pompa robi w tej chwili, a pod nimi jej harmonogram z wykresem dnia.")

## Ręcznie albo Harmonogram {#same-all-day-or-schedule}

Na stronie pompy u góry są dwa przyciski: **Tryb karmienia** (*10 min*) i **Tryb ręczny** (*wybierz falę i prędkość*). Pod nimi jest karta **W tej chwili**: przełącznik zasilania, pierścień prędkości, co teraz działa, do kiedy, co będzie dalej i **Ustaw prędkość**. Potem jest karta **Harmonogram**: stan, na przykład **Działa**, przycisk odświeżania, **Harmonogramy** i **Edytuj harmonogram**, wykres dnia i kafelek dla każdego bloku.

Pompa pracuje w jednym z dwóch trybów:

- **Ręcznie** to jedna intensywność przez cały czas.
- **Harmonogram** to zestaw okresów powtarzany codziennie.

Aby przełączyć, dotknij **Tryb ręczny** i na górze panelu wybierz **Ręcznie** albo **Harmonogram**. Działający jest oznaczony *· działa*. Ustawienia fali i prędkości są pod **Ręcznie**. Gdy działa tryb ręczny, karta Harmonogram pokazuje **Tryb ręczny · harmonogram wstrzymany**, a **Powrót do harmonogramu** wraca do harmonogramu.

Gdy działa harmonogram, pierścień pokazuje prędkość jego najmocniejszego bloku, a tekst obok blok, który właśnie działa. W trybie ręcznym pierścień pokazuje prędkość pompy.

**Ustaw prędkość** zmienia cały harmonogram, także gdy działa tryb ręczny. Ustawiasz prędkość najmocniejszego bloku, a pozostałe bloki są przeskalowane w tej samej proporcji, w granicach możliwości pompy. Dotknij **Zastosuj**, a Cora zapisze nowy harmonogram w pompie.

Gdy telefon jest w sieci pompy, Cora wysyła Twój wybór prosto do pompy. Jeśli nie jest, wybór idzie przez Cora Max przy akwarium. Pompa Bluetooth musi być w zasięgu. Dopóki nie jest, wybór zmienia tylko to, co widzisz na ekranie.

Przerwa na karmienie na chwilę zdejmuje pompę z harmonogramu, a w telefonie harmonogram wraca tylko wtedy, gdy strona pompy pozostaje otwarta. Zobacz [Przerwa na karmienie](/help/mobile-device-control#jecod-feeding).

## Edytor harmonogramu

Aby zmienić harmonogram pompy Jecod (Jebao), otwórz jej stronę i dotknij **Edytuj harmonogram** na karcie Harmonogram. Dotknięcie kafelka bloku otwiera edytor na tym bloku.

Edytor ma takie części.

U góry są przycisk zamknięcia, **Cofnij**, **Ponów** i menu ⋮.

Wykres dnia pokazuje cały dzień od 0 do 24 godzin. Wysokość bloku to jego intensywność, a jego krawędzie możesz przeciągać.

Niżej jest wybrany blok. Przejdź do poprzedniego lub następnego, dodaj blok albo usuń go i ustaw początek oraz koniec. Jeszcze niżej wybierasz jego falę i ustawienia.

Dotknij **Zastosuj** na dole, aby wysłać harmonogram do pompy. Cora zapisuje całą dobę za jednym razem. Jeśli się nie uda, edytor mówi dlaczego i zachowuje Twoje zmiany. Jeśli zamkniesz edytor wcześniej, Cora najpierw pyta: *Odrzucić te zmiany?*

Menu ⋮ ma **Kopiuj z innej pompy**, **Przeciwfaza z**, **Kopiuj do innych pomp**, **Wczytaj…** i **Zapisz jako…**.


Pompa Hydor Koralia Wi-Fi używa tego samego edytora, z planami o pełnych godzinach lub w połowie godziny, które powtarzają się codziennie. Pompa tylko odbiera polecenia, więc jej strona pokazuje harmonogram, który Cora wysłała jako ostatni, a nie to, co zgłasza pompa. Zobacz [Pompy Hydor](/help/mobile-hydor#schedule).

:::warning Zastosuj wysyła harmonogram do urządzenia
Gdy dotkniesz **Zastosuj** w edytorze albo w **Ustaw prędkość**, Cora wysyła program do sprzętu, a sprzęt realizuje go według własnego zegara. Działa dalej niezależnie od tego, czy Cora może się z nim połączyć.
:::

## Kopiowanie programu na inne pompy {#copying-a-program-between-pumps}

Jeśli masz kilka pomp, które powinny pracować tak samo, ułóż jeden program i go skopiuj. Możesz kopiować w obie strony, a nic nie jest wysyłane, dopóki nie dotkniesz **Zastosuj**.

- **Kopiuj z…** (pod **Harmonogramy**; w menu ⋮ edytora to **Kopiuj z innej pompy**) pobiera harmonogram innej pompy cyrkulacyjnej z dowolnego Twojego akwarium: pompy Jecod lub Hydor. Każdy okres dostaje najbliższy tryb, jaki ma ta pompa, prędkości są ograniczane do tego, co może ona uruchomić, a **Co zmieni się w tej pompie** wymienia każdą zmianę. **Wczytaj do edytora** umieszcza kopię w edytorze tej pompy, gdzie możesz ją dopracować, a potem dotknąć **Zastosuj**. Pompa, której harmonogramu Cora jeszcze nie odczytała, jest wyszarzona, z podanym powodem.
- **Skopiuj harmonogram do…** przekazuje dobę tej pompy innym pompom w dowolnym z Twoich akwariów (Jecod lub Hydor), każda opisana jako *Akwarium · Pompa*. Zaznacz pompy i dotknij **Przejrzyj**. Nic nie jest jeszcze wysyłane. **Przejrzyj kopie** wymienia każdą pompę z jej stanem, **Nie zapisano**, **Zapisano na pompie** albo **Niepowodzenie** z powodem, oraz z liczbą zmian, które dostaje. **Otwórz edytor** otwiera własny edytor tej pompy ze skopiowaną dobą, z jego własnym przyciskiem **Zastosuj**, który wysyła ją tylko do tej pompy. Jeśli zapis się nie uda, wersja robocza zostaje, więc możesz spróbować ponownie. Jeśli wychodzisz, gdy część pomp nie jest zapisana, Cora najpierw pyta: *Odrzucić niezapisane kopie?*

## Zachowywanie i udostępnianie harmonogramu

Gdy masz harmonogram, który Ci odpowiada, nie musisz układać go od nowa.

- **Zapisz harmonogram jako…** zachowuje go pod nazwą. **Zapisane harmonogramy…** przywraca go później: **Wczytaj do edytora** otwiera go w edytorze, a **Zastosuj** go wysyła. W menu ⋮ edytora te dwie pozycje to **Zapisz jako…** i **Wczytaj…**.
- **Udostępnij ten harmonogram** zamienia go w krótki kod. **Wklej kod harmonogramu…** wczytuje do edytora kod, który ktoś Ci wysłał, a nic nie jest wysyłane, dopóki nie dotkniesz **Zastosuj**. To funkcja Cora Mobile. Kod przenosi tylko harmonogram. Nie daje nikomu dostępu do Twojego konta.

## Poza siecią pompy

Gdy telefon nie jest w sieci pompy, Cora Mobile łączy się przez Cora Max przy akwarium. Kilka rzeczy działa wtedy inaczej.

- W panelu **Tryb ręczny** opcje **Ręcznie** i **Harmonogram** przełączają pompę przez ten Cora Max.
- Zmiana harmonogramu, którą wysyłasz, przejdzie tylko wtedy, gdy ten Cora Max połączył się z pompą w ciągu ostatniej godziny. Jeśli nie, harmonogram Ci o tym powie i nie zmienisz go z miejsca, w którym jesteś.
- **Skopiuj harmonogram do…**, **Zapisz harmonogram jako…**, **Zapisane harmonogramy…**, **Udostępnij ten harmonogram**, **Wklej kod harmonogramu…** i **Kopiuj z…** wymagają telefonu w sieci pompy. Do tego czasu są wyszarzone, a menu wyjaśnia dlaczego.

Bez Cora Max przy akwarium możesz zmieniać pompę tylko wtedy, gdy telefon jest w jej sieci. Więcej w [Podłączaniu sprzętu](/help/mobile-connections#local-only).

Z pompą Bluetooth połączy się tylko telefon, który jest blisko niej. Stań w jej zasięgu, żeby ją przełączyć, zmienić harmonogram albo użyć którejś z tych opcji menu.

## Stosowanie programu

Pompie możesz jednym krokiem nadać zapisany harmonogram, bez ponownego układania okresów. Otwórz pompę, dotknij **Harmonogramy** na karcie **Harmonogram** i wybierz **Zapisane harmonogramy…**. Na liście są wszystkie harmonogramy zapisane dla tego akwarium, także te utworzone na innej pompie. Wybierz jeden i dotknij **Wczytaj do edytora**. Sprawdź go w edytorze, a potem dotknij **Zastosuj**. Zastąpi on cały dzień pompy.

## Czy się zapisało

Po zastosowaniu harmonogramu strona urządzenia pokazuje program, który realizuje pompa. Jeśli nie zgadza się z tym, co zapisano, zmiana nie dotarła. Sprawdź, czy urządzenie jest osiągalne, i spróbuj ponownie.
