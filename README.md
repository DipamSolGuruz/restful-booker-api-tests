# Restful-Booker API Automation Suite

[![API Tests](https://github.com/DipamSolGuruz/restful-booker-api-tests/actions/workflows/api-tests.yml/badge.svg)](https://github.com/DipamSolGuruz/restful-booker-api-tests/actions/workflows/api-tests.yml)
![Postman](https://img.shields.io/badge/Postman-collection%20v2.1-FF6C37?logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman-6.x-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

Automated API test suite for the public [Restful-Booker](https://restful-booker.herokuapp.com/apidoc/index.html) service, built with **Postman** and **Newman**, with HTML reporting and a **GitHub Actions** CI pipeline.

**At a glance:** 21 requests | 56 assertions | 4 test folders | runs on every push, pull request and daily

## What this demonstrates
- **Collection design:** folders, environment and collection variables, requests chained together (token and booking id passed between them)
- **Assertions:** status codes, headers, JSON schema, data integrity, response time
- **Scenario coverage:** positive, negative, security (auth) and end-to-end flows
- **Defect spotting:** four API behaviours that deviate from REST conventions, documented in the [test plan](docs/test-plan.md)
- **CI/CD:** GitHub Actions pipeline that runs the suite and publishes an HTML report

## Tech stack
| Tool | Purpose |
|------|---------|
| Postman | Writing requests and test scripts |
| Newman | Running the collection from the command line |
| newman-reporter-htmlextra | HTML test report |
| GitHub Actions | Automated runs and report artifact |

## Project structure
```text
restful-booker-api-tests/
|-- .github/workflows/api-tests.yml   CI pipeline
|-- docs/test-plan.md                 scope, coverage, known defects
|-- postman/
|   |-- collections/                  Postman collection (the tests)
|   `-- environments/                 environment variables (URL, login)
|-- reports/                          generated reports (git-ignored)
|-- package.json                      Newman scripts and dependencies
|-- LICENSE
`-- README.md
```

## Getting started
**Prerequisite:** [Node.js 18+](https://nodejs.org)

```bash
git clone https://github.com/DipamSolGuruz/restful-booker-api-tests.git
cd restful-booker-api-tests
npm install
```

### Run the tests
| Command | What it does |
|---------|--------------|
| `npm test` | Runs the suite, prints results in the terminal |
| `npm run test:report` | Same, plus an HTML report at `reports/report.html` |
| `npm run test:ci` | Same, plus JUnit XML (used by the CI pipeline) |

Run a single folder:
```bash
npx newman run postman/collections/restful-booker.postman_collection.json \
  -e postman/environments/prod.postman_environment.json \
  --folder "03 - Negative & Security"
```

> **Windows PowerShell:** if `npm` is blocked by an execution policy error, run
> `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` once.

### Use it in the Postman app
1. Click **Import** and select both files from `postman/collections/` and `postman/environments/`.
2. Choose the **Restful-Booker (public)** environment in the top-right dropdown.
3. Right-click the collection, choose **Run collection**, then **Run**.

## Test coverage
| Folder | Requests | Scenarios |
|--------|----------|-----------|
| 01 Health & Auth | 3 | ping, valid login, invalid login |
| 02 Booking CRUD | 8 | create, get, list, filter, PUT, PATCH, delete, get-after-delete |
| 03 Negative & Security | 5 | no token, bad token, unknown id, malformed body, missing fields |
| 04 E2E Flow | 5 | independent create, verify, delete, verify-gone journey |

Every request also asserts a response time under 3000 ms.

## Findings: API behaviour vs. REST conventions
The suite asserts what the API *actually* does, and flags where that differs from convention:

| Endpoint | Convention | Actual |
|----------|-----------|--------|
| `GET /ping` | 200 OK | 201 Created |
| `POST /auth` with bad credentials | 401 Unauthorized | 200 with `{"reason":"Bad credentials"}` |
| `DELETE /booking/:id` | 204 or 200 | 201 Created |
| `POST /booking` with malformed JSON | 400 Bad Request | 500 Internal Server Error |

## How the CI pipeline works
`.github/workflows/api-tests.yml` runs on every push to `main`, every pull request, daily at 06:00 UTC, and on demand. It installs dependencies, runs `npm run test:ci`, and uploads the HTML report as a downloadable `newman-report` artifact (Actions tab, open a run, Artifacts section).

## Ideas to extend
- [ ] Data-driven runs with a CSV/JSON file (`newman run ... -d data.csv`)
- [ ] A `staging` environment file and runs against both
- [ ] Contract testing from the OpenAPI spec
- [ ] Per-endpoint response-time budgets
- [ ] A second API (for example Petstore or ReqRes) as another collection

## License
[MIT](LICENSE)
