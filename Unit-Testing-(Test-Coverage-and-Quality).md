# 11. Unit Testing (Test Coverage and Quality)

## 11.1 Tools and how to run

- **Test runner:** Node.js's built-in test runner (`node:test`) with `node:assert`. No extra library is needed.
- **Database:** tests that touch data use a separate test database, never the real one.
- **Run all tests:** `npm test`
- **Run with coverage:** `node --test --experimental-test-coverage`

| Test file | What it tests | Tests |
|---|---|---|
| `tests/state-machine.test.js` | Every allowed and refused move of a maintenance request, and who may make it | 12 |
| `tests/api.test.mjs` | The real Express API over HTTP: submitting, viewing, filtering, reports, CSV export, photos, notifications | 22 |
| `tests/billing.test.mjs` | The billing and dashboard API: bills, charges, payments, receipts, report, dashboard figures, recent announcements and search, and who may see what | 28 |
| `tests/auth.test.mjs` | Login and logout: hashed passwords, right and wrong logins, safe session cookie, idle timeout, deactivated users, the set-password command | 12 |
| `tests/residents.test.mjs` | The resident API: add, edit, search, deactivate and reactivate, duplicate checks, admin only | 7 |
| `tests/units.test.mjs` | The apartment API: add units, assign residents, record move-outs, keep history | 6 |
| `tests/announcements.test.mjs` | The announcement API: publish, notify residents, read tracking, edit, delete | 6 |
| `tests/reliability.test.mjs` | Billing transactions: nothing half-saved (NFR-08) | 3 |
| `tests/dates.test.js` | Date and time-zone helpers | 4 |
| `tests/csv.test.js` | CSV export | 2 |
| `tests/uploads.test.js` | Saving photos | 2 |
| **Total** | | **104 passed, 0 failed** |

## 11.2 Results

![Test results](images/test-01-results.png)

## 11.3 Coverage

![Coverage report](images/test-02-coverage.png)

| | Lines | Branches | Functions |
|---|---|---|---|
| **All files** | **98.3%** | **90.7%** | **97.3%** |
| `auth.routes.js` | 100% | 91.3% | 100% |
| `lib/passwords.js` | 100% | 100% | 100% |
| `billing.repository.js` | 100% | 100% | 100% |
| `billing.routes.js` | 99.3% | 88.8% | 100% |
| `dashboard.repository.js` | 100% | 100% | 100% |
| `dashboard.routes.js` | 98.4% | 84.6% | 90.9% |
| `residents.service.js` | 100% | 88.5% | 100% |
| `units.service.js` | 100% | 86.1% | 87.5% |
| `announcements.service.js` | 100% | 100% | 100% |
| `state-machine.js` | 100% | 100% | 100% |
| `maintenance.service.js` | 96.9% | 90.2% | 98.2% |
| `lib/validate.js` | 100% | 91.8% | 100% |

Every module is above 96% line coverage. The billing and dashboard tests (`billing.test.mjs`) raised billing from 64% to 99% and the dashboard from 27% to 98%.

## 11.4 Representative test cases

### Normal case: the whole life of a request
`api.test.mjs`, "the whole life of a request: review, assign, work, notes, resolve, confirm". A resident submits a request, the admin reviews and assigns it, staff start work, add a note and resolve it, and the resident confirms it. The test checks the status after every step.

### Normal case: a resident submits a request
`api.test.mjs`, "a resident submits a request; resident and unit are filled in by the server (FR-16, FR-17)". The request is saved with status Submitted, and the resident and apartment come from the server, not the form.

### Boundary conditions: dates at the edges of months and years
```js
// tests/dates.test.js
test('days add across months and years; impossible days are refused', () => {
  assert.equal(addDays('2026-12-30', 3), '2027-01-02');   // across a year
  assert.equal(addDays('2027-03-01', -1), '2027-02-28');  // back into a short month
  assert.equal(isDay('2028-02-29'), true);                // leap day
  for (const bad of ['2027-02-29', '2026-13-01', '2026-1-5', 'today', '', undefined]) {
    assert.equal(isDay(bad), false, String(bad));         // impossible or badly written days
  }
});
```
Other boundary tests: at most 3 photos per request; request numbers keep working after 99,999; a resolved request closes by itself after exactly 7 days, and a rating is allowed only within 7 days.

### Invalid input: a payment larger than the balance
```js
// tests/reliability.test.mjs
test('a refused payment saves nothing and leaves the balance unchanged', async () => {
  const bill = items.find((b) => b.status !== 'paid');
  const paymentsBefore = await count('payments');

  const res = await fetch(`${base}/api/v1/bills/${bill.id}/payment`, {
    method: 'POST', headers,
    body: JSON.stringify({ amount: bill.balance + 1, method: 'cash' }),   // 1 taka too much
  });
  assert.equal(res.status, 400);                                          // refused

  assert.equal(await count('payments'), paymentsBefore);                  // nothing saved
  const after = await (await fetch(`${base}/api/v1/bills/${bill.id}`, { headers })).json();
  assert.equal(after.bill.balance, bill.balance);                         // balance unchanged
});
```

### Invalid input: dangerous spreadsheet text
```js
// tests/csv.test.js
test('CSV: text that a spreadsheet would run as a formula stays text', () => {
  for (const evil of ['=HYPERLINK("http://x")', '+1+1', '-2', '@SUM(A1)', '\tx']) {
    const line = toCsv(['t'], [[evil]]).split('\r\n')[1];
    assert.ok(line.startsWith(`"'`), evil);   // made safe, opens as plain text
  }
  assert.equal(toCsv(['t'], [['Tap leaking']]).split('\r\n')[1], '"Tap leaking"');  // normal text untouched
});
```

### Invalid input: every wrong payment is refused and nothing is saved
```js
// tests/billing.test.mjs
test('payments: zero, too much, a future date or an unknown method are refused and nothing is saved (FR-11)', async () => {
  const tries = [
    { amount: 0, method: 'cash' },
    { amount: 401, method: 'cash' },                        // 1 taka more than the balance
    { amount: 100, method: 'cash', paidOn: '2999-01-01' },  // in the future
    { amount: 100, method: 'cheque' },                      // not a payment method we accept
    { amount: 10.5, method: 'cash' },                       // not whole taka
  ];
  for (const body of tries) {
    const res = await call('POST', `/bills/${billId}/payment`, admin, body);
    assert.equal(res.status, 400, JSON.stringify(body));
  }
  const { body } = await call('GET', `/bills/${billId}`, admin);
  assert.equal(body.payments.length, 1);   // still only the one earlier payment
  assert.equal(body.bill.balance, 400);    // balance unchanged
});
```

### Normal and boundary case: a partial payment, then the rest
`billing.test.mjs`: paying 600 of a 1,000 bill leaves 400 and the bill stays Unpaid. Paying exactly the remaining 400 makes it Paid, and after that even 1 taka more is refused.

### Normal case: the dashboard matches the billing report (FR-28)
```js
// tests/billing.test.mjs
test('dashboard: the billing summary matches the billing report (FR-28)', async () => {
  const dash = (await call('GET', '/dashboard', admin)).body;
  const report = (await call('GET', '/billing/report', admin)).body;
  assert.equal(dash.billing.collected, report.collected);
  assert.equal(dash.billing.outstanding, report.outstanding);
});
```

### Rules and permissions: work cannot start until someone is assigned
```js
// tests/state-machine.test.js
test('work cannot start until someone is assigned', () => {
  assert.deepEqual(moves(req({ status: 'under_review' }), admin), ['rejected']);
  const assigned = req({ status: 'under_review', assigned_to: 3 });
  assert.deepEqual(moves(assigned, admin), ['in_progress', 'rejected']);
  assert.deepEqual(moves(assigned, caretaker), ['in_progress']);
  assert.deepEqual(moves(assigned, { ...caretaker, id: 9 }), []); // other staff: no moves
});
```
Also tested: only the people involved can see a request, and everyone else gets 404 (FR-21, NFR-16). A resident gets 404 for another resident's bill or receipt, staff get 403 for billing, and only the admin can open the dashboard (FR-02, NFR-16).

### Invalid input: search text is matched literally
`billing.test.mjs`: dashboard search refuses fewer than 2 characters, and searching for `%%` finds nothing, which proves the `%` wildcard is escaped and cannot match every record.

### Security: wrong logins, idle sessions and stored passwords
```js
// tests/auth.test.mjs
test('a wrong password and an unknown email get the same message and no cookie (FR-01)', async () => {
  const wrongPassword = await login('admin@example.com', 'wrong-password');
  const unknownEmail = await login('nobody@example.com', DEMO_PASSWORD);
  for (const res of [wrongPassword, unknownEmail]) {
    assert.equal(res.status, 401);
    assert.equal(res.setCookie, '');          // not logged in
  }
  assert.equal(wrongPassword.body.error.message, unknownEmail.body.error.message);  // reveals nothing
});
```
Other login tests: a session unused for 31 minutes has ended (boundary, the limit is 30); after logout the old cookie no longer works; a deactivated user cannot log in and their open session stops; the database holds only a salted hash of each password and a hash of each session token (NFR-01, NFR-03).

### Exceptional situations: failures leave nothing half-saved
- "a bill and its charge are saved together or not at all": the test saves a bill and its charge inside a transaction, then fails before it finishes, and checks that neither the bill nor its charge was saved (NFR-08).
- "when one photo cannot be written, the ones already written are removed": no stray files are left on disk.
- "generating bills twice for the same month adds no duplicates": a repeated action is safe.

```js
// tests/state-machine.test.js
test('final statuses allow no moves', () => {
  for (const status of ['closed', 'rejected', 'cancelled']) {
    for (const u of [admin, reviewer, caretaker, resident]) {
      assert.deepEqual(moves(req({ status, assigned_to: 3 }), u), [], `${status} / ${u.role}`);
    }
  }
});
```

## 11.5 Why these tests are good quality

- **Each test checks one behaviour** and its name says what that is, often with the requirement number.
- **They cover all four kinds of case:** normal flows, boundaries (month ends, leap days, limits of 3 photos and 7 days), invalid input (overpayment, bad dates, formula text) and failures (a broken transaction, a failed file write).
- **They check side effects, not only the response.** After a refused payment, the test counts the rows in the database to prove nothing was saved.
- **They are independent and repeatable.** They use their own test database and clean up after themselves.
