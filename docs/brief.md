# Brief projektu - portal do korepetycji

## 1. Cel

Celem projektu jest stworzenie portalu, który ułatwi korepetytorowi planowanie zajęć, kontrolowanie płatności i przechowywanie informacji o uczniach w jednym miejscu.

## 2. Użytkownicy

Głównym użytkownikiem aplikacji będzie korepetytor, który organizuje lekcje, prowadzi notatki i kontroluje płatności.

W systemie będą też przechowywane informacje o:

- Uczniach pełnoletnich - mogą samodzielnie ustalać terminy i opłacać swoje zajęcia.
- Uczniach niepełnoletnich - uczestniczą w zajęciach, ale nie zawsze sami je umawiają i opłacają.
- Rodzicach lub opiekunach - mogą odpowiadać za płatności jednego lub kilku dzieci.

Z wywiadów wynika, że osoba uczestnicząca w zajęciach i osoba płacąca często są różne. Dlatego trzeba uwzględnić je osobno w bazie danych.

W MVP dostępny będzie tylko panel korepetytora. Uczniowie i rodzice będą zapisani jako kartoteki, bez osobnego logowania.

Jeden płatnik będzie mógł być przypisany do kilku uczniów, ale ich zajęcia i rozliczenia pozostaną osobne.

## 3. Obecny proces

Na podstawie wywiadów i własnego doświadczenia zauważyłam, że organizacja korepetycji opiera się głównie na komunikatorach, kalendarzach i notatnikach.

Zajęcia najczęściej odbywają się regularnie, raz lub dwa razy w tygodniu. Dodatkowe terminy oraz zmiany ustalane są przez Messengera, WhatsAppa lub SMS-y.

Po lekcji korepetytor musi pamiętać lub zapisać, czy zajęcia się odbyły i czy zostały opłacone. Rozliczenia wyglądają różnie - część osób płaci po każdej lekcji, a część zbiorczo za cały miesiąc.

Notatki są przechowywane w aplikacjach takich jak Goodnotes, OneNote i Samsung Notes albo w papierowych zeszytach.

Własny kalendarz pokazał mi też, że nie wszystkie zajęcia odbywają się tak regularnie, jak były zaplanowane. Z jedną uczennicą mam stały termin raz w tygodniu, a druga często odwołuje lekcje.

## 4. Problemy z dowodami

### Zmiany terminów

Znalezienie dogodnego terminu bywa trudne, szczególnie gdy trzeba przełożyć zajęcia lub umówić dodatkową lekcję przed sprawdzianem.

Wskazały na to korepetytorka nr 2 i uczennica nr 1.

Dlatego w MVP chcę uwzględnić kalendarz z pojedynczymi i cyklicznymi lekcjami. Zmiany terminów będzie wprowadzał sam korepetytor.

### Zapominanie o zajęciach

W dwóch wywiadach pojawiły się konkretne sytuacje zapomnienia o lekcji.

Korepetytorka nr 1 rozpoczęła zajęcia 10 minut później, a uczennica nr 2 nie połączyła się, przez co lekcja się nie odbyła.

W panelu korepetytora znajdzie się lista najbliższych zajęć oraz zadania wymagające jego uwagi, np. zatwierdzenie statusu zakończonej lekcji.

Nie planuję automatycznych przypomnień wysyłanych uczniom, ponieważ nie mieszczą się w obecnym zakresie MVP.

### Kontrola płatności

Nie wszystkie zajęcia są rozliczane od razu, a jedna płatność może dotyczyć kilku lekcji lub nawet kilku miesięcy.

Korepetytorka nr 2 zapisuje liczbę przeprowadzonych zajęć w notatniku i rozlicza je na koniec miesiąca.

W swoim kalendarzu sprawdziłam, że z jedną uczennicą miałam w październiku tylko jedną lekcję, a płatność za październik i listopad została ustalona na koniec listopada.

Dlatego portal powinien pozwalać sprawdzić nieopłacone zajęcia i przypisać jedną wpłatę do kilku lekcji.

### Różne zasady odwoływania lekcji

Korepetytorka nr 1 wymagała odwołania co najmniej 24 godziny przed zajęciami, a korepetytorka nr 2 nie pobierała opłaty nawet za odwołanie w dniu lekcji.

W MVP nie będziemy automatycznie sprawdzać czasu odwołania. Korepetytor sam oznaczy, czy odwołana lekcja ma być płatna, czy bezpłatna.

### Różne role ucznia i rodzica

W wywiadach pojawiły się sytuacje, w których uczeń sam ustalał terminy, ale za zajęcia płacił rodzic.

Dlatego w systemie będzie można przypisać płatnika do ucznia, również wtedy, gdy jeden rodzic opłaca lekcje kilkorga dzieci.

Dokładniejsze informacje z wywiadów i obserwacji znajdują się w `interviews.md` i `report.md`.

## 5. Ograniczenia

- Czas realizacji projektu wynosi 10 tygodni.
- Część technologii będę poznawać w trakcie pracy nad aplikacją.
- Liczba osób dostępnych do rozmów i testów jest ograniczona.
- Budżet i sposób hostowania aplikacji nie zostały jeszcze ustalone.
- Projekt będzie działał wyłącznie na fikcyjnych danych testowych.
- W MVP powstanie tylko panel korepetytora.

Najważniejsze funkcje pierwszej wersji to:

- Kartoteki uczniów i płatników.
- Kalendarz z pojedynczymi i cyklicznymi lekcjami.
- Przekładanie i odwoływanie zajęć.
- Sprawdzanie kolizji terminów.
- Oznaczanie statusów lekcji.
- Ewidencja płatności i zaległości.
- Proste notatki tekstowe przy uczniu.
- Lista najbliższych lekcji i zadań korepetytora.

Poza MVP pozostają:

- Osobne konta i panele uczniów oraz rodziców.
- Wnioski uczniów o zmianę terminu.
- Wpłaty częściowe.
- Automatyczne naliczanie opłat za późne odwołania.
- Rozbudowana historia korekt należności.
- Udostępnianie materiałów uczniom.
- Płatności online i integracje z bankami.
- Automatyczne SMS-y i e-maile.
- Wideorozmowy i prowadzenie lekcji w portalu.
- Rozbudowane statystyki i funkcje AI.

W porównaniu z pierwszym pomysłem zakres został zmniejszony po konsultacji z opiekunem. Chcę najpierw przygotować działający kalendarz i rozliczenia, a dopiero później myśleć o dodatkowych funkcjach.

## 6. Miara sukcesu

Po ukończeniu MVP chciałabym sprawdzić, czy korepetytor może:

- Dodać ucznia i przypisać mu płatnika.
- Przypisać kilkoro dzieci do jednego płatnika i sprawdzić rozliczenia każdego z nich osobno.
- Zaplanować stałe zajęcia raz w tygodniu i przełożyć jedną lekcję bez zmiany całej serii.
- Otrzymać informację o kolizji, jeśli termin pojedynczej lekcji lub jednej z lekcji cyklicznych jest już zajęty.
- Sprawdzić, które lekcje się odbyły, a które zostały odwołane.
- Znaleźć nieopłacone i zaległe lekcje bez przeglądania wiadomości.
- Zapisać jedną płatność za kilka zajęć, także z różnych miesięcy.
- Otworzyć notatki przypisane do właściwego ucznia.
- Sprawdzić najbliższe lekcje i zadania wymagające uwagi.

Do sprawdzenia tych scenariuszy wykorzystam dane fikcyjne.

Nie mam dokładnych pomiarów czasu wykonywania tych czynności w obecnym procesie. Na początku będę więc sprawdzać przede wszystkim, czy korepetytor potrafi wykonać zadania poprawnie i bez korzystania z dodatkowych narzędzi.
