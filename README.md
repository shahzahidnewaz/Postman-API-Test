[![DummyJSON API Tests](https://github.com/shahzahidnewaz/Postman-API-Test/actions/workflows/api-tests.yml/badge.svg)](https://github.com/shahzahidnewaz/Postman-API-Test/actions/workflows/api-tests.yml)

# DummyJSON API Testing Project (Postman & Newman)

An end-to-end REST API automated test suite for [DummyJSON](https://dummyjson.com) built as a Postman v2.1 collection (`collection.json`) and executed via Newman CLI, HTML Extra reporting, CSV data-driven iteration, and GitHub Actions CI.

## Purpose

Validate authentication, CRUD operations, query filtering/pagination/sorting, JSON schemas, negative/boundary cases, and security inputs against the live DummyJSON REST API while documenting real API behaviors and validation gaps.

> **Note:** DummyJSON simulates write operations (`POST`, `PUT`, `PATCH`, `DELETE`) and does not persist changes across requests. Tests validate response payloads, status codes, headers, and documented simulation behavior.

## Test Coverage

- **`00 Health`**: API health check (`GET /test`) and global `< 5000ms` response-time SLA.
- **`01 Auth`**: Valid login with token chaining (`accessToken`, `refreshToken`), current user lookup (`GET /auth/me`), token refresh (`POST /auth/refresh`), and collection-level auto-login pre-request script.
- **`02 Products Read`**: Full list with paging metadata & `Content-Type` header check, single product lookup with JSON schema & rating bounds (`0–5`), pagination (`limit`, `skip`), field selection (`select`), ascending sort (`sortBy`, `order`), keyword search (matching & empty), category listing & chained category filtering, and `limit=0`.
- **`03 Products Write`**: Product creation with dynamic pre-request `title` & Postman dynamic variables (`$randomProductName`, `$randomInt`, `$isoTimestamp`), simulated persistence check (`404` on `GET /products/{{newProductId}}`), full update (`PUT`), partial update (`PATCH`), `PUT` idempotency check, `DELETE` verification (`isDeleted`, `deletedOn`), post-delete `GET` limitation check, and `DELETE` idempotency check.
- **`04 Other Resources`**: User lookup with JSON schema validation (`GET /users/1`), user search (`GET /users/search`), cart discount validation (`discountedTotal <= total`), cart creation (`POST /carts/add`), and user carts lookup (`GET /carts/user/5`).
- **`05 Negative & Security`**: Invalid credentials, empty/incomplete login payloads, missing/invalid/expired JWT tokens (`401`), non-existent and non-numeric IDs (`404`), unvalidated writes, `PUT` body `id` override, SQL-injection style search input, XSS payload echo check, 550-character title boundary, negative price, wrong HTTP method (`DELETE /auth/login`), wrong `Content-Type` (`text/plain`), malformed JSON, UTF-8 Unicode preservation (`জাহিদ`), and huge `limit` boundary.
- **`06 Data Driven`**: Parameterized login test (`POST /auth/login`) driven by [`logins.csv`](logins.csv) across valid, wrong-password, and missing-username cases.

## How to Run

### Prerequisites

- [Node.js](https://nodejs.org/) (v20+)
- Newman & HTML Extra reporter:

```bash
npm install -g newman newman-reporter-htmlextra
```

### Run Full Collection (CLI + HTML Report)

```bash
newman run collection.json -r cli,htmlextra
```

*(In PowerShell, quote the comma-separated reporter list: `newman run collection.json -r "cli,htmlextra"`.)*

### Run Data-Driven Tests (`logins.csv`)

```bash
newman run collection.json --folder "06 Data Driven" -d logins.csv
```

### Verified Run Summary

- **Full collection run**: `58` requests, `167` assertions, `0` failed (`18.6s`, avg `231ms`)
- **CSV data-driven run**: `3` iterations, `4` requests, `6` assertions, `0` failed

## Findings Table

Confirmed validation gaps observed directly against live DummyJSON endpoints:

| # | Endpoint | Expected | Actual | Severity |
| --- | --- | --- | --- | --- |
| 1 | `POST /products/add` (title only) | `400 Bad Request` rejecting missing required fields | `201 Created` (`{"id":195,"title":"Only title"}`) | Medium |
| 2 | `POST /products/add` (`{}`) | `400 Bad Request` rejecting empty request body | `201 Created` (`{"id":195}`) | High |
| 3 | `POST /products/add` (`"price": "abc"`) | `400 Bad Request` rejecting non-numeric `price` | `201 Created` (`"price": "abc"` echoed) | High |
| 4 | `PUT /products/1` (`{}`) | `400 Bad Request` rejecting empty update body | `200 OK` returning unmodified product | Low |
| 5 | `POST /products/add` (`"price": -1`) | `400 Bad Request` rejecting negative `price` | `201 Created` (`"price": -1` echoed) | High |

## Tech Stack

- **API Client & Spec**: Postman Collection v2.1 (`collection.json`)
- **CLI Runner**: Newman (`6.2.2`)
- **Reporting**: `newman-reporter-htmlextra`
- **Data-Driven Testing**: CSV (`logins.csv`)
- **CI/CD**: GitHub Actions ([`.github/workflows/api-tests.yml`](.github/workflows/api-tests.yml))

## Report Screenshot
![Newman Report](<HTML Report.png>)
