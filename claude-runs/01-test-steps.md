# Claude run: TECH-342 test steps

## Prompt sent to Claude

You are a QA engineer. Turn the requirement card below into clear, reproducible manual test steps.

Use these rules:
- Cover every acceptance criterion (AC) with one or more test steps.
- Keep each step traceable to one AC. Do not combine multiple ACs into one step.
- Make every action precise enough that two testers would perform it the same way.
- Make each expected result observable and verifiable.
- State the specific test data needed, including order number, date, status, and total where relevant. Do not write vague phrases such as “a valid order.”
- Use only information supported by the requirement card. Do not invent business rules, status values, dates, totals, messages, or other expected behavior.
- If the card leaves a value or behavior unspecified, keep the step and mark the gap as [⚠ AMBIGUOUS: explain what is unspecified]. Do not guess.
- Do not add tests for out-of-scope functionality.
- Return the test steps using exactly this template:

Test Step [number]
Source AC:        [AC tag]
Precondition:     [state and specific test data before the action]
Action:           [one precise action]
Expected Result:  [something observable]

Requirement card:

📋 TECH-342 — Order history

Description:
Registered users can see a list of their past orders, filter it by status and by date range, and open any order to view its details. The list is paginated, 10 orders per page, newest first.

Acceptance criteria:
AC-1  On the account page, clicking “Order history” navigates the user to the order-history page, which lists the user's orders newest first with order number, date, status and total for each.
AC-2  The list shows 10 orders per page; when the user has more than 10 orders, pagination controls appear and the user can move between pages.
AC-3  Selecting a status in the status filter and clicking “Apply” shows only orders with that status; the status filter offers all statuses.
AC-4  Entering a date range and clicking “Apply” shows only orders placed within that range, inclusive.
AC-5  Clicking “View details” on an order opens that order's details page.
AC-6  A user with no orders sees an empty-state message with a link to the catalogue.

Out of scope:
- Guest (not logged-in) users
- Downloading invoices
- Reordering from history

## Claude's response (verbatim)

Test Step 1Source AC:        AC-1Precondition:     A registered user is logged in and is on the account page. The user has at least two orders with different dates. The order numbers, dates, statuses, totals, and exact fixture values needed to verify newest-first ordering are [⚠ AMBIGUOUS: the card does not provide specific order data].Action:           Click “Order history”.Expected Result:  The order-history page opens and lists the user’s orders newest first. Each listed order shows its order number, date, status, and total. Exact expected values are [⚠ AMBIGUOUS: the card does not provide specific order data].

Test Step 2Source AC:        AC-2Precondition:     A registered user is logged in and has more than 10 orders. Specific order numbers, dates, statuses, and totals for the orders are [⚠ AMBIGUOUS: the card does not provide fixture data].Action:           Open the order-history page.Expected Result:  The page shows 10 orders. The specific orders expected on this page are [⚠ AMBIGUOUS: the card does not specify the test data or how page contents should be verified].

Test Step 3Source AC:        AC-2Precondition:     The user is on the order-history page and has more than 10 orders. Pagination controls are present. Specific order data is [⚠ AMBIGUOUS: the card does not provide fixture data].Action:           Select the control to move to the next page.Expected Result:  The list moves to another page of the user’s orders. The card does not specify the control label or the expected order data on that page [⚠ AMBIGUOUS].

Test Step 4Source AC:        AC-3Precondition:     A registered user is logged in and is on the order-history page. The statuses available in the system and orders associated with each status are [⚠ AMBIGUOUS: the card does not specify status values or fixture data].Action:           Open the status filter and inspect its options.Expected Result:  The filter offers all statuses. The expected option names cannot be verified from the card [⚠ AMBIGUOUS: status values are unspecified].

Test Step 5Source AC:        AC-3Precondition:     A registered user is on the order-history page. At least one order has the selected status and at least one order has a different status. Specific order numbers, dates, statuses, and totals are [⚠ AMBIGUOUS: the card does not provide fixture data].Action:           Select one status in the status filter and click “Apply”.Expected Result:  Only orders with the selected status are shown. The specific expected orders and status value are [⚠ AMBIGUOUS: the card does not provide fixture data or status values].

Test Step 6Source AC:        AC-4Precondition:     A registered user is on the order-history page. The date range and orders placed inside and outside that range are [⚠ AMBIGUOUS: the card does not specify dates or fixture data].Action:           Enter the date range and click “Apply”.Expected Result:  Only orders placed within the entered date range, including orders on the range boundaries, are shown. The specific range and expected order data are [⚠ AMBIGUOUS: the card does not provide dates or fixture data].

Test Step 7Source AC:        AC-5Precondition:     A registered user is on the order-history page and at least one order is listed. Its order number and details-page contents are [⚠ AMBIGUOUS: the card does not provide fixture data or specify which detail fields should be shown].Action:           Click “View details” for the listed order.Expected Result:  The details page for that same order opens. The specific order number and observable detail-page contents are [⚠ AMBIGUOUS: the card does not provide fixture data or specify detail-page contents].

Test Step 8Source AC:        AC-6Precondition:     A registered user is logged in and has no orders.Action:           Open the order-history page.Expected Result:  An empty-state message and a link to the catalogue are displayed. The message text and link destination are [⚠ AMBIGUOUS: the card does not specify them].
