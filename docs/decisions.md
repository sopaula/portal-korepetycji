# Rejestr decyzji - portal do korepetycji

## 1. Cel dokumentu

W tym pliku zapisuję decyzje dotyczące działania portalu i zakresu MVP.

Część zasad została ustalona z opiekunem na podstawie `brief.md` i `domain-rules.md`.

## 2. Decyzje ustalone z opiekunem

| Pytanie | Decyzja | Status |
| --- | --- | --- |
| Kto korzysta z aplikacji w MVP? | Tylko korepetytor. Uczniowie i rodzice nie mają osobnego logowania | Zatwierdzone |
| Czy jeden płatnik może być przypisany do kilku uczniów? | Tak, każdy uczeń ma osobną kartotekę i rozliczenia | Zatwierdzone |
| Czy uczniowie mogą sami zmieniać terminy w aplikacji? | Nie, zmiany wprowadza korepetytor | Zatwierdzone |
| Czy w MVP będą wnioski o zmianę terminu? | Nie | Zatwierdzone |
| Czy będą lekcje cykliczne? | Tak, seria będzie generowana jako pojedyncze rekordy lekcji | Zatwierdzone |
| Co się dzieje po przesunięciu jednej lekcji z serii? | Zmieniamy tylko wybraną lekcję | Zatwierdzone |
| Co, jeśli jeden termin z tworzonej serii koliduje z inną lekcją? | Odrzucamy całą serię i pokazujemy datę kolizji | Zatwierdzone |
| Kto oznacza lekcję jako odbytą? | Korepetytor | Zatwierdzone |
| Czy lekcja automatycznie zmienia status po zakończeniu? | Nie, korepetytor musi ręcznie potwierdzić status | Zatwierdzone |
| Czy automatycznie sprawdzamy zasadę odwołania 24 h? | Nie, korepetytor sam oznacza lekcję jako płatną lub bezpłatną | Zatwierdzone |
| Kto może zwolnić ucznia z opłaty za odwołanie? | Korepetytor | Zatwierdzone |
| Czy tworzymy osobną tabelę należności? | Nie, cena i termin płatności będą zapisane przy lekcji | Zatwierdzone |
| Kiedy należność staje się zaległa? | Gdy minął termin płatności, a lekcja nadal nie została opłacona | Zatwierdzone |
| Czy jedna wpłata może dotyczyć kilku lekcji? | Tak, również z różnych miesięcy | Zatwierdzone |
| Czy obsługujemy wpłaty częściowe? | Nie w MVP | Zatwierdzone |
| Czy potrzebna jest historia korekt kwot? | Nie, wystarczy prosta edycja należności | Zatwierdzone |
| Jak będą wyglądały notatki? | Proste pole tekstowe w kartotece ucznia | Zatwierdzone |
| Który wariant przypomnień wybieramy? | Wariant (a), czyli zadania korepetytora, połączony z listą najbliższych lekcji | Zatwierdzone |
| Co pojawi się na liście zadań? | Lekcje bez zatwierdzonego statusu i zaległe płatności | Zatwierdzone |
| Czy wysyłamy automatyczne przypomnienia? | Nie, informacje będą dostępne tylko w panelu | Zatwierdzone |
| Czy korzystamy z prawdziwych danych uczniów? | Nie, projekt będzie działał na fikcyjnych danych testowych | Zatwierdzone |
| Czy w ramach projektu ustalamy formalnego administratora danych i okres przechowywania prawdziwych danych? | Nie, nie przygotowujemy teraz systemu do pracy z prawdziwymi danymi uczniów | Zatwierdzone |
| Na jaki maksymalny okres tworzymy serię lekcji? | Maksymalnie 12 tygodni. Przy tworzeniu serii wybieram datę końcową | Zatwierdzone |
| Czy można dodawać lekcje po fakcie? | Tak, korepetytor może dodać wcześniejszą lekcję i od razu ustawić jej status | Zatwierdzone |
| Czy potrzebny jest osobny status `przełożona`? | Nie, wystarczy zmiana daty i godziny istniejącej lekcji | Zatwierdzone |
| Jaki jest domyślny termin płatności? | Ostatni dzień miesiąca, w którym odbyła się lekcja. Korepetytor może zmienić termin | Zatwierdzone |
| Kiedy ustawiamy termin płatności (`due_date`)? | W chwili powstania należności, a nie przy planowaniu lekcji | Zatwierdzone |
| Jak przypisywać jedną wpłatę do kilku lekcji? | Pole `payment_id` przy lekcji. Kilka lekcji może wskazywać tę samą wpłatę | Zatwierdzone |
| Czy można łączyć w jednej wpłacie lekcje różnych uczniów? | Tak, jeśli mają tego samego płatnika | Zatwierdzone |
| Które lekcje wliczają się do długu i można je opłacić? | Tylko wymagalne: `odbyta` albo `odwołana`/`nieodbyta` z `is_chargeable = true`. Ten sam filtr dla listy długu i walidacji wpłaty | Zatwierdzone |
| Co sprawdzamy przy zapisie wpłaty? | Niepusta lista lekcji, każda wymagalna i nieopłacona, ten sam korepetytor, ten sam płatnik, suma równa kwocie wpłaty | Zatwierdzone |
| Co zrobić z błędnie zapisaną wpłatą? | Korepetytor może poprawić lub usunąć wpłatę. Przy usunięciu `payment_id` w lekcjach ustawia się na `NULL` (`ON DELETE SET NULL`). To świadome uproszczenie (sekcja 4) | Zatwierdzone |
| Czy można zmienić cenę już opłaconej lekcji? | Najpierw trzeba odpiąć lekcję od wpłaty, poprawić cenę i ponownie zapisać rozliczenie | Zatwierdzone |
| Czy jeden uczeń może zmienić płatnika? | Tak. `payer_id` jest zapisany też przy lekcji, więc wcześniejsze rozliczenia zostają przy pierwotnym płatniku | Zatwierdzone |
| Jakie dane będą zapisane w kartotece ucznia? | Imię i nazwisko, korepetytor, płatnik, stawka godzinowa, notatka i flaga `is_active` | Zatwierdzone |
| Jakie dane będą zapisane w kartotece płatnika? | Imię i nazwisko, opcjonalnie e-mail i numer telefonu oraz flaga `is_active` | Zatwierdzone |
| Czy usuwamy uczniów i płatników? | Nie, archiwizujemy przez `is_active = false`, żeby nie stracić historii lekcji | Zatwierdzone |
| W jakim typie zapisujemy kwoty? | `Integer` w groszach (`hourly_rate`, `price`, `amount`), zgodnie z Załącznikiem B. Cena lekcji jest zaokrąglona do pełnych złotych, więc `price` to wielokrotność 100 | Zatwierdzone |
| Jak liczyć i zaokrąglać cenę lekcji? | Stawka godzinowa razy czas lekcji. Kwotę każdej lekcji zaokrąglam do pełnych złotówek przez `Decimal` z `ROUND_HALF_UP` (74,50 zł daje 75 zł) | Zatwierdzone |
| Czy odwołane lekcje blokują termin w kalendarzu? | Nie, przy sprawdzaniu kolizji pomijam lekcje ze statusem `odwołana` | Zatwierdzone |
| W jakiej kolejności robię backend? | Najpierw migracja, jeden testowy korepetytor w bazie i rdzeń (kartoteki, kalendarz, płatności). Rejestrację i logowanie dopinam w następnym kroku | Zatwierdzone |
| Jaka baza danych? | PostgreSQL lokalnie przez docker-compose. Kolizje lekcji sprawdzam w kodzie, constraint w bazie może dojść później | Zatwierdzone (2026-12-07) |
| Kto zatwierdza większe zmiany zakresu MVP? | Każdą większą zmianę omawiam z opiekunem i zapisuję w tym dokumencie | Zatwierdzone |

## 3. Uzasadnienie wybranych rozwiązań

### PostgreSQL zamiast SQLite (2026-12-07)

Decyzja opiekuna: PostgreSQL uruchamiany lokalnie przez `docker-compose.yml`.

Powody:

- Czystsze migracje w Alembic. SQLite ma ograniczenia przy zmianie istniejących tabel (`ALTER TABLE`).
- Egzekwowane klucze obce (np. `ON DELETE SET NULL` przy wpłatach) i ścisłe typy dat.
- Łatwiejsze darmowe wdrożenie. Darmowe serwery często czyszczą lokalne pliki po restarcie, co kasuje bazę SQLite, a do Postgresa można podpiąć zewnętrzną darmową bazę.

Kolizje lekcji na razie sprawdzam w kodzie, w ramach transakcji (FastAPI/SQLAlchemy). W MVP z panelu korzysta tylko korepetytor, więc to wystarczy. Constraint `EXCLUDE USING gist` (z `btree_gist`, z pominięciem odwołanych lekcji) mogę dodać później, gdy kalendarz będzie działał.

### Lekcje cykliczne

Ograniczam tworzenie serii do 12 tygodni. Nie generuję wtedy od razu bardzo dużej liczby lekcji, a korepetytor nadal będzie mógł zaplanować zajęcia na dłuższy okres.

Każda lekcja zostanie zapisana jako osobny rekord, więc przełożenie jednego terminu nie zmieni całej serii.

Jeżeli jeden z generowanych terminów będzie zajęty, system odrzuci całą serię. Lekcje odwołane nie są brane pod uwagę przy sprawdzaniu kolizji.

### Statusy lekcji

Nie widzę potrzeby dodawania osobnego statusu `przełożona`.

Jeśli uczeń zmienia termin, korepetytor po prostu edytuje datę i godzinę lekcji. Pozwala to uniknąć dodatkowych statusów i niepotrzebnego komplikowania rozliczeń.

Chcę też umożliwić dodawanie zajęć po fakcie, ponieważ korepetytor może zapomnieć wpisać lekcję do kalendarza.

### Terminy płatności

Domyślny termin płatności to ostatni dzień miesiąca, w którym odbyła się lekcja.

Nie chcę jednak narzucać go wszystkim. Korepetytor powinien móc zmienić termin, np. na koniec kolejnego miesiąca.

Termin ustawiam dopiero wtedy, gdy powstaje należność. Gdybym ustawiała go przy planowaniu, lekcja przełożona na inny miesiąc miałaby nieaktualny termin.

Należność będzie zaległa dopiero po przekroczeniu ustawionego terminu.

### Kwoty

Wszystkie kwoty zapisuję jako liczby całkowite w groszach, tak jak wymaga Załącznik B. Najpierw planowałam pełne złote, ale zmieniłam to po sprawdzeniu załącznika. Cenę każdej lekcji nadal zaokrąglam do pełnych złotówek, więc `price` zawsze kończy się na `00`.

Do zaokrąglania używam `Decimal` z `ROUND_HALF_UP`, bo wbudowane `round()` zaokrągla połówki do liczby parzystej.

### Przypisywanie wpłat

Wykorzystuję pole `payment_id` w tabeli `lessons`.

Dzięki temu jedna wpłata może być przypisana do wielu lekcji, ale jedna lekcja nie może zostać opłacona dwa razy.

Nie potrzebuję osobnej tabeli do podziału kwot, ponieważ w MVP nie ma wpłat częściowych.

Przy zapisywaniu wpłaty system sprawdzi:

- Czy lista wybranych lekcji nie jest pusta.
- Czy każda lekcja jest wymagalna.
- Czy wybrane lekcje nie zostały już opłacone.
- Czy wszystkie należą do właściwego korepetytora.
- Czy dotyczą tego samego płatnika.
- Czy kwota wpłaty jest równa sumie należności.

Wpłata i powiązanie z lekcjami powinny zostać zapisane razem, żeby w przypadku błędu nie powstało niepełne rozliczenie.

### Zmiana płatnika

Korepetytor może zmienić płatnika przypisanego do ucznia.

Taka zmiana nie przepisuje wcześniejszych płatności na inną osobę, bo płatnik jest zapisany również przy każdej lekcji (`lessons.payer_id`). Nowe lekcje dostają nowego płatnika, a stare zostają bez zmian.

### Korekty płatności

Nie chcę tworzyć osobnej historii korekt.

Jeśli korepetytor błędnie zapisze wpłatę, powinien móc ją poprawić albo usunąć. Po usunięciu lekcje wracają do stanu nieopłaconych. Jest to świadome uproszczenie opisane w sekcji 4.

Nie można zmienić ceny opłaconej lekcji bez poprawienia jej rozliczenia, ponieważ wtedy kwoty przestaną się zgadzać.

Dlatego przed zmianą ceny korepetytor musi najpierw odpiąć lekcję od wpłaty.

Jeśli wpłata dotyczy kilku lekcji, zmiana jednej z nich będzie wymagała ponownego sprawdzenia całego rozliczenia.

### Archiwizacja

Uczniów i płatników nie usuwam, tylko ustawiam im `is_active = false`. Usunięcie ucznia zabrałoby historię jego lekcji i wpłat albo zostawiło lekcje bez ucznia.

### Kolejność prac

W modelu jest już tabela `tutors` z hasłem i `tutor_id` w pozostałych tabelach. Żeby nie stracić pierwszego tygodnia na samo logowanie, zaczynam od migracji, jednego testowego korepetytora w bazie i rdzenia aplikacji. Rejestrację i uwierzytelnianie robię jako kolejny krok.

### Dane i hosting

Na początku będę uruchamiać aplikację lokalnie i korzystać z fikcyjnych danych.

Przy wdrożeniu chciałabym wybrać rozwiązanie, które nie będzie generowało kosztów, o ile pozwoli na uruchomienie potrzebnych usług.

Konkretny hosting ustalę z opiekunem przed wdrożeniem.

## 4. Świadome uproszczenia wobec Załącznika B

Załącznik B opisuje rozliczenia trochę inaczej niż mój model. Te różnice opiekun zaakceptował razem z modelem danych. Zapisuję je, żeby było jasne, że to wybór, a nie przeoczenie.

| Załącznik B | Mój model w MVP | Dlaczego | Co tracę |
| --- | --- | --- | --- |
| Wpłaty tylko dopisywane, bez edycji i usuwania | Korepetytor może poprawić albo usunąć błędną wpłatę. Lekcje odpinają się przez `ON DELETE SET NULL` | Prostsze poprawianie pomyłek, bez osobnych wpisów korygujących | Po usunięciu nie ma śladu, że wpłata była. Nie widać historii poprawek |
| Status opłacenia wyliczany z wpłat | Lekcja jest opłacona, jeśli ma `payment_id`. Status nie jest osobnym polem, tylko wynika z tego powiązania | Bez wpłat częściowych jedna lekcja ma najwyżej jedną wpłatę, więc wystarczy klucz obcy | Nie da się rozliczyć jednej lekcji kilkoma wpłatami |

Jeśli później dojdą wpłaty częściowe albo prawdziwe dane, trzeba będzie wrócić do wpłat tylko dopisywanych (np. anulowanie przez osobny wpis zamiast usuwania) i tabeli łączącej wpłaty z lekcjami.

## 5. Najważniejsze zmiany po konsultacji

### Panel korepetytora

Początkowo planowałam osobne konta korepetytora, ucznia i rodzica.

Po konsultacji ograniczyliśmy MVP do panelu korepetytora. Uczniowie i płatnicy będą zapisani w bazie danych, ale nie będą mogli samodzielnie się logować.

### Lekcje cykliczne

Przy tworzeniu serii system od razu wygeneruje pojedyncze lekcje na wybrany okres, maksymalnie 12 tygodni.

Przełożenie jednego spotkania nie zmieni pozostałych terminów.

Jeśli choć jeden termin będzie kolidował z innymi zajęciami, cała seria zostanie odrzucona.

### Odwołania

Nie będę automatycznie sprawdzać zasady 24 godzin.

Korepetytor sam zdecyduje, czy odwołana lekcja jest płatna, czy bezpłatna. Odwołana lekcja zwalnia termin w kalendarzu.

### Płatności

W MVP nie będzie wpłat częściowych ani osobnej tabeli należności.

Cena i termin płatności będą zapisane przy lekcji. Jedna wpłata będzie mogła obejmować kilka lekcji, również z różnych miesięcy.

Do długu i do wpłat liczą się tylko lekcje wymagalne.

### Notatki i zadania

Notatki ograniczam do pola tekstowego przy uczniu.

W panelu korepetytora będą widoczne najbliższe lekcje i zadania wymagające uwagi, np. zatwierdzenie statusu zajęć lub sprawdzenie zaległej płatności.

Nie będzie wniosków uczniów ani automatycznych przypomnień SMS lub e-mail.

### Baza danych (2026-12-07)

Zamiast SQLite używam PostgreSQL, zgodnie z zaleceniem opiekuna. Uzasadnienie jest w sekcji 3.

### Dane

Do tworzenia i testowania aplikacji wykorzystam tylko fikcyjne dane.
