# Job Fit Check — Handshake feature prototype

An independent, AI-assisted prototype inspired by the student job-search experience. **Prototype with made-up data.** This is not Handshake itself and does not connect to its services.

## 1. What it does and how to run
The existing remote filter answers whether a role is remote in some setting. The added fit check instead asks whether a student can work remotely from a selected country and whether the compensation includes a guaranteed base. The prototype surfaces the fictional evidence next to each answer and keeps uncertainty visible. Choose UK/US/Canada, toggle remote and base-pay requirements, include or exclude ambiguous listings, search and save results. It supports desktop and mobile.

Open `index.html` or run `python3 -m http.server 8000` in the project directory and visit localhost:8000. No dependencies, build, sign-in, keys, or backend required.

## 2. AI tools and collaboration rules
ChatGPT/Codex assisted with research, concept refinement, interface design, code, copy and tests. The concept explores a common job-search need: genuinely remote roles and guaranteed base pay. The specific Job Fit Check design was proposed by the AI assistant. Working rules: only synthetic listings, no real student information, no live endpoints, no invented evidence, explicit uncertainty, and test changes before publishing.

## 3. AI-assisted design decision
The implementation deliberately avoids a single opaque match percentage. Location and base pay are evaluated separately using yes/no/unknown, and the exact sample statements are exposed. That is safer and more actionable than penalising an ambiguous listing or treating a missing field as verified. This design choice was proposed during AI-assisted development.

## 4. Implementation and assumptions
Vanilla HTML, CSS and JavaScript are enough for this single flow. A static list in `app.js` is the mock data source; pure status logic keeps filter behavior inspectable. Saves are local to the browser and never sent to a service. No external assets, account or analytics. In a real integration, recruiters would explicitly attest to allowed work locations, base compensation and onboarding arrangements; unknown fields would remain unknown. Work authorization is separate from physical work location. Guaranteed hourly pay is not a guarantee of minimum working hours. No actual jobs are available from the demo.

## Test checklist
- UK default: two confirmed fits and two ambiguous matches.
- Excluding ambiguity leaves two confirmed fits; US shows the US role and two ambiguous examples (location or pay).
- Commission-only and hybrid examples are hidden when respective filters apply, visible with both filters off.
- Search, type selector, save/remove, sorting, zero-result reset and mobile list/detail navigation work.
- Preview next step does not submit anything.

Local browser checks confirmed the default results, location switching, ambiguous-case visibility, search, saved-list add/remove, all results, internship filter and safe application preview. Mobile layout is responsive by design but has not been verified in a mobile browser.
