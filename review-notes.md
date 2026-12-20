# Review notes — Stage 1

## Before generating
- Implicit condition — AC-1: The flow starts on the account page, so the user must be registered and signed in; guest users are out of scope.
- Undefined value — AC-3: The card says the status filter offers all statuses but does not list the supported names, so naming the authoritative options would be a guess.
- Boundary — AC-2: Use 11 orders to check the 10/11 pagination boundary; AC-4 also requires checking that orders on both date-range endpoints are included.

## Defects found
- Draft Step 1 · Precision · The draft did not name an account or provide order fixtures. Added a named test account and concrete order numbers, dates, statuses, and totals in final Step 1.
- Draft Step 2 · Precision · “More than 10 orders” did not specify the dataset or expected page contents. Added 11 named orders and the expected 10 orders on page 1.
- Draft Step 3 · Testability · The next-page outcome and expected order were unspecified. Added the remaining order expected on page 2.
- Draft Steps 4–5 · Precision · The draft gave no concrete account, orders, or selected status. Added account and order fixtures; left only the authoritative list of supported status names marked [⚠ AMBIGUOUS] because the card does not provide it.
- Draft Step 6 · Precision · The draft gave no date range or orders to check. Added a concrete range and orders on, inside, and outside its endpoints; left date input format and timezone marked [⚠ AMBIGUOUS] because the card does not define them.
- Draft Step 7 · Testability · The draft claimed the order number appears on the details page, which the card does not say. Removed that unsupported claim and marked the unspecified detail-page contents [⚠ AMBIGUOUS].
- Draft Step 8 · Precision · The draft did not name the empty account. Added a named account with zero orders; left the exact empty-state text and catalogue destination [⚠ AMBIGUOUS] because the card does not specify them.

## Control pass
- Step 2 · Completeness/traceability · Combines AC-2 and AC-3 in one step; those criteria should be separated. Sample left unchanged.
- Step 2 · Precision · “User has a registered account” does not provide specific test data for the email/account; a named account fixture or an ambiguity note is needed.
- Step 5 · Traceability · Source AC is “—”, so this otherwise plausible step is not linked to any acceptance criterion.
- Scope/judgment · The sample models the whole cart page in one class and does not separate repeated cart-item rows; this is a design/size decision to assess against the page-object convention, not a required code rewrite. Sample left unchanged.

## Hardest call
AC-2 was the hardest to make precise because 11 named orders make the page-size boundary observable: page 1 should contain 10 and page 2 the remaining order.

## Second pass
- Applied the review by adding concrete fixtures to the test steps and removing the unsupported claim about which fields appear on the order-details page.
- The saved Claude run still needs to be regenerated from the starter prompt with only the requirement card pasted in, then saved with its full untouched response and original line breaks; the existing run contains extra prompt instructions and a flattened response.
