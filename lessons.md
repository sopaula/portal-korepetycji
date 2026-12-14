# Dziennik pracy

## Dzień 1 - Diagnoza wejścia i rozmowa domenowa

W ramach zadania diagnostycznego przygotowałam proste API w FastAPI z bazą SQLite, migracją Alembic i testami automatycznymi. Przećwiczyłam tworzenie endpointów, walidację danych, zapytania SQL i pracę z Gitem. Najwięcej trudności sprawiło mi zrozumienie SQLAlchemy, migracji i testów integracyjnych, dlatego chcę je jeszcze przećwiczyć. Opisałam też problemy związane z organizacją korepetycji, określiłam role użytkowników i przygotowałam pytania do wywiadów. Dzięki temu lepiej rozumiem, co portal powinien rozwiązywać.

## Dzień 2 - Wywiady i analiza problemów

Przeprowadziłam 5 wywiadów: 2 z korepetytorkami i 3 z uczennicami. Dowiedziałam się, jak organizują zajęcia, ustalają terminy, rozliczają płatności i przechowują notatki. Sprawdziłam też własny kalendarz korepetycji, żeby porównać odpowiedzi z rzeczywistymi sytuacjami. W raporcie oddzieliłam obserwacje od wypowiedzi rozmówców i własnych przypuszczeń. Największe problemy dotyczą przekładania zajęć, pilnowania terminów i kontrolowania płatności. Zauważyłam też, że osoba, która chodzi na zajęcia, często nie jest tą, która za nie płaci.

## Dzień 3 - Brief i reguły domenowe

Na podstawie wywiadów i raportu przygotowałam brief projektu z celem portalu, użytkownikami, obecnym sposobem organizacji korepetycji i najważniejszymi problemami. Przeanalizowałam pytania z Załącznika A i zapisałam zasady działania aplikacji w `domain-rules.md`, m.in. dla lekcji cyklicznych, odwołań, statusów zajęć i płatności. Pytania do opiekuna zebrałam w `decisions.md`. Po konsultacji ograniczyliśmy MVP do panelu korepetytora, bez kont uczniów i rodziców, wpłat częściowych i automatycznych przypomnień. Najtrudniejsze było ustalenie zasad rozliczeń i wybranie, co naprawdę musi być w MVP.

## Dzień 4 - Model danych i poprawki po uwagach opiekuna

Przygotowałam model danych i poprawiłam go po uwagach opiekuna. Zaskoczyło mnie, że `round(74.5)` w Pythonie daje 74, więc do kwot użyję `Decimal` z `ROUND_HALF_UP`, a kwoty zapisuję w groszach. Najdłużej myślałam nad tym, kiedy lekcja wlicza się do długu, i w końcu zapisałam jedną definicję lekcji wymagalnej. Na koniec przeszłam przykłady z dokumentów i sprawdziłam, czy pliki sobie nie przeczą. Następnym razem przy każdej zmianie poprawię od razu wszystkie pliki, bo w kilku zostały stare dopiski.

## Dzień 5 - Przegląd briefu i warsztat pracy

Opiekun zatwierdził wybór bazy: zamiast SQLite używam PostgreSQL uruchamianego przez docker-compose, bo ułatwi migracje, pilnuje kluczy obcych i da się go łatwo wdrożyć za darmo. Kolizje lekcji na razie sprawdzam w kodzie, a ograniczenie w bazie mogę dodać później. Zapisałam tę decyzję z datą w `decisions.md`. Przygotowałam repozytorium do pracy: README, szablon PR, szablon ADR i CI, które przy każdym PR sprawdza Markdown i linki. Pierwsze uruchomienie CI pokazało ponad 470 błędów, głównie spacje na końcu linii i pogrubienia zamiast nagłówków, a do tego zepsute linki w README, bo dokumenty leżą w `docs/`. Większość poprawiło narzędzie, resztę poprawiłam ręcznie. Nauczyłam się, że commit na gałęzi nie trafia do `main` bez PR i merge'a. Następnym razem uruchomię lint lokalnie przed pushem.