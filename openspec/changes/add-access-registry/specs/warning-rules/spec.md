# Spec Delta

## Purpose

Rules from the DUSHA-41 security policy (Yana) with day limits and severity. They are stored as data, so the limits can change without code changes.

## ADDED Requirements

### Requirement: Rules as data
The system SHALL store rules as data, not in code. Each rule has a fixed code used by the program, a name shown to users (in Polish), an optional number of days and a severity (WARNING or URGENT).

#### Scenario: Change a limit without changing code
- **WHEN** the days of the rule PASSWORD_AGE are changed in the database from 90 to 120
- **THEN** the system returns 120 days for this rule, without a code change or a new release

#### Scenario: Rule without days
- **WHEN** the rule NO_2FA has no number of days
- **THEN** the system stores it with empty days and severity URGENT

### Requirement: Initial rules
The system SHALL load example rules on startup with H2. The numbers are examples until Yana approves them.

#### Scenario: Seven rules after startup
- **WHEN** the application has started on H2
- **THEN** the database contains these seven rules:
  - PASSWORD_AGE "Hasło starsze niż", 90 days, WARNING
  - FINANCIAL_PASSWORD_AGE "Hasło do konta finansowego", 60 days, URGENT
  - NO_2FA "Brak 2FA", no days, URGENT
  - COOPERATION_ENDING "Uprzedzenie o końcu współpracy", 14 days, WARNING
  - ACCESS_AFTER_END "Dostęp aktywny po końcu współpracy", 0 days, URGENT
  - SHARED_ACCOUNT "Konto współdzielone", no days, WARNING
  - NOT_APPROVED "Dostęp bez zatwierdzenia", no days, WARNING

#### Scenario: Find a rule by code
- **WHEN** the system looks up the rule FINANCIAL_PASSWORD_AGE
- **THEN** it gets 60 days and severity URGENT
