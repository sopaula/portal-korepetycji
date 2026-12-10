# Analiza problemu - portal do korepetycji

## 1. Cel dokumentu

Celem dokumentu jest rozpoznanie problemów związanych z organizacją korepetycji, szczególnie z ustalaniem terminów, rozliczaniem płatności i przechowywaniem informacji o uczniach.

## 2. Opis zaobserwowanych problemów

### Problem 1 - organizacja terminów

**Co się stało?**

Termin zajęć został zmieniony z wyprzedzeniem, jednak uczeń nie połączył się o ustalonej godzinie, przez co lekcja się nie odbyła.

**Kiedy problem wyszedł na jaw?**

Podobna sytuacja zdarzyła się kilka razy z różnymi uczniami. Najczęściej dowiadywałam się o tym dopiero w momencie rozpoczęcia zajęć.

**Ile trwało wyjaśnienie sytuacji?**

Zazwyczaj kilka minut. Kontaktowałam się wtedy z uczniem przez wiadomości.

**Jaki był skutek?**

Prowadziło to do opóźnienia zajęć, konieczności ustalenia kolejnego terminu albo całkowitego odwołania lekcji.

Nie mam pewności, czy uczniowie zapominali o zmianie, czy po prostu nie zauważyli wiadomości. Dlatego ważne jest ustalenie, w jaki sposób potwierdzane są nowe terminy.

### Problem 2 - rozliczenia i płatności

**Co się stało?**

Kilkukrotnie miałam problem z ustaleniem, czy dana lekcja została już opłacona. Najczęściej zdarzało się to przy przekładaniu i odrabianiu zajęć.

**Kiedy problem wyszedł na jaw?**

Zazwyczaj podczas miesięcznego podliczania wpływów na konto.

**Ile trwało wyjaśnienie sytuacji?**

W niektórych przypadkach nawet kilka godzin, ponieważ rodzic musiał sprawdzić wcześniejsze płatności.

Raz nie otrzymałam pieniędzy za wszystkie przeprowadzone zajęcia. Zorientowałam się zbyt późno, ponieważ lekcje były wielokrotnie przekładane.

**Jaki był skutek?**

Powodowało to zamieszanie przy rozliczeniach i konieczność wyjaśniania sytuacji z rodzicem. W jednym przypadku straciłam część wynagrodzenia.

Nie mam dokładnej kwoty tej płatności, dlatego jej nie podaję.

### Problem 3 - notatki i informacje o uczniach

**Co się stało?**

Podczas zajęć zaczęłam tworzyć notatki w zeszycie innego ucznia.

**Kiedy problem wyszedł na jaw?**

Zauważyłam to dopiero po lekcji, kiedy chciałam udostępnić notatki właściwemu uczniowi.

**Ile trwało wyjaśnienie sytuacji?**

Kilkanaście minut. Musiałam przenieść notatki na tablecie do odpowiedniego folderu.

**Jaki był skutek?**

Uczeń dostał materiały później niż zwykle.

Ten przykład pokazuje, jak łatwo pomylić informacje dotyczące różnych uczniów. W portalu ważne będzie więc wyraźne oznaczenie, czyją kartotekę aktualnie przeglądam.

W MVP chcę skupić się na prywatnych notatkach korepetytora. Udostępnianie materiałów uczniom pozostaje poza zakresem pierwszej wersji.

## 3. Interesariusze

| Rola | Co robi? | Kto płaci? | Jakie informacje są potrzebne? |
| --- | --- | --- | --- |
| Korepetytor | Organizuje i prowadzi zajęcia, zapisuje notatki, kontroluje płatności | Otrzymuje wynagrodzenie | Kalendarz, kartoteki uczniów, historia lekcji, notatki i rozliczenia |
| Uczeń pełnoletni | Uczestniczy w zajęciach, może sam ustalać terminy | Może płacić sam lub korzystać z pomocy rodzica | Terminy swoich lekcji i informacje o rozliczeniach |
| Uczeń niepełnoletni | Uczestniczy w zajęciach, czasami sam uzgadnia terminy | Najczęściej rodzic lub opiekun | Terminy i informacje o własnych zajęciach |
| Rodzic lub opiekun | Może umawiać zajęcia, kontaktować się z korepetytorem i kontrolować płatności | Może opłacać zajęcia jednego lub kilku dzieci | Terminy i rozliczenia dotyczące swoich dzieci |

### Przypadki wymagające uwzględnienia

#### Przypadek 1 - pełnoletni uczeń sam płaci za zajęcia

Pełnoletni uczeń sam kontaktuje się z korepetytorem, ustala terminy i opłaca lekcje. W systemie jest zapisany zarówno jako uczeń, jak i płatnik.

#### Przypadek 2 - rodzic płaci za zajęcia dwojga dzieci

Rodzic opłaca korepetycje dwojga dzieci. Każde dziecko ma osobną kartotekę, terminy i historię lekcji, ale oboje są przypisani do tego samego płatnika.

#### Przypadek 3 - uczeń umawia lekcje, a rodzic za nie płaci

Uczeń samodzielnie kontaktuje się z korepetytorem i ustala terminy. Za zajęcia płaci jednak rodzic, dlatego w kartotece trzeba rozróżnić ucznia od płatnika.

### Jak uwzględniam te role w MVP?

Po konsultacji z opiekunem ustaliliśmy, że w pierwszej wersji aplikacji będzie dostępny tylko panel korepetytora.

Uczniowie i rodzice będą zapisani w bazie jako kartoteki, bez osobnych kont i logowania. Korepetytor będzie mógł sprawdzać ich zajęcia, powiązania i płatności.

Dzięki temu nadal uwzględniamy potrzeby różnych osób, ale nie musimy od razu tworzyć kilku paneli użytkowników.

## 4. Źródła informacji

- Problem 1 - własne doświadczenie.
- Problem 2 - własne doświadczenie.
- Problem 3 - własne doświadczenie.

Dodatkowe informacje zebrałam później podczas wywiadów z korepetytorami i uczniami. Znajdują się one w `interviews.md` i `report.md`.
