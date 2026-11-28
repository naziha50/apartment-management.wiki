# 12. Individual Team Member Contributions

The work was divided by module, following the SRS. Each member owned the requirements for their modules from design through code, testing and documentation. The whole team wrote the SRS and SDS together.

## Summary

| Member | Modules owned | Requirements |
|---|---|---|
| Munaiya Islam Tammi (2211451) | User and Resident Management; Announcements and Notifications; Privacy | FR-03 to FR-08, FR-23 to FR-26, NFR-15, NFR-16 |
| Naziha Jahan (2111467) | Maintenance Management; project base; usability, maintainability, scalability | FR-16 to FR-22, NFR-04 to NFR-07, NFR-12 to NFR-14 |
| Sarwar Hossain (2131231) | Billing and Payment Management; Administrative Dashboard; login and security; reliability and performance; code quality tools | FR-01, FR-02, FR-09 to FR-15, FR-27 to FR-30, NFR-01 to NFR-03, NFR-08 to NFR-11 |

## Munaiya Islam Tammi

- **Requirements and design:** wrote the user and resident management and announcements parts of the SRS and the matching use cases, and wrote the first version of the Technology and Design Decisions report.
- **Coding:** built resident management (add, edit, deactivate residents, FR-03), apartment and occupancy management (units, assigning residents as owner or tenant, occupancy history, FR-04, FR-05), and announcements (publish, edit, delete, notify every resident, read tracking, FR-23, FR-25, FR-26).
- **Testing:** wrote the resident, apartment and announcement API tests (19 tests).
- **Documentation:** updated the project README.

## Naziha Jahan

- **Requirements and design:** wrote the maintenance management part of the SRS, the request status rules and the use cases for maintenance.
- **Project base:** set up the repository, the `.env` configuration and PostgreSQL connection, the database migrations and demo data, the shared page layout and stylesheet, and issue and pull request templates on GitHub.
- **Coding:** built the whole maintenance module: submitting requests with photos (FR-16, FR-17), review and priority (FR-18), assigning staff (FR-19), status changes and progress notes (FR-20), resident tracking (FR-21), history, reports and CSV export (FR-22), scheduled maintenance tasks, and in-app notifications for maintenance updates (part of FR-25, FR-26).
- **Testing:** wrote the API, state machine, date, CSV and photo upload tests.
- **Usability:** responsive layout for phones, clear error messages, consistent design (NFR-04 to NFR-07).

## Sarwar Hossain

- **Requirements:** wrote the billing and dashboard parts of the SRS.
- **Coding:**
  - Billing (FR-09 to FR-15): monthly bill generation for every apartment, bills with several charges (add, edit, remove), full and partial payments, paid/unpaid/overdue status and filter, resident bill view, printable and downloadable receipts, and the collection and dues report.
  - Administrative dashboard (FR-27 to FR-30): building, billing and maintenance figures, overdue highlighting, recent announcements and activity, and search across residents, units, bills and requests.
- **Login (FR-01, FR-02, NFR-01 to NFR-03), agreed with Tammi:** login page and Log out button, passwords stored as salted scrypt hashes, session cookies that end at logout or after 30 minutes idle, deactivated users locked out, and the `npm run user:password` command, with 12 tests.
- **Reliability and performance (NFR-08 to NFR-11):** all-or-nothing billing transactions with row locking, the backup command (`npm run db:backup`), the speed check (`npm run check:speed`) and the reliability tests.
- **Testing:** wrote the billing and dashboard API tests (28 tests), which cover 99% of the billing code and 98% of the dashboard code.
- **Code quality and documentation:** set up ESLint, Prettier, Stylelint and JSDoc (`npm run lint`, `npm run format`, `npm run docs`).
- **Integration:** merged the maintenance work into the billing branch, resolved the merge conflicts and connected billing and the dashboard to the shared layout.

## Shared work

- SRS and SDS: written together, each member covering their own modules.
- Technology and design decisions (languages, frameworks, coding standards, documentation tool, architectural pattern): decided together as a team.
- Final report and GitHub Wiki: prepared together.
- Communication and planning: Discord and Trello.
