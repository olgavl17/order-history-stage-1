# Claude run: TECH-342 test steps

## Prompt sent to Claude

Convert these acceptance criteria into test steps using this template.

📋 TECH-342 — Order history

Description:
Registered users can see a list of their past orders, filter it by status and by date range, and open any order to view its details. The list is paginated, 10 orders per page, newest first.

Acceptance criteria:
AC-1  On the account page, clicking "Order history" navigates the user to the order-history page, which lists the user's orders newest first with order number, date, status and total for each.

AC-2  The list shows 10 orders per page; when the user has more than 10 orders, pagination controls appear and the user can move between pages.

AC-3  Selecting a status in the status filter and clicking "Apply" shows only orders with that status; the status filter offers all statuses.

AC-4  Entering a date range and clicking "Apply" shows only orders placed within that range, inclusive.

AC-5  Clicking "View details" on an order opens that order's details page.

AC-6  A user with no orders sees an empty-state message with a link to the catalogue.

Out of scope:
- Guest (not logged-in) users
- Downloading invoices
- Reordering from history

Template:
Test Step [number]
  Source AC:        [AC tag(s) this step covers]
  Precondition:     [System state / user state required before the action]
  Action:           [Precise user or system action]
  Expected Result:  [Observable, verifiable outcome]

## Claude's response (verbatim)

# 📋 TECH-342 — Order history

## AC-1 — Navigation and order list

**Test Step 1**

- **Source AC:** AC-1
- **Precondition:** A registered user is logged in and is on the account page.
- **Action:** Click "Order history".
- **Expected Result:** The user is redirected to the order-history page.

**Test Step 2**

- **Source AC:** AC-1
- **Precondition:** A registered user with multiple existing orders is on the order-history page. Another registered user also has orders.
- **Action:** Compare the displayed orders with the current user's order records.
- **Expected Result:** Only orders belonging to the logged-in user are displayed.

**Test Step 3**

- **Source AC:** AC-1
- **Precondition:** A registered user with orders placed on different dates is on the order-history page.
- **Action:** Check the sequence of the displayed orders.
- **Expected Result:** Orders are displayed in descending chronological order, with the newest order first.

**Test Step 4**

- **Source AC:** AC-1
- **Precondition:** A registered user with existing orders is on the order-history page.
- **Action:** Inspect each displayed order and compare its information with the corresponding order record.
- **Expected Result:** Each order displays the correct order number, date, status and total.

## AC-2 — Pagination

**Test Step 5**

- **Source AC:** AC-2
- **Precondition:** A registered user with fewer than 10 orders is logged in.
- **Action:** Open the order-history page.
- **Expected Result:** All orders are displayed on a single page.

**Test Step 6**

- **Source AC:** AC-2
- **Precondition:** A registered user with exactly 10 orders is logged in.
- **Action:** Open the order-history page.
- **Expected Result:** Exactly 10 orders are displayed on a single page.

**Test Step 7**

- **Source AC:** AC-2
- **Precondition:** A registered user with 11 orders is logged in.
- **Action:** Open the order-history page.
- **Expected Result:** Exactly 10 orders are displayed, and pagination controls are visible.

**Test Step 8**

- **Source AC:** AC-1, AC-2
- **Precondition:** A registered user with 25 orders is on the first page of the order history.
- **Action:** Navigate to the second page using the pagination controls.
- **Expected Result:** The second page displays the next 10 orders (orders 11–20) in descending chronological order, without duplicates from the first page.

**Test Step 9**

- **Source AC:** AC-1, AC-2
- **Precondition:** A registered user with 25 orders is on the second page of the order history.
- **Action:** Navigate to the third page using the pagination controls.
- **Expected Result:** The third page displays the remaining 5 orders (orders 21–25) in descending chronological order.

**Test Step 10**

- **Source AC:** AC-2
- **Precondition:** A registered user with 25 orders is on the second page of the order history.
- **Action:** Navigate back to the first page using the pagination controls.
- **Expected Result:** The first page displays the original 10 newest orders.

## AC-3 — Status filter

**Test Step 11**

- **Source AC:** AC-3
- **Precondition:** A registered user is on the order-history page. The complete list of supported order statuses is known.
- **Action:** Open the status filter and inspect the available options.
- **Expected Result:** All supported order statuses are available for selection, including statuses for which the user has no orders.

**Test Step 12**

- **Source AC:** AC-3
- **Precondition:** A registered user with orders in different statuses is on the order-history page. No filters are applied.
- **Action:** Select a status for which the user has orders and click "Apply". Repeat for each supported status with matching orders.
- **Expected Result:** For each selected status, only orders with that status are displayed. All matching orders are accessible.

**Test Step 13**

- **Source AC:** AC-3
- **Precondition:** A registered user is on the order-history page and has no orders with a particular supported status.
- **Action:** Select that status and click "Apply".
- **Expected Result:** No orders are displayed.

**Test Step 14**

- **Source AC:** AC-2, AC-3
- **Precondition:** A registered user has 15 orders with the same status and additional orders with other statuses.
- **Action:** Select the status shared by the 15 orders, click "Apply" and navigate to the second page.
- **Expected Result:** The first page displays 10 matching orders, and the second page displays the remaining 5. All displayed orders have the selected status.

## AC-4 — Date range filter

**Test Step 15**

- **Source AC:** AC-4
- **Precondition:** A registered user has orders placed before, within and after a known date range. No filters are applied.
- **Action:** Enter the start and end dates of that range and click "Apply".
- **Expected Result:** Only orders placed within the selected date range are displayed. Orders placed before or after the range are excluded.

**Test Step 16**

- **Source AC:** AC-4
- **Precondition:** A registered user has an order placed on the intended start date and another order placed one day earlier.
- **Action:** Enter the date range and click "Apply".
- **Expected Result:** The order placed on the start date is included. The order placed one day earlier is excluded.

**Test Step 17**

- **Source AC:** AC-4
- **Precondition:** A registered user has an order placed on the intended end date and another order placed one day later.
- **Action:** Enter the date range and click "Apply".
- **Expected Result:** The order placed on the end date is included. The order placed one day later is excluded.

**Test Step 18**

- **Source AC:** AC-4
- **Precondition:** A registered user has multiple orders placed at different times on the same date and additional orders on other dates.
- **Action:** Enter the same date as both the start date and the end date and click "Apply".
- **Expected Result:** All orders placed on the selected date are displayed. Orders placed on other dates are excluded.

**Test Step 19**

- **Source AC:** AC-4
- **Precondition:** A registered user has existing orders but none within a particular date range.
- **Action:** Enter that date range and click "Apply".
- **Expected Result:** No orders are displayed.

**Test Step 20**

- **Source AC:** AC-2, AC-4
- **Precondition:** A registered user has 12 orders within a known date range and additional orders outside that range.
- **Action:** Enter the date range, click "Apply" and navigate to the second page.
- **Expected Result:** The first page displays 10 matching orders, and the second page displays the remaining 2. All displayed orders fall within the selected date range.

## AC-5 — Order details

**Test Step 21**

- **Source AC:** AC-5
- **Precondition:** A registered user with multiple orders is on the order-history page.
- **Action:** Note the order number of a specific order and click its "View details" button.
- **Expected Result:** The details page of the selected order opens, and the displayed order number matches the selected order.

**Test Step 22**

- **Source AC:** AC-2, AC-5
- **Precondition:** A registered user is on the second page of a paginated order history.
- **Action:** Click "View details" on an order displayed on the second page.
- **Expected Result:** The details page of the selected order opens and displays the correct order.

**Test Step 23**

- **Source AC:** AC-3, AC-4, AC-5
- **Precondition:** A registered user has applied a status or date range filter that returns matching orders.
- **Action:** Click "View details" on an order in the filtered results. Repeat for each filter type.
- **Expected Result:** In both cases, the details page of the selected order opens and displays the correct order.

## AC-6 — Empty state

**Test Step 24**

- **Source AC:** AC-6
- **Precondition:** A registered user with no orders is logged in and is on the account page.
- **Action:** Click "Order history".
- **Expected Result:** The order-history page displays an empty-state message indicating that the user has no orders and includes a link to the catalogue.

**Test Step 25**

- **Source AC:** AC-6
- **Precondition:** A registered user with no orders is on the order-history page, and the empty-state message is visible.
- **Action:** Click the catalogue link in the empty-state message.
- **Expected Result:** The catalogue page opens successfully.

---

## Acceptance criteria coverage

| Acceptance criterion | Test steps       | Coverage  |
| -------------------- | ---------------- | --------- |
| AC-1                 | 1–4, 8–9         | ✅ Covered |
| AC-2                 | 5–10, 14, 20, 22 | ✅ Covered |
| AC-3                 | 11–14, 23        | ✅ Covered |
| AC-4                 | 15–20, 23        | ✅ Covered |
| AC-5                 | 21–23            | ✅ Covered |
| AC-6                 | 24–25            | ✅ Covered |

**Total:** 25 test steps covering all 6 acceptance criteria.

## Requirements requiring clarification

The following behaviours are unspecified in the acceptance criteria and have been excluded from definitive expected results.

- Whether pagination controls should be hidden or disabled when there are 10 or fewer orders.
- Whether status and date range filters can be applied simultaneously.
- How invalid date ranges should be handled.
- Whether filters persist after navigating back from order details.
- What message should appear when filters return no matching orders.
- The complete list of supported order statuses.

All explicitly out-of-scope functionality has been excluded.
