# Review notes — Stage 1

## Before generating
- Implicit condition — AC-1: The flow starts on the account page, so the user must be registered and logged in; guest users are out of scope.
- Undefined value — AC-3: The card says the status filter offers all statuses but does not list them; naming specific options would be a guess.
- Boundary — AC-2: Check the 10-to-11-order threshold and confirm pagination appears when there are more than 10 orders. AC-4 also requires checking that orders on both date-range endpoints are included.

## Defects found
- Draft steps 2–3 · Precision/testability · The draft did not specify a boundary-sized dataset or what should appear on the next page. Updated the test data to 11 orders and expected 10 orders on page 1 and the remaining order on page 2.
- Draft steps 4–5 · Testability · The card does not list status names or order fixtures. Kept the filtering checks and marked the missing values as [⚠ AMBIGUOUS] instead of guessing.
- Draft steps 6–8 · Testability · The card does not give exact dates, order details, message text, or catalogue URL. Kept the required outcomes and flagged unspecified details.
- Completeness and traceability · Checked that all six ACs are covered by eight steps and every step names its source AC.

## Control pass
- Step 2 · Completeness/traceability · Combines AC-2 and AC-3 in one step; those criteria should be separated.
- Step 2 · Precision · “User has a registered account” does not provide specific test data for the email/account; the sample card would need that data or an ambiguity note.
- Step 5 · Traceability · Source AC is “—”, so this otherwise plausible step is not linked to any acceptance criterion.

## Hardest call
AC-2 was the hardest to make precise: a literal “more than 10 orders” setup could miss the 10-to-11 boundary, so I used 11 orders and checked that page 1 shows 10 while page 2 shows the remaining order.

## Second pass

