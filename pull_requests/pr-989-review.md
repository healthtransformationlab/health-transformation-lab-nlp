---
pr: 989
branch: docs/987-044-wisdom-teeth-preapproval
title: "044 DOCS8: AccessBench prong 2: a wisdom teeth example, where \"preapproved\" did not mean paid"
author: jcbowyer
reviewed_at: 2026-12-07
reviewer: claude-code (in-session checklist against .claude/review-rubric.md; local pytest; slides 6 and 8 screenshotted at 1920 x 1080)
verdict: approve, merge waits for the owner (publishes to the website)
---

# PR Review: a wisdom teeth example for AccessBench prong 2

## Summary

Closes #987. Adds slide 6, a synthetic case in which a wisdom teeth surgery said to be "preapproved" is denied after the
fact, and two oral tools (`check_prior_authorization`, `get_cost_estimate`) on the tools slide and in
`docs/access_agents/tools.md`. Later slides are renumbered. Approve; the merge waits for the owner because it publishes
to the website.

## Secrets, PHI and Claims Scan

- **Secrets:** none. **PHI:** none; Sam is invented and the slide says so.
- **Claims:** "a dental preauthorization or predetermination ... does not promise payment" and "benefits are decided on
  the day of surgery", with the reasons (coverage still active, yearly maximum, plan year), match the ADA's
  pre-authorization page, read 2026-12-07. That wisdom teeth are usually billed to dental and a complicated removal may
  go to medical matches Cigna's public page (complicated wisdom tooth extractions may be billed as medical); the slide
  states it without naming the insurer. The appeal steps match HealthCare.gov's internal appeals page. The owner's own
  experience isn't on the slide.

## Deck Figures

None on the new slide; `docs/claims.yaml` is unchanged.

## Findings

- 🔵 Nit: the ADA's own wording, "not a guarantee", is paraphrased as "does not promise payment", because
  `test_slides_avoid_absolute_wording` blocks the word "guarantee". The meaning is the same.

No blocking or should-fix findings.
