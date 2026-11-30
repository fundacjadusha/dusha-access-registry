# Tasks

## 1. Szkielet projektu

- [ ] 1.1 Przenieść z `dusha-41` pliki `pom.xml`, `Dusha41Application.java`, `application.properties`, `.gitignore`, `.github/workflows/ci.yml` i test `contextLoads`; sprawdzić, że `mvn test` przechodzi i aplikacja startuje na http://localhost:8080
- [ ] 1.2 Dodać `README.md` z opisem narzędzia, uruchomieniem (`mvn spring-boot:run`) i testami (`mvn test`); sprawdzić, że opisane komendy działają

## 2. Osoby i boty

- [ ] 2.1 Przenieść enum `TypOsoby` i encję `Osoba` z `dusha-41` (pola: nazwa, typ, rolaWFundacji z kolumną `rola_w_fundacji`, koniecWspolpracy, sprzet; bez settera dla id); sprawdzić w `/h2-console`, że tabela `OSOBA` ma te kolumny
- [ ] 2.2 Dodać `OsobaRepository` i test JUnit: zapis osoby i bota, odczyt typu BOT i pustej daty końca (scenariusze „Bot w rejestrze”, „Osoba bez daty końca”)

## 3. Konta

- [ ] 3.1 Dodać encję `Konto` (nazwa, kategoria jako tekst, finansowe jako boolean) i `KontoRepository`; test JUnit dla scenariusza „Konto finansowe”

## 4. Dostępy

- [ ] 4.1 Dodać enum `TypDostepu` i encję `Dostep` (osoba i konto jako `@ManyToOne`, rola, odDnia, doDnia, typ, zatwierdzil, dwaFa, dataZmianyHasla); sprawdzić, że aplikacja startuje i tabela `DOSTEP` ma klucze do `OSOBA` i `KONTO`
- [ ] 4.2 Dodać `DostepRepository` z metodą zwracającą aktywne dostępy (bez `doDnia`); testy JUnit dla scenariuszy „Kilka dostępów jednej osoby”, „Dostęp bez zatwierdzenia”, „Dostęp aktywny”, „Dostęp odebrany”
- [ ] 4.3 Dodać test, że żadna encja nie ma pola z nazwą zawierającą „hasl”, „password”, „token”, „kod” ani „klucz” poza `dataZmianyHasla` (scenariusz „Brak pól na sekrety”)

## 5. Reguły

- [ ] 5.1 Dodać enum `Poziom` i encję `Regula` (nazwa, wartoscDni jako `Integer`, poziom) oraz `RegulaRepository` z wyszukiwaniem po nazwie; test JUnit: zmiana wartości reguły w bazie jest widoczna przy odczycie (scenariusz „Zmiana limitu bez zmiany kodu”)

## 6. Dane testowe

- [ ] 6.1 Napisać `src/main/resources/data.sql`: osoby i boty z listy, konta z zadania i dwa sekrety botów, dostępy przez podzapytania po nazwie, daty przez `dateadd` od `current_date`, siedem reguł; sprawdzić, że aplikacja startuje bez błędów SQL
- [ ] 6.2 Dodać test JUnit, który po starcie sprawdza scenariusze „Konta z zadania”, „Przypadki do reguł”, „Tylko zmyślone osoby”, „Siedem reguł po starcie” i „Odczyt reguły po nazwie”
- [ ] 6.3 Przejrzeć `data.sql`: brak haseł, kodów i tokenów, tylko zmyślone osoby; `mvn verify` przechodzi lokalnie i w GitHub Actions na pull requeście

## Workflow follow-up

- Pull request z tą zmianą do review przez Andrzeja.
- Po zatwierdzeniu i wdrożeniu: `/opsx:archive`, żeby specyfikacje trafiły do `openspec/specs/`.
