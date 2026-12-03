# Proposal

## Why

The foundation has no single place that shows who has access to which accounts, whether they use 2FA and when they last changed their password. Without such a registry we cannot check the rules of the DUSHA-41 security policy or revoke access when someone leaves. The registry is the base for warnings, offboarding and the weekly report.

## What Changes

- New Spring Boot application in this repository (project skeleton, CI in GitHub Actions).
- Registry of people and bots: name, type (person / bot), role in the foundation, cooperation end date, equipment.
- Registry of foundation accounts: name, category, whether the account is financial.
- Registry of accesses: who, which account, role, valid from, valid to, personal or shared account, approved by, 2FA yes/no, password change date.
- Rules table with limits (number of days, severity), so the limits from Yana's policy can change without code changes.
- Fictional test data loaded on startup (H2): people, bots, the accounts from the task and accesses that cover every case the rules will check.

## Out of Scope

- Checking the rules and the "Warnings" page (separate change).
- Offboarding and the "End of cooperation" checklist.
- Pages and forms, login with Spring Security, weekly report.
- PostgreSQL (H2 only for now).
- Things the app does not do at all: password manager, disk encryption, incident reporting, backups, training. These are part of Yana's policy, not of this app.

## Capabilities

### New Capabilities
- `access-registry`: people and bots, foundation accounts and the accesses between them, the rule that the app stores metadata only (no passwords, codes or tokens), and test data.
- `warning-rules`: DUSHA-41 policy rules stored in the database (code, name, number of days, severity). This change only stores the rules; checking accesses against them comes in the next change.

### Modified Capabilities
None, this is the first change in the repository.

## Impact

- New code: `pom.xml`, application class, entities `Person`, `Account`, `Access`, `Rule`, Spring Data repositories, `data.sql`, JUnit tests.
- New dependencies: Spring Boot (web, Thymeleaf, Data JPA, validation, Security), H2, PostgreSQL driver, JUnit.
- CI: `.github/workflows/ci.yml` runs `mvn verify` on every pull request.
- The skeleton and the `Osoba` entity already exist in the working project `dusha-41`; they move here and get English names.
