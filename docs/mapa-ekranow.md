# Mapa ekranów i przepływów

MVP obejmuje tylko panel korepetytora (zob. [decisions.md](decisions.md)).
Makiety są szare (niska wierność), żeby testować układ i przepływ, a nie wygląd.

## Ekrany

| Ekran | Cel | Główna akcja | Odbiorca | Czego nie pokazywać |
| --- | --- | --- | --- | --- |
| Logowanie | Wejść do panelu | Zaloguj | Korepetytor | Czy konto o danym e-mailu istnieje |
| Pulpit | Przegląd tygodnia i należności | Wybierz dzień i oznacz lekcję jako odbytą | Korepetytor | Danych innych korepetytorów |
| Kalendarz | Plan lekcji w tygodniu | Dodaj lekcję/serię | Korepetytor | Lekcji innych korepetytorów |
| Uczniowie | Znaleźć ucznia | Otwórz kartę ucznia | Korepetytor | Notatek na liście |
| Karta ucznia | Wszystko o jednym uczniu | Dodaj notatkę / umów lekcję | Korepetytor | Danych innych uczniów |
| Płatnicy | Kto płaci za kogo | Otwórz rozliczenia płatnika | Korepetytor | Notatek o uczniach |
| Rozliczenia | Co jest opłacone, a co zaległe | Zapisz wpłatę | Korepetytor | Lekcji zaplanowanych w przyszłości jako długu |
| Formularz wpłaty | Zapisać wpłatę za lekcje | Zapisz | Korepetytor | Lekcji innych płatników |

## Mapa ekranów

Wszystkie ekrany widzi tylko korepetytor.

```mermaid
flowchart LR
  Login[Logowanie] --> Pulpit
  Pulpit --> Kalendarz
  Pulpit --> Uczniowie
  Pulpit --> Platnicy[Płatnicy]
  Pulpit --> Rozliczenia
  Kalendarz --> Lekcja[Szczegóły lekcji]
  Uczniowie --> Karta[Karta ucznia]
  Karta --> Kalendarz
  Karta --> Rozliczenia
  Platnicy --> Rozliczenia
  Rozliczenia --> Wplata[Formularz wpłaty]
  Wplata --> Rozliczenia
```

## Przepływy

### 1. Umów lekcję lub serię

- **Start:** korepetytor jest w kalendarzu albo na karcie ucznia.
- **Kroki:** Dodaj lekcję → wybierz ucznia, datę, godzinę i czas trwania → opcjonalnie „powtarzaj co tydzień do…” (maks. 12 tygodni) → podgląd dat → Zapisz.
- **Koniec:** lekcje widać w kalendarzu jako „zaplanowane”.
- **Co może pójść źle:** termin koliduje z inną lekcją, więc cała seria zostaje odrzucona, a komunikat podaje datę i godzinę kolizji. Lekcje odwołane nie blokują terminu. Zakres serii dłuższy niż 12 tygodni.

```mermaid
flowchart TD
  A[Kalendarz] --> B[Formularz lekcji]
  B --> C{Seria?}
  C -- tak --> D[Podgląd dat]
  C -- nie --> E{Kolizja?}
  D --> E
  E -- tak --> F[Komunikat z datą kolizji]
  F --> B
  E -- nie --> G[Lekcje zaplanowane]
```

### 2. Oznacz wpłatę

- **Start:** są lekcje wymagalne (odbyte albo odwołane z opłatą) i nieopłacone.
- **Kroki:** Rozliczenia → wybierz płatnika → Zapisz wpłatę → zaznacz lekcje tego płatnika → wpisz kwotę i datę → Zapisz.
- **Koniec:** zaznaczone lekcje mają stan „opłacone”.
- **Co może pójść źle:** kwota nie równa się sumie cen lekcji, kwota ujemna lub zero, lekcja niewymagalna (zaplanowana albo odwołana bez opłaty), lekcje różnych płatników.

```mermaid
flowchart TD
  A[Rozliczenia] --> B[Wybór płatnika]
  B --> C[Formularz wpłaty]
  C --> D{Kwota = suma lekcji?}
  D -- nie --> E[Komunikat o różnicy]
  E --> C
  D -- tak --> F[Lekcje opłacone]
```

### 3. Przełóż lekcję

- **Start:** lekcja jest zaplanowana.
- **Kroki:** Kalendarz → kliknij lekcję → Przełóż → nowa data i godzina → Zapisz.
- **Koniec:** zmienia się tylko ta jedna lekcja, reszta serii zostaje bez zmian.
- **Co może pójść źle:** nowy termin koliduje z inną lekcją, lekcja jest już odbyta albo odwołana.

```mermaid
flowchart TD
  A[Kalendarz] --> B[Szczegóły lekcji]
  B --> C[Nowy termin]
  C --> D{Kolizja?}
  D -- tak --> E[Komunikat z godziną kolizji]
  E --> C
  D -- nie --> F[Lekcja przełożona]
```

## Pulpit: porównanie wariantów

Wybieram wariant B „tydzień”, bo korepetytor planuje zajęcia w rytmie tygodnia i od razu widzi, w które dni ma lekcje, oraz liczniki: lekcje w tygodniu, nieopłacone i zaległe. Kosztem jest jedno kliknięcie więcej przy oznaczaniu lekcji jako odbytej (wybór dnia, potem „Oznacz odbytą”) niż w wariancie A „co dziś”. Uznałam, że przegląd całego tygodnia jest ważniejszy, a test w dniu 10 sprawdzi, czy dodatkowe kliknięcie komuś przeszkadza.

## Status lekcji a stan płatności

Status lekcji (zaplanowana, odbyta, odwołana) i stan płatności (opłacone, nieopłacone) pokazuję w osobnych kolumnach. „Zaległe” to oznaczenie wyliczane z terminu płatności, a nie status lekcji. Oznaczenie lekcji jako odbytej od razu tworzy należność w rozliczeniach. Błędną wpłatę można skorygować albo usunąć.

## Prototyp

Klikalny prototyp procesu „od lekcji do wpłaty”: [link do Figmy](https://www.figma.com/proto/cmGX9lvwTkyiXsRUhs7oHC/Portal-wireframe-v4?node-id=7-31&p=f&t=VOBpW0QItRQZeRhS-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=7%3A31).

Proces zaczyna się na pulpicie (wariant B): wybór dnia, oznaczenie lekcji jako odbytej, przejście do nieopłaconych, zapis wpłaty i stan „opłacone”. Zamiast panelu ucznia (poza MVP, zob. [decisions.md](decisions.md)) pokazuję cały proces po stronie korepetytora. Z menu można też przejść do kalendarza, formularza serii, listy i kart uczniów.

Zrzuty ekranów są w [wireframe](wireframe/).

## Poza MVP

Ustawienie hasła z zaproszenia, panel ucznia/opiekuna, wnioski o zmianę i przypomnienia SMS/e-mail. Uzasadnienie w [decisions.md](decisions.md). Stan „przypomnienie” w kalendarzu pominęłam, bo w MVP nie ma automatycznych przypomnień.

## Kryteria oceny (heurystyki Nielsena)

Wybrałam 3 najważniejsze dla mojego panelu:

- Widoczność stanu systemu - status lekcji i płatności widać od razu.
- Zapobieganie błędom - kolizja terminu blokuje zapis serii przed zapisem.
- Kontrola i swoboda - korepetytor może anulować formularz, przełożyć lekcję i poprawić lub usunąć błędną wpłatę.
