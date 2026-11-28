# 7. UI Design

The interface is plain HTML and CSS with one shared stylesheet (`public/css/main.css`). Every page uses the same layout script (`public/js/layout.js`), which builds:

- the **top bar** with the building name, the notification bell (with unread count), the logged-in user's name and a **Log out** button (FR-01),
- the **navigation bar**, which shows only the pages for the current user's role (FR-02).

Every page needs a login: without one, the browser goes to the login page and comes back afterwards (NFR-03). Colours have at least 7:1 contrast on white, and the layout adapts to phone screens (NFR-06).

## 7.1 Login (FR-01)

![Login page](images/ui-00-login.png)

Everyone logs in with the email address or phone number the office has for them, and their password. A wrong email, phone or password gets the same message, so the page never reveals which accounts exist. After logging in, the person goes to the page they were trying to open.

## 7.2 Administrator screens

### Administrative dashboard (FR-27 to FR-30)
![Dashboard](images/ui-01-dashboard.png)
A quick picture of the building: total, occupied and vacant units and active residents (FR-27); money collected and outstanding, with overdue bills highlighted in red (FR-28); a count for every maintenance status, plus overdue requests (FR-29); and search across residents, units, bills and requests, the newest announcements, and recent activity (FR-30).

### Bills and payments (FR-09, FR-12)
![Bills, admin view](images/ui-02-bills-admin.png)
The admin generates a month's bills for every apartment in one step, or creates a single bill. The list shows each bill's total, balance, due date and a coloured status badge (Paid, Unpaid, Overdue), and can be filtered by status.

### Bill detail: charges and payments (FR-10, FR-11)
![Bill detail](images/ui-03-bill-detail.png)
Shows every charge on the bill, which the admin can add, edit or remove. The total updates straight away. The payment form records the date, amount and method (cash, bKash or bank). Partial payments are allowed, and overpaying is refused with a clear message.

### Billing report (FR-15)
![Billing report](images/ui-05-billing-report.png)
Total collected and outstanding for a chosen range of months, and the list of units with unpaid dues.

### Manage maintenance requests (FR-18, FR-19, FR-22)
![Manage requests](images/ui-09-manage-requests.png)
All requests with filters for status, category, priority, apartment, staff and dates. The admin opens a request to review it, set the priority and assign staff.

### Maintenance report (FR-22)
![Maintenance report](images/ui-10-maintenance-report.png)
Counts by status and category for a period, time to resolve, and the busiest units. It can be exported as CSV.

### Residents (FR-03)
![Residents](images/ui-13-residents.png)
The admin adds residents, edits their details, searches by name, phone or unit, and deactivates residents who move out without deleting their history.

### Apartments and occupancy (FR-04, FR-05)
![Apartments](images/ui-14-apartments.png)
Every apartment with its status (Occupied or Vacant) and current residents. The admin adds apartments, assigns residents as owner or tenant, records move-outs, and opens each apartment's history.

### Announcements (FR-23, FR-26)
![Announcements](images/ui-15-announcements.png)
The admin publishes an announcement with a title, category and message. Every resident is notified, and each announcement shows how many residents have read it. Announcements can be edited or deleted.

### Notifications (FR-25, FR-26)
![Notifications](images/ui-11-notifications.png)
Every notification for the user, with unread ones marked. Opening one marks it as read.

## 7.3 Resident screens

### My bills (FR-13)
![My bills, resident view](images/ui-06-my-bills-resident.png)
The resident sees only the bills for their own apartments, the total they owe, and their payment history.

### Receipt (FR-14)
![Receipt](images/ui-04-receipt.png)
Each payment has a receipt with the resident, apartment, amount, date and method. It can be printed or downloaded as a file.

### My requests (FR-16, FR-21)
![My requests](images/ui-07-my-requests-resident.png)
The resident's own requests with their current status. "Report a problem" opens the form to submit a new one with photos.

### Request detail and history (FR-20, FR-21)
![Request detail](images/ui-08-request-detail.png)
The request's details, priority and assigned staff, and a timeline of every change and note with who made it and when.

## 7.4 Phone layout (NFR-06)

![Dashboard on a phone](images/ui-12-phone-dashboard.png)

On a narrow screen the navigation folds into a menu button, the search box and button fit the width, and the cards rearrange into two per row.
