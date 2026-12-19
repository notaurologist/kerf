# Studio settings

Read by every skill in the `praxis` plugin. Kerf is a repo-first project: its record is in this repo and its GitHub issues, so each value points at a file, a section, or an issue label. Adopted 2026-12-19.

| Key | Value |
|---|---|
| Record | repo |
| Project | Kerf |
| Division | none: Kerf is neither a game nor a fitness app. Use the core experts, design-check's check 11 (quotes and outside assets), and Kerf's own Rules, never the games or fitness checks |
| Premise | Personal planner for woodworking projects: pick a template, set its parameters, and get a cut list, shopping list, diagrams, build steps for the owner's tools, and structural margins |
| Design doc | `docs/PRODUCT.md` (scope, principles, non-goals); `docs/DOMAIN.md` (lumber, geometry, units, structural checks, flags); `docs/ARCHITECTURE.md` (code structure and principles); `docs/templates/` (one spec per template, the source of truth for its geometry and worked examples); `docs/design/` (visual design and design system) |
| Rules | `AGENTS.md`, Hard rules 1 to 13; `docs/PRODUCT.md`, Core principles. Checks: none yet; design-check runs each hard rule as a project check |
| Glossary | `docs/DOMAIN.md` for the domain terms code and copy use; `packages/core/src/knowledge/glossary.ts` for the woodworking terms the app defines |
| Naming rule | Name things by domain terms from `docs/DOMAIN.md` (part, stock, end cut, operation, method, flag, margin): `AGENTS.md`, Conventions |
| Sources | `docs/DOMAIN.md`, Sources (numbered, cited inline); each design value and safety-relevant entry carries its source and edition in `packages/core/src/design-values/` and `packages/core/src/knowledge/` (decision 0009) |
| Sourcing | standard, plus `AGENTS.md` hard rule 5: record the source and edition in the data, and verify each formula and value against the source before implementing it. A suggested structural input names its source and edition or its rule of thumb (hard rule 3) |
| Banned words | "safe", "unsafe", "pass" and "fail" for structural results in code, copy or tests (hard rule 2: report "margin N.Nx under these assumptions"); brand and product names in tool suggestions (hard rule 11) |
| Decisions | `docs/decisions/`, one numbered record per decision (context, decision, consequences), indexed in `docs/decisions/README.md`. A reversal is a new record that supersedes the old one, noted in the old one's Status line. An Outcome line goes under Status once the result is known |
| Open questions | GitHub issues labelled `decision` (needs the owner's call: research and propose, don't decide) or `question` |
| Prototype log | `docs/EXPLORATIONS.md`, one entry per exploration (issues labelled `exploration`), with write-ups in `docs/explorations/` and code on `explore/<name>` branches |
| Toy home | repo, on an `explore/<name>` branch that the apps never import (`docs/EXPLORATIONS.md`) |
| Repo | notaurologist/kerf, ~/src/kerf |
| Milestones | GitHub milestones of the Repo, described in `docs/MILESTONES.md` |
| Waiting-on issue | none yet (#749) |
| Local tests | `pnpm check` (lint, typecheck, knip, tests), run by the pre-push hook. CI runs the same plus `check-fixture-hashes` and gates merges |
| Session limit | 5 (2 or 3 is safer) |
| Fact audits doc | none: report on the issue or pull request checked |
| Design checks doc | none: report on the issue or pull request checked |
| Experts doc | none |
| Story | none |
| Eras | none |

## Shared experts

These core experts fit Kerf's work:

- **UX and accessibility lead**: the shop modes read at arm's length and on a phone, information architecture, the glossary's tap-to-open definitions, reduced motion in the exploded views.
- **Licensing and IP lead**: the self-hosted fonts (decision 0015), values and tables quoted from sold standards (NDS 2024, ASME, AWPA), and the owner's photos a template starts from (decision 0019).
- **Applied statistician**: claims drawn from seeded sweeps and benchmarks, such as the cut plan's saving over first-fit decreasing (0021) or the leg push's spread across instances (0022). Its scope is repeated measures and decision rules, so it does not cover how uncertainty in loads or design values carries into a structural margin.
- **QA lead** and **art director**, in part: test plans and exploratory sessions, and the look and hierarchy of the diagrams. Both are written for games, so much of each file does not apply.

The **Apple platform engineer** does not fit: Kerf is a web app. No games or fitness expert fits.

No shared expert covers wood structural design (NDS checks, connections, built-up members) or joinery and shop practice. Those would be Kerf experts in `docs/experts/` if the owner wants them.
