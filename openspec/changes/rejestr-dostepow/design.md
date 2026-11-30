# Design

## Context

Repozytorium jest puste. Szkielet Spring Boot (pom.xml, klasa startowa, CI) i encja `Osoba` są już napisane w roboczym projekcie `dusha-41` i zostaną tu przeniesione. Motywacja: zobacz proposal.md, wymagania: specs/.

## Goals / Non-Goals

**Goals:**
- Prosty model JPA, który da się czytać bez znajomości Springa.
- Dane testowe, na których każda przyszła reguła ma swój przypadek, także po upływie czasu.

**Non-Goals:**
- Warstwa serwisów i kontrolery (dojdą razem z regułami i ekranami).
- Migracje bazy (Flyway/Liquibase) - na H2 wystarczy `ddl-auto`.

## Decisions

**Ludzie i boty w jednej tabeli `osoba` z polem `typ`.** Bot ma te same dane co osoba (nazwa, dostępy, data zmiany hasła). Osobna tabela dla botów podwoiłaby kod bez zysku.

**Pola `odDnia` / `doDnia` zamiast `od` / `do`.** `do` jest słowem zastrzeżonym w Javie, a w PostgreSQL też jest słowem kluczowym.

**Enumy zapisywane jako tekst (`@Enumerated(EnumType.STRING)`).** Zapis jako numer psuje dane przy zmianie kolejności w enumie.

**`kategoria` konta jako zwykły tekst, nie enum.** Lista kategorii może się zmienić po inwentaryzacji Yany; nie chcemy wtedy zmieniać kodu.

**Jawna nazwa kolumny `rola_w_fundacji`.** Domyślna strategia nazw Hibernate robi z `rolaWFundacji` kolumnę `rolawfundacji` (dwie wielkie litery obok siebie).

**Bez settera dla `id`.** Id nadaje baza (`GenerationType.IDENTITY`); ręczne ustawienie id powoduje, że JPA robi update zamiast insert.

**Bez Lomboka.** Gettery i settery generowane w IDE; mniej zależności i kod czytelny dla code review.

**`data.sql` bez jawnych id, dostępy przez podzapytania po nazwie.** Przy kolumnach IDENTITY ręczne id w H2 nie przesuwa licznika, więc późniejszy zapis z aplikacji kończy się konfliktem klucza. Podzapytanie `(select id from osoba where nazwa = '...')` jest też czytelniejsze niż numery.

**Daty w danych testowych liczone od dzisiaj (`dateadd('DAY', -n, current_date)`).** Stałe daty po kilku tygodniach przestałyby pokazywać przypadki „kończy się za 10 dni” itp. `dateadd` jest funkcją H2, dlatego `data.sql` jest tylko dla H2.

**Reguły szukane po nazwie.** Na ekranie „Reguły” zmienia się tylko wartość i poziom, nie nazwa; nazwa działa więc jak stały klucz. Alternatywa (osobne pole `kod`) - jeśli nazwy kiedyś będą edytowalne.

## Risks / Trade-offs

- [Zmiana nazwy reguły w bazie zepsuje jej odczyt] → nazwa nie jest edytowalna w interfejsie; test sprawdza, że wszystkie siedem reguł istnieje po starcie.
- [`data.sql` z `dateadd` nie zadziała na PostgreSQL] → przy przejściu na PostgreSQL dane testowe tylko w profilu dev/H2; na produkcji ładowanie `data.sql` wyłączone.
- [Ktoś wpisze sekret w pole tekstowe, np. w „sprzęt” albo nazwę konta] → nie da się tego w pełni zablokować technicznie; formularze nie mają pól na hasło, a zasada jest w README i polityce.

## Migration Plan

Brak - pierwsza wersja, baza H2 w pamięci tworzona przy każdym starcie.

## Open Questions

Te pytania dotyczą reguł (następna zmiana) i nie zmieniają modelu danych:
- Co, jeśli `dataZmianyHasla` jest puste? Propozycja: traktować jak stare hasło.
- Czy reguła „Brak 2FA” dotyczy sekretów botów (kategoria bot-sekret)?
- Sprzęt: zostaje polem tekstowym przy osobie czy tylko punktem checklisty offboardingu?
