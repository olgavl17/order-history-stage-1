Test Step 1
Source AC:        AC-1
Precondition:     Registered account qa.orderhistory@example.test is logged in and is on the account page. It has OH-1001 (2026-03-01, Delivered, £20.00) and OH-1002 (2026-03-10, Shipped, £39.50). These status labels are chosen fixture data; confirm they are supported because [⚠ AMBIGUOUS: the card does not enumerate status names].
Action:           Click “Order history”.
Expected Result:  The order-history page opens with OH-1002 first and OH-1001 second. Each row displays its order number, date, status, and total as listed in the fixture.

Test Step 2
Source AC:        AC-2
Precondition:     Registered account qa.orderhistory@example.test is logged in and has these 11 orders (newest first; format is order number/date/status/total): OH-1101/2026-03-01/Pending/£10.01; OH-1102/2026-03-02/Confirmed/£10.02; OH-1103/2026-03-03/Processing/£10.03; OH-1104/2026-03-04/Shipped/£10.04; OH-1105/2026-03-05/Delivered/£10.05; OH-1106/2026-03-06/Cancelled/£10.06; OH-1107/2026-03-07/Pending/£10.07; OH-1108/2026-03-08/Confirmed/£10.08; OH-1109/2026-03-09/Processing/£10.09; OH-1110/2026-03-10/Shipped/£10.10; OH-1111/2026-03-11/Delivered/£10.11. The status labels are fixture choices; supported names are [⚠ AMBIGUOUS: the card does not enumerate status names].
Action:           Open the order-history page.
Expected Result:  The first page displays exactly 10 orders, OH-1111 through OH-1102 in descending date order, and pagination controls are visible.

Test Step 3
Source AC:        AC-2
Precondition:     The logged-in qa.orderhistory@example.test account has the 11 orders listed in Step 2; page 1 shows OH-1111 through OH-1102 and pagination is visible.
Action:           Click the pagination control for the next page.
Expected Result:  Page 2 displays the remaining order OH-1101 (2026-03-01, Pending, £10.01).

Test Step 4
Source AC:        AC-3
Precondition:     Logged-in account qa.orderhistory@example.test has OH-1201 (2026-03-05, Shipped, £20.00) and OH-1202 (2026-03-06, Delivered, £30.00); these are chosen fixture labels. The complete system status list is [⚠ AMBIGUOUS: the card does not enumerate supported status names].
Action:           Open the status filter and inspect its options.
Expected Result:  The filter offers all supported statuses. The exact option names are [⚠ AMBIGUOUS: the card does not provide the status list].

Test Step 5
Source AC:        AC-3
Precondition:     Logged-in account qa.orderhistory@example.test has OH-1301 (2026-03-06, Shipped, £35.00) and OH-1302 (2026-03-07, Delivered, £52.00). Shipped and Delivered are chosen fixture statuses; confirm they are supported because [⚠ AMBIGUOUS: the card does not enumerate status names].
Action:           Select “Shipped” in the status filter and click “Apply”.
Expected Result:  Only OH-1301 (2026-03-06, Shipped, £35.00) is shown; OH-1302 is not shown.

Test Step 6
Source AC:        AC-4
Precondition:     Logged-in account qa.orderhistory@example.test has OH-1401 (2026-02-28, Pending, £10.00), OH-1402 (2026-03-01, Confirmed, £20.00), OH-1403 (2026-03-05, Processing, £30.00), OH-1404 (2026-03-10, Shipped, £40.00), and OH-1405 (2026-03-11, Delivered, £50.00). Use the range 2026-03-01 through 2026-03-10. The date input format and timezone interpretation are [⚠ AMBIGUOUS: the card does not specify them].
Action:           Enter 2026-03-01 as the start date and 2026-03-10 as the end date, then click “Apply”.
Expected Result:  OH-1402, OH-1403, and OH-1404 are shown; OH-1401 and OH-1405 are excluded. Both boundary dates are included.

Test Step 7
Source AC:        AC-5
Precondition:     Registered account qa.orderhistory@example.test is logged in and has OH-1501 (2026-03-06, Shipped, £64.50) listed on the order-history page.
Action:           Click “View details” in the OH-1501 row.
Expected Result:  The details page for the order opened from OH-1501 is displayed. The fields shown on that page are [⚠ AMBIGUOUS: the card does not specify the details-page contents].

Test Step 8
Source AC:        AC-6
Precondition:     Registered account qa.orderhistory.empty@example.test is logged in and has zero orders.
Action:           Open the order-history page.
Expected Result:  An empty-state message and a catalogue link are displayed. The exact message text and link destination are [⚠ AMBIGUOUS: the card does not specify them].
