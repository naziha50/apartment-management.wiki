# 5. Coding Standards and Guidelines

The team follows published style guides, and tools check them automatically:

| Area | Standard we follow | Checked by |
|---|---|---|
| JavaScript | Airbnb JavaScript Style Guide | ESLint (`eslint.config.js`) |
| JavaScript layout | Prettier | Prettier (`.prettierrc.json`) |
| HTML and CSS | Google HTML/CSS Style Guide | Stylelint (`.stylelintrc.json`), W3C validator |
| CSS class names | BEM (Block__Element--Modifier) | Code review |
| Database | Numbered migrations, snake_case names | Code review |

Run every check with one command:

```
npm run lint      # ESLint for JavaScript, then Stylelint for CSS
npm run format    # Prettier rewrites the layout of the JavaScript files
```

Each rule is explained below with an example from our code.

## 5.1 JavaScript rules (Airbnb style, enforced by ESLint)

### Rule 1: Use `const`, or `let` when the value changes. Never `var`.
ESLint rules: `no-var`, `prefer-const`. `var` leaks out of blocks and can be redeclared by mistake; `const` shows the value never changes.

```js
// server/modules/billing/billing.routes.js
const PAYMENT_METHODS = ['cash', 'bkash', 'bank'];
const BILL_TYPES = ['service_charge', 'rent', 'utility', 'other'];
```

### Rule 2: Compare with `===` and `!==`
ESLint rule: `eqeqeq` (smart mode). `==` converts types (`'0' == 0` is true), which hides bugs. The only allowed exception is `== null`, which checks for both `null` and `undefined` at once.

```js
// server/modules/billing/billing.routes.js
return req.user.role === 'admin' ? next() : next(forbidden('Only the admin can do this.'));
```

### Rule 3: No unused variables
ESLint rule: `no-unused-vars`. Unused code confuses readers. Express's required `req`, `res`, `next` parameters and names starting with `_` are allowed.

### Rule 4: Two-space indentation, single quotes, semicolons, trailing commas, lines up to 120 characters
Enforced by Prettier (`.prettierrc.json`).

```js
// server/modules/billing/billing.repository.js
async function listAllUnits(client, buildingId) {
  const { rows } = await client.query(
    `SELECT u.id, u.unit_number FROM units u
      WHERE u.building_id = $1
      ORDER BY u.unit_number`,
    [buildingId],
  );
  return rows.map((r) => ({ id: Number(r.id), unitNumber: r.unit_number }));
}
```

### Rule 5: Clear camelCase names for variables and functions, UPPER_CASE for fixed lists
Names say what the thing is or does: `listAllUnits`, `requireAdmin`, `lockBill`, `PAYMENT_METHODS`.

### Rule 6: One module per file, one folder per feature
Each file does one job and exports it. Billing SQL lives only in `billing.repository.js`; billing routes live only in `billing.routes.js`.

```js
// server/modules/billing/billing.routes.js
const bills = require('./billing.repository');
const { requireUser } = require('../../middleware/current-user');
const { badRequest, forbidden, notFound, conflict } = require('../../lib/errors');
```

### Rule 7: Always use parameterised SQL
Values are passed as `$1, $2` and never pasted into the SQL text. This prevents SQL injection.

```js
await client.query('SELECT ... WHERE u.building_id = $1', [buildingId]);
```

### Rule 8: Validate input and send clear error messages (NFR-07)
Every field is checked on the server, and each error says what to fix.

```js
// server/modules/billing/billing.routes.js
const errors = {};
if (!Number.isInteger(amount) || amount <= 0) errors.amount = 'Enter the amount in whole taka, more than 0.';
if (!PAYMENT_METHODS.includes(method)) errors.method = 'Choose cash, bKash or bank.';
if (Object.keys(errors).length) throw badRequest('Please fix the highlighted fields.', errors);
```

### Rule 9: Changes that belong together run in one transaction (NFR-08)

```js
const paymentId = await db.withTransaction(async (client) => {
  ... // lock the bill, check the balance, save the payment: all or nothing
});
```

## 5.2 HTML rules (Google HTML/CSS Style Guide)

### Rule 10: Lowercase tags, two-space indentation, semantic elements
Use `header`, `main`, `section`, `nav` instead of plain `div`s, and always give `lang`, `charset` and `viewport`.

```html
<!-- public/bills.html -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Bills · Apartment Management</title>
</head>
<body class="billing-page">
  <header class="site-header" id="site-header"></header>
  <main class="page">
    <h1>Bills and payments</h1>
```

### Rule 11: Every form field has a label
Labels wrap their inputs, and messages are announced to screen readers with `aria-live`.

```html
<label>Month
  <input name="month" type="month">
  <span class="field-error" data-for="month"></span>
</label>
<p id="message" aria-live="polite"></p>
```

## 5.3 CSS rules

### Rule 12: BEM class names (Block__Element--Modifier)
Class names show which block they belong to, so styles do not clash between pages.

```css
/* public/css/main.css */
.topbar { background: var(--primary); color: var(--primary-ink); }
.topbar__inner { ... }
.brand__mark { ... }
.brand__name { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
```

### Rule 13: Colours and spacing come from shared variables
`var(--primary)`, `var(--ink-2)`, `var(--line)` are defined once at the top of `main.css`, so the look stays consistent (NFR-04).

### Rule 14: No duplicate selectors or invalid properties
Stylelint (`no-duplicate-selectors`, `property-no-deprecated`) reports these. See [Code Review Tools and Findings](Code-Review-Tools-and-Findings) for real cases.

## 5.4 Database rules

### Rule 15: Every schema change is a new numbered migration
Files run in order and are never edited once shared, so everyone's database matches: `db/migrations/021_bill_months_charges_and_partial_payments.sql`. Run them with `npm run db:migrate`.

### Rule 16: snake_case names and database constraints
Tables and columns are `snake_case` (`bill_month`, `bill_charges`). Rules that must always hold are constraints, for example one bill per unit, type and month:

```sql
ALTER TABLE bills ADD CONSTRAINT bills_one_per_type_and_month UNIQUE (unit_id, bill_type, bill_month);
```
