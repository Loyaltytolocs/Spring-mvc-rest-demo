# Spring MVC REST Demo — Customer Tracker API

A small Spring MVC + Hibernate REST service that returns customer records from a
MySQL database as JSON. One endpoint: `GET /api/customers`.

## Origin — please read first

This is **tutorial solution code** from the luv2code Spring & Hibernate course
("Spring CRM REST Demo — Get All Customers"), which Ranae stored, ran, and
demonstrated as part of her Per Scholas / capstone work. It is **not** original
application code written from scratch, and it is **not** the Loyalty To Locs
capstone — it is a learning exercise kept here so the work that was actually
done can be seen in one place.

**Ranae's own part:** she set the project up, configured the database, ran it
locally, and demonstrated it in her capstone video (Slide 14: browser at
`localhost:8097/spring-crm-rest/api/customers` returning the customer list as
JSON). The customer records shown in that video were entered locally on her own
machine — they are **not** in the seed SQL shipped here. The seed data in
`sql-scripts/02-customer-tracker.sql` is the tutorial's own five sample rows
(David Adams, John Doe, Ajay Rao, Mary Public, Maxwell Dixon).

## What it does

- `GET /api/customers` — returns every row of the `customer` table as JSON
  (id, first name, last name, email).
- A minimal `index.jsp` landing page links to that endpoint.
- Data access is Hibernate/JPA (`Customer` entity) behind a DAO and a service
  layer, wired with Spring Java config (no XML).

## Tech

- Java 8, Spring Framework 5.0.6 (spring-webmvc, spring-tx, spring-orm),
  Hibernate 5.4.1, MySQL Connector/J 5.1.49 (updated from 5.1.45 on
  December 6, 2026 — 5.1.45 cannot log in to MySQL 8.4, which uses
  `caching_sha2_password`; the URL also now sets
  `allowPublicKeyRetrieval=true`), Jackson 2.9.5, C3P0 0.9.5.2
- Packaged as a WAR (`spring-crm-rest`) for a servlet container (Tomcat)
- MySQL database `web_customer_tracker`

## Project layout

| Path | What it is |
| --- | --- |
| `pom.xml` | Maven build; WAR packaging, Java 1.8 |
| `sql-scripts/01-create-user.sql` | Creates the `springstudent` MySQL user (password redacted — set your own) |
| `sql-scripts/02-customer-tracker.sql` | Creates `web_customer_tracker` + `customer` table with 5 tutorial seed rows |
| `src/main/java/com/luv2code/springdemo/config/` | `DemoAppConfig` (DataSource, Hibernate), `MySpringMvcDispatcherServletInitializer` |
| `src/main/java/com/luv2code/springdemo/dao/` | `CustomerDAO`, `CustomerDAOImpl` |
| `src/main/java/com/luv2code/springdemo/entity/` | `Customer` JPA entity |
| `src/main/java/com/luv2code/springdemo/rest/` | `CustomerRestController` — `GET /api/customers` only |
| `src/main/java/com/luv2code/springdemo/service/` | `CustomerService`, `CustomerServiceImpl` |
| `src/main/resources/persistence-mysql.properties` | JDBC/Hibernate settings (password redacted — see below) |
| `src/main/webapp/index.jsp` | Landing page with a link to the API |

## Setup

1. Install **Java 8** and **Apache Tomcat 8.5 or 9 only** (Tomcat 10+ uses
   `jakarta.*` and will not run this `javax.servlet` 3.1 / Spring 5 project),
   and **MySQL**. For MySQL 8.4, Connector/J 5.1.49 and
   `allowPublicKeyRetrieval=true` in the JDBC URL are required — see Tech
   above; as originally written (5.1.45, no such parameter) login to a
   fresh MySQL 8.4 server is expected to fail.
   > MySQL for this project lives on Ranae's Vegas laptop only; it is not
   > installed on the machine used to organize this repository.
2. Create the database user and schema:
   ```sql
   mysql -u root -p < sql-scripts/01-create-user.sql
   mysql -u root -p < sql-scripts/02-customer-tracker.sql
   ```
   Edit `01-create-user.sql` first and replace `<CHOOSE_A_STRONG_PASSWORD>`
   with a real password. Do **not** reuse the tutorial's default password.
3. Copy `src/main/resources/persistence-mysql.properties.example` to
   `persistence-mysql.properties` and fill in your own database password.
   The committed properties file ships with a placeholder password.
   (That copy step is redundant as committed: the real file already exists
   with the same placeholder password.)
4. Build the WAR and deploy it to Tomcat:
   ```bash
   mvn clean package
   # copy target/spring-crm-rest.war to Tomcat's webapps/ directory
   ```
5. Start Tomcat and MySQL, then visit
   `http://localhost:8080/spring-crm-rest/` (or your Tomcat port) and follow
   the link to `/api/customers` to see the JSON list.

## Working vs. planned

**Working (demonstrated):** `GET /api/customers` returning JSON from MySQL,
as shown in the capstone video (Slide 14).

**Not present / planned only:** there is no `POST`, `PUT`, or `DELETE`
endpoint in this project — the controller implements `GET` only. There is no
authentication or authorization, no input validation beyond the entity
mapping, no tests, and no pagination or filtering. Adding write endpoints,
auth, and tests would be new work, not a restore of something lost.

## Known limitations

- GET-only API (see above).
- No authentication — anyone who can reach the app can read all customers.
- No automated tests ship with this project.
- Built against Java 8 / Spring 5 / Hibernate 5; dependency versions are
  pinned to the tutorial's versions and are several years old.
- The seed data is tutorial sample data, not real customer data.

## Source

Organized from the backup archive
`solution-code-spring-crm-rest-demo-get-all-customers.zip`. See
`SOURCE-PATHS.md` for the file-by-file source mapping. The `__MACOSX` resource
forks and `.DS_Store` files from the original zip were dropped — they carry no
code. No original Git history survived in the archive, so this repository
starts fresh; see `SOURCE-PATHS.md`.
