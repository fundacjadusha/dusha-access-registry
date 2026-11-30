# Spec Delta

## Purpose

Reguły z polityki bezpieczeństwa DUSHA-41 (Yana) z limitami w dniach i poziomem ważności. Są przechowywane jako dane, żeby limity można było zmienić bez zmiany kodu.

## ADDED Requirements

### Requirement: Reguły jako dane
System SHALL przechowywać reguły jako dane, a nie w kodzie. Każda reguła ma nazwę, opcjonalną liczbę dni i poziom (OSTRZEZENIE albo PILNE).

#### Scenario: Zmiana limitu bez zmiany kodu
- **WHEN** wartość reguły „Hasło starsze niż” zostanie zmieniona w bazie z 90 na 120 dni
- **THEN** system zwraca dla tej reguły 120 dni, bez zmiany kodu i bez nowego wydania

#### Scenario: Reguła bez liczby dni
- **WHEN** reguła „Brak 2FA” nie ma liczby dni
- **THEN** system zapisuje ją z pustą liczbą dni i poziomem PILNE

### Requirement: Reguły startowe
System SHALL przy starcie na bazie H2 załadować przykładowe reguły: „Hasło starsze niż” 90 dni OSTRZEZENIE, „Hasło do konta finansowego” 60 dni PILNE, „Brak 2FA” PILNE, „Uprzedzenie o końcu współpracy” 14 dni OSTRZEZENIE, „Dostęp aktywny po końcu współpracy” 0 dni PILNE, „Konto współdzielone” OSTRZEZENIE, „Dostęp bez zatwierdzenia” OSTRZEZENIE. Liczby są przykładowe, dopóki Yana ich nie zatwierdzi.

#### Scenario: Siedem reguł po starcie
- **WHEN** aplikacja wystartowała na H2
- **THEN** w bazie jest siedem reguł z powyższymi nazwami, wartościami i poziomami

#### Scenario: Odczyt reguły po nazwie
- **WHEN** system szuka reguły „Hasło do konta finansowego”
- **THEN** dostaje 60 dni i poziom PILNE
