# 4. Architectural Pattern

We use **Model-View-Controller (MVC)**. The browser pages are the Views, the Express route files are the Controllers, and the repository and service files with the PostgreSQL tables are the Model.

## 4.1 How the code maps to MVC

| MVC part | What it does | Where it is in our code |
|---|---|---|
| **Model** | Holds the data and the business rules | `server/modules/*/*.repository.js` (SQL queries), `*.service.js` and `state-machine.js` (rules such as which status a request may move to), and the PostgreSQL tables created by `db/migrations/*.sql` |
| **View** | What the user sees | HTML pages and one shared stylesheet in `public/` (`dashboard.html`, `bills.html`, `request.html`, `css/main.css`), with small page scripts in `public/js/` that fill them with data from the API |
| **Controller** | Receives the user's action, checks the role, calls the Model, sends back the result | `server/modules/*/*.routes.js`, Express routers mounted under `/api/v1` in `server/app.js` |

Every module has its own folder with the same split:

```
server/modules/
  announcements/  announcements.routes.js (Controller)   announcements.service.js, announcements.repository.js (Model)
  auth/           auth.routes.js                         auth.repository.js
  billing/        billing.routes.js                      billing.repository.js
  dashboard/      dashboard.routes.js                    dashboard.repository.js
  maintenance/    maintenance.routes.js                  maintenance.service.js, maintenance.repository.js, state-machine.js
  notifications/  notifications.routes.js                notifications.service.js, notifications.repository.js
  residents/      residents.routes.js                    residents.service.js, residents.repository.js
  units/          units.routes.js                        units.service.js, units.repository.js
  users/          users.routes.js                        users.repository.js
public/           *.html, css/main.css, js/*.js (Views)
db/migrations/    001_... to 030_... .sql (the tables)
```

## 4.2 One request through the layers

Recording a payment shows how the three parts work together:

1. **View:** the admin fills in the payment form on `bill.html`. `public/js/bill.js` sends `POST /api/v1/bills/4/payment` with the amount and method.
2. **Controller:** `billing.routes.js` checks the user is the admin, then validates the amount, method and date.
3. **Model:** `billing.repository.js` locks the bill row, reads the balance and saves the payment inside one database transaction.
4. **View:** the route returns the updated bill as JSON, and the page redraws the balance and payment list.

```js
// server/modules/billing/billing.routes.js (Controller)
router.post('/bills/:id/payment', requireUser, requireAdmin, async (req, res) => {
  const id = readId(req.params.id);
  const { amount, method } = req.body;
  ...
  // The bill row is locked, so two payments at the same moment cannot add up to more than the balance.
  const paymentId = await db.withTransaction(async (client) => {
    if (!id || !(await bills.lockBill(client, id, req.user.buildingId))) throw notFound('We could not find that bill.');
    const { total, paid } = await bills.getTotals(client, id);   // Model
    ...
    return bills.createPayment(client, { billId: id, amount, method, paidOn, recordedBy: req.user.id });
  });
  res.status(201).json({ paymentId, bill: await bills.findById(id, req.user.buildingId, null) });
});
```

## 4.3 Why MVC

- **It matches our technology.** The Views are plain HTML and CSS pages, kept separate from the server logic.
- **It keeps modules apart (NFR-12).** Each module has its own folder, so team members built billing, maintenance and residents at the same time without editing the same files.
- **It puts security in one place (NFR-02, NFR-15, NFR-16).** Every Controller checks the role before it calls the Model, for example `requireAdmin` in `billing.routes.js`.
- **It is realistic for a student team.** It is simple, well known and easy to build with Express.

## 4.4 Why not the other patterns

- **Entity-Control-Boundary (ECB)** is mainly a way of analysing and modelling a system. It maps less directly to web pages and REST routes.
- **CQRS** splits reading and writing into separate models. That adds a lot of complexity, and our system is small with modest traffic, so it is not needed.
