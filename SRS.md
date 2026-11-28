# 1. Software Requirements Specification

**Apartment Management: A Complete Apartment Operations Platform**
Prepared by Munaiya Islam Tammi (2211451), Naziha Jahan (2111467) and Sarwar Hossain (2131231) · Independent University, Bangladesh · Software Engineering

## 1. Introduction

### 1.1 Purpose

This document describes what the Apartment Management system will do and how well it is expected to do it. The system is a web application that brings the daily work of an apartment building into one place: resident records, bills and payments, maintenance requests, and announcements.

In many apartment buildings today, these tasks are handled with paper records, phone calls, chat apps, and separate payment channels. This leads to late replies, billing mistakes, and requests that get forgotten. This SRS explains the requirements for a simple, central system that fixes these problems. It is written with apartment communities in Bangladesh in mind, but it can fit other residential buildings as well.

### 1.2 Intended Audience

- **Developers**, who will use it to build the system.
- **Testers**, who will use it to write test cases and check that everything works.
- **Project team members and the course instructor**, who will use it to review the scope and progress of the project.
- **Future maintainers**, who will use it to understand why the system works the way it does.

### 1.3 Intended Use

The team will use this SRS as the main reference throughout the project. It guides the system design (UML diagrams, ERD, and architecture), the implementation, and the testing. If a new feature idea comes up, it is checked against this document first. If the idea is accepted, the document is updated so that everyone stays on the same page.

### 1.4 Product Scope

The Apartment Management system is a browser-based platform with three types of users: residents, building administrators, and authorized building staff. Each user sees only the screens and data that match their role.

Goals and benefits:

- Keep all apartment, resident, and staff records in one central database.
- Make billing clear: generate bills, record payments, and track dues.
- Let residents report maintenance problems and follow their progress.
- Give management a single place to send announcements and notifications.
- Give administrators dashboards and reports to make better decisions.

**Included in the scope:** user and resident management, billing and payment records, maintenance management, announcements and notifications, and the administrative dashboard with reports.

**Not included in the first version:** visitor management, facility and amenity management, smart-home or IoT features, hardware-based device control, and live online payment processing. In this version, payments are recorded inside the application only.

### 1.5 Risk Definition

Table 1.1: Risk assessment of the apartment management system

| ID | Risk | What could go wrong |
|---|---|---|
| R1 | Unauthorized access to data | A resident could see another resident's bills or personal details. This is reduced by role-based access and hashed passwords. |
| R2 | Wrong billing records | A bill or payment may be recorded wrongly, or lost if an operation fails halfway. This is reduced by consistent, all-or-nothing updates. |
| R3 | Lost maintenance requests | A request may be forgotten or never reach the right person. This is reduced by clear statuses, assignment, and history. |
| R4 | Missed announcements | Residents may not see an important notice. This is reduced by in-app notifications and read-status tracking. |
| R5 | Data loss | Records may be lost because of a system failure. This is reduced by regular backups and reliable storage. |

## 2. Overall Description

### 2.1 User Classes and Characteristics

Table 2.1: User classes and their roles in the system

| User Class | Who they are | What they can do |
|---|---|---|
| Resident | Owners or tenants living in the building. Technical skill may be low to medium. | View their profile, apartment information, bills, and payment history. Download receipts. Submit and track maintenance requests. Receive announcements and notifications. |
| Building Administrator | The building manager or committee member in charge. Uses the system regularly. | Manage residents, apartments, staff, bills, payments, maintenance requests, announcements, and reports. Configure and oversee the whole system. |
| Authorized Building Staff | Caretakers or office staff who help the administrator. | Depending on permissions: review and update maintenance requests, record progress, and help maintain apartment-related records. |

Residents are the largest group and use the system occasionally. Administrators and staff are fewer but use it more often and need more powerful tools. The system does not need a separate external maintenance person role. Administrators and staff coordinate all maintenance work.

### 2.2 User Needs

- Residents need a simple way to see what they owe, report problems, and stay informed without calling anyone.
- Administrators need accurate records, a quick view of dues and pending work, and one channel to talk to all residents.
- Staff need a clear list of the tasks assigned to them and an easy way to update progress.

### 2.3 Operating Environment

- The system runs as a web application, used through a modern web browser (such as Chrome, Firefox, Edge, or Safari) on a computer, tablet, or phone.
- It needs an internet connection (or a local network for a demonstration setup).
- The server side consists of a web server, a backend application with APIs, and a database.
- No special hardware is required.

### 2.4 Constraints

- The project must be finished within the course timeline by a small student team.
- The system is web-based only. A mobile app is not part of this version.
- Payments are only recorded. There is no live payment gateway connection.
- Visitor management, facility and amenity management, and IoT or smart-device control are out of scope.
- Only established, freely available web technologies will be used because of the limited budget.
- Passwords must be stored in hashed form, and access to personal and financial data must follow role-based rules.

### 2.5 Assumptions

- Every user has a device with a web browser and some internet access.
- The administrator enters correct apartment, resident, and billing information when setting things up.
- Each resident has a valid email address or phone number to create or receive an account.
- Payments happen outside the system (cash, bank, or mobile banking), and the administrator or staff record them afterwards.
- Staff members will update maintenance statuses honestly and on time.
- The system will be demonstrated in a test environment with a small amount of data.

If any of these turn out to be false, some requirements, especially around payment recording and notifications, may need to change.

## 3. Requirements

### 3.1 Functional Requirements

The functional requirements are written as user stories. Each story has a confirmation part that describes how we can check that the story is really done. The stories are grouped by module. The roles are Resident, Administrator, and Staff.

#### 3.1.1 User and Resident Management

**FR-01: Log in securely**
*User story:* As a user (resident, administrator, or staff), I want to log in with my account and password so that I can reach my own information safely.
*Confirmation:*
- If I enter the correct details, I am taken to the home page for my role.
- If I enter wrong details, I see an error message and I am not logged in.
- My password is never shown and is stored in hashed form.
- I can log out at any time.

**FR-02: Role-based access**
*User story:* As an administrator, I want each user to see only the pages and actions for their role so that private information stays protected.
*Confirmation:*
- A resident cannot open administrator or staff pages, even by typing the address.
- A staff member can only use the features that the administrator has permitted.
- A resident can see only their own bills, requests, and profile data.

**FR-03: Register and manage residents**
*User story:* As an administrator, I want to add, edit, and deactivate resident profiles so that the building records are always correct.
*Confirmation:*
- I can create a resident with name, contact details, and other required information.
- I can edit a resident's details and the changes are saved.
- I can deactivate a resident who has moved out without deleting their history.
- The system warns me if required fields are missing.

**FR-04: Manage apartment units**
*User story:* As an administrator, I want to add and edit apartment units so that the building structure is stored in the system.
*Confirmation:*
- I can add a unit with details such as unit number, floor, and status.
- I can edit unit details.
- Each unit has a unique identifier, and duplicates are rejected.

**FR-05: Assign residents to apartments and keep occupancy records**
*User story:* As an administrator, I want to assign a resident to an apartment and record the start and end of their stay so that I know who lives where.
*Confirmation:*
- I can link a resident to a unit as an owner or tenant.
- The unit shows as occupied after assignment and as vacant after the resident moves out.
- Past occupancy records are kept and can be viewed.

**FR-06: Manage staff accounts**
*User story:* As an administrator, I want to create and manage staff accounts and their permissions so that only trusted people can help with operations.
*Confirmation:*
- I can create, edit, and deactivate a staff account.
- I can choose what each staff member is allowed to do.
- A deactivated staff member can no longer log in.

**FR-07: View my profile and apartment information**
*User story:* As a resident, I want to view my profile and apartment details so that I can check that my information is correct.
*Confirmation:*
- I can see my personal details and my apartment information after logging in.
- I cannot see the profile of any other resident through this page.

**FR-08: Resident directory**
*User story:* As an authorized user, I want to search a resident directory so that I can quickly find who lives in which unit.
*Confirmation:*
- I can search by name or unit number and get matching results.
- Only authorized users can open the directory, and only the allowed information is shown.

#### 3.1.2 Billing and Payment Management

**FR-09: Generate monthly maintenance bills**
*User story:* As an administrator, I want to generate monthly bills for apartments so that I do not have to prepare each bill by hand.
*Confirmation:*
- I can generate bills for all apartments for a chosen month.
- Each bill shows the amount, the billing month, and the due date.
- The system prevents creating two bills of the same type for the same unit and month.

**FR-10: Record rent, utilities, and other fees**
*User story:* As an administrator, I want to add rent, utility charges, and other fees to a unit's bill so that residents see the full amount they owe.
*Confirmation:*
- I can add a charge with a type, amount, and description.
- The bill total updates correctly after charges are added or changed.

**FR-11: Record payments**
*User story:* As an administrator, I want to record a payment with its date, amount, and method so that the payment history is complete.
*Confirmation:*
- I can enter the payment date, amount paid, and payment method (for example cash, bank, or mobile banking).
- The bill balance is reduced by the amount paid.
- If I enter an invalid amount, the system shows an error and does not save it.

**FR-12: Track paid, unpaid, and overdue balances**
*User story:* As an administrator, I want to see which bills are paid, unpaid, or overdue so that I can follow up on dues.
*Confirmation:*
- Every bill shows one clear status: paid, unpaid, or overdue.
- A bill becomes overdue automatically after its due date if it is not fully paid.
- I can filter bills by status.

**FR-13: View my bills and payment history**
*User story:* As a resident, I want to see my current bills and past payments so that I always know what I owe.
*Confirmation:*
- I can see my outstanding balance and a list of my previous bills.
- I can see the date, amount, and method of each payment I made.
- I cannot see any other resident's billing information.

**FR-14: Download receipts**
*User story:* As a resident, I want to download a receipt for a payment so that I have proof that I paid.
*Confirmation:*
- A receipt is available for every recorded payment.
- The receipt shows the resident, apartment, amount, date, and payment method.
- The downloaded file opens correctly.

**FR-15: Collection and dues reports**
*User story:* As an administrator, I want reports on collections and outstanding dues so that I can understand the building's finances.
*Confirmation:*
- I can see total collected and total outstanding amounts for a chosen period.
- I can see which units have unpaid dues.
- The report numbers match the recorded bills and payments.

#### 3.1.3 Maintenance Management

**FR-16: Submit a maintenance request**
*User story:* As a resident, I want to submit a maintenance request with a description, category, and optional photo so that the building management can fix the problem.
*Confirmation:*
- I can choose a category, write a description, and optionally attach photos.
- I cannot submit the request if the description or category is missing.
- After submission, I can see my request in my request list with the status "Submitted".

**FR-17: Automatic resident and apartment details**
*User story:* As a resident, I want the system to attach my name and apartment to my request automatically so that I do not have to type them every time.
*Confirmation:*
- Every new request stores the resident who submitted it and their apartment.
- These details cannot be changed by the resident after submission.

**FR-18: Review and prioritize requests**
*User story:* As an administrator or staff member, I want to review new requests and set their priority so that urgent problems are handled first.
*Confirmation:*
- I can see a list of all new requests.
- I can set a priority (for example low, medium, or high) for each request.
- The status changes to "Under review" once I start reviewing it.

**FR-19: Assign requests to staff**
*User story:* As an administrator, I want to assign a request to a staff member so that someone is clearly responsible for it.
*Confirmation:*
- I can choose a staff member from the list and assign the request.
- The assigned staff member can see the request in their task list.
- The request shows who it is assigned to.

**FR-20: Update status and progress**
*User story:* As a staff member, I want to update the status and add progress notes on my assigned requests so that everyone knows how the work is going.
*Confirmation:*
- I can change the status between Submitted, Under review, In progress, and Resolved.
- I can add a note about progress and resolution details.
- Each update is saved with the date and the name of the person who made it.

**FR-21: Track my requests**
*User story:* As a resident, I want to see the current status and updates of my requests so that I do not need to call the office.
*Confirmation:*
- I can see the status and progress notes of each of my requests.
- I am notified when the status of my request changes.
- I cannot see requests from other residents.

**FR-22: Maintenance history and reports**
*User story:* As an administrator, I want to see the history of maintenance requests and basic reports so that I can find repeated problems and measure how fast we respond.
*Confirmation:*
- I can view past requests and filter them by status, category, apartment, or date.
- I can see counts of pending, in-progress, and resolved requests.

#### 3.1.4 Announcements and Notifications

**FR-23: Publish announcements**
*User story:* As an administrator, I want to publish announcements about maintenance work, meetings, service interruptions, and building rules so that residents are well informed.
*Confirmation:*
- I can write a title and message and publish it.
- Published announcements appear on the residents' pages.
- I can edit or remove an announcement I published.

**FR-24: Targeted announcements**
*User story:* As an administrator, I want to send an announcement to specific apartments or groups so that residents only get messages that matter to them.
*Confirmation:*
- I can choose all residents, selected apartments, or a resident group as the audience.
- Only the chosen audience can see the announcement.

**FR-25: In-app notifications**
*User story:* As a resident, I want to receive in-app notifications for bill deadlines, maintenance updates, and important announcements so that I do not miss anything.
*Confirmation:*
- A notification appears in the system when a new announcement is posted for me, a maintenance update is made, or a bill is near its deadline.
- Unread notifications are clearly marked.

**FR-26: Notification history and read status**
*User story:* As a user, I want to see my past notifications and whether I have read them so that I can go back to earlier messages.
*Confirmation:*
- I can open a list of all my past notifications.
- A notification is marked as read after I open it.
- An administrator can see whether a resident has read an announcement.

#### 3.1.5 Administrative Dashboard and Reporting

**FR-27: Building overview**
*User story:* As an administrator, I want a dashboard that shows the total apartments, occupied units, and registered residents so that I get a quick picture of the building.
*Confirmation:*
- The dashboard shows the correct counts.
- The numbers update when records are added or changed.

**FR-28: Billing summary**
*User story:* As an administrator, I want a summary of collected payments and outstanding bills on the dashboard so that I can watch the money side at a glance.
*Confirmation:*
- The dashboard shows the total collected and the total outstanding amounts.
- These numbers match the billing reports.

**FR-29: Maintenance overview**
*User story:* As an administrator, I want to see the number of pending, in-progress, and overdue maintenance requests so that I know where the team needs to focus.
*Confirmation:*
- The dashboard shows counts for each request status.
- Overdue requests are highlighted.

**FR-30: Recent activity and search**
*User story:* As an administrator, I want to see recent announcements and activities and search the records so that I can find information quickly.
*Confirmation:*
- The dashboard lists the most recent announcements and activities.
- I can search residents, apartments, bills, and requests and get matching results.
- I can view basic reports for management.

### 3.2 Non-Functional Requirements

#### 3.2.1 Security
- **NFR-01:** All passwords must be stored in hashed form, never as plain text.
- **NFR-02:** Every page and action must check the user's role before allowing access.
- **NFR-03:** Users must log in before using any feature, and sessions should end after logout or a period of inactivity.

#### 3.2.2 Usability
- **NFR-04:** The interface must be simple and easy to understand for users with different levels of technical skill.
- **NFR-05:** A new resident should be able to find their bills and submit a maintenance request without any training.
- **NFR-06:** The pages must work well on both computer and phone screens.
- **NFR-07:** Error messages must be clear and tell the user what to fix.

#### 3.2.3 Reliability
- **NFR-08:** Records and payment updates must stay consistent. If an operation fails, no partial changes should be saved.
- **NFR-09:** The system should keep regular backups of its data.

#### 3.2.4 Performance
- **NFR-10:** Common actions, such as opening a page or saving a record, should respond within about 3 seconds under the expected demonstration workload.
- **NFR-11:** Searching and filtering records should return results quickly for the expected number of apartments and residents.

#### 3.2.5 Maintainability
- **NFR-12:** The code must be divided into modules (users, billing, maintenance, announcements, dashboard) so that one part can be changed without breaking others.
- **NFR-13:** The code and the APIs must be documented so that new developers can understand them.

#### 3.2.6 Scalability
- **NFR-14:** The design must allow more apartments, residents, and management features to be added later without major redesign.

#### 3.2.7 Privacy
- **NFR-15:** Personal and financial information must be visible only to the people who are authorized to see it.
- **NFR-16:** A resident must never be able to see another resident's bills, payments, or maintenance requests.
