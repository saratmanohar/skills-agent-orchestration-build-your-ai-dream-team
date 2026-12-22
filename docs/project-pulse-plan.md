# Project Pulse implementation plan

## Goal

Build Mona's lightweight, static Project Pulse dashboard so contributors can scan active projects, owners, status, recent activity, priority or risk, and a short summary. Use the requirements in [the dashboard brief](../.github/project-pulse-brief.md). Keep the implementation focused on the four assigned app/run files; do not add a framework or build system.

## Ownership and file assignments

| File | Owner | Deliverable |
| --- | --- | --- |
| `app/index.html` | Coder | Semantic page titled **Project Pulse**. Load `styles.css` and `project-data.json`, and render one visible `.project-card` per project, including every required field and its contributor-friendly summary. Use stable classes such as `.dashboard` and `.project-card` so markup and styling integrate cleanly. |
| `app/styles.css` | Designer | Polished responsive dashboard styling, including clear hierarchy, readable spacing and typography, visible status badges, distinct priority treatment, card rounding and shadows. Style the agreed markup hooks; preserve readable contrast and make status understandable without color alone. |
| `app/project-data.json` | Coder | Valid JSON with a top-level `projects` array. Each representative project record has `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary`; use contributor-friendly values and enough sample projects to demonstrate the dashboard. |
| `.vscode/launch.json` | Coder | Strict JSON defining **Run Project Pulse Dashboard**. Serve the `app/` directory with `python3 -m http.server 5500` (working directory `${workspaceFolder}/app`) and use `serverReadyAction` to open `http://localhost:%s/index.html`, not the directory root. |

The app files do not exist yet. Preserve unrelated workspace configuration, including `.vscode/tasks.json`.

## Ordered phases and dependencies

1. **Orchestrator/Planner — confirm the contract.** Orchestrator asks Planner to ground the implementation in the brief, confirm this plan's file ownership, and give Designer and Coder the shared data fields and CSS hooks. Planner does not edit app files. This plan is the handoff; report any conflict with the brief to Orchestrator before implementation.
2. **Parallel preparation — separate files, fixed interface.**
   - Designer creates `app/styles.css` against the agreed hooks and dashboard requirements.
   - Coder creates `app/project-data.json` and `.vscode/launch.json` to the specifications above.
   These tasks can run in parallel: the brief fixes the schema and the class-name contract, and the file scopes do not overlap. Neither task should change `app/index.html`.
3. **Sequential integration — Coder creates `app/index.html`.** Start after the data schema and styling hooks are agreed (and preferably after the parallel deliverables are ready). Connect the page to the JSON and stylesheet, render project records, and provide a clear loading, empty, or data-load error state. This depends on the data contract and markup hooks; integrating earlier risks mismatched field names or selectors.
4. **Sequential integrated validation — Orchestrator with Coder and Designer.** Check the four deliverables together, launch the dashboard, collect Designer's accessibility/visual review and Coder's run results, and resolve any integration defects within assigned files before handoff. This must follow implementation because it depends on the complete page and launch setup.

Do not parallelize edits to a shared file. If the agreed selectors or data fields change, Orchestrator updates the interface contract first and reorders dependent work rather than allowing competing edits.

## Responsibilities and dependencies

- **Planner:** Research the repository brief and existing structure; keep the plan actionable, ordered, and explicit about dependencies and ownership. No implementation.
- **Designer:** Own `app/styles.css`; define or advise the layout, information hierarchy, responsive behavior, accessibility, and status/priority presentation. Coordinate markup hooks with Coder before styling against them; do not edit Coder-owned files unless Orchestrator explicitly reassigns ownership.
- **Coder:** Own `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`; implement page/data integration and the runnable preview. Keep `launch.json` strict JSON and scoped to the `app/` directory.
- **Orchestrator:** Request the Planner handoff first, assign these non-overlapping scopes, manage the interface agreement and phase gates, then verify the integrated app and report the outcome.

The key dependencies are: agreed field names and class hooks before independent work; the JSON schema and Designer's hooks before page integration; and all four files before browser/run validation. The launch configuration can be authored independently of the page, but its final behavior can only be verified once the page exists.

## Validation expectations

**Plan and file-contract checks**

- Confirm all four assigned paths and their owners match this plan.
- Confirm `app/project-data.json` has a top-level `projects` array and every record has the five specified properties plus a contributor-friendly `summary`.
- Confirm the page references `styles.css` and `project-data.json`, uses the exact title **Project Pulse**, and renders the data fields into project cards.
- Confirm `launch.json` is valid strict JSON and names the configuration **Run Project Pulse Dashboard**.

**Integrated behavior and presentation**

- Run `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json`; both must pass.
- Select **Run Project Pulse Dashboard** in VS Code and start it. Confirm the preview opens `http://localhost:5500/index.html` and shows the dashboard, not a directory listing; stop the server after checking.
- Check multiple project cards show name, owner, status, recent activity, and priority. Confirm loading, empty-data, and failed-data-load states are understandable.
- Review the layout at a narrow/mobile width and a desktop width. Check keyboard navigation, semantic headings/labels, readable contrast, and that status/priority remain clear without color alone.
- Have Orchestrator verify that the final files agree on selectors, fields, paths, and launch behavior; Coder reports command/browser results and Designer reports visual/accessibility findings.

## Assumptions and open questions

- This is a static, local preview; there is no backend, persistence, authentication, or framework requirement.
- The brief names five required data properties and separately asks for a short contributor-friendly summary. This plan treats `summary` as an additional property and expects it to be displayed.
- The launch setup assumes Python 3 is available in the Codespace and VS Code can launch a Python debug configuration with `serverReadyAction`. If the Python debugger is unavailable, Orchestrator should surface that dependency and agree on an alternative before changing the requested launch behavior.
