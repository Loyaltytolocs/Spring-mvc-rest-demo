# SOURCE-PATHS.md — spring-mvc-rest-demo

Where every file in this repository came from, so the organized copy can be
checked against the original material.

## Source archive

`solution-code-spring-crm-rest-demo-get-all-customers.zip`, held in the
project backup (`~/workspace/github-organization/backup/archives/`).
Inside the zip, the project lived under the top-level folder
`solution-code-spring-crm-rest-demo-get-all-customers/`.

## File mapping (repo path → archive path)

| Repo path | Archive path |
| --- | --- |
| `pom.xml` | `solution-code-spring-crm-rest-demo-get-all-customers/pom.xml` |
| `sql-scripts/01-create-user.sql` | `.../sql-scripts/01-create-user.sql` — **password redacted** (see below) |
| `sql-scripts/02-customer-tracker.sql` | `.../sql-scripts/02-customer-tracker.sql` |
| `src/main/java/com/luv2code/springdemo/config/DemoAppConfig.java` | `.../src/main/java/com/luv2code/springdemo/config/DemoAppConfig.java` |
| `src/main/java/com/luv2code/springdemo/config/MySpringMvcDispatcherServletInitializer.java` | `.../src/main/java/com/luv2code/springdemo/config/MySpringMvcDispatcherServletInitializer.java` |
| `src/main/java/com/luv2code/springdemo/dao/CustomerDAO.java` | `.../src/main/java/com/luv2code/springdemo/dao/CustomerDAO.java` |
| `src/main/java/com/luv2code/springdemo/dao/CustomerDAOImpl.java` | `.../src/main/java/com/luv2code/springdemo/dao/CustomerDAOImpl.java` |
| `src/main/java/com/luv2code/springdemo/entity/Customer.java` | `.../src/main/java/com/luv2code/springdemo/entity/Customer.java` |
| `src/main/java/com/luv2code/springdemo/rest/CustomerRestController.java` | `.../src/main/java/com/luv2code/springdemo/rest/CustomerRestController.java` |
| `src/main/java/com/luv2code/springdemo/service/CustomerService.java` | `.../src/main/java/com/luv2code/springdemo/service/CustomerService.java` |
| `src/main/java/com/luv2code/springdemo/service/CustomerServiceImpl.java` | `.../src/main/java/com/luv2code/springdemo/service/CustomerServiceImpl.java` |
| `src/main/resources/persistence-mysql.properties` | `.../src/main/resources/persistence-mysql.properties` — **password redacted** (see below) |
| `src/main/resources/persistence-mysql.properties.example` | Added during organization (copy of the redacted properties file) |
| `src/main/webapp/index.jsp` | `.../src/main/webapp/index.jsp` |
| `README.md` | Added during organization |
| `.gitignore` | Added during organization |
| `SOURCE-PATHS.md` | This file |

All 13 code/config files from the archive are included. No source file was
left out.

## Credentials redacted

Two files in the archive contained a credential value. The values are **not**
reproduced anywhere in this repository; only the file and line are named here:

- `src/main/resources/persistence-mysql.properties`, line 7
  (`jdbc.password`) — replaced with the placeholder `<YOUR_MYSQL_PASSWORD>`.
  The `.example` file carries the same placeholder.
- `sql-scripts/01-create-user.sql`, line 1 — the password in the
  `IDENTIFIED BY` clause was replaced with `<CHOOSE_A_STRONG_PASSWORD>`.
  Set a strong password of your own before running the script.

## Dropped from the archive

- `__MACOSX/` resource-fork files and `.DS_Store` files throughout the zip.
  These are macOS metadata, not code, and were not copied.

## Git history

The archive contained **no Git history** (no `.git` directory), so no commit
history could be preserved. This repository starts with a single organizing
commit. Nothing was squashed — there was simply no history to carry over.

## What was verified

- File count and names were checked against the archive listing (13 files).
- `CustomerRestController.java` was read and confirms the API is
  `GET /api/customers` only — no `POST`/`PUT`/`DELETE` in this project.
- `02-customer-tracker.sql` was read and confirms the 5 tutorial seed rows
  (David Adams, John Doe, Ajay Rao, Mary Public, Maxwell Dixon).
- The project was **not** compiled or run during organization: no Java or
  Maven is installed on the organizing machine, and MySQL for this project
  lives on Ranae's Vegas laptop only. See README "Setup" and the handoff
  report for the exact blockers.
