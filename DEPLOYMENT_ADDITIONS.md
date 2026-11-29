# CyberSec Summit Deployment Additions

## What this delivery adds

- `DEPLOYMENT_ADDITIONS.md` — deployment and integration summary.
- `END_TO_END_TEST_PLAN.md` — an Excel-ready test-plan outline with executed results.

The application integration was already present in the repository, so this delivery does not change application code or claim new endpoint behavior. The existing implementation was verified using an isolated local MongoDB database and browser tests.

## Application architecture

- **Frontend:** Static HTML/CSS and JavaScript served by Express. The project uses jQuery, React (proposal and registration flows), and AngularJS (billing and returns).
- **REST API:** Express routes in `server.js`, using same-origin `/api/...` requests.
- **Database:** MongoDB through Mongoose models in `models.js`.
- **Startup and seed data:** At startup the server connects to MongoDB, initializes model indexes, and seeds the products and sessions collections from `public/products.json` and `public/sessions.json` only when those collections are empty.
- **Configuration:** `PORT` and `MONGODB_URI` are read from the environment. `.env.example` contains local-development defaults. `.env` is ignored by Git; do not commit database credentials.

## Data collections and API coverage

| Collection | Main API operations | Frontend flow |
|---|---|---|
| `products` | List, read by ID, create, update, delete | Storefront, product manager, cart, returns |
| `attendees` | List, read by ID, create, update, delete | Attendee registration page |
| `sessions` | List, read by ID, create, update, delete | Session manager and registration finalizer |
| `registrations` | List, read by ID, create, update, delete | React-based conference registration finalizer |
| `proposals` | List/filter, read by ID, create, update, approve/reject, delete | React proposal submission and moderator review |
| `carts` | Read by cart ID, create/replace by ID, delete by ID | Storefront, cart, and checkout; local storage is a display/migration cache |
| `billings` | List and create through checkout | AngularJS billing flow; order snapshots are not edited through the API |
| `shippings` | List; created together with checkout | Shipping/pickup record associated with billing |
| `returns` | List, read by ID, create, update review status, delete | AngularJS returns page |

Billing and shipping are order-history records rather than general editable resources. Checkout derives prices from the current product records, stores only the payment method and last four digits, creates the associated shipping record, and empties the persisted cart. It does not charge a payment method.

## Deployment and local run

Prerequisites: Node.js 20+ and a reachable MongoDB instance.

```powershell
npm install
if (!(Test-Path .env)) { Copy-Item .env.example .env }
# Edit .env only if the local MongoDB URI or port differs.
npm start
```

Open `http://localhost:3000/`; do not open pages with a `file://` URL. For a hosted database, set `MONGODB_URI` through the deployment platform's secret/environment configuration rather than committing it.

## Verification performed

On **2026-11-29**, the existing app was run against a temporary local database named `cybersec_summit_lab_validation` on a separate port. Verification covered 32 API assertions and 3 browser UI CRUD checks, all passing. It included product and attendee CRUD, validation failures, session-backed registrations, proposal review, cart persistence, checkout totals and cart clearing, returns, and static page delivery. Test records were removed and the isolated validation database was dropped afterward.

These are verification results for the local development setup, not a claim that a production/hosted deployment was exercised. The checks were run as a one-off API/browser harness; the repository does not currently define an `npm test` script. Full case details and actual outcomes are in [END_TO_END_TEST_PLAN.md](./END_TO_END_TEST_PLAN.md).

## Known demo limitations

- The site is a course demo, not an authenticated or production checkout/moderation system.
- Do not submit real personal or payment information.
- Full card numbers, expiration dates, and security codes are validated in the browser and must not be sent to the server. The API rejects full card-number/security-code fields.
- The database must be available before startup; the server exits with an explicit startup error if it cannot connect or seed.
