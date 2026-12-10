# Przypadki brzegowe

> Zgodnie z planem projektu- listę przypadków przygotowało AI na podstawie `domain-rules.md` (bez danych osobowych). Każdy z nich oceniam sama.

Oceny: **przyjmuję** (dopisuję regułę albo kryterium do Issue), **odrzucam** (nie dotyczy albo już obsłużone), **po MVP** (ma sens, ale później).

| Nr | Przypadek | Ocena | Uzasadnienie |
| --- | --- | --- | --- |
| 1 | Dwie lekcje się stykają: 16:00-17:00 i 17:00-18:00 | przyjmuję | To nie jest kolizja. Sprawdzam przedziały półotwarte (`start < inny_end` i `end > inny_start`). Dopisuję do historii 2 |
| 2 | Odwołaną lekcję przywracam do `zaplanowana`, a w jej czasie jest już inna lekcja | przyjmuję | Odwołana nie blokuje terminu, więc przy przywracaniu trzeba znowu sprawdzić kolizje |
| 3 | Seria przechodzi przez zmianę czasu z letniego na zimowy | przyjmuję | Lekcja o 17:00 ma zostać o 17:00 czasu lokalnego. Serię generuję w strefie Europe/Warsaw i dodaję test |
| 4 | Lekcja przechodzi przez północ, np. 23:30-00:30 | odrzucam | Więz `end_at > start_at` i sprawdzanie kolizji obsługują to bez dodatkowej reguły |
| 5 | Przełożenie lekcji, która jest już opłacona | przyjmuję | Przełożyć można tylko lekcję `zaplanowaną`. Opłacona lekcja ma już należność, więc to nie jest przełożenie |
| 6 | Zmiana statusu opłaconej lekcji, np. z `odbyta` na `odwołana` bezpłatną | przyjmuję | Tak samo jak przy zmianie ceny: najpierw odpięcie od wpłaty. Inaczej wpłata nie zgadza się z sumą lekcji |
| 7 | Zmiana stawki ucznia, gdy ma zaplanowaną serię | przyjmuję | Zaplanowane lekcje zachowują cenę z planowania, tak jak mówi plan. Nowa stawka działa dla nowych lekcji |
| 8 | Zmiana płatnika ucznia, gdy ma zaplanowane przyszłe lekcje | przyjmuję | Do decyzji z opiekunem. Moja propozycja: nowy płatnik dla lekcji `zaplanowanych`, stary zostaje przy wymagalnych |
| 9 | Archiwizacja ucznia, który ma zaplanowane przyszłe lekcje albo nieopłacone należności | przyjmuję | System ostrzega i prosi o odwołanie przyszłych lekcji. Należności zostają widoczne na liście długu |
| 10 | Archiwizacja płatnika, który ma aktywnych uczniów | przyjmuję | Zablokować, dopóki uczniowie nie mają innego płatnika albo nie są zarchiwizowani |
| 11 | Data końcowa serii przed datą początkową | przyjmuję | Prosta walidacja w API. Dopisuję do historii 3 |
| 12 | Dwa zapisy lekcji w tym samym czasie (np. dwie karty przeglądarki) | przyjmuję | Sama walidacja w API tego nie łapie. Pytam opiekuna, jak zrobić blokadę w bazie. Test równoczesnych zapisów jest wymagany przy T7 |
| 13 | Nadpłata albo zwrot pieniędzy | po MVP | Bez wpłat częściowych wpłata musi równać się sumie lekcji. Zwroty korepetytor załatwia poza aplikacją |
| 14 | Lekcja grupowa, dwoje uczniów naraz | po MVP | Model zakłada jednego ucznia na lekcję. W wywiadach nie było zajęć grupowych |
| 15 | Rabat dla rodzeństwa | odrzucam | Korepetytor może ustawić niższą stawkę w kartotece albo poprawić cenę lekcji, więc osobna funkcja nie jest potrzebna |
| 16 | Uczeń w innej strefie czasowej | odrzucam | Jeden korepetytor i lekcje w jego czasie lokalnym. W wywiadach nie było takiej sytuacji |
