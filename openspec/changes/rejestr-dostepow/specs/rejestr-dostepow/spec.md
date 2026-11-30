# Spec Delta

## Purpose

Rejestr osób, botów, kont fundacji i dostępów między nimi. Na nim opierają się ostrzeżenia z polityki DUSHA-41, offboarding i raport dla opiekuna.

## ADDED Requirements

### Requirement: Rejestr osób i botów
System SHALL przechowywać osoby i boty w jednym rejestrze. Każdy wpis ma nazwę i typ (OSOBA albo BOT). Opcjonalnie: rolę w fundacji, datę końca współpracy i opis sprzętu fundacji.

#### Scenario: Bot w rejestrze
- **WHEN** w rejestrze jest „bot-raporty” z typem BOT
- **THEN** system pokazuje go w tym samym rejestrze co ludzi, z typem BOT

#### Scenario: Osoba bez daty końca
- **WHEN** „Ewa Próbna” nie ma daty końca współpracy
- **THEN** system zapisuje ją bez daty końca i nie traktuje jej współpracy jako zakończonej

### Requirement: Rejestr kont fundacji
System SHALL przechowywać konta fundacji z nazwą, kategorią (poczta, narzędzia, social media, finanse, bot-sekret) i informacją, czy konto jest finansowe.

#### Scenario: Konto finansowe
- **WHEN** w rejestrze jest konto „PKO BP” oznaczone jako finansowe
- **THEN** system zwraca je jako konto finansowe z kategorią „finanse”

### Requirement: Rejestr dostępów
System SHALL przechowywać dostępy łączące jedną osobę albo bota z jednym kontem. Dostęp ma rolę, datę od, opcjonalnie datę do, typ (IMIENNE albo WSPOLDZIELONE), opcjonalnie osobę zatwierdzającą, informację o 2FA (tak/nie) i opcjonalnie datę ostatniej zmiany hasła. Jedna osoba może mieć wiele dostępów, jedno konto też.

#### Scenario: Kilka dostępów jednej osoby
- **WHEN** „Jan Testowy” ma dostęp do Slacka, Jiry i Instagrama
- **THEN** system zwraca trzy dostępy przypisane do Jana

#### Scenario: Dostęp bez zatwierdzenia
- **WHEN** dostęp „Ewa Próbna” do „Kontakt z BR Napora” nie ma osoby zatwierdzającej
- **THEN** system zapisuje dostęp z pustym polem „zatwierdził”

### Requirement: Dostęp aktywny i odebrany
System SHALL uznawać dostęp za aktywny, gdy nie ma daty do. Dostęp z datą do jest odebrany i zostaje w rejestrze jako historia.

#### Scenario: Dostęp aktywny
- **WHEN** dostęp nie ma daty do
- **THEN** system traktuje go jako aktywny

#### Scenario: Dostęp odebrany
- **WHEN** dostęp „Adam Opiekun (test)” do Jiry ma datę do sprzed 100 dni
- **THEN** system traktuje go jako odebrany i nie zwraca go na liście aktywnych dostępów

### Requirement: Tylko metadane, bez sekretów
System MUST NOT przechowywać haseł, kodów 2FA, tokenów ani kluczy API, także w danych testowych. Rejestr przechowuje tylko metadane: kto, do czego, rola, daty, 2FA tak/nie i datę zmiany hasła.

#### Scenario: Sekret bota
- **WHEN** w rejestrze jest konto „Token Slacka (bot)” z kategorią bot-sekret
- **THEN** system zapisuje tylko, który bot ma ten sekret i kiedy go zmieniono, bez wartości tokenu

#### Scenario: Brak pól na sekrety
- **WHEN** sprawdzamy, jakie dane zapisuje rejestr
- **THEN** żaden wpis nie ma pola na hasło, kod, token ani klucz

### Requirement: Dane testowe przy starcie
System SHALL przy starcie na bazie H2 załadować zmyślone dane testowe: osoby Jan Testowy, Ewa Próbna, Ola Przykładowa, Adam Opiekun (test), boty bot-raporty i bot-mail, konta z zadania DUSHA-41 oraz dostępy, które pokazują każdy przypadek z reguł ostrzeżeń. Daty liczone są względem dnia startu.

#### Scenario: Konta z zadania
- **WHEN** aplikacja wystartowała na H2
- **THEN** w rejestrze są konta: Skrzynki @dusha-fund.com, Panel small.pl, DUSHA CRM, Slack, Jira, Instagram @dusha.tennis.padel, Meta Business Suite, PKO BP, Saldeo, Kontakt z BR Napora oraz sekrety botów

#### Scenario: Przypadki do reguł
- **WHEN** aplikacja wystartowała na H2
- **THEN** w danych jest co najmniej: aktywny dostęp bez 2FA, dostęp do konta współdzielonego, dostęp bez zatwierdzenia, hasło starsze niż 90 dni, hasło do konta finansowego starsze niż 60 dni, osoba po końcu współpracy z otwartymi dostępami (w tym finansowym) i osoba, której współpraca kończy się w ciągu 14 dni

#### Scenario: Tylko zmyślone osoby
- **WHEN** aplikacja wystartowała na H2
- **THEN** wszystkie osoby i boty w danych pochodzą z listy zmyślonych danych testowych
