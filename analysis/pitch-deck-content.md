# En Passant Atlas — Pitch Deck Content

## Design and evidence rules

- **Format:** 16:9 widescreen; concise, large-type slides.
- **Primary sans-serif:** Aptos Display for titles and headings.
- **Secondary sans-serif:** Aptos for body copy, labels, and footnotes.
- **Type scale:** Cover title 36 pt bold; tagline 22 pt; slide headings 29 pt; body 18–24 pt; footnotes and source lines 10–12 pt.
- **Visual language:** Navy, teal, warm white, and restrained gold; use simple chessboard and journey diagrams. Keep evidence notes legible.
- **Evidence rule:** All project claims below come from the approved artifacts listed for each slide. The problem statement is the approved product framing, not a measured prevalence estimate. Scenario values are not actual results, approved pricing, or forecasts.
- **Mockup rule:** No implemented interface or approved screen mockup is present in the project artifacts. Use the editable board and workflow diagrams; do not present a fabricated screen as a real product screenshot.

## Slide 1 — En Passant Atlas

**Project name:** En Passant Atlas  
**Tagline:** Find a lesson. Explore the position. Save the learning.  
**Descriptor:** A web-based visual chess-learning journal for beginner players and school chess clubs.  
**Team/contact:** Team and operator to be confirmed before launch; no contact details are documented in the approved artifacts.

**Visual:** A simple chessboard motif paired with the three-part tagline and the find → practice → journal path. Keep the missing contact explicit rather than using a fabricated address.

**Supporting artifacts:** [Business Logic v1.1](business-logic-v1.1.md) — project title, target audience, value proposition, responsive web direction, and team/operator status.

## Slide 2 — Make practice coherent; keep outcomes honest

**Approved product problem framing:** Beginners often study positions from scattered sources and lack a simple place to bring practice and useful notes together. This is a product framing, not a quantified finding about how many learners experience it.

**Evidence on slide:**

- **Evidence is mixed:** One quasi-experimental school study associated extracurricular chess with gains across cognitive and social-emotional measures; a meta-analysis found only modest transfer to academic and cognitive skills and noted limitations in the evidence.
- **Design guardrails:** Digital learning should supplement teachers, and connectivity gaps can limit who benefits.
- **Implication:** Support focused practice and reflection; do not promise improved grades or cognitive outcomes.

**Visual:** Show lesson, board position, and notes as separate cards, then label the design goal “one focused study loop.” Add two compact evidence cards: “mixed learning evidence” and “access matters.”

**Supporting artifacts:** [Sense Making](../planning/sense-making.md) — Sala and Gobet (2016), Aciego et al. (2012), and UNESCO GEM (2023); [Business Logic v1.1](business-logic-v1.1.md) — approved problem framing.

## Slide 3 — A four-step MVP loop

1. **Discover:** Browse or search lessons; no account needed.
2. **Practice:** Make or undo moves; reveal the intended solution line.
3. **Save:** Google sign-in; save a lesson with an optional private note.
4. **Return:** Reopen, edit, or delete the learner’s own entries.

**Supporting MVP controls:** Trusted editors publish lessons; administrators manage editor access and can remove incorrect or harmful content. Requirements include a responsive web experience, the selected Next.js direction, keyboard-accessible navigation, understandable board instructions, clear error states, and board feedback that does not rely on color alone.

**Visual:** Four connected cards with one verb and one short description each. Use a small footer for editor/admin controls and accessibility.

**Supporting artifacts:** [Business Requirements](business-requirements.md) — functional and non-functional requirements; [Use Case Model](use-case-model.md) — Discover lessons, Practice position, Save lesson to journal, Manage journal entries, Publish lessons, Manage editor access, and Remove content; [Business Logic v1.1](business-logic-v1.1.md) — MVP access and solution layers.

## Slide 4 — Audience defined; market evidence is not

**Target audience:** Beginner chess players and school chess clubs.

**Approved validation target:** In a moderated pilot with five beginner learners, at least four should independently find a lesson, try its board position, save a note, and reopen that journal entry. This is a usability-validation target—not a market-size estimate, achieved result, or proof of demand.

**Evidence gap:** The approved artifacts do not provide a direct market-size estimate, local school/learner counts, validated demand, competitor analysis, or willingness-to-pay research. Do not claim TAM/SAM/SOM or market share.

**Visual:** Two audience tiles lead to a “pilot target” card displaying “5 beginner learners” and “≥4 independently complete find → practice → save → reopen”; label the figures “target, not result.” Place the missing-market-evidence note in a high-contrast footer panel.

**Supporting artifacts:** [Business Logic v1.1](business-logic-v1.1.md) — target audience and pilot success criterion; [Sense Making](../planning/sense-making.md) — broad education-technology context, not a project-specific market study.

## Slide 5 — Commercialization is a hypothesis, not the MVP

- **MVP:** Subscriptions and paid access are explicitly out of scope.
- **Feasibility scenario only:** 25 paid learner accounts at PHP 59/month beginning in Year 2, growing 5% annually; approval is required beyond the MVP. These are assumptions, not validated demand or approved pricing.
- **Modeled outcome:** The best tested Conservative + Conventional Tech ramp reports an NPV of **−PHP 8,547,317** and no payback within the 10-year horizon. Staffing is unconfirmed and materially affects feasibility.

**Visual:** Contrast “MVP: no paid access” with a clearly marked “hypothetical post-pilot scenario” and a prominent negative NPV. Label the NPV “model output—not actual revenue or a forecast.”

**Supporting artifacts:** [Business Logic v1.1](business-logic-v1.1.md) — subscriptions out of scope; [Business Requirements](business-requirements.md) — paid access requirement is excluded; [Feasibility Analysis](../planning/feasibility-analysis.md) — conditional subscription assumptions, modeled financial outcomes, and staffing sensitivity.

## Slide 6 — Roles are modeled; the team is not confirmed

**Roles used in the feasibility model:** Business Lead · Technical Lead · Web Developer  
**Status:** These are modeled roles, not confirmed assignments. The team/operator is still “to confirm before launch.” Names, qualifications, and confirmed role allocations are not documented in the approved artifacts.

**Visual:** Three role cards with a “modeled, unconfirmed” label. Do not add names, biographies, credentials, or claims of completed work.

**Supporting artifacts:** [Feasibility Analysis](../planning/feasibility-analysis.md) — modeled staff roles and assumptions; [Business Logic v1.1](business-logic-v1.1.md) — team/operator confirmation status.

## Slide 7 — Approve the pilot; decide with evidence

**Call to action:** Authorize planning for the approved moderated usability pilot.

1. Confirm the operator, accountable roles, and pilot logistics.
2. Test the find → practice → save → reopen workflow with five beginner learners; the target is at least four independent completions.
3. Record task completion and usability issues, then review the next scope and feasibility decision.

**Decision boundary:** This asks to validate the MVP workflow; it does not ask to launch subscriptions or claim commercial viability.

**Visual:** A three-step action path ending in “Review evidence before the next decision.”

**Supporting artifacts:** [Business Logic v1.1](business-logic-v1.1.md) — pilot procedure and success target; [Feasibility Analysis](../planning/feasibility-analysis.md) — need to treat post-pilot subscriptions as conditional and the financial case as unproven.

## Approved references used on Slide 2

- Aciego, R., García, L., & Betancort, M. (2012). The benefits of chess for the intellectual and social-emotional enrichment in schoolchildren. *The Spanish Journal of Psychology, 15*(2), 551–559. https://doi.org/10.5209/rev_SJOP.2012.v15.n2.38866
- Global Education Monitoring Report Team. (2023). *Global education monitoring report 2023: Technology in education: A tool on whose terms?* UNESCO. https://www.unesco.org/gem-report/en/technology
- Sala, G., & Gobet, F. (2016). Do the benefits of chess instruction transfer to academic and cognitive skills? A meta-analysis. *Educational Research Review, 18*, 46–57. https://doi.org/10.1016/j.edurev.2016.02.002
