# Portfolio Website Milestone: Explore the Portfolio

## Brief (Micro Development)

- **Goal:** Plan a React portfolio whose main screen is a compact, shiny energy themed environment. A character representing the portfolio owner appears with a laptop, notebook, phone, and ID; selecting each object opens its related portfolio section.
- **Context:** The repository is currently an empty portfolio scaffold with a README. The milestone covers a first usable portfolio experience and its content, interaction, accessibility, and release readiness.
- **Limits:** This is a planning artifact; no implementation, real personal data, credentials, deployment changes, or framework/dependency choices are authorized by this plan. The engineer owns architecture, asset choices/licensing, content approval, and any shared configuration. Use MOCK content in development.
- **Output:** One milestone with epics and leaf issues, each with the Git Workflow issue template and explicit DoD. Keep vertical slices small enough to prove independently.
- **When to stop and ask:** Stop at decisions about visual identity likeness, personal content/contact details, asset licensing, architecture/dependencies, hosting, analytics, external services, or any change to shared configuration. Stop if a proposed leaf spans multiple independent outcomes.

## Milestone outcome

A visitor can explore the portfolio from one responsive interactive scene, reach every section without relying on scrolling, use an equivalent accessible navigation path, and return to the scene. Sections: Projects (laptop), About (notebook), Contact (phone), and Credentials (ID). The character and energy wallpaper establish the visual identity.

## Epics and leaf issues

### Epic 1 — [Epic] Build the interactive portfolio environment

#### [Discovery] Confirm portfolio content, visual direction, and technical boundaries
Part of Epic 1

## Goal
Approve the section content map, visual references, character direction, and project boundaries before implementation.

## Context
This is the first decision leaf because the repository currently contains no React application or product specification.

## Scope / limits
Produce a decision record only. Do not add dependencies, select licensed assets, or publish personal details without owner approval.

## Definition of Done
- [ ] Behaviour: inventory sections and map scene objects to destinations.
- [ ] Tests: owner review checklist confirms scope and content placeholders.
- [ ] Build, format and lint checks clean (not applicable to this planning-only leaf; record decisions instead).
- [ ] Inputs have shape, limit and over-limit rule (content fields are documented with maximum lengths and reject/flag behavior).
- [ ] Off switch / alarm (document rollback to previous published site; identify owner and failure signal).
- [ ] Docs updated (decision record and approved content map are in the repository).

## Proof (replay)
Reviewer follows the content map and decision record; verify each section has one destination and each open decision has an owner.

#### [Foundation] Scaffold the React portfolio application
Part of Epic 1

## Goal
Create the React app shell and establish a repeatable local build and quality-check path.

## Context
Repository currently has no application source; this is the minimum foundation for the remaining UI leaves.

## Scope / limits
Engineer decides build tool, routing approach, supported browsers, and shared configuration before work starts. No unrelated dependencies.

## Definition of Done
- [ ] Behaviour: app renders a stable entry screen and section route/shell.
- [ ] Tests: a documented smoke check verifies app startup and route fallback.
- [ ] Build, format and lint checks clean.
- [ ] Inputs have shape, limit and over-limit rule (environment/config values are validated; invalid values fail clearly).
- [ ] Off switch / alarm (rollback to prior commit/deploy is documented; startup errors have a stable diagnostic).
- [ ] Docs updated (setup and exact check commands).

## Proof (replay)
Reviewer runs the documented install, development, build, and lint commands from a clean checkout; expected result is successful startup and production build.

#### [Scene] Create the responsive energy wallpaper and character landing scene
Part of Epic 1

## Goal
Render a polished landing scene with energy wallpaper and a character plus laptop, notebook, phone, and ID.

## Context
The scene is the primary navigation surface and visual identity of the portfolio.

## Scope / limits
Use approved or original assets only; no unapproved real personal information. Mobile, reduced-motion, and low-power behavior are in scope.

## Definition of Done
- [ ] Behaviour: scene composition remains legible at phone, tablet, and desktop widths.
- [ ] Tests: screenshot/responsive review at defined viewports; reduced-motion review.
- [ ] Build, format and lint checks clean.
- [ ] Inputs have shape, limit and over-limit rule (asset dimensions/formats and text lengths are documented; invalid assets/content are rejected or use a safe fallback).
- [ ] Off switch / alarm (static-site rollback to prior deploy; rendering errors produce stable diagnostics).
- [ ] Docs updated (asset sources, licensing, and replacement instructions).

## Proof (replay)
Reviewer follows the asset manifest and viewport checklist using MOCK content; expected result: no clipped controls or unreadable labels.

#### [Navigation] Connect scene objects to portfolio sections
Part of Epic 1

## Goal
Make each scene object a reliable, keyboard-accessible entry point to its related section.

## Context
Laptop → Projects; notebook → About; phone → Contact; ID → Credentials. Provide a persistent equivalent menu and return-to-scene action.

## Scope / limits
No pointer-only interactions, hidden destinations, or scroll-only navigation. Engineer approves routing/state boundary.

## Definition of Done
- [ ] Behaviour: each object opens the mapped section; back/return preserves a predictable route and focus.
- [ ] Tests: automated interaction checks for pointer, keyboard, back/forward, and direct section URLs.
- [ ] Build, format and lint checks clean.
- [ ] Inputs have shape, limit and over-limit rule (route identifiers allow only declared section slugs; unknown values show a safe not-found/fallback view).
- [ ] Off switch / alarm (navigation feature can be disabled by reverting to the prior deploy; route failures are logged with a stable event name).
- [ ] Docs updated (section/object map and route behavior).

## Proof (replay)
Reviewer runs the interaction suite and manually opens each section URL; expected destinations and return paths match the map.

#### [Accessibility] Provide accessible alternatives and motion-safe interaction
Part of Epic 1

## Goal
Ensure visitors can use every navigation and content path without depending on vision, pointer input, or animation.

## Context
The exploratory scene is visual, so semantic controls and an explicit section menu are needed as equivalent paths.

## Scope / limits
Apply semantic HTML, visible focus, accessible names, contrast, reduced motion, and screen-reader announcements. Do not claim conformance without an audit.

## Definition of Done
- [ ] Behaviour: all destinations are reachable with keyboard and assistive technology; focus is managed on section changes.
- [ ] Tests: automated accessibility checks plus keyboard and screen-reader spot checks.
- [ ] Build, format and lint checks clean.
- [ ] Inputs have shape, limit and over-limit rule (dynamic labels and content use bounded approved strings; missing text falls back safely).
- [ ] Off switch / alarm (motion can be disabled via OS preference; rollback to previous deploy documented).
- [ ] Docs updated (known limitations and manual accessibility replay steps).

## Proof (replay)
Reviewer follows the accessibility checklist and replays automated checks; expected output records findings and resolution status.

#### [Content] Add About, Projects, Contact, and Credentials section templates
Part of Epic 1

## Goal
Present concise portfolio content in four readable, direct-entry sections.

## Context
Content is delivered through scene navigation, and each section must also work as a direct URL.

## Scope / limits
Use MOCK placeholders until the owner approves biography, work samples, contact details, and credentials. Contact content must be explicitly approved.

## Definition of Done
- [ ] Behaviour: all four section templates render empty, populated, and missing optional content states.
- [ ] Tests: content-shape checks and section rendering tests pass.
- [ ] Build, format and lint checks clean.
- [ ] Inputs have shape, limit and over-limit rule (schema sets required/optional fields and max lengths; invalid items are rejected with a safe fallback and diagnostic).
- [ ] Off switch / alarm (bad content falls back to last known good local content; rollback documented).
- [ ] Docs updated (content schema, placeholder replacement guide, and project-link safety).

## Proof (replay)
Replay tests with the repository's MOCK content fixtures; expected result is all sections render and invalid entries are excluded safely.

#### [Release] Verify cross-device quality and prepare portfolio release
Part of Epic 1

## Goal
Complete a release-readiness pass for usability, performance, reliability, and rollback.

## Context
This is the final leaf after the scene and section experiences are integrated.

## Scope / limits
No deployment or publication without owner approval. Confirm target browsers, performance budget, and hosting behavior with the engineer.

## Definition of Done
- [ ] Behaviour: first-time visitors can discover every section and return to the scene across supported devices.
- [ ] Tests: end-to-end smoke, responsive review, accessibility checks, and production build pass.
- [ ] Build, format and lint checks clean.
- [ ] Inputs have shape, limit and over-limit rule (all content/assets/routes covered by declared contracts and fallback behavior).
- [ ] Off switch / alarm (owner, rollback procedure, and failure signal are documented and replayed in preview).
- [ ] Docs updated (release checklist, known limitations, and content update guide).

## Proof (replay)
Reviewer follows the release checklist against a preview build; attach command output and viewport/accessibility evidence before requesting G3.

## Epic body layout

### [Epic] Build the interactive portfolio environment

## Goal
Deliver an accessible, responsive React portfolio that visitors explore through a compact character-led scene, with direct access to Projects, About, Contact, and Credentials.

<!-- tracker:start -->
<!-- tracker:end -->

## Done means
- [ ] All child leaf issues are linked as GitHub sub-issues and meet their DoD.
- [ ] G1 build/tests/format/lint checks pass with replayable output.
- [ ] G2 separate critic review finds no unresolved security or boundary issues.
- [ ] G3 owner reviews every artifact and signs the record.
- [ ] Approved content and licensed assets are used; no secrets or unapproved personal data are tracked.
- [ ] Accessibility alternatives, reduced motion, responsive behavior, rollback, and failure diagnostics are verified.

## Risk now
- React scaffold and build tool are not present; engineer must choose the application boundaries and commands.
- Character likeness, visual direction, final work samples, credentials, and contact details require owner approval.
- Asset sources/licensing and hosting/rollback mechanism must be decided before implementation.

Branch: `workflow`. Workflow: micro-development-general + git-workflow-general. Tracker: run `.\\.github\\scripts\\Update-EpicTracker.ps1 -Repo sulafjudah/Portfolio -Epic <n>` after child issue/status changes.
