# Spec Delta

## Purpose

Registry of people, bots, foundation accounts and the accesses between them. DUSHA-41 warnings, offboarding and the supervisor's report are built on it.

## ADDED Requirements

### Requirement: People and bots registry
The system SHALL store people and bots in one registry. Each entry has a name and a type (PERSON or BOT). Optional: role in the foundation, cooperation end date and a description of foundation equipment they hold.

#### Scenario: Bot in the registry
- **WHEN** the registry contains "bot-raporty" with type BOT
- **THEN** the system returns it from the same registry as people, with type BOT

#### Scenario: Person without an end date
- **WHEN** "Ewa Próbna" has no cooperation end date
- **THEN** the system stores her without an end date and does not treat her cooperation as ended

### Requirement: Foundation accounts registry
The system SHALL store foundation accounts with a name, a category (poczta, narzędzia, social media, finanse, bot-sekret) and whether the account is financial.

#### Scenario: Financial account
- **WHEN** the registry contains the account "PKO BP" marked as financial
- **THEN** the system returns it as a financial account with category "finanse"

### Requirement: Access registry
The system SHALL store accesses that link one person or bot to one account. An access has a role, a valid-from date, an optional valid-to date, a type (PERSONAL or SHARED), an optional approver, 2FA yes/no and an optional password change date. One person can have many accesses, and so can one account.

#### Scenario: Several accesses of one person
- **WHEN** "Jan Testowy" has access to Slack, Jira and Instagram
- **THEN** the system returns three accesses for Jan

#### Scenario: Access without approval
- **WHEN** the access of "Ewa Próbna" to "Kontakt z BR Napora" has no approver
- **THEN** the system stores the access with an empty "approved by"

### Requirement: Active and revoked access
The system SHALL treat an access as active when it has no valid-to date. An access with a valid-to date is revoked and stays in the registry as history.

#### Scenario: Active access
- **WHEN** an access has no valid-to date
- **THEN** the system treats it as active

#### Scenario: Revoked access
- **WHEN** the access of "Adam Opiekun (test)" to Jira has a valid-to date 100 days ago
- **THEN** the system treats it as revoked and does not return it in the list of active accesses

### Requirement: Metadata only, no secrets
The system MUST NOT store passwords, 2FA codes, tokens or API keys, including in test data. The registry stores metadata only: who, which account, role, dates, 2FA yes/no and the password change date.

#### Scenario: Bot secret
- **WHEN** the registry contains the account "Token Slacka (bot)" with category bot-sekret
- **THEN** the system stores only which bot holds this secret and when it was changed, never the token value

#### Scenario: No fields for secrets
- **WHEN** we check which data the registry stores
- **THEN** no entry has a field for a password, code, token or key

### Requirement: Test data on startup
The system SHALL load fictional test data on startup with the H2 database: people Jan Testowy, Ewa Próbna, Ola Przykładowa, Adam Opiekun (test), bots bot-raporty and bot-mail, the accounts from the DUSHA-41 task and accesses that cover every case of the warning rules. Dates are relative to the startup day.

#### Scenario: Accounts from the task
- **WHEN** the application has started on H2
- **THEN** the registry contains the accounts: Skrzynki @dusha-fund.com, Panel small.pl, DUSHA CRM, Slack, Jira, Instagram @dusha.tennis.padel, Meta Business Suite, PKO BP, Saldeo, Kontakt z BR Napora, and the bot secrets

#### Scenario: Cases for the rules
- **WHEN** the application has started on H2
- **THEN** the data contains at least: an active access without 2FA, an access to a shared account, an access without approval, a password older than 90 days, a password of a financial account older than 60 days, a person after the end of cooperation with open accesses (including a financial one) and a person whose cooperation ends within 14 days

#### Scenario: Only fictional people
- **WHEN** the application has started on H2
- **THEN** every person and bot in the data comes from the list of fictional test data
