# Restful-Booker API Automation Suite

![API Tests](https://github.com/DipamSolGuruz/restful-booker-api-tests/actions/workflows/api-tests.yml/badge.svg)

Automated API test suite for the public [Restful-Booker](https://restful-booker.herokuapp.com/apidoc/index.html) service, built with **Postman** and **Newman**, with HTML reporting and **GitHub Actions** CI.

## What this demonstrates
- Postman collection design: folders, collection variables, chained requests (token and id passing)
- Assertions: status codes, headers, JSON schema, data integrity, response time
- Positive, negative, security (auth) and end-to-end scenarios
- Documented API defects found while testing (see [docs/test-plan.md](docs/test-plan.md))
- CI pipeline that runs on every push, PR and daily, publishing an HTML report

## Project structure
```
restful-booker-api-tests/
â”œâ”€â”€ .github/workflows/api-tests.yml     # CI pipeline
â”œâ”€â”€ docs/test-plan.md                   # scope, coverage, known defects
â”œâ”€â”€ postman/
â”‚   â”œâ”€â”€ collections/                    # Postman collection (v2.1)
â”‚   â””â”€â”€ environments/                   # environment variables
â”œâ”€â”€ reports/                            # generated HTML/JUnit (git-ignored)
â”œâ”€â”€ package.json                        # Newman scripts
â””â”€â”€ README.md
```

## Run locally
Prerequisite: [Node.js 18+](https://nodejs.org)

```bash
npm install
npm test               # console output
npm run test:report    # also writes reports/report.html
```

You can also import the collection and environment from `postman/` into the Postman app.

## Test coverage
| Folder | Scenarios |
|--------|-----------|
| 01 Health & Auth | ping, valid login, invalid login |
| 02 Booking CRUD | create, get, list, filter, PUT, PATCH, delete, get-after-delete |
| 03 Negative & Security | no token, bad token, unknown id, malformed body, missing fields |
| 04 E2E Flow | independent create > verify > delete > verify journey |

## Ideas to extend (for practice)
- [ ] Data-driven runs with a CSV/JSON file (`newman run ... -d data.csv`)
- [ ] Add a `staging` environment and run against both
- [ ] Contract testing from the OpenAPI spec
- [ ] Add a performance smoke test (response-time budgets per endpoint)
- [ ] Add a second API (e.g. Petstore or ReqRes) as another collection

## License
MIT
