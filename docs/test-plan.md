# Test Plan: Restful-Booker API

**API under test:** https://restful-booker.herokuapp.com (public practice API)
**Tooling:** Postman collection, Newman CLI, htmlextra reports, GitHub Actions

## Scope
| Area | Endpoints |
|------|-----------|
| Health | `GET /ping` |
| Auth | `POST /auth` |
| Booking | `GET/POST /booking`, `GET/PUT/PATCH/DELETE /booking/:id` |

## Test coverage
| Folder | What is verified |
|--------|------------------|
| 01 Health & Auth | Service up, token issued, bad credentials rejected |
| 02 Booking CRUD | Create, read, list, filter, full update, partial update, delete, 404 after delete; JSON schema; data matches request |
| 03 Negative & Security | No token (403), bad token (403), unknown id (404), malformed body, missing fields |
| 04 E2E Flow | Independent create > verify > delete > verify-gone journey |

Every request also asserts response time under 3000 ms (collection-level test).

## Known API quirks (asserted on purpose)
| # | Behaviour | Expected by REST convention | Actual |
|---|-----------|----------------------------|--------|
| 1 | `GET /ping` | 200 | 201 |
| 2 | `POST /auth` with bad credentials | 401 | 200 with `{"reason":"Bad credentials"}` |
| 3 | `DELETE /booking/:id` | 204 or 200 | 201 |
| 4 | `POST /booking` with malformed JSON | 400 | 500 |

These are good talking points in interviews: they show you validate real behaviour and spot deviations from REST standards.

## Risks / limitations
- Public shared API: data is reset periodically and other users can create bookings concurrently.
- Cold start on the hosting platform can cause slow first responses.
