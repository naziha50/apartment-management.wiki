# 2. Software Design Specification

This page has the UML use case diagram, the narratives of all 30 use cases, the UML state diagrams and the DFD Level 0. The diagrams are written in Mermaid, which GitHub draws automatically.

## 2.1 UML Use Case Diagram

The system has three actors: **Resident**, **Administrator** and **Staff**. There is one use case for each functional requirement (UC-01 to UC-30). The diagram is drawn one module at a time so the links stay readable; an actor shown in several diagrams is the same actor. Residents and staff are on the left, the administrator on the right.

### (a) User and Resident Management

```mermaid
flowchart LR
  R(((Resident)))
  S(((Staff)))
  A(((Administrator)))
  subgraph M1[User and Resident Management]
    direction TB
    UC01([UC-01 Log in])
    UC02([UC-02 Enforce role-based access])
    UC03([UC-03 Manage residents])
    UC04([UC-04 Manage apartment units])
    UC05([UC-05 Assign resident to apartment])
    UC06([UC-06 Manage staff accounts])
    UC07([UC-07 View my profile])
    UC08([UC-08 Search resident directory])
  end
  R --- UC01 & UC07
  S --- UC01 & UC08
  UC01 & UC02 & UC03 & UC04 & UC05 & UC06 & UC08 --- A
```

### (b) Billing and Payment Management

```mermaid
flowchart LR
  R(((Resident)))
  A(((Administrator)))
  subgraph M2[Billing and Payment Management]
    direction TB
    UC09([UC-09 Generate monthly bills])
    UC10([UC-10 Add charges to a bill])
    UC11([UC-11 Record a payment])
    UC12([UC-12 Track bill status])
    UC13([UC-13 View my bills and payments])
    UC14([UC-14 Download a receipt])
    UC15([UC-15 Collection and dues report])
  end
  R --- UC13 & UC14
  UC09 & UC10 & UC11 & UC12 & UC15 --- A
```

### (c) Maintenance Management

```mermaid
flowchart LR
  R(((Resident)))
  S(((Staff)))
  A(((Administrator)))
  subgraph M3[Maintenance Management]
    direction TB
    UC16([UC-16 Submit a request])
    UC17([UC-17 Attach resident and apartment])
    UC18([UC-18 Review and prioritize])
    UC19([UC-19 Assign request to staff])
    UC20([UC-20 Update status and progress])
    UC21([UC-21 Track my requests])
    UC22([UC-22 History and reports])
  end
  R --- UC16 & UC21
  S --- UC18 & UC20
  UC18 & UC19 & UC20 & UC22 --- A
  UC16 -. "«include»" .-> UC17
```

### (d) Announcements and Notifications

```mermaid
flowchart LR
  R(((Resident)))
  S(((Staff)))
  A(((Administrator)))
  subgraph M4[Announcements and Notifications]
    direction TB
    UC23([UC-23 Publish an announcement])
    UC24([UC-24 Targeted announcement])
    UC25([UC-25 Receive notifications])
    UC26([UC-26 Notification history])
  end
  R --- UC25 & UC26
  S --- UC26
  UC23 & UC24 & UC26 --- A
  UC24 -. "«extend»" .-> UC23
```

### (e) Dashboard and Reporting

```mermaid
flowchart LR
  A(((Administrator)))
  subgraph M5[Dashboard and Reporting]
    direction TB
    UC27([UC-27 Building overview])
    UC28([UC-28 Billing summary])
    UC29([UC-29 Maintenance overview])
    UC30([UC-30 Recent activity and search])
  end
  UC27 & UC28 & UC29 & UC30 --- A
```

Submitting a request always includes attaching the resident and apartment (UC-17). A targeted announcement extends publishing an announcement (UC-24 extends UC-23).

## 2.2 Use Case Narratives

Each narrative gives the actor, what must be true first, the normal steps, what can go differently, and the result.

### User and Resident Management

#### UC-01 Log in
- **Actor:** Resident, Administrator, Staff
- **Precondition:** The user has an active account.
- **Main flow:**
  1. The user opens the login page and enters email or phone and password.
  2. The system checks the password against the stored hash.
  3. The system opens the home page for the user's role.
- **Alternative flows:** Wrong details: the system shows an error and the user stays logged out. Deactivated account: login is refused.
- **Postcondition:** The user is logged in and can log out at any time.

#### UC-02 Enforce role-based access
- **Actor:** Administrator (sets roles); all users (are checked)
- **Precondition:** The user is logged in.
- **Main flow:**
  1. The user opens a page or sends an action.
  2. The system checks the user's role and permissions.
  3. The system allows the action and shows only the data that role may see.
- **Alternative flows:** The role is not allowed: the system refuses (403). A resident asks for another resident's record: the system answers "not found".
- **Postcondition:** Private data stays with the people allowed to see it.

#### UC-03 Manage residents
- **Actor:** Administrator
- **Precondition:** The administrator is logged in.
- **Main flow:**
  1. The administrator opens the residents page and chooses Add or Edit.
  2. The administrator enters name, contact details and other required fields.
  3. The system validates and saves the resident.
- **Alternative flows:** A required field is missing: the system marks it and does not save. Resident moved out: the administrator deactivates the resident and history is kept.
- **Postcondition:** The resident record is created, updated or deactivated.

#### UC-04 Manage apartment units
- **Actor:** Administrator
- **Precondition:** The administrator is logged in.
- **Main flow:**
  1. The administrator adds a unit with unit number, floor and status, or edits one.
  2. The system checks the unit number is unique and saves it.
- **Alternative flows:** Duplicate unit number: the system rejects it with a message.
- **Postcondition:** The unit is stored in the building structure.

#### UC-05 Assign resident to apartment
- **Actor:** Administrator
- **Precondition:** The resident and the unit exist.
- **Main flow:**
  1. The administrator picks a resident and a unit and chooses owner or tenant.
  2. The system records the start date and shows the unit as occupied.
  3. When the resident moves out, the administrator records the end date and the unit shows as vacant.
- **Alternative flows:** The unit is already taken by that resident: the system refuses the duplicate.
- **Postcondition:** Current and past occupancy records are kept.

#### UC-06 Manage staff accounts
- **Actor:** Administrator
- **Precondition:** The administrator is logged in.
- **Main flow:**
  1. The administrator creates or edits a staff account.
  2. The administrator chooses the staff member's permissions.
  3. The system saves the account.
- **Alternative flows:** The administrator deactivates the account: the staff member can no longer log in.
- **Postcondition:** The staff account and permissions are stored.

#### UC-07 View my profile
- **Actor:** Resident
- **Precondition:** The resident is logged in.
- **Main flow:**
  1. The resident opens My profile.
  2. The system shows the resident's personal details and apartment information.
- **Alternative flows:** None. Other residents' profiles are never shown here.
- **Postcondition:** The resident has checked their information.

#### UC-08 Search resident directory
- **Actor:** Administrator, authorized Staff
- **Precondition:** The user has directory permission.
- **Main flow:**
  1. The user types a name or unit number.
  2. The system lists matching residents with the allowed fields only.
- **Alternative flows:** No match: the system says nothing was found. User without permission: access is refused.
- **Postcondition:** The user finds who lives in which unit.

### Billing and Payment Management

#### UC-09 Generate monthly bills
- **Actor:** Administrator
- **Precondition:** Apartment units exist.
- **Main flow:**
  1. The administrator chooses a month, bill type, amount and due date and clicks Generate.
  2. The system creates one bill for every apartment, in one transaction.
  3. The system reports how many bills were created.
- **Alternative flows:** A unit already has a bill of that type for that month: the system skips it and reports it as skipped, never creating a duplicate.
- **Postcondition:** Each apartment has a bill showing amount, month and due date.

#### UC-10 Add charges to a bill
- **Actor:** Administrator
- **Precondition:** The bill exists.
- **Main flow:**
  1. The administrator opens the bill and adds a charge with type (rent, utility, other), amount and description.
  2. The system saves the charge and updates the bill total.
- **Alternative flows:** Edit or remove a charge: the total updates. A change would make the total lower than what is already paid: the system refuses it.
- **Postcondition:** The bill shows the full amount owed.

#### UC-11 Record a payment
- **Actor:** Administrator
- **Precondition:** The bill has a balance to pay.
- **Main flow:**
  1. The administrator enters the payment date, amount and method (cash, bank or mobile banking).
  2. The system locks the bill, checks the amount and saves the payment.
  3. The system reduces the balance and creates a receipt.
- **Alternative flows:** Amount is zero, negative or more than the balance: the system shows an error and saves nothing. A partial payment is allowed and leaves the rest unpaid.
- **Postcondition:** The payment is in the history and the balance is lower.

#### UC-12 Track bill status
- **Actor:** Administrator
- **Precondition:** Bills exist.
- **Main flow:**
  1. The administrator opens the bills list.
  2. The system shows each bill as paid, unpaid or overdue, worked out from its charges, payments and due date.
  3. The administrator filters by status.
- **Alternative flows:** None. A bill becomes overdue automatically the day after its due date if it is not fully paid.
- **Postcondition:** The administrator knows which dues to follow up.

#### UC-13 View my bills and payments
- **Actor:** Resident
- **Precondition:** The resident is logged in and lives in a unit.
- **Main flow:**
  1. The resident opens My bills.
  2. The system shows the total owed, the resident's bills and each payment's date, amount and method.
- **Alternative flows:** The resident tries another resident's bill: the system answers "not found".
- **Postcondition:** The resident knows what they owe.

#### UC-14 Download a receipt
- **Actor:** Resident (also Administrator)
- **Precondition:** A payment has been recorded.
- **Main flow:**
  1. The user opens the payment and chooses Receipt.
  2. The system shows the resident, apartment, amount, date and method.
  3. The user prints it or downloads it as a file.
- **Alternative flows:** The receipt belongs to someone else: the system refuses it.
- **Postcondition:** The resident has proof of payment.

#### UC-15 View collection and dues report
- **Actor:** Administrator
- **Precondition:** Bills and payments exist.
- **Main flow:**
  1. The administrator chooses a from and to month.
  2. The system shows total collected, total outstanding and the units with unpaid dues.
- **Alternative flows:** The from month is after the to month: the system shows an error.
- **Postcondition:** The report numbers match the recorded bills and payments.

### Maintenance Management

#### UC-16 Submit a maintenance request
- **Actor:** Resident
- **Precondition:** The resident is logged in and lives in a unit.
- **Main flow:**
  1. The resident opens New request, chooses a category, writes a description and optionally attaches photos.
  2. The system validates and saves the request with a request number and status Submitted.
  3. The request appears in the resident's list.
- **Alternative flows:** Description or category missing: the system marks the field and does not submit.
- **Postcondition:** A new request with status Submitted exists.

#### UC-17 Attach resident and apartment automatically
- **Actor:** Resident (system behaviour inside UC-16)
- **Precondition:** The resident is submitting a request.
- **Main flow:**
  1. The system takes the resident from the logged-in account and the apartment from their occupancy.
  2. The system stores both on the request.
- **Alternative flows:** None. The resident cannot change these details after submission.
- **Postcondition:** Every request records who submitted it and for which apartment.

#### UC-18 Review and prioritize a request
- **Actor:** Administrator, Staff with review permission
- **Precondition:** The request is Submitted.
- **Main flow:**
  1. The reviewer opens the list of new requests and opens one.
  2. The reviewer sets priority (low, medium or high).
  3. The system moves the request to Under review.
- **Alternative flows:** The request is not valid: the reviewer rejects it with a reason, and the resident is notified.
- **Postcondition:** The request has a priority and is Under review.

#### UC-19 Assign a request to staff
- **Actor:** Administrator
- **Precondition:** The request is still open.
- **Main flow:**
  1. The administrator chooses a staff member from the list.
  2. The system saves the assignment and notifies the staff member.
  3. The request appears in that staff member's task list and shows who it is assigned to.
- **Alternative flows:** The administrator reassigns it to someone else: the history records the change.
- **Postcondition:** One staff member is responsible for the request.

#### UC-20 Update status and progress
- **Actor:** Staff (assigned), Administrator
- **Precondition:** The request is assigned to the staff member.
- **Main flow:**
  1. The staff member starts work, and the system moves the request to In progress.
  2. The staff member adds progress notes and photos.
  3. When finished, the staff member resolves it with a resolution note.
- **Alternative flows:** The move is not allowed from the current status: the button is not shown and the server refuses it.
- **Postcondition:** Each update is saved with the date and the person who made it.

#### UC-21 Track my requests
- **Actor:** Resident
- **Precondition:** The resident has submitted requests.
- **Main flow:**
  1. The resident opens My requests and selects one.
  2. The system shows the status, progress notes and timeline.
  3. When the status changes, the resident receives a notification.
- **Alternative flows:** After resolution the resident confirms it (Closed) or reopens it within the allowed days. The resident tries another resident's request: it is not shown.
- **Postcondition:** The resident knows the state of their requests without calling the office.

#### UC-22 View maintenance history and reports
- **Actor:** Administrator
- **Precondition:** Requests exist.
- **Main flow:**
  1. The administrator opens the maintenance report.
  2. The administrator filters by status, category, apartment or date.
  3. The system shows matching requests and counts of pending, in-progress and resolved requests.
- **Alternative flows:** The administrator exports the list as a CSV file.
- **Postcondition:** The administrator can spot repeated problems and response times.

### Announcements and Notifications

#### UC-23 Publish an announcement
- **Actor:** Administrator
- **Precondition:** The administrator is logged in.
- **Main flow:**
  1. The administrator writes a title and message and clicks Publish.
  2. The system saves it and shows it on residents' pages.
- **Alternative flows:** The administrator edits or removes an announcement they published. Title or message missing: the system does not publish.
- **Postcondition:** Residents can read the announcement.

#### UC-24 Send a targeted announcement
- **Actor:** Administrator
- **Precondition:** The administrator is writing an announcement.
- **Main flow:**
  1. The administrator chooses the audience: all residents, selected apartments or a resident group.
  2. The system publishes it to that audience only.
- **Alternative flows:** No audience chosen: the system asks for one.
- **Postcondition:** Only the chosen audience sees the announcement.

#### UC-25 Receive in-app notifications
- **Actor:** Resident (the system sends them)
- **Precondition:** The resident is logged in.
- **Main flow:**
  1. An event happens: a new announcement, a maintenance update, or a bill near its deadline.
  2. The system creates a notification for the affected users.
  3. The bell shows the unread count and the notification is marked unread.
- **Alternative flows:** None.
- **Postcondition:** The resident is told about the event inside the app.

#### UC-26 View notification history
- **Actor:** All users
- **Precondition:** The user is logged in.
- **Main flow:**
  1. The user opens Notifications.
  2. The system lists past notifications, with unread ones marked.
  3. The user opens one and the system marks it read.
- **Alternative flows:** The user marks all as read. The administrator checks whether a resident has read an announcement.
- **Postcondition:** Read status is stored for each notification.

### Administrative Dashboard and Reporting

#### UC-27 View building overview
- **Actor:** Administrator
- **Precondition:** The administrator is logged in.
- **Main flow:**
  1. The administrator opens the dashboard.
  2. The system shows total apartments, occupied units and registered residents.
- **Alternative flows:** None. The numbers are read live, so they update when records change.
- **Postcondition:** The administrator has a quick picture of the building.

#### UC-28 View billing summary
- **Actor:** Administrator
- **Precondition:** The administrator is on the dashboard.
- **Main flow:**
  1. The system shows total collected, total outstanding and the number of overdue bills.
- **Alternative flows:** None. The figures use the same calculation as the billing report, so they always match.
- **Postcondition:** The administrator sees the money side at a glance.

#### UC-29 View maintenance overview
- **Actor:** Administrator
- **Precondition:** The administrator is on the dashboard.
- **Main flow:**
  1. The system shows counts of pending, in-progress and overdue requests.
  2. Overdue requests are highlighted.
- **Alternative flows:** None.
- **Postcondition:** The administrator knows where the team should focus.

#### UC-30 View recent activity and search records
- **Actor:** Administrator
- **Precondition:** The administrator is on the dashboard.
- **Main flow:**
  1. The system lists recent announcements and activities.
  2. The administrator types at least two characters into search.
  3. The system returns matching residents, apartments, bills and requests, each linking to its page.
- **Alternative flows:** Fewer than two characters: the system asks for more. No match: the system says nothing was found.
- **Postcondition:** The administrator finds records quickly and can open basic reports.

## 2.3 UML State Diagrams

Two objects change state: a **bill** and a **maintenance request**. Both diagrams match the code: `billing.repository.js` works out the bill status, and `state-machine.js` lists every allowed request move.

### (a) Bill

```mermaid
stateDiagram-v2
  [*] --> Unpaid: bill created
  Unpaid --> Unpaid: partial payment
  Unpaid --> Paid: paid in full
  Unpaid --> Overdue: due date passes
  Overdue --> Overdue: partial payment
  Overdue --> Paid: paid in full
  Paid --> [*]
```

A bill's status is never typed in. It is worked out from its charges, payments and due date, so a partial payment keeps it Unpaid or Overdue until the total is covered.

### (b) Maintenance request

```mermaid
stateDiagram-v2
  [*] --> Submitted
  Submitted --> UnderReview: review, set priority
  Submitted --> Cancelled: resident cancels
  Submitted --> Rejected: reject with reason
  UnderReview --> Rejected: reject with reason
  UnderReview --> InProgress: start work (staff assigned)
  InProgress --> Resolved: resolve with note
  Resolved --> InProgress: resident reopens with note
  Resolved --> Closed: resident confirms, or auto-close after set days
  Closed --> [*]
  Cancelled --> [*]
  Rejected --> [*]
  UnderReview: Under review
  InProgress: In progress
```

A request can only move to In progress once a staff member is assigned. Only the resident who submitted it can cancel, confirm or reopen it.

## 2.4 DFD Level 0

At level 0 the whole system is one process. Residents, administrators and staff are the external entities, and every piece of data they send or receive passes through it.

```mermaid
flowchart LR
  R[Resident]
  A[Administrator]
  S[Staff]
  P((0<br/>Apartment<br/>Management<br/>System))

  R -- "login details, requests, photos, confirmations" --> P
  P -- "bills, payment history, receipts, request status, notifications" --> R
  A -- "residents, units, staff, bills, charges, payments, announcements, assignments" --> P
  P -- "dashboard figures, reports, search results, receipts" --> A
  S -- "status updates, progress notes" --> P
  P -- "assigned tasks, request details" --> S
```

Inside the process, the data is kept in one PostgreSQL database (users, units, occupancies, bills, charges, payments, maintenance requests, notifications).
