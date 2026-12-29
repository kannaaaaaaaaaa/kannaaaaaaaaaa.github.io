# Portfolio v2 roadmap
## Design direction
Fashion editorial × gaming × football: a statement-making cover, strong typography, high-contrast accents, case-study layouts styled as editorial features, a career timeline, and an optional off-the-clock section. Professional evidence comes first; personality lives in the framing. Working headline: "Make it work. Make it matter. Make it back before kickoff."

## Project inventory (provisional)
| Priority | Project | Case-study angle | Readiness gate |
| --- | --- | --- | --- |
| 1 | FPL-AI | Football intelligence, AI product design | Confirm implemented features; reproducible setup and verified demo |
| 2 | SideQuest | Mobile product engineering | Verify auth, user flows, and demo consent |
| 3 | Valuation | Financial modeling and decision analytics | Verify model assumptions, data rights and example output |
| 4 | WSL | Sports sponsorship analytics | Review report, methods, and publishable artifacts |
| 5 | Breast cancer classifier | Applied ML research | Reproduce metrics, explain methodology and limitations |
| Hold | Kalshi weather bot | Forecasting and paper-trading research | Review before sharing; no financial or live-performance claims |

Other projects and work experience: reconcile against the owner's current career document and source access; do not invent public demos, metrics, or case studies. Prioritize three flagship projects, then supporting work and art.

## Rollout
1. Baseline branch from reviewed main; verify publishing settings. Add isolated v2 prototype and open draft PR. No edits to existing live pages.
2. Documentation and reproducibility: separate reviewed PRs per repo; setup, architecture, screenshots, limitations, data licenses and test commands.
3. Case studies: role, problem, approach, implementation, validation, actual outcomes, and links. Mark prototypes clearly. Confirm permission for work done with employers or collaborators.
4. Design: editorial homepage, Work, About/Off the Clock, Contact, resume link after approved PDF exists. Use original art/photos and accessible navigation.
5. QA: mobile layout, keyboard focus, reduced motion, contrast, touch targets, working links, performance and a recruiter five-second scan. Optimize large images using derivatives, retain originals.
6. Deployment only with owner approval following preview, rollback plan and verified Pages configuration.

## PR acceptance
- Changes only under docs/ and v2/; no live HTML, assets, workflow or hosting configuration changes.
- No credentials, confidential work, personal data, unsupported claims, or generated dependencies.
- Draft PR is review-only. No merge or deployment.

## Phase 2: case-study review (2026-12-29)
- FPL-AI, SideQuest and Valuation Workbench now have direct-source case studies on the isolated preview. Prototype status and test scope are explicit.
- Offline smoke tests: four FPL schema-helper checks and four valuation-model checks passed against the reviewed source locally. Full integrations and notebook reproduction remain pending.
- SideQuest setup/typecheck/device execution is pending; avoid production readiness claims.
- Prioritize shipped products when public ownership, links and measured outcomes can be confirmed. Obtain approval before including collaborator or employer materials.
- Next: approved portrait and project imagery, resume/contact destinations, expanded career timeline, full responsive browser QA and owner review. Retain the three reviewed research summaries; do not add full papers or private data.
