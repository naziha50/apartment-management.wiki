# 8. Nielsen's Usability Heuristics

We evaluated the UI against Jakob Nielsen's 10 usability heuristics with two kinds of tools: an automated checker for the issues a program can find, and a structured heuristic checklist for the rest.

## 8.1 Tools used

| Tool | What it is | How it helps |
|---|---|---|
| **axe-core 4.10.2** (Deque) | The accessibility engine also used inside Chrome Lighthouse and the axe DevTools extension. We ran it on 9 main pages in headless Chrome. | Finds problems automatically: missing labels, low contrast, empty headers, missing page language. These map to heuristics 4, 5 and 6 (consistency, error prevention, recognition). |
| **Chrome DevTools** (device toolbar, Elements, Console) | Built into Chrome | Checks the layout at phone width (NFR-06), the page structure and any console errors. |
| **Nielsen heuristic checklist** | A table of the 10 heuristics, filled in screen by screen | Covers what no program can judge, such as whether messages are clear and whether the user stays in control. |

## 8.2 Automated results (axe-core)

![axe-core results](images/ux-01-axe-results.png)

| Page | Checks passed | Problems |
|---|---|---|
| Dashboard (admin) | 34 | 0 |
| Bills (admin) | 38 | 1 minor |
| Bill detail (admin) | 40 | 0 |
| Receipt (resident) | 35 | 0 |
| Billing report (admin) | 40 | 0 |
| My requests (resident) | 38 | 0 |
| Request detail (resident) | 36 | 0 |
| Manage requests (admin) | 46 | 0 |
| Notifications (admin) | 35 | 0 |

**Finding:** on the Bills page the last table column, which holds the "Open" link for each row, has an empty header (`<th></th>`), so a screen reader announces nothing for it. **Fix:** give it hidden text, for example `<th><span class="visually-hidden">Actions</span></th>`.

## 8.3 Heuristic evaluation

| # | Heuristic | How our UI meets it | Evidence |
|---|---|---|---|
| 1 | **Visibility of system status** | Every bill and request shows a coloured status badge. The bell shows the unread count. Messages appear after each save. | Bills list, request detail, top bar |
| 2 | **Match between system and the real world** | Uses the residents' words: "Report a problem", "My bills", "Receipt". Money is shown in taka (৳) and dates as "28 Nov 2026". Bangla names are shown correctly. | Bills, receipt, dashboard |
| 3 | **User control and freedom** | The resident can cancel a request that is still Submitted, or reopen a resolved one. The admin can edit or remove a charge, and Cancel leaves the edit form. | Request detail, bill detail |
| 4 | **Consistency and standards** | One shared header, navigation and stylesheet on every page. The same badge colours for the same statuses everywhere. | All pages |
| 5 | **Error prevention** | Only allowed actions get buttons (for example, Start work appears only after a staff member is assigned). Overpaying, duplicate monthly bills and removing a charge below the amount paid are blocked. | Request detail, bill detail |
| 6 | **Recognition rather than recall** | Pick lists for category, payment method and staff. Filters are shown on screen, not typed. Navigation shows only what the role can use. | Forms, manage requests |
| 7 | **Flexibility and efficiency of use** | "Generate bills" creates a whole month for every apartment in one step. Dashboard search finds residents, units, bills and requests from one box. CSV export for reports. | Bills, dashboard |
| 8 | **Aesthetic and minimalist design** | White cards on a light background, one accent colour, and only the information needed for the task. | Dashboard, bills |
| 9 | **Help users recognize, diagnose and recover from errors** | Error messages say what to fix, next to the field: "The amount cannot be more than the balance of ৳3,000." (NFR-07) | Payment form, request form |
| 10 | **Help and documentation** | Short hints under forms explain what will happen ("Creates one bill for every apartment that does not already have this type of bill for the month."). The README explains every page and command. | Bills form, README |

## 8.4 Improvements made from the evaluation

- **Empty error markers:** a warning symbol showed under form fields even when there was no error. We hid empty error messages (`.field-error:empty { display: none; }`), which follows heuristic 8.
- **Stale page title:** after switching the "Viewing as" user, a bill page still showed the previous bill's title. We now reset the title on every load, which follows heuristic 1.
- **Bills for every apartment:** bills were first generated only for occupied units, so vacant units were missed. We changed this to every apartment and made the form text say so, which follows heuristics 2 and 5.
- **Empty table header:** from axe-core (section 8.2), still to fix.
