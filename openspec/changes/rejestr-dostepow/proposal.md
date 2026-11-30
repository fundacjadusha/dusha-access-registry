# Proposal

## Why

Fundacja nie ma jednego miejsca, w którym widać, kto ma dostęp do jakich kont, czy ma 2FA i kiedy zmieniał hasło. Bez takiego rejestru nie da się sprawdzać reguł z polityki DUSHA-41 ani odbierać dostępów przy końcu współpracy. Rejestr jest pierwszym krokiem, na którym oprą się ostrzeżenia, offboarding i raport.

## What Changes

- Nowa aplikacja Spring Boot w tym repozytorium (szkielet projektu, CI w GitHub Actions).
- Rejestr osób i botów: nazwa, typ (osoba / bot), rola w fundacji, data końca współpracy, sprzęt.
- Rejestr kont fundacji: nazwa, kategoria, czy konto jest finansowe.
- Rejestr dostępów: kto, do jakiego konta, rola, od kiedy, do kiedy, konto imienne czy współdzielone, kto zatwierdził, 2FA tak/nie, data zmiany hasła.
- Tabela reguł z limitami (liczba dni, poziom), żeby limity z polityki Yany dało się zmienić bez zmiany kodu.
- Zmyślone dane testowe ładowane przy starcie (H2): osoby, boty, konta z zadania i dostępy, które pokazują każdy przypadek z reguł.

## Poza zakresem

- Sprawdzanie reguł i strona „Ostrzeżenia” (osobna zmiana).
- Offboarding i checklista „Koniec współpracy”.
- Ekrany i formularze, logowanie przez Spring Security, raport tygodniowy.
- PostgreSQL (na razie tylko H2).
- Wszystko, czego program nie robi w ogóle: menedżer haseł, szyfrowanie dysków, zgłaszanie incydentów, kopie zapasowe, szkolenia. To część polityki Yany, nie programu.

## Capabilities

### New Capabilities
- `rejestr-dostepow`: osoby i boty, konta fundacji i dostępy między nimi, wraz z zasadą, że program przechowuje tylko metadane (bez haseł, kodów i tokenów), oraz dane testowe.
- `reguly-ostrzezen`: reguły z polityki DUSHA-41 przechowywane w bazie (nazwa, liczba dni, poziom). Ta zmiana dodaje tylko przechowywanie reguł; samo sprawdzanie dostępów dojdzie w następnej zmianie.

### Modified Capabilities
Brak, to pierwsza zmiana w repozytorium.

## Impact

- Nowy kod: `pom.xml`, klasa startowa, encje `Osoba`, `Konto`, `Dostep`, `Regula`, repozytoria Spring Data, `data.sql`, testy JUnit.
- Nowe zależności: Spring Boot (web, Thymeleaf, Data JPA, validation, Security), H2, sterownik PostgreSQL, JUnit.
- CI: `.github/workflows/ci.yml` uruchamia `mvn verify` przy każdym pull requeście.
- Szkielet i encja `Osoba` są już napisane w roboczym projekcie `dusha-41`; zostaną przeniesione tutaj.
