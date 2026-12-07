# Lead Analytics Oracle API

A Spring Boot 3 / Java 17 REST service for sales-lead analytics, backed by **Oracle** with **Hibernate (Spring Data JPA)** for persistence and a hand-written **PL/SQL package** for the heavy analytics — built to demonstrate the exact stack used by enterprise Lead Analyst teams: **Oracle · PL/SQL · RESTful APIs · Spring Boot · Hibernate · TOAD**.

## What it does
- CRUD + pagination for sales leads (`/api/leads`)
- Conversion analytics computed **two ways** — JPA aggregate queries in Java, and an Oracle PL/SQL function (`FN_CONVERSION_RATE`) — so results can be cross-checked
- A PL/SQL package procedure (`SP_REFRESH_DAILY_SUMMARY`) that rebuilds a daily summary table, triggered from the REST API (`POST /api/analytics/refresh-summary`)
- A database trigger that keeps `UPDATED_AT` accurate on every update

## Stack mapping
| Requirement | Where it lives |
|---|---|
| Oracle | `docker-compose.yml` (Oracle XE 21c), `sql/01_schema.sql` |
| PL/SQL | `sql/02_plsql_package.sql` — package spec + body, stored procedure, function, trigger |
| RESTful APIs | `LeadController.java` — versioned `/api` endpoints, validation, proper status codes |
| Spring Boot | `pom.xml`, `LeadAnalyticsApplication.java`, layered controller → service → repository |
| Hibernate | `LeadRecord.java` JPA entity + `LeadRecordRepository.java` (Spring Data JPA / Hibernate dialect for Oracle) |
| TOAD | All SQL/PLSQL is TOAD-ready: run `sql/*.sql` as scripts (F5), compile the package, use the commented quick-check queries and Explain Plan (F10) to tune |

## Run it
```bash
docker compose up -d          # starts Oracle XE and loads sql/ as CLAIMSAPP-style init scripts
mvn spring-boot:run           # API on http://localhost:8080
```

```bash
curl -X POST localhost:8080/api/leads -H 'Content-Type: application/json' \
  -d '{"fullName":"Test User","email":"t@example.com","source":"WEB","status":"NEW","estimatedValue":5000}'
curl "localhost:8080/api/analytics/conversion-rate?source=WEB"
curl -X POST localhost:8080/api/analytics/refresh-summary
curl localhost:8080/api/analytics/daily-summary
```

## PL/SQL highlight
```sql
FUNCTION FN_CONVERSION_RATE (P_SOURCE IN VARCHAR2) RETURN NUMBER IS
    V_TOTAL NUMBER; V_CONVERTED NUMBER;
BEGIN
    SELECT COUNT(*), SUM(CASE WHEN STATUS = 'CONVERTED' THEN 1 ELSE 0 END)
      INTO V_TOTAL, V_CONVERTED FROM LEADS
     WHERE UPPER(SOURCE) = UPPER(P_SOURCE);
    IF V_TOTAL = 0 THEN RETURN 0; END IF;
    RETURN ROUND(V_CONVERTED / V_TOTAL, 4);
END;
```
Full source (package, procedure, trigger, schema, seed data) is in `sql/` and in `lead-analytics-oracle-api.zip` (complete Maven project).

## Design notes
- `ddl-auto: validate` — the schema is owned by the SQL scripts, not Hibernate, matching how enterprise Oracle shops work (DBA-reviewed DDL, app validates against it).
- Native PL/SQL call (`SELECT FN_CONVERSION_RATE(:source) FROM DUAL`) sits next to the JPA implementation on purpose: analysts can verify app numbers against database numbers.
- Actuator health/metrics endpoints are exposed for ops visibility.

*Portfolio project by Om Lakhia — built to demonstrate production-style patterns for the Oracle / Spring Boot / PL/SQL stack.*
