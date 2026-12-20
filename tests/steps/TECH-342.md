Test Step 1
Source AC:        AC-1
Precondition:     A registered user is logged in and is on the account page. The account has at least two orders with different dates so newest-first ordering can be checked. Exact order numbers, dates, statuses, and totals are [⚠ AMBIGUOUS: the requirement card does not provide fixture data].
Action:           Click “Order history”.
Expected Result:  The order-history page opens. The user's orders are listed newest first, and each listed order displays an order number, date, status, and total. Exact expected values are [⚠ AMBIGUOUS: fixture values are not provided].

Test Step 2
Source AC:        AC-2
Precondition:     A registered user is logged in and has 11 orders. Exact order identifiers and dates are [⚠ AMBIGUOUS: the requirement card does not provide fixture data].
Action:           Open the order-history page.
Expected Result:  The first page displays 10 orders and pagination controls are visible. Which exact 10 orders should appear is [⚠ AMBIGUOUS: the requirement card does not define fixture values, though the description says the list is newest first].

Test Step 3
Source AC:        AC-2
Precondition:     The registered user is on the order-history page and has 11 orders; 10 are displayed on the first page and pagination controls are visible. Exact order identifiers are [⚠ AMBIGUOUS: the requirement card does not provide fixture data].
Action:           Select the pagination control that moves to the next page.
Expected Result:  The next page of the user's orders is displayed and contains the remaining order. The exact control label and order identifier are [⚠ AMBIGUOUS: not specified in the requirement card].

Test Step 4
Source AC:        AC-3
Precondition:     A registered user is logged in and is on the order-history page.
Action:           Open the status filter and inspect the available options.
Expected Result:  The filter offers every order status supported by the system. The complete expected status list is [⚠ AMBIGUOUS: the requirement card does not enumerate status values].

Test Step 5
Source AC:        AC-3
Precondition:     A registered user is on the order-history page. At least one order has a chosen status and at least one other order has a different status. The exact status names and order data are [⚠ AMBIGUOUS: the requirement card does not provide them].
Action:           Select the chosen status in the status filter and click “Apply”.
Expected Result:  Only orders with the selected status are shown. The exact expected order set depends on fixture data, which is [⚠ AMBIGUOUS: not provided in the requirement card].

Test Step 6
Source AC:        AC-4
Precondition:     A registered user is on the order-history page. Test data includes orders dated before, on the start date, between the start and end dates, on the end date, and after the end date. The exact date range and order dates are [⚠ AMBIGUOUS: the requirement card does not provide fixture data].
Action:           Enter the chosen start and end dates in the date-range filter and click “Apply”.
Expected Result:  Only orders dated within the chosen range are shown; orders on both boundary dates are included, and orders outside the range are excluded.

Test Step 7
Source AC:        AC-5
Precondition:     A registered user is on the order-history page and at least one order is listed. Its order number is [⚠ AMBIGUOUS: no fixture order number is provided].
Action:           Click “View details” for that order.
Expected Result:  The details page for the same order opens. The order number identifies the same order; other required details-page fields are [⚠ AMBIGUOUS: the requirement card does not specify them].

Test Step 8
Source AC:        AC-6
Precondition:     A registered user is logged in and has no orders.
Action:           Open the order-history page.
Expected Result:  An empty-state message and a link to the catalogue are displayed. The exact message text and catalogue URL are [⚠ AMBIGUOUS: the requirement card does not specify them].
