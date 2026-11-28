# 6. Source Code Documentation Tool

We use **JSDoc**. Developers write `/** ... */` comments above modules and functions, and JSDoc turns them into an HTML documentation website.

**Why JSDoc:** it is the standard documentation tool for JavaScript, which is the language of both our front end and back end. It is free, and the website is rebuilt with one command whenever the code changes, so it stays up to date (NFR-13).

## 6.1 Installation and setup

1. Install JSDoc as a development dependency (already done; it is listed in `package.json`):
   ```
   npm install --save-dev jsdoc
   ```
2. Add the settings file `jsdoc.json` in the project root:
   ```json
   {
     "source": {
       "include": ["server", "db", "scripts", "public/js", "README.md"],
       "includePattern": "\\.js$",
       "excludePattern": "(node_modules|vendor)"
     },
     "opts": {
       "destination": "docs",
       "recurse": true
     }
   }
   ```
3. Add the script to `package.json`:
   ```json
   "docs": "jsdoc -c jsdoc.json"
   ```
4. Generate the documentation:
   ```
   npm run docs
   ```
5. Open `docs/index.html` in a browser. The `docs/` folder is generated, so it is in `.gitignore`; anyone can rebuild it with step 4.

## 6.2 Documentation format and conventions

| Convention | Rule |
|---|---|
| File header | Every file starts with a `/** */` block saying what the file is for and which requirements it covers (for example FR-09). |
| Route files | The header lists every endpoint: method, path, who may call it, and the requirement it serves. |
| Functions | One-line summary of what the function does. Add `@param {type} name - meaning` and `@returns {type}` when the inputs or result are not obvious. |
| Requirement links | Mention the FR/NFR number in the comment, so code can be traced back to the SRS. |
| Language | Short, plain English sentences. Explain *why*, not just *what*. |

Common tags: `@param`, `@returns`, `@throws`, `@example`, `@module`.

## 6.3 Sample source code with documentation comments

File header of a route file (lists the API):

```js
/**
 * Billing and payment API. Staff have no access to billing.
 *
 * GET    /api/v1/bills                      admin: every bill · resident: bills of their own units (FR-12)
 * POST   /api/v1/bills                      admin: create one bill with its first charge (FR-09)
 * POST   /api/v1/bills/generate             admin: bills for every unit for a month (FR-09)
 * GET    /api/v1/bills/:id                  one bill with its charges and payments (FR-10)
 * POST   /api/v1/bills/:id/charges          admin: add a charge (FR-10)
 * POST   /api/v1/bills/:id/payment          admin: record a payment, full or partial (FR-11)
 * GET    /api/v1/payments/:id               one payment, for the receipt (FR-14)
 * GET    /api/v1/billing/report             admin: totals and unpaid dues (FR-15)
 */
```

Function comments:

```js
/** Stops the request unless the current user is the admin. */
function requireAdmin(req, res, next) {
  return req.user.role === 'admin' ? next() : next(forbidden('Only the admin can do this.'));
}

/** Every unit in the building (FR-09: monthly bills go to all apartments, occupied or not). */
async function listAllUnits(client, buildingId) { ... }
```

Shared definitions documented once, at the top of `billing.repository.js`:

```js
/**
 * Database access for bills, charges and payments. SQL only, no business rules here.
 *
 * Shared definitions (the dashboard uses the same ones):
 *   total   = sum of the bill's charges
 *   paid    = sum of the bill's payments (0 if none)
 *   balance = total - paid
 *   status  = 'paid' if total > 0 and paid >= total,
 *             'overdue' if not paid and due_date < today, else 'unpaid'
 */
```

## 6.4 Generated documentation output

The home page of the generated site, with every documented file listed in the menu:

![JSDoc home page](images/doc-01-jsdoc-home.png)

Documented constants and functions, each linked to its source file and line:

![JSDoc functions page](images/doc-02-jsdoc-functions.png)

A documented class (`HttpError`, used for every API error):

![JSDoc class page](images/doc-03-jsdoc-class.png)
