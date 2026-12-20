# Review notes — Stage 1

## Before generating
- Implicit condition — AC-1: The flow starts on the account page, so the user must be registered and signed in; guest users are out of scope.
- Undefined value — AC-3: The card says the status filter offers all statuses but does not list the supported names, so naming the authoritative options would be a guess.
- Boundary — AC-2: Use 11 orders to check the 10/11 pagination boundary; AC-4 also requires checking that orders on both date-range endpoints are included.

## Defects found
- Draft Steps 1–4 · Completeness/precision · Step 1 checks navigation but omits the required order-list contents; Step 2 adds an unsupported cross-user isolation check; Steps 3–4 use generic orders. Final Step 1 checks navigation, newest-first order, and all four listed fields with named fixture data, and omits the isolation check.
- Draft Steps 5–7 · Scope/precision · Steps 5–6 add one-page behavior for fewer than or exactly 10 orders, which the card does not explicitly require; Step 7 has no named order. Final Step 2 uses 11 named orders for the required page-size boundary, and final Step 7 names account `qa.orderhistory@example.test` and order OH-1501 without asserting unspecified detail-page fields.
- Draft Steps 8–10 · Traceability/scope · Steps 8–9 combine AC-1 and AC-2, and the 25-order/three-page/back-navigation scenarios add detail beyond the stated requirement. Final Steps 2–3 cover AC-2 alone with 11 orders and the exact remaining order on page 2.
- Draft Steps 11–14 · Precision/traceability · Step 11 assumes statuses with no matching orders must be offered; Step 12 is an open-ended repeat; Step 13 asserts an unspecified no-results outcome; Step 14 combines AC-2 and AC-3. Final Steps 4–5 use named fixtures, check one selected status, and mark only the authoritative status list [⚠ AMBIGUOUS] because it is absent from the card.
- Draft Steps 15–20 · Precision/traceability · The date ranges and orders are unspecified, Steps 16–18 repeat boundary cases without concrete dates, and Step 20 combines AC-2 and AC-4. Final Step 6 uses specific orders inside, outside, and on both range boundaries; date format and timezone remain [⚠ AMBIGUOUS].
- Draft Steps 21–23 · Testability/traceability · Step 21 claims the details page displays the same order number, which the card does not state; Steps 22–23 combine ACs and add pagination/filter combinations. Final Step 7 checks only that the details page for the selected row opens and marks its unspecified contents [⚠ AMBIGUOUS].
- Draft Steps 24–25 · Testability/scope · Step 24 invents the empty-message meaning, and Step 25 adds a successful catalogue-navigation assertion not stated in the AC. Final Step 8 checks for an empty-state message and catalogue link; their exact text and destination are [⚠ AMBIGUOUS].
- Draft Steps 1–25 · Format · The response uses headings and bullet lists instead of the required four-line template and adds a coverage table and clarification section. Final `tests/steps/TECH-342.md` uses the required template for every step and links each step to one AC.

## Control pass
- Step 2 · Completeness/traceability · Combines AC-2 and AC-3 in one step; those criteria should be separated. Sample left unchanged.
- Step 2 · Precision · “User has a registered account” does not provide specific test data for the email/account; a named account fixture or an ambiguity note is needed.
- Step 5 · Traceability · Source AC is “—”, so this otherwise plausible step is not linked to any acceptance criterion.
- Scope/judgment · The sample models the whole cart page in one class and does not separate repeated cart-item rows; this is a design/size decision to assess against the page-object convention, not a required code rewrite. Sample left unchanged.

## Hardest call
AC-4 was the hardest to make precise because the card requires inclusive date boundaries but does not supply dates, so I chose explicit test dates and orders on both endpoints while leaving date format and timezone unspecified.

## Second pass
- Saved the starter-template prompt and Claude’s complete response without changing the response text in `claude-runs/01-test-steps.md`.
- Reworked the test steps to use concrete fixtures, separate each step by AC, remove unsupported expected behavior, and retain ambiguity only for values the card does not define.
