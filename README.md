![Employee Records API architecture banner](docs/assets/banner.svg)

# Employee Records API

An Express and Sequelize prototype for multi-part employee onboarding records.

[Source](https://github.com/pratyushsetu28/Add-Edit-Employee) · [Portfolio](https://pratyushsetu28.github.io/pratyushsetu28/)

## Scope

This repository holds a backend prototype, requirements material and relational schemas for adding employee information. It models basic details, addresses, pay, education, prior employment, family members and pending records. It is a separate implementation from the `add_edit_emp` React/API repository; no front-end application is shipped here.

## Architecture and repository map

```mermaid
flowchart LR
  JSON["Nested employee JSON"] --> Routes["Express /api/add-edit-employee"]
  Routes --> Controller["add_employee.controller.js"]
  Controller --> Models["Sequelize employee / user / pending models"]
  Models --> MySQL["MySQL database"]
```

| Path | Purpose |
| --- | --- |
| `backend/server.js` | CORS, body parsers, Sequelize sync, route mounting and HTTP port |
| `backend/app/routes/add_edit_employee.routes.js` | Employee-ID check and section-specific POST routes |
| `backend/app/controllers/add_employee.controller.js` | Maps request fields to model operations |
| `backend/app/models/` | User, employee, faculty, pay, address and pending-record models |
| `backend/app/config/db.config.js` | Environment-configured database connection settings |
| `backend/app/test/test_add.json` | Existing payload example; inspect it locally and replace all personal data before use |
| `SRS.pdf`, `dfd.png` | Original requirements and data-flow design |
| `employeeand usertables.sql`, `pendingemployeetables.sql` | Schema/database material to review before import |

## Run locally

Install Node.js 22+ and a local MySQL instance. The dependency ranges come from a 2020-era Express/Sequelize application; current installation/build compatibility has not been established.

```sh
git clone https://github.com/pratyushsetu28/Add-Edit-Employee.git
cd Add-Edit-Employee/backend
npm install
cp .env.example .env
node --env-file=.env server.js
```

Before starting, set `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` and optionally `PORT` in `.env`, and create a dedicated empty database. Inspect the supplied SQL and model definitions together; do not import data dumps into an existing database. Startup calls `sequelize.sync()`; it is not a versioned migration system. The default HTTP port is 8080. CORS currently allows `http://localhost:8081`.

`package.json` has no start script, so use `node ... server.js`, as above. `npm test` is an unimplemented placeholder. The `GET /` handler does not send a response; use the documented API routes for testing after database setup.

## Request contract

The base URL is `http://localhost:8080/api/add-edit-employee`. Each route is a `POST`:

| Suffix | Input collection / responsibility |
| --- | --- |
| `/add-employee` | `employeeId` uniqueness check |
| `/add-employee-basic-details` | `employeeId` plus `personalDetails`, `employmentDetails`, `salaryDetails`, `addressDetails`, `bankDetails`, `otherDetails` |
| `/add-employee-previous-employment-details` | `previousEmploymentDetails` |
| `/add-employee-previous-stay-details` | `previousStayDetails` |
| `/add-employee-educational-qualifications` | `educationalQualifications` |
| `/add-employee-dependent-family-members-details` | `dependentFamilyMembers` |

The controller accesses nested fields directly; incomplete payloads can throw. Read `backend/app/test/test_add.json` for field spelling, using synthetic replacement values. Many model definitions do not imply that all CRUD operations are exposed: several generic routes in the router are commented out.

## Constraints, status and next work

The API writes multiple related records without a documented transaction/rollback policy. Validate payloads, verify authorization, use database migrations and transactions, and add integration checks before handling employee data. This is an onboarding prototype, not a complete HR product.

Source review covered the server, route mounts, controller and model registry. Environment configuration passed JavaScript syntax checks; no MySQL setup or request execution was performed. Hardcoded database credentials have been replaced with environment variables. **Rotate any previously committed values; changing the current file does not remove them from Git history.** The legacy schema/data files have not been certified as anonymized.

## References

- [Sequelize v6](https://sequelize.org/docs/v6/) — the ORM major version declared by this project.
- [Sequelize transactions](https://sequelize.org/docs/v6/other-topics/transactions/) — atomic multi-table operations.
- [Express routing](https://expressjs.com/en/guide/routing.html) — mounted router behavior.
- The repository's `SRS.pdf` and `dfd.png` are the project-specific design references.
