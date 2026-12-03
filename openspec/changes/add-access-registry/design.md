# Design

## Context

The repository is empty. The Spring Boot skeleton (pom.xml, application class, CI) and the `Osoba` entity already exist in the working project `dusha-41`; they move here and get English names. Motivation: see proposal.md, requirements: specs/.

## Goals / Non-Goals

**Goals:**
- A simple JPA model that is easy to read without deep Spring knowledge.
- Test data where every future rule has its case, also after time passes.

**Non-Goals:**
- Service layer and controllers (they come with the rules and the pages).
- Database migrations (Flyway/Liquibase); `ddl-auto` is enough on H2.

## Decisions

**English names in code, Polish only in data and UI.** Entities: `Person`, `Account`, `Access`, `Rule`; enums: `PersonType` (PERSON, BOT), `AccessType` (PERSONAL, SHARED), `Severity` (WARNING, URGENT). Test data (people, account names, categories) and rule names are shown to foundation staff, so they stay in Polish.

**People and bots in one table `person` with a `type` field.** A bot has the same data as a person (name, accesses, password change date). A separate bots table would double the code for no gain.

**`validFrom` / `validTo` for access dates.** Clearer than `from` / `to`, and `to`/`do` style names clash with SQL and Java keywords.

**Enums stored as text (`@Enumerated(EnumType.STRING)`).** Storing them as numbers breaks the data when the enum order changes.

**Account `category` as plain text, not an enum.** The list of categories may change after Yana's inventory; we do not want a code change then.

**No setter for `id`.** The database assigns ids (`GenerationType.IDENTITY`); setting an id by hand makes JPA run an update instead of an insert.

**No Lombok.** Getters and setters are generated in the IDE; fewer dependencies and code that is easy to review.

**`data.sql` without explicit ids, accesses linked by subqueries on name.** With IDENTITY columns, explicit ids in H2 do not move the counter, so a later insert from the app fails with a key conflict. A subquery `(select id from person where name = '...')` is also easier to read than numbers.

**Test dates relative to today (`dateadd('DAY', -n, current_date)`).** Fixed dates would stop showing cases like "ends in 10 days" after a few weeks. `dateadd` is an H2 function, so `data.sql` is for H2 only.

**Rules found by a fixed `code`, not by name.** The code (e.g. `PASSWORD_AGE`) is used by the program and never changes; the Polish `name` is only for the UI and can be edited. Alternative considered: lookup by name, rejected because renaming a rule would break the program.

## Risks / Trade-offs

- [A rule code is changed in the database] → codes are not editable in the UI; a test checks that all seven codes exist after startup.
- [`data.sql` with `dateadd` does not work on PostgreSQL] → when moving to PostgreSQL, test data only in the dev/H2 profile; loading `data.sql` is turned off in production.
- [Someone types a secret into a text field, e.g. equipment or account name] → this cannot be fully blocked technically; forms have no password fields and the rule is in the README and the policy.

## Migration Plan

None, first version; the in-memory H2 database is created on every startup.

## Open Questions

These belong to the rules (next change) and do not change the data model:
- What if `passwordChangedOn` is empty? Proposal: treat it as an old password.
- Does the NO_2FA rule apply to bot secrets (category bot-sekret)?
- Equipment: keep it as a text field on the person, or only as a checklist item in offboarding?
