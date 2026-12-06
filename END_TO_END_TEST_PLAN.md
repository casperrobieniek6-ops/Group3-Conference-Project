# CyberSec Summit End-to-End Test Plan

Use this outline as the worksheet for the Excel test-plan submission. Each row is a case, and the column names below match the required spreadsheet fields. The execution rows record tests run on **2026-11-29** against a temporary local MongoDB database and the local Express server; they do not represent a production deployment test.

## Spreadsheet columns

| Field | Description |
|---|---|
| Test ID | Unique ID for the case |
| Test Date | Date performed |
| Tester | Person or method executing the case |
| Area Tested | Functional area or data entity |
| Testing Actions Performed | Steps or behavior exercised |
| Expected Results | Required system response |
| Actual Results | Observed outcome |
| Pass/Fail | Recorded outcome |
| Comments | Findings, cleanup, or issue notes |
| Bug Fixed On Date | Resolution date where a defect was found; otherwise N/A |

## Executed test cases

All rows below passed. API checks used a separate local test database and temporary records; browser checks used the actual attendee registration UI. Test records were removed and the temporary database was dropped after execution. No defects were found, so no bug-fix dates apply. There are 34 worksheet cases for 35 API/browser assertions because `SESS-02` combines its create and update assertions in one row. `SYS-01` likewise groups the eight successful page requests as one route-availability case.

| Test ID | Test Date | Tester | Area Tested | Testing Actions Performed | Expected Results | Actual Results | Pass/Fail | Comments | Bug Fixed On Date |
|---|---|---|---|---|---|---|---|---|---|
| SYS-01 | 2026-11-29 | Copilot (automated) | Frontend/API | Request the home page and the signup, finalization, sessions, proposal, billing, returns, and cart pages from Express. | Each route serves successfully. | All eight page routes returned HTTP 200. | Pass | Local server, isolated test run. | N/A |
| PROD-01 | 2026-11-29 | Copilot (automated) | Products | List products after startup. | Seeded product records are returned from MongoDB. | Product list returned seeded data. | Pass | Verified against temporary MongoDB database. | N/A |
| PROD-02 | 2026-11-29 | Copilot (automated) | Products | POST a valid temporary product. | Product is created with HTTP 201 and its requested ID. | HTTP 201; returned product ID matched. | Pass | Temporary record removed. | N/A |
| PROD-03 | 2026-11-29 | Copilot (automated) | Products | GET the temporary product by ID. | The created product and fields are returned. | HTTP 200; product name matched. | Pass |  | N/A |
| PROD-04 | 2026-11-29 | Copilot (automated) | Products | PUT changed name and price to the temporary product. | Updated values are returned and persisted. | HTTP 200; updated name and price returned. | Pass |  | N/A |
| PROD-05 | 2026-11-29 | Copilot (automated) | Products / validation | POST a product with a negative price. | Invalid product is rejected with HTTP 400. | HTTP 400 returned. | Pass | Negative/invalid-input case. | N/A |
| PROD-06 | 2026-11-29 | Copilot (automated) | Products | DELETE the temporary product. | Product is deleted with HTTP 204. | HTTP 204 returned. | Pass |  | N/A |
| PROD-07 | 2026-11-29 | Copilot (automated) | Products | GET the deleted product by ID. | Missing product returns HTTP 404. | HTTP 404 returned. | Pass | Not-found edge case. | N/A |
| ATT-01 | 2026-11-29 | Copilot (automated) | Attendees | POST a valid temporary attendee. | Attendee is created with HTTP 201 and a database ID. | HTTP 201; attendee ID returned. | Pass | Temporary record removed. | N/A |
| ATT-02 | 2026-11-29 | Copilot (automated) | Attendees | GET the attendee by returned ID. | Saved attendee details are returned. | HTTP 200; name matched. | Pass |  | N/A |
| ATT-03 | 2026-11-29 | Copilot (automated) | Attendees | PUT changed attendee name, age, and address. | Updated values are returned and persisted. | HTTP 200; updated age returned. | Pass |  | N/A |
| ATT-04 | 2026-11-29 | Copilot (automated) | Attendees / validation | POST attendee with invalid age and email. | Invalid attendee is rejected with HTTP 400. | HTTP 400 returned. | Pass | Negative/input-validation case. | N/A |
| ATT-05 | 2026-11-29 | Copilot (browser) | Attendee UI → API → MongoDB | Submit a valid attendee through `signup.html`. | UI reports success and renders the saved attendee. | Success message displayed and attendee rendered. | Pass | Browser used the live same-origin API. | N/A |
| ATT-06 | 2026-11-29 | Copilot (browser) | Attendee UI → API → MongoDB | Edit the attendee in the UI and save the changed name. | API persists the update and the UI reflects it. | Update success displayed; changed name rendered. | Pass |  | N/A |
| ATT-07 | 2026-11-29 | Copilot (browser) | Attendee UI → API → MongoDB | Delete the edited attendee and verify it is absent from the attendee list/database. | UI removes the row after successful deletion; no matching DB record remains. | Success displayed; row and database record absent. | Pass | Confirms full frontend CRUD cycle. | N/A |
| SESS-01 | 2026-11-29 | Copilot (automated) | Sessions | List sessions after startup. | Seeded schedule is returned from MongoDB. | Session list returned seeded data. | Pass |  | N/A |
| SESS-02 | 2026-11-29 | Copilot (automated) | Sessions | POST a temporary session and PUT updated title/format. | Create and update return the saved session values. | HTTP 201 create and HTTP 200 update; values matched. | Pass | Temporary record removed. | N/A |
| REG-01 | 2026-11-29 | Copilot (automated) | Registrations | POST registration referencing an existing database session. | Registration is created using validated session data. | HTTP 201; registration created. | Pass |  | N/A |
| REG-02 | 2026-11-29 | Copilot (automated) | Registrations | GET registration and inspect selected-session snapshot. | Persisted registration contains session title/track/format from MongoDB. | HTTP 200; updated session title appeared in snapshot. | Pass | Confirms session-to-registration data integrity. | N/A |
| REG-03 | 2026-11-29 | Copilot (automated) | Registrations | PUT changed participation type and registration details. | Updated registration is returned and persisted. | HTTP 200; updated participation type returned. | Pass | Temporary record removed. | N/A |
| REG-04 | 2026-11-29 | Copilot (automated) | Registrations / validation | POST registration referencing a nonexistent session. | Request is rejected with HTTP 400. | HTTP 400 returned. | Pass | Negative/reference-integrity case. | N/A |
| PROP-01 | 2026-11-29 | Copilot (automated) | Proposals | POST a valid proposal. | Proposal is saved with pending review status. | HTTP 201; status was `pending`. | Pass | Temporary record removed. | N/A |
| PROP-02 | 2026-11-29 | Copilot (automated) | Proposals | PUT changes to proposal details. | Updated proposal is returned and persisted. | HTTP 200; updated title returned. | Pass |  | N/A |
| PROP-03 | 2026-11-29 | Copilot (automated) | Proposals | PATCH decision status to approved. | Approved status and decision timestamp are saved. | HTTP 200; status approved and timestamp present. | Pass |  | N/A |
| CART-01 | 2026-11-29 | Copilot (automated) | Cart | PUT a cart with a valid catalog product and quantity. | Cart is saved and product details are resolved from the catalog. | HTTP 200; item and quantity returned. | Pass |  | N/A |
| CART-02 | 2026-11-29 | Copilot (automated) | Cart | GET cart by ID after saving. | Persisted items are returned from MongoDB. | HTTP 200; saved product ID and quantity matched. | Pass |  | N/A |
| CART-03 | 2026-11-29 | Copilot (automated) | Cart / validation | PUT cart containing an unknown product ID. | Invalid cart is rejected with HTTP 400. | HTTP 400 returned. | Pass | Negative/catalog-integrity case. | N/A |
| BILL-01 | 2026-11-29 | Copilot (automated) | Checkout / database flow | Submit checkout for a populated database cart using valid address and masked payment data. | Server computes the total from current product prices and creates order/shipping records. | HTTP 201; order total matched database product price × quantity plus standard shipping. | Pass | Dummy masked last-four only; no charge or real payment data. | N/A |
| BILL-02 | 2026-11-29 | Copilot (automated) | Checkout / cart | GET cart after successful checkout. | Persisted cart is empty. | HTTP 200; no cart items remained. | Pass |  | N/A |
| BILL-03 | 2026-11-29 | Copilot (automated) | Checkout / payment safety | POST request containing full card-number and security-code fields. | API rejects prohibited payment details with HTTP 400. | HTTP 400 returned. | Pass | Negative safety/validation case. | N/A |
| RET-01 | 2026-11-29 | Copilot (automated) | Returns | POST valid return referencing an existing product. | Return is created with a product-name/price snapshot. | HTTP 201; product snapshot matched catalog. | Pass | Temporary record removed. | N/A |
| RET-02 | 2026-11-29 | Copilot (automated) | Returns | GET created return by ID. | Saved return and initial status are returned. | HTTP 200; status was `pending`. | Pass |  | N/A |
| RET-03 | 2026-11-29 | Copilot (automated) | Returns | PATCH return status to approved. | Updated status is returned and persisted. | HTTP 200; status was `approved`. | Pass |  | N/A |
| RET-04 | 2026-11-29 | Copilot (automated) | Returns / validation | POST return with malformed email, short reason, and invalid condition. | Request is rejected with HTTP 400. | HTTP 400 returned. | Pass | Negative/input-validation case. | N/A |

## Recommended additional execution before production

These are further regression cases, not represented as passed in the execution results above:

- Exercise session, registration, proposal, return, and cart deletion/listing paths through their respective UIs or API clients; explicitly verify authorization expectations before exposing moderator actions beyond a classroom demo.
- Exercise attendee duplicate-email conflict handling and proposal/return invalid status values.
- Exercise checkout with pickup, tampered totals, empty cart, deleted product, and failed shipping-record persistence.
- Verify database-unavailable startup behavior and deploy against the intended hosted database only after configuring secrets safely.
- Repeat the browser-driven flows in the target browsers and capture any screenshots/evidence required by the course submission.
