# Contributor guidance

## Review coverage at handoff

Use the shared [FifeCIC review protocol](https://github.com/FifeCIC/ReactStack-Core/blob/feba5350dad20f799eaac61f752020c07382602b/docs/REVIEWS.md). From the repository root run `node "$env:REVIEW_TOOL" next chatgpt` in PowerShell with your own reviewer ID. Respect existing claims, scope and delegation limits. Record requests separately from observed verdicts. Never impersonate another reviewer or the owner.

At the normal milestone run `node "$env:REVIEW_TOOL" handoff BASE` with the actual base ref. Include review status, revision, evidence and outstanding issue IDs in the existing handoff. Keep private records outside Git and web roots. If the tool or shared history is unavailable, state the gap and continue the existing handoff. Never infer approval.
