# Zadania odbiorowe

## 1. Cel dokumentu

W tym pliku opisuję trzy zadania, na których sprawdzę, czy MVP działa: umówienie lekcji, odnalezienie należności i sprawdzenie terminu.

Dla każdego zadania zapisuję, kto je wykonuje, gdzie zaczyna, gdzie kończy i co mierzę. Wszystko sprawdzam na fikcyjnych danych z seeda.

Nie mam pomiarów czasu z obecnego procesu. W wywiadach pytałam o konkretne sytuacje, ale nikt nie mierzył, ile trwa np. szukanie płatności w notatniku. Dlatego tam, gdzie nie mam danych, piszę „brak punktu odniesienia”

## 2. Zadanie 1 - umówienie lekcji

| | |
| --- | --- |
| **Kto** | Korepetytor |
| **Punkt startu** | Korepetytor ustalił z uczennicą termin w komunikatorze i otwiera panel aplikacji (jest zalogowany) |
| **Koniec** | Lekcja jest zapisana w kalendarzu albo korepetytor dostał informację o kolizji z datą konfliktu |
| **Co mierzę** | Czy korepetytor zrobił to bez pomocy, czy lekcja ma poprawną datę, godzinę i cenę, czy kolizja została wykryta, ile czasu zajęło zadanie w aplikacji |
| **Obecny proces** | Termin ustalany przez Messengera, WhatsAppa albo SMS i wpisywany do kalendarza albo notatnika |
| **Punkt odniesienia** | Brak punktu odniesienia dla czasu. Z wywiadów wiem tylko, że znalezienie terminu bywa trudne przy przekładaniu i dodatkowych lekcjach |

Warianty do sprawdzenia:

- Pojedyncza lekcja w wolnym terminie.
- Pojedyncza lekcja w terminie, który koliduje z inną.
- Seria raz w tygodniu na 4 tygodnie, w której trzeci termin jest zajęty.

## 3. Zadanie 2 - odnalezienie należności

| | |
| --- | --- |
| **Kto** | Korepetytor |
| **Punkt startu** | Rodzic (fikcyjna Ewa Testowa) pisze „ile jestem winna za dziewczynki?”. Korepetytor otwiera panel |
| **Koniec** | Korepetytor podaje kwotę i listę nieopłaconych lekcji Ali i Oli |
| **Co mierzę** | Czy kwota zgadza się z danymi z seeda, czy lista nie zawiera zaplanowanych lekcji ani lekcji odwołanych bezpłatnie, czy korepetytor nie musiał zaglądać do czatu ani notatnika, ile czasu zajęło zadanie |
| **Obecny proces** | Korepetytorka nr 2 zapisuje liczbę zajęć w notatniku i rozlicza je na koniec miesiąca. Ja ustaliłam płatność za październik i listopad na koniec listopada |
| **Punkt odniesienia** | Brak punktu odniesienia dla czasu. Miara sukcesu z briefu to odnalezienie należności bez przeglądania wiadomości |

## 4. Zadanie 3 - sprawdzenie terminu

Plan praktyk zakłada, że to zadanie wykonuje uczeń albo opiekun, który sprawdza swój termin. W MVP uczniowie i rodzice nie mają kont, więc zadanie wykonuje korepetytor, gdy uczeń o termin zapyta.

| | |
| --- | --- |
| **Kto** | Korepetytor (w imieniu ucznia) |
| **Punkt startu** | Uczennica (fikcyjna Ola) pisze „kiedy mamy następne zajęcia?”. Korepetytor otwiera panel |
| **Koniec** | Korepetytor podaje datę i godzinę najbliższej lekcji Oli |
| **Co mierzę** | Czy podany termin jest poprawny także po przełożeniu jednej lekcji z serii, czy odwołana lekcja nie jest pokazana jako najbliższa, ile czasu zajęło zadanie |
| **Obecny proces** | Uczeń pyta w komunikatorze, a korepetytor sprawdza kalendarz albo notatki |
| **Punkt odniesienia** | Brak punktu odniesienia. W wywiadach były sytuacje zapomnienia o lekcji (korepetytorka nr 1 zaczęła 10 minut później, uczennica nr 2 nie połączyła się), ale bez pomiarów |

Gdy po MVP pojawią się konta ucznia/opiekuna, to zadanie wykona już sam uczeń albo rodzic.

## 5. Jak będę sprawdzać

- Przed testem ładuję seed z fikcyjnymi danymi i zapisuję, jaki powinien być wynik każdego zadania.
- Zadanie wykonuje korepetytor (albo ja w roli korepetytora, jeśli nikt nie będzie dostępny, i wtedy zapisuję to jako ograniczenie).
- Zapisuję, czy zadanie się udało, gdzie były problemy i ile trwało. Czas porównuję tylko między kolejnymi wersjami aplikacji, nie z obecnym procesem.
