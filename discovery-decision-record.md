# Discovery Decision Record — Interactive Portfolio

Status: **Owner-approved — Discovery complete**

## Purpose and authority

This record covers only the planning leaf `[Discovery] Confirm portfolio content, visual direction, and technical boundaries` from `portfolio-milestone.md`. That milestone is the project plan. Its constraints are treated as acceptance criteria: this record does not authorize implementation, dependency or architecture selection, publishing, personal data, or use of assets whose rights are unconfirmed.

## Proposed experience map

| Scene item | Destination | Development content | Direct entry and return |
| --- | --- | --- | --- |
| Laptop | Projects | MOCK project cards only | Declared `projects` section route; return to scene |
| Notebook | About | MOCK biography and highlights only | Declared `about` section route; return to scene |
| Phone | Contact | MOCK contact channels only; no real details | Declared `contact` section route; return to scene |
| ID | Credentials | MOCK credential entries only | Declared `credentials` section route; return to scene |

Every destination also needs an equivalent persistent, semantic menu. No section depends on scrolling or pointer-only input. Unknown section slugs must fall back safely.

## Visual reference inventory

The supplied files indicate a pastel pixel-art garden scene with cherry blossoms, grass, and flowers. `landscape with all items and character.jpg` is a combined composition reference; `landscape.jpg` is the scene without foreground objects; `landscape with character shadow.jpg` is another composition candidate; `character.png` is a separate character candidate; `laptop.png`, `notebookk.png`, `phone.png`, and `idpixel.png` are separate object candidates. These are owner-supplied references. The portfolio owner approved the supplied visual direction and character for this project on 2026-12-05. The supplied folder does not include asset creation provenance or third-party license terms; record those in the asset manifest before public release. Asset selection, cropping, and responsive composition remain open.

## MOCK content contracts for owner review

Over-limit or malformed records are rejected from rendering with a stable diagnostic; strings are not silently truncated. Optional missing fields are omitted or rendered using a neutral MOCK fallback. The portfolio owner approved these limits on 2026-12-05.

- **About:** required `heading` (1–80 chars) and `summary` (1–600); optional `highlights` (0–6 strings, each 1–160 chars).
- **Projects:** 0–8 entries. Each has required `slug` (lowercase letters, digits, and hyphens; 1–64), `title` (1–100), and `summary` (1–500); optional `role` (1–100), `technologies` (0–8 labels, each 1–32), and `url` (HTTPS only, at most 2,048 characters). Invalid entries are excluded; project links must not use unsafe schemes.
- **Contact:** 0–4 MOCK channels from `email`, `linkedin`, and `website`; each has a required `label` (1–40) and a `value` (1–2,048). No real contact value is permitted until the owner approves it. Invalid channels are excluded.
- **Credentials:** 0–12 entries. Each has required `title` (1–120) and `issuer` (1–120); optional `date` (1–32) and HTTPS `url` (at most 2,048). Invalid entries are excluded.
- All visible labels and fallback strings are bounded to 120 characters. Missing optional text is omitted or replaced by a neutral MOCK label; no blank interactive name is allowed.

These contracts describe placeholder data only. They do not approve biography, projects, contact details, credentials, or public claims.

## Technical and operational boundaries

- React is the planned application framework; the build tool, routing/state boundary, browser support, and dependencies remain engineer decisions and are not selected here.
- No dependencies, shared configuration, hosting, analytics, external services, or deployment behavior are changed by this Discovery record.
- Rollback: restore the previous published site/deployment. No published portfolio is identified in the supplied folder; confirm the concrete prior deployment or commit to restore before release.
- Rollback owner: portfolio owner/maintainer, GitHub account `sulafjudah`.
- Failure signal: a preview smoke check cannot load the scene or any declared section route, or an asset/content validation error prevents a usable view. Diagnostic event names and preview checks must be agreed before release.
- No public release or real personal data without owner approval. Reduced-motion, keyboard, assistive-technology, and responsive behavior remain required acceptance criteria.

## Owner review checklist — approved 2026-12-05

- [x] Approve the four section/object mappings and persistent menu requirement.
- [x] Approve the MOCK content contracts and limits above.
- [x] Approve the supplied visual references and character direction; source recorded as owner-supplied, with detailed provenance/license evidence to be added to the asset manifest before public release.
- [x] Confirm rollback owner (`sulafjudah`) and failure signal.
- [x] Confirm the technical boundary: engineering decisions are recorded before Foundation work; no architecture/dependency choice is made by Discovery.

## Discovery DoD status

- Behaviour map: approved by the portfolio owner.
- Owner review checklist: approved by the portfolio owner on 2026-12-05.
- Build/format/lint: not applicable to this planning-only leaf; no application code changed.
- Input shapes, limits, and over-limit rules: approved by the portfolio owner.
- Off switch/alarm: rollback procedure, owner (`sulafjudah`), and failure signal identified; confirm the concrete rollback target before release.
- Docs updated in repository: **satisfied**. This approved record is committed to the `workflow` branch as `discovery-decision-record.md`.

## Proof / replay

Reviewer verifies that each of the four objects maps to exactly one declared destination, checks each pending approval above, and confirms no real personal content or implementation decisions were added. Discovery is complete: the owner approved the record on 2026-12-05 and it is present in the repository.

