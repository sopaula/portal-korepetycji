# Backlog - portal do korepetycji
 
Każda historia poniżej to osobne Issue na GitHubie.
 
## Etykiety do założenia
 
| Etykieta | Do czego |
|---|---|
| `MVP` | Wchodzi do pierwszej wersji |
| `po MVP` | Ma sens, ale później. Przy każdej jest zdanie dlaczego |
| `poza produktem` | Nie robimy tego w tym projekcie |
| `korepetytor` | Historia z perspektywy korepetytora |
| `uczeń/opiekun` | Historia z perspektywy ucznia albo rodzica |
| `zadanie techniczne` | Praca potrzebna do historii, ale nie widoczna dla użytkownika |
| `priorytet: wysoki` | Bez tego aplikacja nie spełnia celu |
| `priorytet: średni` | Ważne, ale można zrobić po wysokich |
| `priorytet: niski` | Na koniec albo do wycięcia przy opóźnieniu |
 
## Kamienie milowe do założenia
 
Jeden kamień milowy na tydzień: `T1` do `T10`. Przy każdej historii wpisałam etap pracy. Numer tygodnia (kamień milowy T2-T10) przypiszę według planu praktyk, gdy założę Issues.
 
## Podsumowanie
 
| Nr | Tytuł | Zakres | Rola | Priorytet |
|---|---|---|---|---|
| 0 | Migracja bazy i testowy korepetytor | MVP | zadanie techniczne | wysoki |
| 1 | Kartoteki uczniów i płatników | MVP | korepetytor | wysoki |
| 2 | Dodanie pojedynczej lekcji z kontrolą kolizji | MVP | korepetytor | wysoki |
| 3 | Seria cotygodniowa | MVP | korepetytor | wysoki |
| 4 | Statusy lekcji, odwołanie i przełożenie | MVP | korepetytor | wysoki |
| 5 | Lista nieopłaconych i zaległych lekcji | MVP | korepetytor | wysoki |
| 6 | Wpłata za kilka lekcji i poprawianie wpłaty | MVP | korepetytor | wysoki |
| 7 | Prywatna notatka przy uczniu | MVP | korepetytor | średni |
| 8 | Panel z najbliższymi lekcjami i zadaniami | MVP | korepetytor | średni |
| 9 | Logowanie i dostęp tylko do własnych danych | MVP | korepetytor | wysoki |
| 10 | Podgląd lekcji i należności przez ucznia/opiekuna | po MVP | uczeń/opiekun | niski |
| 11 | Wniosek o zmianę lub odwołanie terminu | po MVP | uczeń/opiekun | niski |
| 12 | Przypomnienia e-mail i SMS | poza produktem | uczeń/opiekun | niski |
 
---
 
## 0. Migracja bazy i testowy korepetytor
 
**Etykiety:** `MVP`, `zadanie techniczne`, `priorytet: wysoki`
**Etap:** pierwszy tydzień pracy nad backendem
 
Pierwsza migracja Alembic z tabelami `tutors`, `students`, `payers`, `lessons`, `payments` według `data-model.md`, razem z więzami. Do tego seed z jednym testowym korepetytorem i fikcyjnymi danymi.
 
**Kryteria akceptacji**
 
- Dane: pusta baza → Działanie: `alembic upgrade head` → Wynik: powstaje 5 tabel z kluczami obcymi i więzami `CHECK`.
- Dane: baza po migracji → Działanie: `alembic downgrade base` → Wynik: tabele znikają bez błędów.
- Dane: baza po migracji → Działanie: uruchomienie seeda → Wynik: w `tutors` jest jeden korepetytor „Testowy Korepetytor”, a w pozostałych tabelach fikcyjni uczniowie, płatnik i kilka lekcji.
- Dane: lekcja z `end_at` wcześniejszym niż `start_at` → Działanie: próba zapisu bezpośrednio w bazie → Wynik: baza odrzuca zapis.
- Dane: lekcja ze statusem `przełożona` → Działanie: próba zapisu → Wynik: baza odrzuca zapis.
 
## 1. Kartoteki uczniów i płatników
 
**Etykiety:** `MVP`, `korepetytor`, `priorytet: wysoki`
**Etap:** rdzeń, kartoteki
 
Jako korepetytor chcę dodać ucznia i przypisać mu płatnika, żeby wiedzieć, kto chodzi na zajęcia, a kto za nie płaci.
 
**Kryteria akceptacji**
 
- Dane: płatnik Ewa Testowa nie ma uczniów → Działanie: korepetytor dodaje uczennice Alę i Olę z płatnikiem Ewa Testowa → Wynik: obie mają osobne kartoteki i tego samego płatnika.
- Dane: pełnoletni uczeń Kuba Przykładowy → Działanie: korepetytor dodaje go jako własnego płatnika → Wynik: Kuba jest zapisany jako uczeń i jako płatnik.
- Dane: Ala ma 5 odbytych lekcji → Działanie: korepetytor archiwizuje Alę → Wynik: Ala znika z listy aktywnych uczniów, a jej lekcje i wpłaty dalej są w bazie.
- Dane: Ala jest zarchiwizowana → Działanie: korepetytor planuje jej nową lekcję → Wynik: system odrzuca zapis.
- Dane: Ala ma zaplanowaną lekcję na przyszły tydzień → Działanie: korepetytor archiwizuje Alę → Wynik: system ostrzega i prosi o odwołanie tej lekcji.
- Dane: Ewa Testowa ma aktywne uczennice Alę i Olę → Działanie: korepetytor archiwizuje Ewę → Wynik: system odrzuca archiwizację.
- Dane: Ala ma stawkę 80 zł → Działanie: korepetytor zmienia stawkę na 90 zł → Wynik: nowe lekcje mają cenę z nowej stawki, stare zostają po 80 zł.
 
## 2. Dodanie pojedynczej lekcji z kontrolą kolizji
 
**Etykiety:** `MVP`, `korepetytor`, `priorytet: wysoki`
**Etap:** rdzeń, kalendarz
 
Jako korepetytor chcę zaplanować pojedynczą lekcję, żeby mieć wszystkie terminy w jednym miejscu i nie umówić dwóch osób na tę samą godzinę.
 
**Kryteria akceptacji**
 
- Dane: wtorek 16:00-17:00 jest wolny → Działanie: korepetytor planuje lekcję Ali 16:00-17:00 → Wynik: lekcja ma status `zaplanowana` i cenę wyliczoną ze stawki Ali.
- Dane: Ala ma lekcję we wtorek 16:00-17:00 → Działanie: korepetytor planuje lekcję Oli na 16:30 → Wynik: zapis odrzucony z informacją o kolizji.
- Dane: Ala ma lekcję we wtorek 16:00-17:00 → Działanie: korepetytor planuje lekcję Oli 17:00-18:00 → Wynik: zapis przyjęty, bo lekcje tylko się stykają.
- Dane: lekcja Ali we wtorek 16:00-17:00 ma status `odwołana` → Działanie: korepetytor planuje w tym czasie lekcję Oli → Wynik: zapis przyjęty.
- Dane: lekcja 45 min, stawka 99 zł → Działanie: zapis lekcji → Wynik: cena to 74 zł (`price = 7400`).
 
## 3. Seria cotygodniowa
 
**Etykiety:** `MVP`, `korepetytor`, `priorytet: wysoki`
**Etap:** rdzeń, kalendarz
 
Jako korepetytor chcę zaplanować stałe zajęcia raz w tygodniu na kilka tygodni naraz, żeby nie wpisywać każdej lekcji osobno.
 
**Kryteria akceptacji**
 
- Dane: wolne wtorki o 17:00 przez 4 tygodnie → Działanie: korepetytor tworzy serię dla Ali na 4 tygodnie → Wynik: w bazie są 4 osobne lekcje.
- Dane: w trzecim tygodniu o 17:00 jest już lekcja Oli → Działanie: korepetytor tworzy serię dla Ali na 4 tygodnie → Wynik: cała seria odrzucona, system pokazuje datę z trzeciego tygodnia i nie zapisuje żadnej lekcji.
- Dane: seria na 4 tygodnie istnieje → Działanie: korepetytor przesuwa drugą lekcję na środę → Wynik: zmienia się tylko druga lekcja.
- Dane: data końcowa wypada po 13 tygodniach → Działanie: próba zapisu serii → Wynik: zapis odrzucony, bo seria może mieć maksymalnie 12 tygodni.
- Dane: data końcowa serii jest wcześniejsza niż początkowa → Działanie: próba zapisu serii → Wynik: zapis odrzucony.
 
## 4. Statusy lekcji, odwołanie i przełożenie
 
**Etykiety:** `MVP`, `korepetytor`, `priorytet: wysoki`
**Etap:** rdzeń, kalendarz
 
Jako korepetytor chcę oznaczyć, czy lekcja się odbyła, została odwołana albo przełożona, żeby wiedzieć, za co należy się zapłata.
 
**Kryteria akceptacji**
 
- Dane: lekcja Ali z wczoraj ma status `zaplanowana` → Działanie: korepetytor oznacza ją jako `odbyta` → Wynik: powstaje należność, a `due_date` to ostatni dzień miesiąca lekcji.
- Dane: lekcja Oli jutro → Działanie: korepetytor odwołuje ją jako bezpłatną → Wynik: status `odwołana`, brak należności, termin jest wolny.
- Dane: lekcja Oli dziś → Działanie: korepetytor odwołuje ją jako płatną → Wynik: status `odwołana`, `is_chargeable = true`, lekcja jest na liście nieopłaconych.
- Dane: lekcja Ali w czwartek 16:00 → Działanie: korepetytor przenosi ją na piątek 16:00 → Wynik: ta sama lekcja ma nowy termin, nie powstaje druga lekcja ani druga należność.
- Dane: lekcja Ali z poniedziałku ma status `odbyta` → Działanie: korepetytor próbuje przenieść ją na wtorek → Wynik: system odrzuca zmianę, bo przełożyć można tylko lekcję `zaplanowaną`.
- Dane: lekcja z zeszłego tygodnia nie była wpisana → Działanie: korepetytor dodaje ją po fakcie ze statusem `odbyta` → Wynik: lekcja jest w historii i ma należność.
- Dane: lekcja ma już przypisaną wpłatę → Działanie: korepetytor zmienia jej status albo cenę → Wynik: system odrzuca zmianę, dopóki lekcja nie zostanie odpięta od wpłaty.
 
## 5. Lista nieopłaconych i zaległych lekcji
 
**Etykiety:** `MVP`, `korepetytor`, `priorytet: wysoki`
**Etap:** rdzeń, płatności
 
Jako korepetytor chcę zobaczyć, kto i za które lekcje mi jeszcze nie zapłacił, żeby nie szukać tego w wiadomościach i notatkach.
 
**Kryteria akceptacji**
 
- Dane: Ala ma 2 odbyte lekcje po 80 zł bez wpłaty i 3 zaplanowane na przyszły tydzień → Działanie: korepetytor otwiera należności Ewy Testowej → Wynik: widzi 2 lekcje i sumę 160 zł. Zaplanowane lekcje się nie liczą.
- Dane: lekcja z października ma termin płatności 30.11 → Działanie: korepetytor sprawdza listę 15.11 → Wynik: lekcja jest nieopłacona, ale nie zaległa.
- Dane: ta sama lekcja → Działanie: korepetytor sprawdza listę 1.12 → Wynik: lekcja jest zaległa.
- Dane: Ala i Ola mają tego samego płatnika → Działanie: korepetytor otwiera kartotekę Oli → Wynik: widzi tylko należności Oli.
 
## 6. Wpłata za kilka lekcji i poprawianie wpłaty
 
**Etykiety:** `MVP`, `korepetytor`, `priorytet: wysoki`
**Etap:** rdzeń, płatności
 
Jako korepetytor chcę zapisać jedną wpłatę za kilka lekcji, także różnych dzieci i z różnych miesięcy, żeby rozliczenie zgadzało się z tym, jak naprawdę płacą rodzice.
 
**Kryteria akceptacji**
 
- Dane: 2 odbyte lekcje Ali i 1 Oli po 80 zł, płatnik Ewa Testowa → Działanie: korepetytor zapisuje wpłatę 240 zł za te 3 lekcje → Wynik: powstaje jedna wpłata, a wszystkie 3 lekcje są opłacone.
- Dane: te same lekcje → Działanie: wpłata 200 zł → Wynik: zapis odrzucony, bo kwota nie równa się sumie.
- Dane: brak zaznaczonych lekcji → Działanie: zapis wpłaty → Wynik: zapis odrzucony.
- Dane: zaznaczona lekcja ma status `zaplanowana` → Działanie: zapis wpłaty → Wynik: zapis odrzucony.
- Dane: zaznaczone lekcje mają różnych płatników → Działanie: zapis wpłaty → Wynik: zapis odrzucony.
- Dane: wpłata 240 zł za 3 lekcje → Działanie: korepetytor usuwa wpłatę → Wynik: 3 lekcje znowu są nieopłacone.
- Dane: błąd w trakcie zapisu wpłaty → Działanie: zapis → Wynik: nie zapisuje się ani wpłata, ani powiązanie z lekcjami.
 
## 7. Prywatna notatka przy uczniu
 
**Etykiety:** `MVP`, `korepetytor`, `priorytet: średni`
**Etap:** rdzeń, kartoteki
 
Jako korepetytor chcę zapisać krótką notatkę przy uczniu, żeby przed lekcją przypomnieć sobie, co robiliśmy.
 
**Kryteria akceptacji**
 
- Dane: kartoteka Ali bez notatki → Działanie: korepetytor zapisuje „powtórzyć ułamki” → Wynik: po ponownym otwarciu kartoteki notatka jest widoczna.
- Dane: Ala i Ola mają tego samego płatnika → Działanie: korepetytor otwiera kartotekę Oli → Wynik: nie widzi notatki Ali.
- Dane: drugi korepetytor w bazie → Działanie: próba odczytu notatki Ali przez API → Wynik: odmowa dostępu (sprawdzane w historii 9).
 
## 8. Panel z najbliższymi lekcjami i zadaniami
 
**Etykiety:** `MVP`, `korepetytor`, `priorytet: średni`
**Etap:** rdzeń, panel
 
Jako korepetytor chcę po zalogowaniu zobaczyć najbliższe lekcje i rzeczy do zrobienia, żeby nie zapomnieć o zajęciach i o niezatwierdzonych statusach.
 
**Kryteria akceptacji**
 
- Dane: 3 zaplanowane lekcje w tym tygodniu → Działanie: korepetytor otwiera panel → Wynik: widzi je posortowane od najbliższej.
- Dane: wczorajsza lekcja nadal ma status `zaplanowana` → Działanie: otwarcie panelu → Wynik: lekcja jest na liście zadań „zatwierdź status”.
- Dane: lekcja z terminem płatności, który minął → Działanie: otwarcie panelu → Wynik: lekcja jest na liście zadań „zaległa płatność”.
- Dane: korepetytor oznaczył lekcję jako `odbyta` → Działanie: ponowne otwarcie panelu → Wynik: lekcja znika z listy zadań.
- Dane: panel → Działanie: przegląd ekranu → Wynik: nic nie sugeruje, że uczeń dostał przypomnienie e-mail albo SMS.
 
## 9. Logowanie i dostęp tylko do własnych danych
 
**Etykiety:** `MVP`, `korepetytor`, `priorytet: wysoki`
**Etap:** po rdzeniu
 
Jako korepetytor chcę logować się do swojego panelu, żeby nikt inny nie widział danych moich uczniów i płatności.
 
Robię to po rdzeniu, zgodnie z ustaleniem z opiekunem. Kontroli dostępu na serwerze, ochrony CSRF i macierzy uprawnień w CI nie wolno wyciąć.
 
**Kryteria akceptacji**
 
- Dane: konto korepetytora z poprawnym hasłem → Działanie: logowanie → Wynik: korepetytor widzi swój panel.
- Dane: złe hasło → Działanie: logowanie → Wynik: odmowa, bez informacji, czy e-mail istnieje.
- Dane: brak logowania → Działanie: wywołanie endpointu z listą uczniów → Wynik: odmowa dostępu.
- Dane: dwóch korepetytorów A i B → Działanie: A pobiera ucznia, lekcję, wpłatę albo notatkę B po `id` → Wynik: odmowa dostępu.
- Dane: żądanie zmieniające dane bez tokenu CSRF → Działanie: wysłanie żądania → Wynik: odrzucone.
- Dane: macierz uprawnień (rola × zasób × akcja) → Działanie: uruchomienie testów w CI → Wynik: wszystkie przypadki z macierzy przechodzą.
 
---
 
## Po MVP
 
## 10. Podgląd lekcji i należności przez ucznia/opiekuna
 
**Etykiety:** `po MVP`, `uczeń/opiekun`, `priorytet: niski`
 
Jako rodzic chcę zobaczyć lekcje moich dzieci i to, ile jestem winna, żeby nie pytać o to korepetytora.
 
**Dlaczego po MVP:** wymaga kont, zaproszeń i nowej roli w macierzy uprawnień, a w wywiadach uczniowie i rodzice ustalali wszystko przez komunikatory (decyzja zapisana w `decisions.md`).
 
**Kryteria akceptacji (szkic)**
 
- Dane: Ewa Testowa płaci za Alę i Olę → Działanie: Ewa loguje się → Wynik: widzi lekcje i należności obu córek, ale nie widzi notatek korepetytora.
 
## 11. Wniosek o zmianę lub odwołanie terminu
 
**Etykiety:** `po MVP`, `uczeń/opiekun`, `priorytet: niski`
 
Jako uczeń chcę poprosić o przełożenie lekcji w aplikacji, żeby korepetytor miał prośbę w jednym miejscu.
 
**Dlaczego po MVP:** bez kont ucznia/opiekuna nie ma kto złożyć wniosku. Dziś korepetytor dostaje prośbę w komunikatorze i sam przekłada lekcję (historia 4).
 
**Kryteria akceptacji (szkic)**
 
- Dane: lekcja Ali w czwartek 16:00 → Działanie: Ala prosi o piątek 16:00, korepetytor akceptuje → Wynik: lekcja ma nowy termin, wniosek ma status „zaakceptowany”.
 
---
 
## Poza produktem
 
## 12. Przypomnienia e-mail i SMS
 
**Etykiety:** `poza produktem`, `uczeń/opiekun`, `priorytet: niski`
 
Jako uczeń chcę dostać SMS przed lekcją, żeby o niej nie zapomnieć.
 
**Dlaczego poza produktem:** plan praktyk wyklucza wysyłkę e-mail, SMS i push. Przypomnienia w MVP to lista zadań korepetytora w panelu (historia 8).
 
## Inne rzeczy poza zakresem (bez osobnych Issues)
 
- Wpłaty częściowe - po MVP. Wymagałyby tabeli łączącej wpłaty z lekcjami (`decisions.md`, sekcja 4).
- Bramka płatności, fakturowanie, integracje z bankiem - poza produktem według planu.
- Wideorozmowy i synchronizacja z kalendarzem Google - poza produktem według planu.
 