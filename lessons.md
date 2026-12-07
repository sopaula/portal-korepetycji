# Dziennik pracy
 
## Dzień 1 - Diagnoza wejścia i rozmowa domenowa
 
W ramach zadania diagnostycznego przygotowałam proste API w FastAPI, dodałam bazę SQLite, migrację Alembic oraz testy automatyczne. Przećwiczyłam tworzenie endpointów, walidację danych, wykonywanie zapytań SQL i pracę z Gitem. Najwięcej trudności sprawiło mi zrozumienie działania SQLAlchemy, migracji oraz testów integracyjnych, dlatego są to obszary, które chcę jeszcze przećwiczyć. Opisałam również problemy związane z organizacją korepetycji, określiłam role użytkowników i przygotowałam pytania do wywiadów. Pozwoliło mi to lepiej zrozumieć, jakie problemy powinien rozwiązywać projektowany portal.
 
## Dzień 2 - Wywiady i analiza problemów
 
Przeprowadziłam 5 wywiadów, w tym 2 z korepetytorkami i 3 z uczennicami. Dowiedziałam się, jak organizują zajęcia, ustalają terminy, rozliczają płatności i przechowują notatki. Sprawdziłam też własny kalendarz korepetycji, żeby porównać odpowiedzi z rzeczywistymi sytuacjami. Przygotowałam raport, w którym oddzieliłam obserwacje od wypowiedzi rozmówców i własnych przypuszczeń. Zauważyłam, że największe problemy dotyczą przekładania zajęć, pilnowania terminów i kontrolowania płatności.
 
## Dzień 3 - Brief i reguły domenowe
 
Na podstawie wywiadów i raportu przygotowałam brief projektu, w którym opisałam cel portalu, użytkowników, obecny sposób organizacji korepetycji oraz najważniejsze problemy. Przeanalizowałam pytania z Załącznika A i zapisałam propozycje zasad działania aplikacji w `domain-rules.md`, między innymi dotyczące lekcji cyklicznych, odwołań, statusów zajęć i płatności. Przygotowałam też `decisions.md` z pytaniami, które wymagają jeszcze omówienia z opiekunem. Najtrudniejsze było określenie zasad rozliczeń i zdecydowanie, które funkcje powinny znaleźć się w MVP. Dokumentacja jest przygotowana do konsultacji, a ostateczne reguły zostaną ustalone przed rozpoczęciem programowania.
 
## Dzień 4 - Model danych i poprawki po uwagach opiekuna
 
Przygotowałam model danych i poprawiłam go po uwagach opiekuna. Zaskoczyło mnie, że `round(74.5)` w Pythonie daje 74, więc do kwot użyję `Decimal` z `ROUND_HALF_UP`. Najdłużej myślałam nad tym, kiedy lekcja wlicza się do długu, i w końcu zapisałam jedną definicję lekcji wymagalnej. Na koniec przeszłam przykłady z dokumentów i sprawdziłam, czy pliki sobie nie przeczą. Następnym razem przy każdej zmianie poprawię od razu wszystkie pliki, bo w kilku zostały stare dopiski.
 