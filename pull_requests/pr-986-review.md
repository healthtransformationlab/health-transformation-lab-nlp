---
pr: 986
branch: docs/985-044-access-agents-deck
title: "044 DOCS7: AccessBench prong 2: agents and MCP servers that help people get care, with an oral health example"
author: jcbowyer
reviewed_at: 2026-12-07
reviewer: claude-code (in-session checklist against .claude/review-rubric.md; local pytest; all nine slides screenshotted at 1920 x 1080)
verdict: approve, merge waits for the owner (publishes to the website)
---

# PR Review: AccessBench prong 2, agents and MCP servers

## Summary

Closes #985. A new nine-slide deck, `docs/access_agents/`, presents AccessBench's second prong: agent apps and MCP
servers that act (coverage, finding care, booking with a ride, disputing a denied claim) with the person's consent,
walked through one synthetic oral health case, and a proposed way for AccessBench to test agents. The site copy goes to
`access-bench/agents/`. Approve; the merge waits for the owner because it publishes to the website (AGENTS.md, rule 6).

## Scope of Change

Nine slide sources and the two built files; `docs/build_decks.py` (one deck entry, `SECTION_OF` for the top nav); the
copy script, its workflow (watched path and staged path) and its test; one new test in `test_decks.py`; one README row.

## CI Status

Pending at review time. Local: the deck, claims, copy, wording, bench-order and org-name tests and every test that
reads the README or `docs/`: 1,045 passed. Four tests (`test_data_contracts`, `test_data_products`,
`test_judge_scorecard`, `test_medical_record`) fail identically on `main` in this sandbox for missing local
dependencies; not touched.

## Secrets, PHI and Claims Scan

- **Secrets:** none.
- **PHI / real data:** none. The one person, Maria, is invented and labelled synthetic on the slide.
- **Organization claims:** no organization's plan, study or partnership is described. Products (Vital Care Finder,
  Flexpa, HealthEx, Turquoise) are described as their own public pages describe them, with the pages in the notes and
  the check date (2026-12-07) in the footer. MCP's origin (Anthropic, November 2024) and CMS's 2020 Interoperability and
  Patient Access rule (patient-access and provider directory APIs for Medicare Advantage, Medicaid and CHIP) are stated
  as their public sources do. Whether dental benefits appear in those APIs is left as "to check", not asserted.

## Deck Figures

No figure on any slide (`test_deck_claims.py` finds none), so `docs/claims.yaml` is unchanged. Every slide footer says
proposed or names its source; nothing is presented as built or measured.

## Repo Rules

| Rule | Result |
|---|---|
| Synthetic only, label simulated | Pass: the case is synthetic; the deck says "proposal" in its disclaimer, cover and footers |
| Benchmark order | Pass: only AccessBench is named |
| Wording (no "diagnose") | Pass |
| Absolute wording | Pass: `test_slides_avoid_absolute_wording` |
| Generated files not hand-edited | Pass: `deck.html` and `full_text_and_notes.md` come from `build_decks.py` |
| Issue, branch, `Closes` | Pass: #985 with its four parts, `docs/985-044-access-agents-deck` |

## Update, 2026-12-07: the tools slide

The owner asked for the oral health, mental health and other equivalents of `find_doctor` and `find_insurance_plan`.
Slide 7 now names the proposed tools for each AccessBench section (Oral Health, Medical Care, Mental Health) and four
shared ones; `docs/access_agents/tools.md` gives each tool's inputs and returns. Crisis support comes first in the mental
health set, and a test checks that order and that every tool on the slide has a row in `tools.md`. The 988 Lifeline
number is registered in `docs/claims.yaml` as an identifier. The deck is now ten slides; checked at 1920 x 1080.

## Update, 2026-12-07: suicide and addiction referrals

The owner asked for addiction and suicide referrals too. Slide 8 adds them: suicide and crisis (`find_crisis_support`
first, `connect_crisis_line`, `find_crisis_followup`, with rules: nothing comes before it, no means or methods, never only
a list) and addiction (`find_naloxone` first, then treatment, medication treatment, benefits, recovery support and an
intake), plus the stricter consent for substance use records (42 CFR Part 2). The numbers (988, veterans press 1, 911,
SAMHSA's National Helpline 1-800-662-4357) and FindTreatment.gov were checked today against samhsa.gov and usa.gov, and
are registered in `docs/claims.yaml` as identifiers. A test checks that the life-saving step comes first in each list and
that every tool has a row in `tools.md`. The deck is now eleven slides; checked at 1920 x 1080.

## Findings

- 🔵 Nit: the site cover (`img/access_agents_deck_cover.png`, in the site PR) is rendered once by hand, like the
  AccessBench: Oral Health cover; it won't follow a cover-slide edit until re-rendered.

No blocking or should-fix findings.
