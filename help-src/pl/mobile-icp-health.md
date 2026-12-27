---
title: ICP i raporty zdrowia
description: Prześlij PDF z testem ICP albo pozwól, żeby laboratorium go wysłało, przeczytaj ocenę, śledź każdy pierwiastek w czasie i uruchom Raport zdrowia całego systemu.
section: Cora Mobile
reviewed: 2026-12-22
order: 36
group: Intelligence
twin: max-intelligence
---

W zakładce **Inteligencja** są Twoje wyniki z laboratorium i raporty długoterminowe. Najpierw wybierz akwarium na górze. Wszystko na ekranie należy do tego akwarium.

![Zakładka Inteligencja](img/mobile-intelligence.webp "Prześlij ICP, uruchom raport zdrowia i zobacz, co się zmieniło od ostatniego razu.")

## Przesyłanie testu ICP {#uploading-an-icp-test}

Cora odczytuje raport PDF, który przysyła Ci laboratorium. Najpierw pobierz go z e-maila albo strony laboratorium. Zdjęć, skanów i zrzutów ekranu nie da się odczytać.

1. Dotknij **Przesłać ICP**.
2. Wybierz laboratorium albo zostaw **Auto: wykryj laboratorium**. Cora ma wskazówki dla ATI, Fauna Marin, Modern Reef, Oceamo, Reef Zlements i Triton.
3. Powiedz, czym jest próbka: **Woda z akwarium**, **Woda RO/DI**, **Mieszanka soli** albo **Inne**. Tylko woda z akwarium aktualizuje panel i alerty.
4. Sprawdź datę pobrania próbki. Laboratoria drukują datę analizy, więc Cora pyta o Twoją i na jej podstawie umieszcza wyniki na wykresach.
5. Dotknij **Wybierz PDF** i wybierz plik.

Zwykle trwa to minutę do dwóch. Nie zamykaj ekranu, a raport otworzy się, gdy tylko będzie gotowy. Nie musisz niczego przepisywać.

Możesz też wysłać PDF e-mailem na **icp@in.coraiq.tech**. Wyślij go z adresu e-mail, którym się logujesz, albo z potwierdzonego e-maila laboratorium (zobacz niżej), a dotrze tak jak wynik od laboratorium.

Jeśli prześlesz ten sam raport dwa razy, Cora pokaże ten, który już masz, i nie policzy go ponownie.

:::note Cora najpierw potrzebuje Twojej zgody
Analiza ICP wysyła raport do AI, więc wymaga **Pozwól Cora Assistant korzystać z zapisanych danych akwarium**. Jeśli to jest wyłączone, Cora zapyta przed przesłaniem. Zobacz [czego dotyczy przełącznik](/help/mobile-assistant#what-the-switch-covers).
:::

## Którego e-maila może użyć laboratorium {#which-email-a-lab-can-use}

Laboratorium albo wynik wysłany e-mailem znajduje Twoje konto po adresie e-mail, który zna. To Twój e-mail do logowania oraz każdy e-mail laboratorium, który dodasz w **Ustawienia → karta Twojego konta (Konto i subskrypcja) → E-maile laboratorium i ICP**.

1. Dotknij **Dodaj e-mail laboratorium** i wpisz adres, którego używa Twoje laboratorium.
2. Dotknij **Wyślij kod**. Cora wyśle 6-cyfrowy kod na ten adres. Wygasa po 10 minutach.
3. Wpisz kod i dotknij **Potwierdź**. Jeśli kod nie dotarł, dotknij **Wyślij kod ponownie**.

Możesz dodać do 3 e-maili laboratorium. Każdy pokazuje **Potwierdzony** albo **Czeka na kod**, a **Usuń** zdejmuje go z listy. Potem wyniki wysłane na ten adres nie trafiają już na Twoje konto. Nie można dodać adresu, który należy już do innego konta Cora.

Jeśli logujesz się ukrytym adresem Apple, laboratoria nie znajdą Twojego konta. Ekran ICP pokazuje wtedy kartę **Otrzymuj wyniki z laboratorium automatycznie**, która prowadzi do tego ustawienia. Gdy logujesz się przez Apple, wybierz **Udostępnij mój adres e-mail**, żeby uniknąć problemu.

## Wyślij do Cory: wyniki, które dostarcza laboratorium albo e-mail {#send-to-cora-results-a-lab-or-an-email-delivers-for-you}

Niektóre laboratoria mogą wysłać wynik prosto do Cory, a PDF z ICP wysłany e-mailem dociera w ten sam sposób. Nie musisz niczego przesyłać samodzielnie.

Jeśli masz jedno akwarium, wynik od zaufanego laboratorium albo wysłany przez Ciebie e-mailem trafia prosto do niego. Przy więcej niż jednym akwarium zobaczysz baner: *„Wynik laboratoryjny od {lab} czeka na Ciebie.”* Dotknij **Wybierz akwarium** i wybierz akwarium, do którego należy. Cora nie ustali tego sama.

Raport pokazuje u góry **Wysłane przez {lab}** albo **Otrzymano e-mailem**, więc odróżnisz go od przesłanego przez Ciebie.

Jeśli **Pozwól Cora Assistant korzystać z zapisanych danych akwarium** jest wyłączone, wynik czeka z komunikatem *Cora Assistant potrzebuje Twojej zgody, aby go odczytać.* Wyraź zgodę, a wynik zostanie dodany.

:::note Za pierwszym razem
Gdy wynik dotrze w ten sposób po raz pierwszy, Cora pokaże krótką podpowiedź, co się dzieje, żeby nie wyglądało to na błąd.
:::

### Pierwszy wynik od nowego laboratorium

Gdy laboratorium po raz pierwszy wysyła Ci wynik, Cora prosi o zatwierdzenie, zanim go gdziekolwiek doda, nawet jeśli masz tylko jedno akwarium. Zobaczysz, kto go wysłał, i możesz zaznaczyć **Ufaj temu laboratorium**, żeby następnym razem pominąć tę kontrolę dla wyników od niego.

Dotknij **Zatwierdź**, żeby dodać wynik, albo **Odrzuć**, żeby go usunąć bez dodawania do żadnego akwarium.

### Zaufane laboratoria i co widzą laboratoria {#trusted-labs}

**Ustawienia → Udostępnianie danych → Zaufane laboratoria** wymienia każde laboratorium, któremu zaufano. Lista pojawia się, gdy zaufasz co najmniej jednemu. **Odwołaj** usuwa laboratorium, więc jego kolejny wynik znów wymaga zatwierdzenia.

**Udostępniaj laboratoriom analizę Cora**, na tym samym ekranie, decyduje, co widzi laboratorium po wysłaniu Ci wyniku. Gdy jest włączone, widzi oceny i pisemną analizę Cory. Gdy jest wyłączone, widzi tylko, że wynik dotarł. Jest wyłączone, dopóki tego nie włączysz. Ten sam przełącznik jest też na raporcie przysłanym przez laboratorium.

Jeśli coś tu nie działa, zobacz [Rozwiązywanie problemów](/help/troubleshooting).

## Co dostajesz

![Raport ICP](img/mobile-icp-report.webp "Każdy raport ma ocenę i podsumowanie napisane dla Twojego akwarium.")

Dostajesz ocenę na 100 i podsumowanie zwykłym językiem, co to oznacza dla Twojego systemu, z uwzględnieniem typu akwarium, jego wieku i obsady.

Ocena porównuje Twoje wyniki z ich zakresami docelowymi, także z tymi, które ustawiono samodzielnie. Jeśli jakikolwiek wynik jest poza zakresem, ocena nie przekroczy 70, więc nie może pokazać **Zdrowe**. Jeśli któryś jest daleko poza zakresem, nie przekroczy 40, bez względu na to, jak dobre są pozostałe. Etykieta pod oceną to **Zdrowe** od 71 do 100, **Wymaga uwagi** od 40 do 70 i **Krytyczne** od 0 do 39. Raporty zdrowia są oceniane tak samo.

Śledzony jest każdy pierwiastek, w tym pierwiastki śladowe i zanieczyszczenia, a także główne parametry. Cora zapisuje wszystkie pierwiastki i zanieczyszczenia, które może podać laboratorium, a linia, którą niektóre laboratoria nazywają *Acidity*, to pH.

W każdym wierszu pierwiastka zobaczysz zakres wydrukowany przez laboratorium, pokazany jako *Zakres laboratorium*, obok własnego zakresu Cory dla tego pierwiastka. Pierwiastek, dla którego Cora nie ma zakresu odniesienia, ma znacznik **Brak zakresu Cora**. Raport mówi, ile pierwiastków ma zakres Cory, a resztę ocenia na podstawie ogólnej wiedzy rafowej. Cora Assistant komentuje każdy przebadany pierwiastek, a jego komentarz obowiązuje także wtedy, gdy nie ma zakresu Cory.

Jeśli laboratorium drukuje dla pierwiastka *n.d.* albo *not detected*, Cora zapisuje go jako 0 i podaje, że go nie wykryto.

Jeśli laboratorium podaje **ciężar właściwy** (lub gęstość względną) zamiast zasolenia, Cora zapisuje go jako zasolenie, nadal pokazane w SG, i ocenia według Twojego zakresu zasolenia.

:::note Rozpuszczony CO2 to nie CO2 w pomieszczeniu
**Rozpuszczony CO₂** w raporcie ICP to CO2 w wodzie, w mg/L. To inny odczyt niż CO2 w powietrzu w pomieszczeniu, który mierzy monitor powietrza w pomieszczeniu Inkbird. Mają różne zakresy i nigdy nie są mieszane.

:::

Karta **Od Twojego ostatniego ICP** pokazuje, co zmieniło się najbardziej od ostatniego razu. To zwykle najszybsza droga do nowego raportu.

Dotknij **Trendy**, żeby zobaczyć dowolny pierwiastek we wszystkich przesłanych testach. Tu ICP staje się naprawdę przydatne.

:::tip Ciekawie robi się przy drugim teście
Jeden ICP mówi, gdzie jesteś. Drugi mówi, w którą stronę zmierzasz, i na tym możesz działać. Testuj w regularnym rytmie i nie czekaj, aż coś pójdzie nie tak.
:::

## Test wody RO/DI albo wody źródłowej

Jeśli przesyłasz wodę RO/DI albo inną wodę źródłową, wybierz przy przesyłaniu **Woda RO/DI**. Cora nie ocenia jej według celów Twojego akwarium. Podaje prosty werdykt, czy woda jest wystarczająco czysta do użycia, i trzyma te liczby poza odczytami akwarium. Jest zapisywana jako osobny raport. Cora robi to samo dla **Mieszanka soli** albo **Inne**: mówi, jak wygląda próbka, i nie ocenia jej jak Twojego akwarium.

## Raporty zdrowia {#health-reports}

**Raport zdrowia** to głębsze sprawdzenie całego systemu, robione od czasu do czasu. Bierze pod uwagę razem każdy parametr, każde źródło, dozowanie, historię i ostatnie wyniki ICP. Jeśli skonfigurowano kamerę z Monitorem odpieniacza, patrzy też na wydajność odpieniacza: Twoje kubki na dobę z ostatnich 7 dni na tle zwykłych.

Dotknij **Raport zdrowia**, a potem **Generuj**. Zwykle trwa to około dwudziestu sekund. Tak jak analiza ICP, wymaga **Pozwól Cora Assistant korzystać z zapisanych danych akwarium**.

Używaj go, gdy chcesz dokładnie przyjrzeć się akwarium. Dobre momenty to czas przed dużą zmianą, po problemie albo co kilka tygodni dla kontroli.

Otwarty raport ma na górze przyciski do eksportu jako PDF, udostępnienia zdjęcia akwarium albo usunięcia.

## ICP a Twoje sondy

Cora porównuje wyniki z laboratorium z tym, co zgłasza Twój sprzęt. Jeśli sonda alkaliczności pokazuje 8,4, a ICP 7,6, chcesz o tym wiedzieć, a Cora to pokazuje i nie wybiera po cichu jednej wartości.

To jedna z najbardziej przydatnych rzeczy, jakie ICP robi w Corze. Traktuj to jako **trzecią opinię**. Nie jest ostatnim słowem. Laboratoria się różnią, a sposób pobrania, przechowywania i wysyłki próbki zmienia wynik. Pojedynczy ICP to dowód, a dwa zgodne testy liczą się dużo bardziej niż jeden. Jeśli różnica się utrzymuje, sprawdź sondę. To nie dowodzi, że sonda się myli.

:::tip Zmiana laboratorium albo metody testu
Jeśli zmienisz laboratorium albo przejdziesz między testami ICP-OES i ICP-MS tego samego laboratorium, wyniki mogą się przesunąć, choć w akwarium nic się nie zmieniło. Cora zwraca na to uwagę przy porównaniu. ICP-OES nie mierzy bardzo niskich stężeń chromu, cyny, niklu, miedzi, kobaltu ani selenu. Wynik **Poniżej wykrywalności** dla nich w teście ICP-OES nie oznacza więc, że w akwarium ich nie ma.
:::

## Twój limit

Plan ustala, ile analiz ICP i Raportów zdrowia dostajesz co miesiąc. Linijka pod przyciskami pokazuje, ile wykorzystano. Liczby dla każdego planu są w [Planach i subskrypcjach](/help/mobile-plans).

Gdy analizy ICP się wyczerpią, Cora najpierw pokaże plany, na które możesz przejść. Jeśli wolisz nie zmieniać planu, zapyta **Zapisać wyniki bez analizy AI?** Dotknij **Zapisz moje wyniki**, a Cora i tak odczyta raport i zapisze każdą wartość, więc trendy, historia i odczyty zaktualizują się normalnie. Ocena i pisemna analiza pozostaną zablokowane. Możesz uruchomić je później z samego raportu, gdy będziesz mieć analizę ICP do wykorzystania.

Niezależnie od limitu planu Cora przyjmuje do 10 przesłanych ICP dziennie. Przesłanie odrzucone z tego powodu nie zużywa analiz ICP z planu. Cora Mobile pokazuje jednak tylko ogólny błąd przesyłania, więc jeśli przesyłanie zacznie zawodzić po wielu próbach w jednym dniu, spróbuj jutro.

## Gdzie są raporty

Ekran Inteligencja trzyma oba rodzaje osobno. Wyniki z laboratorium są w **RAPORTY ICP**, a wygenerowane przeglądy w **RAPORTY ZDROWIA**. Każda lista pokazuje najnowsze na górze, z oceną. Dotknij raportu, żeby otworzyć go ponownie w całości.

Obie listy są w zakładce **Inteligencja**. Wybierz akwarium na górze.
