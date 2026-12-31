# Job Fit Check

A lightweight web prototype that helps students identify job opportunities with genuine remote eligibility and transparent compensation before they invest time applying.

**[Launch the interactive demo](https://unseendev011.github.io/job-fit-check/)**

This is an independent concept inspired by the Handshake job-search experience. All listings are fictional; no real account or recruitment system is connected.

## Product problem

A job being labelled remote does not necessarily mean that a candidate can work from their own country. Compensation descriptions can also obscure whether a base salary is guaranteed. Job Fit Check makes both constraints directly visible, including supporting listing evidence and explicit unknown states rather than an opaque match score.

## Features

- Country-aware remote eligibility for the UK, US and Canada.
- Guaranteed base pay preference, with explicit confirmed, unconfirmed and mismatch states.
- Interactive keyword search, employment-type filters, sorting and a saved-jobs view.
- Evidence panels and clarification questions for uncertain listings.
- Responsive layout, keyboard-accessible controls and accessible status labels.

## Engineering approach

| Component | Implementation |
| --- | --- |
| Front end | Semantic HTML, responsive CSS and vanilla JavaScript |
| Matching logic | Deterministic evaluation of remote eligibility and base pay, including unknown values |
| Data | Synthetic structured job objects; no live integrations |
| State | Client-side filters and local browser storage for saved jobs |
| Testing | Browser interaction checks and a repeatable Playwright test script |
| Deployment | Static hosting through GitHub Pages |

The rules engine separates work location from compensation. Each criterion is evaluated independently so missing evidence is never interpreted as a confirmed match. Work authorization and physical work location are different requirements, and a guaranteed hourly rate does not imply guaranteed hours.

## Quick start

Open `index.html` directly or serve the directory locally:

```bash
python3 -m http.server 8000
```

Visit http://localhost:8000. No application dependencies, backend or API keys are needed. The optional Playwright test script requires Node.js, Playwright and Chromium.

## Validation

Six checks passed against the published demo: default result counts, confirmed-only filtering, US eligibility, search and evidence, saving/removing jobs, and reset. Additional local browser checks covered job type and the simulated application preview. The mobile-responsive layout is implemented, but has not been verified in a mobile browser.

## Development notes

ChatGPT/Codex proposed the feature design based on an identified remote-work and base-pay problem, and assisted with research, design, implementation, copy and testing. The design deliberately uses explainable yes/no/unknown rules instead of a single score. Development guardrails: synthetic data only, no personal information, no live recruitment actions, explicit uncertainty and verification before publishing.
