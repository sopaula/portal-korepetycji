# Model danych - portal do korepetycji
 
## 1. Cel dokumentu
 
Celem dokumentu jest przygotowanie modelu bazy danych dla portalu do korepetycji.
 
Chcę określić, jakie tabele będą potrzebne, jakie dane będą w nich zapisywane i jak będą ze sobą połączone.
 
Model przygotowałam na podstawie `brief.md`, `domain-rules.md` oraz ustaleń z opiekunem. Propozycje z sekcji 8 zaakceptował opiekun, a jego uwagi wprowadziłam przed pierwszą migracją.
 
## 2. Założenia
 
W MVP z aplikacji będzie korzystał tylko korepetytor. Uczniowie i rodzice nie będą mieli osobnych kont, ale ich dane będą zapisane w bazie.
 
Baza powinna pozwalać na:
 
- Dodawanie uczniów i płatników.
- Przypisanie kilku uczniów do jednego płatnika.
- Archiwizowanie uczniów i płatników bez usuwania ich historii.
- Zapisywanie pojedynczych i cyklicznych lekcji.
- Zmienianie terminów i statusów zajęć.
- Oznaczanie odwołanych lekcji jako płatnych lub bezpłatnych.
- Zapisywanie jednej wpłaty za kilka lekcji, również z różnych miesięcy.
- Sprawdzanie nieopłaconych i zaległych zajęć.
- Zapisywanie krótkich notatek o uczniach.
- Wyświetlanie najbliższych lekcji i zadań korepetytora.
 
Nie planuję osobnej tabeli należności, historii korekt ani obsługi wpłat częściowych.
 
Wszystkie kwoty zapisuję jako `Integer` w groszach, tak jak wymaga Załącznik B. Przykładowo 80 zł to w bazie `8000`. Nie ma wtedy problemów z liczbami zmiennoprzecinkowymi przy sumowaniu. Cenę lekcji nadal zaokrąglam do pełnych złotówek, więc `price` zawsze jest wielokrotnością 100. Na złotówki zamieniam kwoty dopiero przy wyświetlaniu.
 
## 3. Proponowane tabele
 
### 3.1. Korepetytor - `tutors`
 
Tabela będzie przechowywać informacje o korepetytorze korzystającym z aplikacji.
 
| Pole | Typ | Opis |
|---|---|---|
| `id` | Integer, PK | Identyfikator korepetytora |
| `name` | String | Imię i nazwisko |
| `email` | String, unique | Adres e-mail |
| `password_hash` | String | Hasło zapisane w postaci skrótu |
 
Jeden korepetytor może mieć wielu uczniów, płatników i wiele lekcji.
 
W MVP nie będzie kont uczniów ani rodziców, dlatego nie potrzebuję na razie rozbudowanego systemu ról.
 
Tabelę tworzę już w pierwszej migracji, bo `tutor_id` jest w pozostałych tabelach. Na początku dodam do niej jednego testowego korepetytora (seed z fikcyjnymi danymi). Rejestrację i logowanie zrobię jako kolejny krok, po rdzeniu aplikacji.
 
### 3.2. Uczeń - `students`
 
Tabela będzie przechowywać kartoteki uczniów.
 
| Pole | Typ | Opis |
|---|---|---|
| `id` | Integer, PK | Identyfikator ucznia |
| `tutor_id` | Integer, FK | Korepetytor prowadzący ucznia |
| `payer_id` | Integer, FK | Aktualny płatnik ucznia |
| `name` | String | Imię i nazwisko ucznia |
| `hourly_rate` | Integer | Stawka za godzinę zajęć w groszach |
| `notes` | Text, nullable | Prywatne notatki korepetytora |
| `is_active` | Boolean, NOT NULL, domyślnie `true` | Czy uczeń jest aktualnie prowadzony |
 
Każdy uczeń ma osobną kartotekę, lekcje i rozliczenia.
 
Jeden płatnik może być przypisany do kilku uczniów, np. rodzic może opłacać zajęcia dwojga dzieci.
 
Stawkę godzinową zapisuję przy uczniu, żeby nie trzeba było wpisywać jej przy każdej lekcji. Cenę konkretnej lekcji będę jednak zapisywać osobno, ponieważ stawka może się później zmienić.
 
Ucznia, który skończył zajęcia, nie usuwam. Ustawiam `is_active = false`, dzięki czemu znika z bieżących list, ale jego lekcje i rozliczenia zostają w bazie.
 
### 3.3. Płatnik - `payers`
 
Tabela będzie przechowywać informacje o osobach, które opłacają zajęcia.
 
| Pole | Typ | Opis |
|---|---|---|
| `id` | Integer, PK | Identyfikator płatnika |
| `tutor_id` | Integer, FK | Korepetytor, do którego należy kartoteka |
| `name` | String | Imię i nazwisko płatnika |
| `email` | String, nullable | Adres e-mail |
| `phone` | String, nullable | Numer telefonu |
| `is_active` | Boolean, NOT NULL, domyślnie `true` | Czy płatnik jest aktualny |
 
Płatnikiem może być rodzic, opiekun albo sam pełnoletni uczeń.
 
Nie tworzę osobnej tabeli rodziców, ponieważ w rozliczeniach najważniejsze jest to, kto płaci za lekcje.
 
Przykładowo jeden rodzic może mieć przypisanych dwoje dzieci. Każde dziecko ma własne zajęcia, ale oboje mają ten sam `payer_id`.
 
Płatnika też archiwizuję przez `is_active = false` zamiast go usuwać, bo jest powiązany z lekcjami i wpłatami.
 
### 3.4. Lekcja - `lessons`
 
Tabela będzie przechowywać informacje o zaplanowanych i przeprowadzonych zajęciach.
 
| Pole | Typ | Opis |
|---|---|---|
| `id` | Integer, PK | Identyfikator lekcji |
| `tutor_id` | Integer, FK | Korepetytor prowadzący lekcję |
| `student_id` | Integer, FK | Uczeń uczestniczący w lekcji |
| `payer_id` | Integer, FK | Płatnik przypisany do tej lekcji |
| `payment_id` | Integer, FK, nullable, `ON DELETE SET NULL` | Wpłata, którą rozliczono lekcję |
| `start_at` | DateTime | Data i godzina rozpoczęcia |
| `end_at` | DateTime | Data i godzina zakończenia |
| `status` | String | Aktualny status lekcji |
| `is_chargeable` | Boolean | Czy za lekcję należy zapłacić |
| `price` | Integer | Kwota należna za lekcję w groszach, zaokrąglona do pełnych złotych |
| `due_date` | Date, nullable | Termin płatności |
 
Więzy w bazie:
 
- `CHECK (end_at > start_at)` - lekcja nie może kończyć się przed rozpoczęciem ani w tej samej chwili.
- `CHECK (price >= 0)` - cena nie może być ujemna.
- `CHECK (price % 100 = 0)` - cena jest zawsze pełną kwotą w złotych.
- `CHECK (status IN ('zaplanowana', 'odbyta', 'odwołana', 'nieodbyta'))` - w bazie nie zapisze się inny status.
- `payment_id` z `ON DELETE SET NULL` - jeśli usunę błędną wpłatę, lekcje wracają do stanu nieopłaconych i baza nie zwraca błędu klucza obcego.
 
Proponowane statusy:
 
- `zaplanowana` - lekcja znajduje się w kalendarzu.
- `odbyta` - zajęcia zostały przeprowadzone.
- `odwołana` - zajęcia zostały odwołane.
- `nieodbyta` - lekcja nie doszła do skutku.
 
Korepetytor będzie ręcznie zmieniał status lekcji. Sam upływ czasu nie może automatycznie oznaczyć jej jako odbytej.
 
Pole `is_chargeable` pozwoli określić, czy za odwołane lub nieodbyte zajęcia należy zapłacić. Nie będę automatycznie sprawdzać zasady 24 godzin.
 
Cenę i termin płatności zapisuję bezpośrednio przy lekcji, dlatego nie potrzebuję osobnej tabeli należności.
 
Cenę wyliczam i zapisuję przy planowaniu lekcji. Pole `due_date` ustawiam dopiero w chwili powstania należności, czyli gdy korepetytor oznaczy lekcję jako `odbyta` albo jako płatną `odwołaną` lub `nieodbytą`. Domyślnie jest to ostatni dzień miesiąca, w którym była lekcja. Gdybym ustawiała termin przy planowaniu, lekcja przełożona na inny miesiąc miałaby nieaktualny termin płatności. Dla zaplanowanych lekcji `due_date` jest puste.
 
Dodałam też `payer_id`, żeby zapamiętać, kto odpowiadał za konkretną lekcję. Dzięki temu późniejsza zmiana płatnika w kartotece ucznia nie zmieni wcześniejszych rozliczeń.
 
Pole `payment_id` będzie wskazywać wpłatę, którą opłacono lekcję. Jeśli jest puste, lekcja nie została jeszcze rozliczona.
 
Przyjęłam, że każda płatna lekcja może zostać przypisana tylko do jednej wpłaty, ponieważ w MVP nie obsługujemy wpłat częściowych.
 
### 3.5. Wpłata - `payments`
 
Tabela będzie przechowywać informacje o otrzymanych płatnościach.
 
| Pole | Typ | Opis |
|---|---|---|
| `id` | Integer, PK | Identyfikator wpłaty |
| `tutor_id` | Integer, FK | Korepetytor, do którego należy wpłata |
| `payer_id` | Integer, FK | Osoba dokonująca wpłaty |
| `amount` | Integer | Kwota wpłaty w groszach |
| `paid_at` | Date | Data otrzymania pieniędzy |
| `method` | String, nullable | Sposób płatności, np. BLIK, gotówka lub przelew |
 
Więzy w bazie:
 
- `CHECK (amount > 0)` - wpłata musi mieć dodatnią kwotę.
 
Jedna wpłata będzie mogła obejmować kilka lekcji, także z różnych miesięcy.
 
Może również dotyczyć zajęć kilkorga dzieci, jeśli mają tego samego płatnika.
 
Przy zapisywaniu wpłaty system powinien sprawdzić:
 
- Czy lista wybranych lekcji nie jest pusta.
- Czy wszystkie wybrane lekcje należą do właściwego korepetytora.
- Czy mają przypisanego tego samego płatnika, zgodnego z płatnikiem wpłaty.
- Czy każda z nich jest wymagalna (definicja w sekcji 3.6).
- Czy nie zostały już opłacone.
- Czy kwota wpłaty jest równa sumie cen wybranych lekcji.
 
Nie będzie możliwości zapisania wpłaty częściowej.
 
Nie można też ręcznie zmienić kwoty zapisanej wpłaty, jeśli nie zgadza się z sumą przypisanych do niej lekcji. Przy edycji wpłaty system sprawdza tę samą zgodność co przy zapisie.
 
Chcę też, żeby zapisanie wpłaty i przypisanie jej do lekcji odbywało się w jednej transakcji. Jeśli pojawi się błąd, system nie powinien zapisać tylko części rozliczenia.
 
### 3.6. Lekcja wymagalna
 
Żeby lista długu i walidacja wpłaty liczyły to samo, ustalam jedną definicję lekcji wymagalnej, czyli takiej, za którą trzeba zapłacić:
 
`status = 'odbyta'` LUB (`status IN ('odwołana', 'nieodbyta')` AND `is_chargeable = true`)
 
Z tego filtra korzystają:
 
- Lista nieopłaconych lekcji - wymagalne lekcje z pustym `payment_id`.
- Lista zaległych lekcji - wymagalne lekcje z pustym `payment_id` i `due_date` w przeszłości.
- Walidacja wpłaty - można przypisać tylko lekcje wymagalne.
 
Przyszłe lekcje ze statusem `zaplanowana` nie wpadają więc do długu i nie da się ich opłacić z góry. Filtr chcę mieć w jednym miejscu w kodzie, a nie kopiować go do kilku zapytań.
 
## 4. Relacje między tabelami
 
| Relacja | Typ | Wyjaśnienie |
|---|---|---|
| `tutors` - `students` | 1:N | Jeden korepetytor może prowadzić wielu uczniów |
| `tutors` - `payers` | 1:N | Jeden korepetytor może mieć wielu płatników |
| `tutors` - `lessons` | 1:N | Jeden korepetytor może prowadzić wiele lekcji |
| `tutors` - `payments` | 1:N | Jeden korepetytor może zapisać wiele wpłat |
| `payers` - `students` | 1:N | Jeden płatnik może opłacać zajęcia kilku uczniów |
| `students` - `lessons` | 1:N | Jeden uczeń może mieć wiele lekcji |
| `payers` - `lessons` | 1:N | Jeden płatnik może odpowiadać za wiele lekcji |
| `payers` - `payments` | 1:N | Jeden płatnik może dokonać wielu wpłat |
| `payments` - `lessons` | 1:N | Jedna wpłata może rozliczyć kilka lekcji |
 
Najważniejsze jest dla mnie rozdzielenie ucznia od płatnika oraz lekcji od wpłaty.
 
Mogę wtedy przypisać kilku uczniów do jednego płatnika i rozliczyć wiele lekcji jedną wpłatą.
 
Nie potrzebuję też dodatkowej tabeli do dzielenia kwot, ponieważ nie obsługuję wpłat częściowych.
 
## 5. Lekcje cykliczne
 
Zgodnie z ustaleniami z opiekunem przy tworzeniu serii zajęć system od razu wygeneruje pojedyncze rekordy w tabeli `lessons`.
 
Przykładowo jeśli korepetytor ustawi zajęcia w każdy wtorek przez cztery tygodnie, w bazie zostaną zapisane cztery osobne lekcje.
 
Przełożenie jednego spotkania to po prostu zmiana daty i godziny tego jednego rekordu. Pozostałe terminy się nie zmienią.
 
Przed zapisaniem serii system musi sprawdzić wszystkie wygenerowane terminy.
 
Jeżeli choć jeden z nich koliduje z inną lekcją, cała seria zostanie odrzucona. System powinien wskazać datę konfliktu i nie zapisać żadnego terminu z tej próby.
 
Przy sprawdzaniu kolizji pomijam lekcje ze statusem `odwołana`. Inaczej po odwołaniu zajęć nie dałoby się nikogo wpisać w zwolnione okienko.
 
Serię można wygenerować na maksymalnie 12 tygodni. Korepetytor wybiera datę końcową.
 
## 6. Zasady dotyczące płatności
 
Cenę lekcji obliczam na podstawie stawki godzinowej ucznia i czasu trwania zajęć:
 
`kwota = stawka godzinowa × czas lekcji w minutach / 60`
 
Wynik zaokrąglam matematycznie do pełnych złotówek, osobno dla każdej lekcji. Końcówki od 50 groszy w górę zaokrąglam w górę. Do liczenia używam `Decimal` i `quantize(Decimal("1"), rounding=ROUND_HALF_UP)`, a nie wbudowanego `round()`, bo `round()` zaokrągla połówki do liczby parzystej (np. `round(74.5)` daje `74`, a powinno być `75`).
 
W groszach wygląda to tak: stawka `9900` (99 zł) i lekcja 45 min dają 7425 groszy, czyli 74,25 zł. Po zaokrągleniu do pełnych złotych zapisuję `price = 7400`. Stawka `14900` i lekcja 30 min dają 7450 groszy, więc zapisuję `7500`.
 
Domyślnym terminem płatności jest ostatni dzień miesiąca, w którym odbyła się lekcja. Ustawiam go w chwili powstania należności. Korepetytor może ten termin zmienić.
 
Lekcja staje się zaległa dopiero wtedy, gdy minął termin płatności, a wpłata nadal nie została przypisana.
 
W przypadku błędnie zapisanej wpłaty korepetytor powinien móc ją poprawić lub usunąć, ale bez tworzenia osobnej historii korekt. Po usunięciu wpłaty `payment_id` w powiązanych lekcjach ustawia się na `NULL`, więc lekcje znowu są nieopłacone.
 
Nie można jednak zmienić ceny już opłaconej lekcji i pozostawić jej powiązanej z wpłatą o niezgodnej kwocie.
 
Dlatego przed zmianą ceny trzeba odpiąć lekcję od wpłaty, poprawić cenę i ponownie zapisać rozliczenie.
 
## 7. Przykładowe sytuacje
 
### Przypadek 1 - rodzic płaci za dwoje dzieci
 
W tabeli `payers` zapisuję rodzica.
 
Następnie w tabeli `students` dodaję dwie uczennice, np. Alę i Olę.
 
Każda ma własny identyfikator, historię lekcji i stawkę, ale obie mają tego samego płatnika.
 
Korepetytor może sprawdzać rozliczenia każdej z nich osobno.
 
### Przypadek 2 - jedna wpłata za kilka lekcji
 
Uczeń miał trzy lekcje po 80 zł.
 
W tabeli `lessons` znajdują się trzy rekordy z `price = 8000` i pustym polem `payment_id`.
 
Korepetytor wybiera te lekcje i zapisuje wpłatę 240 zł (`amount = 24000`).
 
System tworzy jeden rekord w `payments`, a następnie przypisuje jego identyfikator do wszystkich trzech lekcji.
 
W ten sposób jedna wpłata rozlicza trzy zajęcia.
 
### Przypadek 3 - płatność za dwoje dzieci
 
Rodzic opłaca dwie lekcje Ali i jedną lekcję Oli.
 
Każda lekcja kosztuje 80 zł.
 
Korepetytor wybiera wszystkie trzy lekcje i zapisuje jedną wpłatę 240 zł.
 
System sprawdza, czy wszystkie mają tego samego płatnika, a następnie przypisuje im jedną wpłatę.
 
### Przypadek 4 - zmiana płatnika
 
Uczeń początkowo miał zajęcia opłacane przez rodzica, ale później zaczął płacić sam.
 
Korepetytor zmienia aktualnego płatnika w kartotece ucznia.
 
Nowe lekcje będą miały przypisanego nowego płatnika, ale wcześniejsze zachowają starego.
 
Dzięki temu zmiana nie wpłynie na historię rozliczeń.
 
### Przypadek 5 - płatność za dwa miesiące
 
Uczeń miał jedną lekcję w październiku i dwie w listopadzie.
 
Termin płatności za wszystkie został ustalony na koniec listopada.
 
Przed upływem tego terminu lekcje są nieopłacone, ale nie są jeszcze zaległe.
 
Po otrzymaniu pieniędzy korepetytor może rozliczyć wszystkie trzy lekcje jedną wpłatą.
 
### Przypadek 6 - odwołana lekcja
 
Uczeń odwołuje zajęcia w ostatniej chwili.
 
Korepetytor zmienia status na `odwołana` i wybiera, czy lekcja jest płatna.
 
Jeśli oznaczy ją jako bezpłatną, nie powstaje należność.
 
Jeżeli jest płatna, jej cena zostaje uwzględniona w rozliczeniu.
 
W obu przypadkach termin tej lekcji przestaje blokować kalendarz i można w to miejsce wpisać inne zajęcia.
 
### Przypadek 7 - kolizja przy lekcjach cyklicznych
 
Korepetytor chce zaplanować cztery lekcje w kolejne wtorki o 17:00.
 
Jednak w trzecim tygodniu ma już zaplanowane inne zajęcia o tej samej godzinie.
 
System powinien odrzucić całą serię i pokazać, który termin powoduje kolizję.
 
Nie może zapisać trzech poprawnych lekcji i pominąć czwartej, ponieważ seria byłaby niekompletna.
 
### Przypadek 8 - niezatwierdzona lekcja
 
Korepetytor miał zaplanowaną lekcję, której godzina już minęła.
 
Nie oznaczył jednak, czy zajęcia się odbyły.
 
Lekcja nadal ma status `zaplanowana`, dlatego pojawia się na liście zadań w panelu korepetytora.
 
Po zatwierdzeniu statusu znika z tej listy.
 
### Przypadek 9 - usunięcie błędnej wpłaty
 
Korepetytor zapisał wpłatę 240 zł za trzy lekcje, ale wybrał złego płatnika.
 
Usuwa tę wpłatę. Baza ustawia `payment_id = NULL` w trzech lekcjach.
 
Lekcje znowu są widoczne jako nieopłacone i korepetytor może zapisać poprawną wpłatę.
 
## 8. Ustalenia z opiekunem
 
Zaakceptowane przez opiekuna:
 
- Pięć tabel wystarczy do obsługi MVP.
- Powiązanie wpłaty z lekcjami przez `payment_id` jest odpowiednie, bo nie ma wpłat częściowych.
- Zapisanie `payer_id` i `price` przy lekcji chroni wcześniejsze rozliczenia przed zmianą stawki albo płatnika.
- Seria lekcji maksymalnie na 12 tygodni.
- Domyślny termin płatności to ostatni dzień miesiąca.
- Przed zmianą ceny opłaconej lekcji trzeba odpiąć ją od wpłaty.
 
Poprawki wprowadzone po tej konsultacji:
 
- Kwoty jako `Integer` w groszach (zmienione z pełnych złotych po sprawdzeniu Załącznika B).
- Więzy `end_at > start_at`, `price >= 0`, `amount > 0` i dozwolone statusy.
- `ON DELETE SET NULL` na `lessons.payment_id`.
- Flaga `is_active` w `students` i `payers`.
- Definicja lekcji wymagalnej (sekcja 3.6).
- `due_date` ustawiany w chwili powstania należności.
 
Świadome uproszczenia wobec Załącznika B (usuwanie wpłat, opłacenie przez `payment_id`) zapisałam w `decisions.md`.
 
Pozostałe zasady są opisane w `domain-rules.md` i `decisions.md`.
 