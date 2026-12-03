# Tasks

## 1. Project skeleton

- [ ] 1.1 Move from `dusha-41`: `pom.xml`, `Dusha41Application.java`, `application.properties`, `.gitignore`, `.github/workflows/ci.yml` and the `contextLoads` test; verify that `mvn test` passes and the app starts on http://localhost:8080
- [ ] 1.2 Add `README.md` with what the tool does, how to run it (`mvn spring-boot:run`) and how to test it (`mvn test`); verify the documented commands work

## 2. People and bots

- [ ] 2.1 Add enum `PersonType` (PERSON, BOT) and entity `Person` (fields: name, type, roleInFoundation, cooperationEndDate, equipment; no setter for id), based on `Osoba` from `dusha-41`; verify in `/h2-console` that table `PERSON` has these columns
- [ ] 2.2 Add `PersonRepository` and a JUnit test: save a person and a bot, read back type BOT and an empty end date (scenarios "Bot in the registry", "Person without an end date")

## 3. Accounts

- [ ] 3.1 Add entity `Account` (name, category as text, financial as boolean) and `AccountRepository`; JUnit test for scenario "Financial account"

## 4. Accesses

- [ ] 4.1 Add enum `AccessType` (PERSONAL, SHARED) and entity `Access` (person and account as `@ManyToOne`, role, validFrom, validTo, type, approvedBy, twoFactor, passwordChangedOn); verify the app starts and table `ACCESS` has foreign keys to `PERSON` and `ACCOUNT`
- [ ] 4.2 Add `AccessRepository` with a method that returns active accesses (no `validTo`); JUnit tests for scenarios "Several accesses of one person", "Access without approval", "Active access", "Revoked access"
- [ ] 4.3 Add a test that no entity has a field whose name contains "password", "token", "code", "secret" or "key", except `passwordChangedOn` and the rule `code` (scenario "No fields for secrets")

## 5. Rules

- [ ] 5.1 Add enum `Severity` (WARNING, URGENT), entity `Rule` (code, name, days as `Integer`, severity) and `RuleRepository` with lookup by code; JUnit test: a changed days value in the database is returned on the next read (scenario "Change a limit without changing code")

## 6. Test data

- [ ] 6.1 Write `src/main/resources/data.sql`: people and bots from the list, accounts from the task and two bot secrets, accesses via subqueries on name, dates via `dateadd` from `current_date`, seven rules; verify the app starts without SQL errors
- [ ] 6.2 Add a JUnit test that checks after startup the scenarios "Accounts from the task", "Cases for the rules", "Only fictional people", "Seven rules after startup" and "Find a rule by code"
- [ ] 6.3 Review `data.sql`: no passwords, codes or tokens, only fictional people; `mvn verify` passes locally and in GitHub Actions on the pull request

## Workflow follow-up

- Pull request with this change for review by Andrii.
- After approval and implementation: `/opsx:archive`, so the specs move to `openspec/specs/`.
