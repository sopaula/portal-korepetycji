# Zasady działania portalu - domain rules
 
## 1. Cel dokumentu
 
W tym pliku zapisuję zasady, według których ma działać portal do korepetycji. Część wynika z wywiadów, a część została ustalona po konsultacji z opiekunem.
 
Na razie skupiam się na MVP, czyli podstawowej wersji aplikacji z panelem korepetytora, kalendarzem i rozliczeniami.
 
## 2. Użytkownicy i dostęp do danych
 
**R1.** W MVP tylko korepetytor korzysta z panelu aplikacji. Uczniowie i rodzice są zapisani w bazie danych, ale nie mają osobnego logowania.
 
**R2.** Jeden płatnik może być przypisany do kilkorga uczniów. Każdy uczeń ma jednak osobną kartotekę, historię lekcji i rozliczenia.
 
**R3.** W panelu korepetytor widzi tylko uczniów i płatników przypisanych do siebie.
 
**R4.** Korepetytor może dodawać uczniów, planować im lekcje, prowadzić notatki i zapisywać płatności.
 
Uczniów i płatników nie usuwamy, tylko archiwizujemy (`is_active = false`). Zarchiwizowany uczeń znika z bieżących list, ale jego lekcje i rozliczenia zostają w bazie.
 
Jeśli uczeń ma zaplanowane przyszłe lekcje, system przed archiwizacją ostrzega i prosi o ich odwołanie. Nieopłacone należności ucznia dalej są widoczne na liście długu.
 
Płatnika nie można zarchiwizować, dopóki są do niego przypisani aktywni uczniowie.
 
**R5.** Osoba uczestnicząca w zajęciach nie musi być osobą, która za nie płaci. Dlatego uczeń i płatnik są zapisywani osobno.
 
**R6.** Do ucznia przypisujemy płatnika, np. rodzica albo samego pełnoletniego ucznia. Dzięki temu wiadomo, kogo dotyczy rozliczenie.
 
W MVP nie ma osobnych uprawnień uczniów i rodziców, ponieważ nie logują się oni do aplikacji.
 
## 3. Planowanie zajęć i cykliczność
 
Z wywiadów wynika, że większość zajęć odbywa się regularnie. Dlatego lekcje cykliczne pozostają w MVP.
 
**R7.** Korepetytor może dodać pojedynczą lekcję, wybierając ucznia, datę, godzinę rozpoczęcia i czas trwania.
 
**R8.** Korepetytor może utworzyć serię zajęć, np. w każdy wtorek o 17:00, na wybrany okres. Seria może trwać maksymalnie 12 tygodni, a korepetytor wybiera datę końcową. Data końcowa musi być późniejsza niż data początkowa.
 
Podczas tworzenia serii system od razu zapisuje w bazie pojedyncze lekcje dla wszystkich wygenerowanych terminów.
 
**R9.** Przesunięcie jednej lekcji z serii zmienia tylko jej termin. Pozostałe lekcje zostają bez zmian.
 
**R10.** Odwołanie jednej lekcji nie usuwa pozostałych zajęć z serii.
 
**R11.** Korepetytor nie może mieć dwóch lekcji, których godziny się nakładają.
 
Przy dodawaniu pojedynczej lekcji system sprawdza, czy termin jest wolny.
 
Przy tworzeniu serii sprawdza wszystkie wygenerowane terminy. Jeśli choć jeden koliduje z inną lekcją, cała seria zostaje odrzucona. System pokazuje datę, która powoduje konflikt, i nie zapisuje żadnej lekcji z tej próby.
 
Lekcje ze statusem `odwołana` nie blokują terminu. Po odwołaniu zajęć można wpisać w to miejsce inną lekcję.
 
**R12.** Korepetytor może dodać lekcję po fakcie, np. jeśli zapomniał wcześniej wpisać ją do kalendarza.
 
## 4. Statusy lekcji
 
Każda lekcja ma jeden aktualny status:
 
- `zaplanowana` - lekcja jest wpisana do kalendarza.
- `odbyta` - zajęcia zostały przeprowadzone.
- `odwołana` - zajęcia zostały anulowane.
- `nieodbyta` - termin minął, ale zajęcia nie zostały przeprowadzone.
 
**R13.** Nowa lekcja otrzymuje status `zaplanowana`.
 
**R14.** Korepetytor ręcznie oznacza lekcję jako odbytą, odwołaną lub nieodbytą.
 
**R15.** Sam upływ godziny zakończenia nie zmienia statusu na `odbyta`.
 
Jeśli termin już minął, a lekcja nadal ma status `zaplanowana`, pojawia się na liście zadań korepetytora do sprawdzenia.
 
**R16.** Przy odwołanej lub nieodbytej lekcji korepetytor określa, czy ma zostać naliczona opłata.
 
**R17.** Przełożenie lekcji nie tworzy dodatkowej należności. Zmieniamy termin istniejącej lekcji, zamiast zapisywać ją drugi raz.
 
W MVP nie tworzę osobnego statusu `przełożona`. Lekcja zachowuje swój aktualny status, a korepetytor zmienia jej termin.
 
Przełożyć można tylko lekcję ze statusem `zaplanowana`. Lekcja odbyta, odwołana albo nieodbyta ma już ustalony wynik i jej termin się nie zmienia.
 
## 5. Odwoływanie lekcji
 
W wywiadach pojawiły się różne zasady odwołań. Jedna korepetytorka wymagała zgłoszenia co najmniej 24 godziny wcześniej, a druga pozwalała odwoływać zajęcia nawet tego samego dnia.
 
Dlatego w MVP nie będę automatycznie sprawdzać, ile godzin zostało do rozpoczęcia lekcji.
 
**R18.** Korepetytor sam oznacza, czy odwołana lekcja jest płatna, czy bezpłatna.
 
**R19.** System nie nalicza opłaty automatycznie na podstawie czasu, jaki pozostał do rozpoczęcia zajęć.
 
**R20.** Jeśli odwołana lekcja jest płatna, system uwzględnia jej cenę w rozliczeniu. Jeśli jest bezpłatna, nie powstaje należność.
 
**R21.** Korepetytor może zwolnić ucznia z opłaty za późne odwołanie, ustawiając lekcję jako bezpłatną.
 
**R22.** Przy odwołanej lekcji musi być widoczne, czy została oznaczona jako płatna, czy bezpłatna.
 
Dzięki temu nie muszę tworzyć osobnych ustawień dla zasad 24 godzin ani rozbudowanego mechanizmu wyjątków.
 
## 6. Należności i płatności
 
Z wywiadów wynika, że część osób płaci po każdej lekcji, a część za cały miesiąc. Sama też mam sytuację, w której płatność za dwa miesiące została ustalona na koniec listopada.
 
W MVP nie tworzę osobnej tabeli należności. Cena, termin płatności i informacja o rozliczeniu są powiązane bezpośrednio z lekcją.
 
**R23.** Cenę lekcji liczę na podstawie stawki godzinowej i czasu trwania zajęć:
 
`kwota = stawka godzinowa × czas lekcji w minutach / 60`
 
Kwotę zaokrąglam matematycznie do pełnych złotówek. Końcówki poniżej 50 groszy zaokrąglam w dół, a od 50 groszy w górę.
 
W kodzie używam `Decimal.quantize(Decimal("1"), rounding=ROUND_HALF_UP)`, np. 74,50 zł daje 75 zł. Nie używam wbudowanego `round()`, bo zaokrągla połówki do liczby parzystej i z 74,5 zrobiłby 74.
 
Zaokrąglenie wykonuję osobno dla każdej lekcji, przed zsumowaniem należności. Kwoty zapisuję w bazie jako liczby całkowite w groszach, np. 80 zł to `8000`. Cena lekcji po zaokrągleniu zawsze kończy się na `00`.
 
**R24.** Należność za lekcję powstaje, kiedy korepetytor oznaczy ją jako `odbyta` albo jako płatną lekcję `odwołaną` lub `nieodbytą`. Taką lekcję nazywam wymagalną.
 
Kwota należności jest przechowywana przy danej lekcji. Lekcja `zaplanowana` nigdy nie jest wymagalna, więc nie wlicza się do długu.
 
**R25.** Każda wymagalna lekcja ma określony termin płatności. Termin (`due_date`) ustawiam w chwili powstania należności, a nie przy planowaniu lekcji. Domyślnie jest to ostatni dzień miesiąca, w którym była lekcja. Korepetytor może zmienić ten termin, także na koniec kolejnego miesiąca.
 
**R26.** Należność staje się zaległa, jeśli minął termin płatności, a lekcja nadal nie została opłacona.
 
Na liście zadań korepetytora pojawiają się lekcje z przekroczonym terminem płatności.
 
**R27.** Jedna wpłata może rozliczać kilka wybranych lekcji, również z różnych miesięcy.
 
Korepetytor wybiera lekcje do rozliczenia, a system przypisuje do nich jedną płatność.
 
Przy zapisie wpłaty system sprawdza, czy:
 
- Lista wybranych lekcji nie jest pusta.
- Każda wybrana lekcja jest wymagalna.
- Żadna z lekcji nie została już opłacona.
- Wszystkie lekcje należą do tego samego korepetytora.
- Wszystkie lekcje mają tego samego płatnika co wpłata.
- Suma wpłaty jest równa łącznej kwocie wybranych należności.
 
Tych samych warunków pilnuję przy edycji wpłaty. Nie można ręcznie zmienić kwoty wpłaty tak, żeby nie zgadzała się z sumą przypisanych lekcji.
 
**R28.** W MVP nie obsługuję wpłat częściowych.
 
Nie można oznaczyć jednej lekcji jako częściowo opłaconej. Jeśli wpłata nie pokrywa w całości wybranych lekcji, system nie zapisuje takiego rozliczenia.
 
**R29.** System pokazuje łączną kwotę należności, kwotę otrzymanych wpłat i sumę nieopłaconych lekcji.
 
Nieopłacone lekcje można sprawdzić niezależnie od miesiąca, w którym się odbyły.
 
**R30.** Korepetytor może poprawić błędnie wpisaną kwotę należności przez edycję danych lekcji.
 
W MVP nie ma osobnej tabeli korekt ani historii zmian kwot.
 
Nie można jednak po cichu zmienić kwoty już opłaconej lekcji i pozostawić niezgodnego rozliczenia. Przed zmianą ceny trzeba odpiąć lekcję od wpłaty, a potem zapisać rozliczenie jeszcze raz.
 
Jeśli korepetytor usunie błędną wpłatę, powiązane lekcje wracają do stanu nieopłaconych.
 
**R31.** Samo oznaczenie lekcji jako odbytej nie oznacza, że została opłacona.
 
Przykład z moich korepetycji: lekcja odbyła się w październiku, ale termin płatności został ustalony na koniec listopada. Przed upływem tego terminu należność jest nieopłacona, ale jeszcze nie zaległa.
 
Szczegóły rozliczeń w bazie (pola, więzy i definicja lekcji wymagalnej) są opisane w `data-model.md`.
 
## 7. Notatki i prywatność
 
W wywiadach korepetytorki korzystały z różnych aplikacji do notatek. W portalu chcę umożliwić zapisanie podstawowych informacji o uczniu bez tworzenia osobnego modułu materiałów.
 
**R32.** Korepetytor może zapisać prywatną notatkę tekstową w kartotece ucznia.
 
**R33.** Notatka jest przypisana do konkretnego ucznia i widoczna dla korepetytora, który prowadzi jego kartotekę.
 
**R34.** Uczniowie i rodzice nie mają dostępu do notatek, ponieważ w MVP nie korzystają z własnych kont.
 
**R35.** Jeden płatnik może być przypisany do kilkorga uczniów, ale ich kartoteki i notatki pozostają osobne.
 
**R36.** W bazie zapisuję tylko informacje potrzebne do działania aplikacji, np. dane kartotek, terminy i rozliczenia.
 
**R37.** Podczas tworzenia, testowania i prezentacji aplikacji korzystam wyłącznie z fikcyjnych danych.
 
W związku z tym w ramach tego projektu nie przygotowuję rozwiązania do przechowywania prawdziwych danych uczniów. Kwestie formalnego administratora danych i przechowywania dokumentacji po zakończeniu współpracy pozostają poza obecnym zakresem.
 
Udostępnianie materiałów uczniom również nie wchodzi do MVP.
 
## 8. Przypomnienia i zadania korepetytora
 
W dwóch wywiadach pojawiły się sytuacje zapomnienia o lekcji. W MVP nie planuję jednak wysyłania przypomnień uczniom.
 
Po konsultacji z opiekunem wybieram wariant (a) z planu praktyk, czyli zadania korepetytora, połączone z listą najbliższych zajęć.
 
**R38.** W panelu korepetytora widoczna jest lista najbliższych zaplanowanych lekcji.
 
**R39.** Panel pokazuje zadania wymagające uwagi korepetytora:
 
- Lekcje, których termin już minął, ale nadal mają status `zaplanowana`.
- Nieopłacone lekcje, których termin płatności już minął.
 
**R40.** Informacje są wyświetlane bezpośrednio w panelu. W MVP nie wysyłam automatycznych SMS-ów ani e-maili.
 
Nie ma też licznika wniosków o zmianę terminu, ponieważ uczniowie nie składają takich wniosków przez aplikację.
 
## 9. Zakres MVP
 
Po konsultacji z opiekunem ustaliliśmy, że w pierwszej wersji skupiam się na:
 
- Panelu korepetytora.
- Kartotekach uczniów i płatników.
- Powiązaniu kilku uczniów z jednym płatnikiem.
- Kalendarzu i lekcjach cyklicznych.
- Przekładaniu zajęć i sprawdzaniu kolizji.
- Statusach lekcji.
- Ręcznym oznaczaniu płatnych i bezpłatnych odwołań.
- Rozliczaniu kilku lekcji jedną wpłatą.
- Sprawdzaniu nieopłaconych i zaległych lekcji.
- Prostym polu tekstowym na notatki przy uczniu.
- Panelu z najbliższymi lekcjami i zadaniami korepetytora.
 
Poza MVP pozostają:
 
- Osobne logowanie uczniów i rodziców.
- Wnioski o zmianę terminu.
- Wpłaty częściowe.
- Automatyczne zasady odwoływania lekcji na podstawie 24 godzin.
- Historia korekt należności.
- Udostępnianie materiałów i plików.
- Płatności online i integracje z bankami.
- Automatyczne SMS-y i e-maile.
- Wideorozmowy.
- Rozbudowane statystyki i automatyczne planowanie przez AI.
 
## 10. Przykłady do późniejszych testów
 
| Sytuacja | Oczekiwane działanie |
|---|---|
| Jeden rodzic płaci za dwoje dzieci | Korepetytor widzi osobne lekcje i rozliczenia każdego dziecka, ale tego samego płatnika |
| Korepetytor przesuwa jedną lekcję cykliczną | Pozostałe terminy się nie zmieniają |
| Jedna z lekcji tworzonej serii koliduje z innymi zajęciami | System odrzuca całą serię, pokazuje datę kolizji i nie zapisuje żadnego terminu |
| Korepetytor próbuje dodać dwie lekcje w tym samym czasie | System odrzuca zapis |
| Lekcja zakończyła się, ale nie ma zatwierdzonego statusu | Pojawia się na liście zadań korepetytora |
| Korepetytor odwołuje lekcję i oznacza ją jako bezpłatną | Nie powstaje należność |
| Korepetytor odwołuje lekcję i oznacza ją jako płatną | Kwota lekcji jest uwzględniona w rozliczeniu |
| Lekcja odbyła się w październiku, a termin płatności przypada na koniec listopada | Przed upływem terminu należność nie jest zaległa |
| Korepetytor wybiera trzy lekcje po 80 zł i zapisuje wpłatę 240 zł | Wszystkie trzy lekcje zostają oznaczone jako opłacone |
| Korepetytor próbuje zapisać 40 zł wpłaty za lekcję kosztującą 80 zł | System odrzuca częściową wpłatę |
| Korepetytor próbuje zmienić cenę już opłaconej lekcji | System nie pozwala pozostawić niezgodnego rozliczenia |
| Korepetytor otwiera kartotekę ucznia | Widzi jego prywatną notatkę tekstową |
| Termin płatności minął, a lekcja nie została opłacona | Lekcja pojawia się na liście zaległych płatności |
| Korepetytor odwołuje lekcję i w ten sam termin wpisuje inną | System pozwala zapisać nową lekcję |
| Lekcja 45 min przy stawce 99 zł za godzinę (`hourly_rate = 9900`, wynik 7425 gr) | Cena lekcji to 74 zł (`price = 7400`) |
| Lekcja 30 min przy stawce 149 zł za godzinę (`hourly_rate = 14900`, wynik 7450 gr) | Cena lekcji to 75 zł (`price = 7500`) |
| Korepetytor próbuje zapisać wpłatę bez wybranych lekcji | System odrzuca zapis |
| Korepetytor próbuje opłacić lekcję, która jest jeszcze `zaplanowana` | System odrzuca zapis |
| Uczeń ma lekcje zaplanowane na przyszły tydzień | Nie pojawiają się na liście nieopłaconych |
| Korepetytor usuwa błędną wpłatę | Lekcje znowu są nieopłacone, baza nie zwraca błędu |
| Korepetytor archiwizuje ucznia | Uczeń znika z bieżącej listy, ale jego lekcje i wpłaty zostają |
| Korepetytor archiwizuje ucznia, który ma zaplanowane przyszłe lekcje | System ostrzega i prosi o odwołanie tych lekcji |
| Korepetytor archiwizuje płatnika z aktywnym uczniem | System odrzuca archiwizację |
| Korepetytor próbuje przełożyć lekcję ze statusem `odbyta` | System odrzuca zmianę |
| Data końcowa serii jest wcześniejsza niż początkowa | System odrzuca serię |
 
## 11. Podsumowanie
 
Najważniejsze zmiany dotyczą jednego panelu korepetytora, sposobu tworzenia lekcji cyklicznych, uproszczonych rozliczeń oraz ręcznego oznaczania płatnych odwołań.
 
Schemat bazy danych jest opisany w `data-model.md`.
 
Pozostałe decyzje zapisuję w `decisions.md`.