# Changelog

## [Unreleased]

### 2026-12-22

The rate limits follow the table Figma publishes now, and the skill opens a file session before its first call.

#### Fixed

- **The rate limits were out of date.** Critical Rule #2, `edge-cases.md` and the README gave tiers per minute and per day (Professional: 10 a minute, 200 a day). Figma's `rate-limits-access` page lists daily limits by seat: a Full seat has 5,000 calls on Professional, 7,500 on Organization and 10,000 on Enterprise; a Dev seat has 200, 200 and 600; View and Collab seats have 20 a month. All three places carry that table and the per-minute advice is gone. The reason for the validation ladder is stated for both seats: the daily cap on a Dev seat, and on a Full seat the weight of a screenshot that says nothing about a binding.

#### Added

- **A file session before the first call.** Where the Figma server offers `create_session`, the skill calls it with the file key and a task description before any file call, read-only work included, and passes the `sessionId` on.

### 2026-10-20

The touch-target check names the WCAG tier it measures, and the validator warns on text pairs between 3:1 and 4.5:1; `npm test` runs 77 checks over six fixtures.

#### Fixed

- **The touch-target check carried an AAA criterion under an AA label.** Module 3 called itself "WCAG 2.1 AA" and its 44×44 check "WCAG 2.5.5", which is Level AAA; WCAG 2.1 has no AA target-size criterion at all. `accessibility.md`, the script header and the README now name what runs: 1.4.3 and 2.4.7 at AA, target size against 2.5.8 (AA, 24×24, WCAG 2.2) and 2.5.5 (AAA, 44×44), and a font-size floor that is a house rule. The pass bar stays 44×44, stated as the stricter bar on purpose: a component measured alone cannot use the spacing exception of 2.5.8, and one shipped at the AA minimum leaves its consumers no headroom. The check is now "Touch target (WCAG 2.5.8 AA / 2.5.5 AAA)", its `details` name the tier reached, a `meetsAA` flag sits next to `width` and `height`, and the bar is one constant, `PASS_SIDE`. `component-spec.md` keeps 44×44 for new components and says what a smaller one needs. The report templates gain a Standard line (the client's or the law's WCAG version and level, or "not stated") and the tier next to the touch-target size. New fixture `touch-target-tiers` (44×44, 32×32, 48×20 and a non-interactive set), red against the old script.
- **The validator was silent on text pairs between 3:1 and 4.5:1.** SKILL.md and `token-taxonomy.md` promise every text-on-bg pair at 4.5:1, but `validate-design-system.js` warned only below 3:1, so a pair at 3.9:1 raised no issue and no count. Such a pair now warns in its own words: it fails 4.5:1 for normal text and passes 3:1 at ≥ 24px or ≥ 18.66px bold, because a token pair carries no font size. The Phase 5 checklist names both bands. `contrast.failures` counts every pair below 4.5:1, split into `largeTextOnly` and `failAllSizes`; the below-3:1 wording is unchanged, and the 10-issue cap and the "+N more" line count both bands. New fixture `contrast-tiers`, red before the change. The `alias-with-opacity` key moves from 6 failures to 7: its link text on the Dark page background is 3.91:1.

### 2026-10-02

Descriptions, modes, and names that a second tool rewrites; one validator check; a formatter that writes `tokens.css`. `npm test`: 50 checks over four fixtures. The validator ran read-only on a live design-system file before and after the change, on the same page: the same 22 findings (0 errors, 21 warnings, 1 info) both times, and 0 collisions.

#### Added

- **Variable description template** (`references/build/variable-description-template.md`): PURPOSE, USAGE and CONSTRAINT in UPPERCASE plain text, under the component template's MCP format rules. A variable description had no template, so whatever an agent wrote went in, history included. Critical Rule #10 and Phase 2a point to it, and Rule #2's in-script read-back names `variable.description`.
- **Collision check after dash collapse** in `validate-design-system.js`. `--color--text-primary` and `--color-text--primary` are different CSS custom properties, so the exact duplicate check passes them, but a tool that collapses dashes or lowercases names on import keeps one token for both. Names that become equal after lowercasing and collapsing every run of dashes (a leading `--` kept) are an error naming each variable, and the groups come back as `codeSyntaxCollisions`, outside the capped issue list. The css / other / value tiers and the exact duplicate error are unchanged. New fixture `codesyntax-collisions`, baseline red before the check existed.
- **`scripts/export/formatTokensCSS.js`**: `tokens.css` from the exporter's JSON, in Node, with no dependencies. The mode strategy is a targets map (per collection and mode: a selector, a media query, both, or null). A default mode goes to `:root`; every other mode must be named or the formatter refuses, as it does on a non-CSS codeSyntax, one CSS name on two variables, a missing or ambiguous alias target, and an alpha token whose opacity did not resolve. `tests/run.js` can now feed one key entry's result into a Node module, so the formatter is tested on the exporter's real output. New fixture `platform-modes`, with a hand-composed expected `tokens.css` and two refusals.
- **Platform modes** in `token-taxonomy.md` and the `naming-conventions.md` mode table: one collection, the same names, a value per output platform (a web mode and a presentation mode of one typography collection), beside theme and responsive modes. A consumer outside an explicit-mode frame reads the collection's default mode.
- **Mode-divergent variables on shared styles** in `edge-cases.md`. Bound to a shared text style, such a variable changes every consumer outside an explicit-mode frame in one write. Audit each consumer's resolved mode read-only first (`getStyleConsumersAsync`, `resolvedVariableModes`), and treat styles bound this way as a frozen zone for scripts unless the owner names the step.
- **"Collections with platform modes"** in `code-export.md`: an attribute, a file per mode, or one mode exported and the other out of scope, chosen in Phase 1e. The three Light/Dark strategies are given as targets too.

#### Changed

- **A description is the spec, not a changelog.** The component template, Critical Rule #10 and inspect Module 6 say a description never carries dates, people's names, decision history, node ids, repo or file paths, scan notes or instance counts; that history belongs in the project's decision records and work logs. Notes the skill asks for (a Rule #3 exception, a slot decision) stay, written as the current rule. Module 6 flags history in an existing description and lists where each cut fragment belongs.
- **One codeSyntax dash form per project.** `naming-conventions.md`: the single-dash and the double-dash form are both valid CSS; the form is confirmed in Phase 1e and never mixed. Rule #5, Phase 1c and the Phase 5 checklist add uniqueness after dash collapse.
- **Phase 6 never writes `tokens.css` from prose.** 6d saves the exporter JSON, writes the targets map and runs the formatter; a wrong value is fixed in the variable, its codeSyntax or the targets map. Where Node cannot run, the output is the JSON, the targets map and the command. Phase 1e asks for the CSS strategy of every non-default mode when export is in scope.
- **Other design surfaces: names must survive the import.** Before pushing tokens into a second tool, run the collision check over that tool's normalization; after the push, read the names back and diff them 1:1 against the file. A name the import changed is a drift, fixed by renaming at the source, never by hand in the tool.

#### Fixed

- **The formatter command ran in the wrong folder.** Phase 6d and `code-export.md` said to run it from the skill folder, which holds neither the export and the targets map nor the project's `tokens.css`. It now runs from the project root with the script's path in front. Its first stderr line is the variable and collection count, to compare with the validator's stats.
- **A FLOAT with no unit scope came out unitless.** A FLOAT at `ALL_SCOPES`, at `[]`, or with no dimension, opacity or font-weight scope is now refused, with the variable and its scopes named: fix the scopes (Critical Rule #6) before Phase 6. New fixture `unscoped-float`.
- **`clamp()` was promised and never emitted.** Phase 2b, `token-taxonomy.md` and the mode table in `naming-conventions.md` now send the Mobile type mode to a media-query target, as `code-export.md` says.
- **The attribute strategy for platform modes** puts the attribute on the root element: on a container, an alias declared in `:root` keeps the value it resolved at the root.
- **Smaller fixes.** The exporter header names the formatter. The report template counts dash-collapse collisions and carries `codeSyntaxCollisions` in its JSON. A versioned component name sends the version to the release notes, not to the description. The history example in the description rules reads "previous version".

## 2.1.1 — 2026-09-22

Patch release. Guidance only: the semantic tier gains a home for values that are absent or provisional, so they stop borrowing a status hue. No script change.

### Added

- **A data-state group in the semantic tier of `token-taxonomy.md`.** Two products in a row needed a fill for a value that was never observed and one for a provisional value, and both reached for a status hue because the taxonomy offered nothing else. The Tier 2 table gains `color/data/{state}` (`not-observed`, `provisional`), and a paragraph under the status rule says what absence is not: a graphic fill only, never text, never summed as zero, never a status colour; provenance labels carry no colour at all; every status also carries a word, so removing colour removes nothing.

## 2.1.0 — 2026-09-17

Minor release. A Figma colour variable can now alias another colour variable **and** carry an opacity without detaching from the alias — the shape every semi-transparent token wants. Every reader in this repo tested two value shapes and returned `null` on the third, so the tokens written this way disappeared from the audits instead of failing them. All four scripts read it now, and the repo gains a fixed set that runs them in Node.

### Fixed

- **Alpha tokens resolved to `null` and dropped out silently.** `validate-design-system.js` tested `raw.type === "VARIABLE_ALIAS"` or `'r' in raw`; a value of the shape `{ color: <alias>, opacity: <percent> }` matched neither, so the variable resolved to nothing and its contrast pairs were skipped without a word. The tokens written that way are the disabled, ghost, overlay and scrim ones — the ones most likely to fail contrast. The resolver now branches on `raw.color` first, resolves the colour through the existing mode-matching (lifted into a shared helper), then the opacity — a percent, or an alias to a FLOAT variable holding one — and multiplies it into the aliased colour's own alpha.
- **Contrast was measured on translucent colours.** A ratio is defined on opaque colours, so the pass now composites the background over a white page base and the text over that background before measuring, and marks the entry `alphaComposited`. Both steps are the identity at `a = 1`: a file with no alpha token scores exactly as before, verified on a live design-system file (85 issues before and after, 72 / 12 / 1).
- **`exportTokensToCSS.js` wrote `[object Object]`.** The shape carries neither `type` nor `r`, so it fell through both object branches into the string branch and Phase 6 emitted a broken declaration. It now emits the alias entry it always did — `ref` kept — plus `opacity`, `opacityRef` when the percent is itself a token, and a ready `css` value: `color-mix(in srgb, var(--ref) N%, transparent)`. `color-mix` over relative colour syntax for browser support today; the comment names the alternative so the choice can be revisited in one place.
- **The raw-opacity warning had no remedy.** `audit-tokens.js` reported "raw opacity on bound fill" and the reference called it maybe intentional — true while a bound colour plus a typed opacity was the only way to express a tint. The warning now states the remedy and names the file's own token when one matches the colour and percent, filtered by the scope that makes it bindable in that place, so a `TEXT_FILL` token is not proposed for a rectangle.
- **Auto-fix bound opaque tokens over raw opacities.** `fixHardcodedToTokens.js` matched such a paint on colour alone and bound it at confidence 1.00, leaving the raw opacity in place to multiply with the token's. It now skips that paint when a matching alpha token exists and names it for a human to bind; alias-with-opacity values are explicitly excluded from distance matching rather than dropped by a side effect of the `'r' in candVal` test. Limit, stated in the script: matching reads each collection's default mode only, and no alpha token is ever bound automatically.

### Added

- **The fixed set — `npm test`, no dependencies.** `tests/run-script.js` wraps a script's text in an `AsyncFunction` and hands it a mock `figma` built from a JSON fixture, which is what makes these scripts testable at all: they end in a top-level `return` and read a global, so they cannot be imported. `tests/run.js` runs every script named in an answer key, compares the result field by field, and prints a fixture × check grid with one score line, non-zero exit on any FAIL. First fixture `alias-with-opacity` covers all five colour value shapes plus a component set with a bound fill at 10%, a bound stroke at 40% and an unbound fill: 23 checks, 9 green at baseline (the shapes that already worked), 23 after. Runs in 0.01s, so there is no reason to skip it. SKILL.md Phase 5 and the README say to run it before and after every script edit.
- **"Alpha tokens" in `token-taxonomy.md`.** The two value shapes with `setValueForMode` calls, the percent-not-alpha trap (`opacity: 10`, not `0.1`), aliasing instead of a fourth copy of the colour, a small Opacity group of FLOATs in Primitives scoped `["COLOR_OPACITY"]` (the picker Figma labels "Color variable opacity"; `["OPACITY"]` is the older layer-opacity scope), naming by role rather than by percent, compositing before any contrast claim, and the one CSS value per token. The scope table now has a row for each of the two opacity scopes.
- **The null-resolution trap in `edge-cases.md`.** The three value shapes side by side, why a reader that knows two fails quietly rather than loudly, and the note that the bundled typings and the REST docs do not describe the shape yet although `setValueForMode` accepts it and `resolveForConsumer` returns `a = opacity / 100`.
- **Critical Rule #3 says a tint is a token.** One sentence where binding is decided: a disabled, ghost, overlay or scrim value is an alias-with-opacity token, never a bound fill with a raw opacity typed on the paint.

## 2.0.4 — 2026-09-06

Patch release. Figma platform sync (rate-limit tiers, agent skills, text wrap), validator hardening, semantic-layer and responsive-type guidance, and a note on second design surfaces. Script changes were verified live on two design-system files of different sizes.

### Fixed

- **Rate limit was wrong for most users.** Critical Rule #2 and `edge-cases.md` said "~15 calls/min". Figma's published tiers: Professional Full/Dev seat **10/min and 200/day**; Organization 15/min, 200/day; Enterprise 20/min, 600/day; Starter 20/month; View/Collab 6/month. The **daily** cap was never mentioned and is the one that ends an inspect run. Now stated per tier in Rule #2, `edge-cases.md`, `inspect/overview.md` and the README prerequisites, with `whoami` as the way to learn the tier.
- **Scripts looped page switches.** `validate-design-system.js`, `inventory.js` and `audit-detached.js` called `loadAllPagesAsync()` or looped `setCurrentPageAsync` over every page — the `use_figma` runtime forbids the former and reloads the file on every iteration of the latter. All three are now **page-scoped**: they scan `PAGE_ID` when defined, else the current page, and return `scannedPage` / `otherPages` so the caller fans out one call per page in a single message. Variables and styles stay file-level. `inspect/overview.md` documents the fan-out; the module table marks the affected modules.
- **Sync `figma.getNodeById()`** in six scripts replaced by `await figma.getNodeByIdAsync()` — the sync lookup is not part of the dynamic-page API the runtime exposes, and the async form reaches nodes on pages that are not current.
- **Validator errored on flat domain-based architecture** ("Missing Primitives collection") although SKILL.md Phase 2a declares Colors / Spacing / Radius / Typography collections valid. Now an info line when ≥2 domain collections exist.

### Added

- **Empty-scope detection.** `scopes: []` makes a variable invisible in every property picker, so designers hand-paste hex into frames; a file with 46 primitives all empty-scoped passed the ALL_SCOPES check. Validator error; Rule #6, Phase 1c, Phase 5 and the report template updated.
- **codeSyntax.WEB quality, not just presence.** Three tiers in the validator: a CSS custom property in either spelling (`--name` / `var(--name)`) is what Phase 6 needs; another documented convention (`$token`, bare `token-name`) is reported as info; a **value** (`1rem`, `#fff`, `400`, `Regular`) is an error. **Duplicate names** across variables are an error on the bare name (six semantic roles sharing one primitive's CSS name; two font-family tokens sharing `--font-primary`). Critical Rule #5, Phase 1c, Phase 5 and the report template updated. Under presence-only checks one library validated with 0 errors; under these checks it reported 89, all real.
- **Text wrap (Figma, Aug 2026)** — `Balance` / `Pretty` on text layers, styles and paragraphs. Phase 2b now says to decide it per text style and warns that it does not survive PPTX / Slides export. Plugin API property not yet documented in `figma-use`; set in the UI or verify against the typings first.
- **Uppercase via `textCase`, never typed capitals** — Phase 3 specimen guidance; a restyle should never require retyping.
- **Publish reminder** in Phase 5 for published libraries: consumer files keep old scopes, names and bindings until the update is accepted.
- **Edge cases:** `componentPropertyDefinitions` owner narrowing (figma-use Rule #18); fill/stroke binds on TEXT nodes do not need the font loaded when the agent's machine lacks it; internally inconsistent MCP reads (phantom nodes) are bad reads, not bad files; desktop Dev Mode MCP as the read-only fallback when remote auth fails; downstream regeneration + publish after a taxonomy rename.
- **Phase 2c — Semantic layer completeness checklist.** Enumerates the full role surface (bg / text / border / interactive / status / accent) and makes **status** explicitly mandatory for app UIs. Adds a rule for palettes with no status hue: surface the gap and propose a functional, AA-checked status ramp rather than silently skipping or forcing a brand colour into `error`. Before this, the build flow (Phase 2 / 4) never mentioned status; it lived only in `token-taxonomy.md` tables.
- **Phase 2b — responsive / fluid type via collection modes.** Documents modelling `Desktop` / `Mobile` as two modes on the Typography collection (each token carries a per-mode value = `clamp()` endpoints), previewing mobile with `setExplicitVariableModeForCollection`. The taxonomy previously only knew Light / Dark modes.
- **Phase 3 — foundations specimen anatomy.** Concrete colour-card spec (swatch + name + `--token` + HEX, role-grouped, luminance-based border for light swatches) and a Desktop / Mobile type-specimen layout. Phase 3 previously said only "rendered swatches".
- **`token-taxonomy.md` — status-colour guidance + responsive-type-modes note** mirroring the above.
- **"Other design surfaces" section in SKILL.md.** Rules for the case where screens are drawn in a second canvas tool with its own token store: the tokens file stays the source of truth; the tool's tokens are created from the file through its token API; before any hand-off the tool's token list is read back and diffed against the file (colors, spacing, radius 1:1; line-height drift recorded, not fixed); a token that exists only in the tool is an invented rule and needs a decision; inspect mode's semantic-role coverage applies to a design-system document as it does to a Figma library.

### Removed

- **`BACKLOG.md`** — planning notes moved out of the repository. Unshipped ideas are tracked privately.

## 2.0.3 — 2026-05-27

Patch release. Three small additions. **No changes to behavioural Critical Rules** — original Rule #1 (one component per `use_figma` call) and the slot/description/detach rules are unchanged. Only adds a project-overrides loader, loosens one validation cadence rule that the rate limit was hurting in practice, and moves examples + edge cases into reference files so they don't load on every session.

### Added

- **Phase 1d — project overrides loader.** Skill now checks `<projectRoot>/.claude/rules/design-system.md`, `<projectRoot>/.claude/rules/component-build-rules.md`, and `<projectRoot>/CLAUDE.md` ("Design System" / "Components — Build Rules" sections) on entry. Loads them as **extensions** (not replacements) of this skill's Critical Rules. Surfaces the loaded path to the user in one line. **Why:** without the loader, the skill grades component descriptions against its own generic template (PURPOSE / BEHAVIOR / COMPOSITION / USAGE / CODE GENERATION NOTES) even when the project has documented different conventions, and flags compliant descriptions as incomplete for sections the team does not use.

### Changed

- **Critical Rule #2 — validation depth ladder.** Old rule: `get_metadata + get_screenshot` after every mutation. New rule: structural changes (variants, auto-layout, properties, `swapComponent`) → external `get_metadata + get_screenshot`; binding / description / codeSyntax / scope / rename changes → verify INSIDE the same script via property reads; end-of-batch → one screenshot for visual sanity. **Why:** `get_screenshot` is the heaviest call and Figma MCP rate-limits it (the "~15 calls/min" figure this release used is superseded by the per-tier limits in 2.0.4); matching depth to risk frees that budget for the structural changes that actually need visual verification. Same audit correctness on a 3-CS Tabs family with 1 fewer `use_figma` call.

### Moved (no behaviour change)

- **Examples 2–8 → `references/examples.md`.** SKILL.md keeps a single inline example for the inspect mode; the other seven (full build, slot retrofit, narrow-scope inspect, end-to-end Phase 6, code-export-only, etc.) load on demand.
- **15 «Common edge cases» entries → `references/edge-cases.md`.** Plus 3 new entries: description round-trip encoding (`setB.description = setA.description` double-encodes `&`), Figma MCP rate-limit symptoms, and the override-vs-Critical-Rule conflict precedence.
- **Net effect on SKILL.md:** 540 lines → ~430 lines. Saves ~5–10k tokens per session entry.

### Not in this release (insufficient evidence)

- **Touch-up workflow path** — a faster path for single-binding tweaks / description fixes.
- **Loosen Critical Rule #1 to allow idempotent batches** — safe batch operations (binding the same variable across N nodes, codeSyntax pass, descriptions across a CS family) sharing one `use_figma` call.
- **"If you read nothing else" compact reference** at the end of SKILL.md.

## 2.0.1 — 2026-04-28

Patch release. Bug fixes surfaced by the first end-to-end inspect on a real production design system (~65 component sets, ~500 variants). No API changes; reports become accurate where v2.0.0 either crashed, over-flagged, or scored 0% on industry-correct components.

### Fixed

- **`audit-tokens.js` — type guards on TEXT/GROUP/etc. nodes.** Figma's Plugin API throws (rather than returns `undefined`) when `layoutMode`, `cornerRadius`, or `fills` are read on incompatible node types. The previous truthy guards evaluated the property access first and crashed. Added `LAYOUT_TYPES` / `RADIUS_TYPES` / `PAINT_TYPES` membership checks at each branch — the script now runs through component sets that contain TEXT or GROUP nodes (i.e. anything with labels, which is every real DS).
- **`audit-detached.js` — switched from name matching to `detachedInfo` API.** Previous heuristic flagged any FRAME whose name matched a known component, producing ~90% false positives on documentation/spec frames named after components ("Title", "Link", "Arrow"). Now uses `node.detachedInfo` — the canonical Plugin API property that Figma sets only on frames that were actually detached from instances. Resolves the original component name where possible (local `id` or library `key`).
- **`audit-states.js` — longest-match archetype detection.** Object-key iteration order made "Radio Button" match `button` first, leading to a false `Pressed` requirement (radios don't have Pressed in any industry DS). Now collects all matching keys and picks the longest, so multi-word archetypes (`radio button`, `inline link`, `icon button`, `toggle switch`, `text field`, `date picker`) win over single-word fallbacks.
- **`audit-states.js` — binary-state archetypes no longer score 0%.** Toggle, Checkbox, Radio have two state dimensions (binary on/off + interaction Default/Hover/Disabled), per Material, Apple HIG, Polaris, IBM Carbon. Expected-state lists now include both axes (`Off`/`On`, `Unchecked`/`Checked`/`Indeterminate`, `Unselected`/`Selected`) so a DS that correctly models the binary axis is no longer falsely flagged. Quick fix; proper multi-dimensional scoring deferred to v2.1.
- **`audit-states.js` — static archetypes treated as N/A instead of 0%.** Tooltip, Spinner, Loader, Image, Video, Logo, Pagination, Breadcrumbs, Badge, Avatar, Divider don't have interactive states by design (per Material/Polaris/Carbon — state for pagination/breadcrumbs lives in nested items). Added `NO_STATE_REQUIRED` set; these archetypes now return 100% with an explanatory note. Tabs are explicitly NOT in this set — flagging tabs without state remains correct.
- **`audit-states.js` — accept plural `States` as state property name.** Singular `State` is canonical (Figma's official guidance, every major DS). Plural is recognized for real-world tolerance only.
- **`inventory.js` and `audit-detached.js` — removed `loadAllPagesAsync` calls.** The MCP Plugin API doesn't expose this method. Per-page iteration with `setCurrentPageAsync` already loads page content as needed; the dead guard was misleading future maintainers.

### Why these and not other audit findings

The first real-world test surfaced ~30 distinct findings. Categorized as:

1. **Real bugs** (above) — fixed.
2. **Architectural gaps** — multi-dimensional state modeling for binary archetypes is patched here permissively; the proper multi-axis fix lands in v2.1.
3. **Correct flags on a non-standard DS** — components legitimately missing Focused (WCAG 2.1 AA 2.4.7), Tabs without State, etc. Skill behavior unchanged.

## 2.0.0 — 2026-04-28

Major release. The skill was renamed from `generate-design-system` to `work-with-design-systems` and now covers both inspecting (read-only audits) and building. The previous audit functionality (formerly planned as a separate `audit-design-system` skill) is now an integrated mode. Build mode optionally extends to a new Phase 6 — sync to code — that generates `tokens.css`, AI rules, and audit script for the user's codebase.

### Breaking change: skill renamed

The skill is now `work-with-design-systems`. The old name `generate-design-system` is no longer used.

### If you installed this skill before v2.0.0

The GitHub repo URL still works via redirect (old `generate-design-system` URL → new `work-with-design-systems`), so `git pull` continues to work. But to avoid the deprecation warning and stay aligned:

1. Update your git remote:
   ```bash
   cd path/to/your/local/clone
   git remote set-url origin https://github.com/natdexterra/work-with-design-systems.git
   ```

2. Rename your skill folder (Claude resolves skills by folder name):
   ```bash
   mv .claude/skills/generate-design-system .claude/skills/work-with-design-systems
   ```
   Or for global skills:
   ```bash
   mv ~/.claude/skills/generate-design-system ~/.claude/skills/work-with-design-systems
   ```

3. Update any references to `/generate-design-system` in your CLAUDE.md, scripts, or docs to `/work-with-design-systems`.

4. Pull the latest changes.

The skill description updates automatically once Claude reads the new SKILL.md.

### Added

#### Inspect mode (entirely new)

- **Six audit modules.** Token compliance (with severity tiers — errors and warnings), interactive states, WCAG 2.1 AA accessibility, detached instances, naming quality, component descriptions.
- **Weighted readiness scoring.** Per-component score 0–100 (states ×3, token errors ×2, token warnings ×0.6, accessibility ×1, naming ×0.5).
- **Three export formats.** Markdown report, JSON for programmatic use, AI prompt for direct input to code generators.
- **Six inspect scripts.** `scripts/inspect/inventory.js`, `audit-tokens.js` (with severity), `audit-states.js`, `audit-accessibility.js`, `audit-detached.js`, `audit-naming.js`. All read-only.
- **Mandatory pause after inspect.** Skill always stops with report and waits for explicit user decision before any build action.

#### Build mode additions

- **Phase 6 — Sync to code (optional, OFF by default).** New phase that exports `tokens.css` (three-layer indirection with Light/Dark strategies), AI rules file (`.claude/rules/design-system.md`, `.cursor/rules/design-system.mdc`, or scoped section in `AGENTS.md`), CI-ready Node.js audit script, and optional `specs/patterns/*.md` files. Closes the design-to-code loop end-to-end. Triggers only on explicit user request, accepted Phase 5 closing prompt, or upfront request like "build DS and generate tokens.css". Retrofit scenarios (slot retrofit, partial fixes) never trigger Phase 6.
- **Slots support (Critical Rule #9).** Compound components (Card, Modal, Dialog, ListItem, ReviewCard) use named slots instead of detach patterns. New Phase 4c "Slot decision" guides when to use variants vs booleans vs instance swap vs slots. New `references/build/slots-guide.md`.
- **Mandatory component descriptions (Critical Rule #10).** Every public component must have a PURPOSE/BEHAVIOR/COMPOSITION/USAGE/CODE NOTES description. Template in `references/build/component-description-template.md`.
- **No-detach rule (Critical Rule #11).** Explicit prohibition. If variation needed, use variant / boolean / instance swap / slot.
- **Patterns documentation (Phase 4d, optional).** Composition patterns (form layouts, page layouts, content flows) get their own page in Figma with annotated examples. New `references/build/patterns-guide.md`.
- **Story-to-variant parity check.** Phase 1b reads Storybook stories if present in codebase and flags mismatches between stories and Figma variants.
- **Auto-rename fallback in Phase 1c.** When generic layer names exceed 20% of layers in components, suggests Figma's built-in AI rename before manual work.
- **Fuzzy auto-fix for hardcoded values.** Optional build-mode operation that binds unbound fills, strokes, paddings, item spacing, and corner radii to existing variables using property-aware fuzzy matching (scope-filtered, similarity-scored, with a Semantic-layer preference boost). New `scripts/build/fixHardcodedToTokens.js` and `references/build/auto-fix-guide.md`. Confidence threshold (default 0.85) determines which bindings apply automatically vs are flagged for manual review. Triggers only when user explicitly requests "auto-fix" — never silently. Closes the inspect → build loop without forcing the user to decide every binding by hand.
- **Nested components inventory in descriptions.** Component descriptions now include a list of nested component instances (e.g., a Card that contains an Avatar and a Badge). Helps downstream AI tools reason about composition without traversing structure. Added to `references/build/component-description-template.md` as a dedicated section.
- **Property suggestions in Module 6 (inspect mode).** When generating component descriptions, the skill now reasons about missing component properties (variant vs boolean vs instance swap vs slot) and surfaces suggestions alongside the description. Catches cases like "two near-duplicate variants should be a State property" or "Body content varies between examples — should be a slot." Added as a new section in `references/inspect/component-descriptions.md`.

#### Code-side outputs (Phase 6)

- **`scripts/build/exportTokensToCSS.js`** — reads all variables and modes via Plugin API, returns structured JSON for `tokens.css` generation.
- **`references/build/code-export.md`** — full templates for: three-layer `tokens.css` with three Light/Dark strategies (`[data-theme]`, `@media (prefers-color-scheme)`, both), Node.js audit script with errors/warnings tiers, AI rules templates for Claude Code / Cursor / Codex, optional `specs/patterns/*.md` template.
- **Format detection in Phase 6a.** Auto-detects client by project structure (`.claude/` → Claude Code, `.cursor/` → Cursor, `AGENTS.md` → Codex).
- **Scoped output paths.** Never overwrites top-level `CLAUDE.md`, `AGENTS.md`, or full `.cursor/rules`. Writes to `.claude/rules/design-system.md`, `.cursor/rules/design-system.mdc`, or scoped section in `AGENTS.md` with explicit start/end markers.
- **Inline output fallback.** If running in environment without file write tools (Claude.ai web), Phase 6 outputs file contents in fenced code blocks with clear save-as headers.

#### Architecture

- **Two modes.** Inspect (read-only) and Build (write), with mandatory pause between them. Build optionally extends to Phase 6.
- **Subfolder structure.** `references/inspect/`, `references/build/`, `scripts/inspect/`, `scripts/build/`. Each mode loads only its own references and scripts.
- **Mode router in SKILL.md.** Auto-detects mode from request, asks if ambiguous, defaults to inspect-first when explicitly mixed.
- **New build workflow path: "Code export only."** For users with solid Figma DS who just want Phase 6 outputs.

### Changed

- **Renamed `references/audit-scripts.md`** (which previously contained all audit code as inline JS blocks) into individual `.js` files under `scripts/inspect/`. Old markdown file becomes overview-only documentation.
- **Renamed Phase 1c from "audit" to "quick health check".** Phase 1c is a fast sanity check during build mode, not a full audit. For comprehensive audits, switch to inspect mode.
- **Renamed workflow path "Audit only" to "Fix foundations only".** Matches the new scope split.
- **Updated description trigger list.** Now triggers on inspect keywords (audit, check, score, WCAG, find detached), build keywords (create, build, generate, sync, add slots), and Phase 6 keywords (export tokens, sync to code, generate CLAUDE.md).
- **Phase 4 component creation sequence.** Description writing is now an explicit step.
- **Examples expanded.** Added examples for inspect mode, inspect→build flow, slot retrofit, end-to-end build with Phase 6, code export only.
- **Module 1 (token compliance) now outputs errors and warnings separately.** Errors: unbound fills/strokes/spacing/radii. Warnings: raw opacity, blur, durations.
- **Existing build references moved to `references/build/`.** `token-taxonomy.md`, `component-spec.md`, `naming-conventions.md`, `framework-mappings.md` now live under the build subfolder. Git history preserved via `git mv`.
- **`scripts/validate-design-system.js` moved to `scripts/build/validate-design-system.js`.** Same content; only the path changed. Phase 5 still references it.
- **`component-spec.md` extended** with a "Slot decision" section covering compound components.
- **`naming-conventions.md` extended** with PascalCase slot names (Leading, Trailing, Header, Body, Footer, Actions) and pattern frame names (`P{section}.{number} {Name}`).
- **`framework-mappings.md` extended** with a Storybook stories detection section.

### Fixed

#### Audit scripts

- **Template literal spacing.** Removed extraneous spaces inside `${...}` and trailing spaces before closing backticks throughout all audit scripts.
- **Touch target check now finds Default variant correctly.** Was previously using `cs.children[0]`, which is not necessarily the Default variant. Now searches by `State=Default` with fallback.
- **Detached instances scanner restores currentPage.** Was leaving the user on the last scanned page. Now saves and restores `figma.currentPage`.
- **Inventory script restores currentPage.** Same fix as above for consistency.
- **fontWeight check uses fontName.style only.** Removed incorrect `textNode.fontWeight >= 700` check (Figma TEXT nodes don't have a `fontWeight` property — only `fontName.style`).
- **Token compliance dedupe key now includes value.** Two distinct hex values on the same logical layer no longer collapse to a single entry.
- **Focus indicator check is gated to interactive components.** For non-interactive types (Card, Badge, Avatar) the check is no longer added to the totals — it would always fail and skew the percentage.

### Notes

- Existing build workflows continue to work. The renaming and reorganization don't change build behavior.
- Phase 6 is opt-in only. If you don't want code export, you'll never see it — the skill stops at Phase 5 unless you explicitly request more.
- For files that don't have compound components or Storybook, most new content is advisory and won't change the workflow materially.
- The previous v1.3.1 release of `generate-design-system` remains accessible via git tag `v1.3.1` if you need to roll back.

---

## 1.3.1 — 2026-04-17

### Fixed

- **Duplicate primitive detection now groups by name domain.** `spacing/16` and `type/size/body` happen to share the numeric value 16 but are not duplicates. Cross-domain collisions (spacing × radius × type) no longer trigger warnings. Same-domain duplicates (e.g., two spacing variables with the same value) are still flagged. On a 138-variable test file this eliminated 6 false-positive warnings.
- **Scope-aware contrast pairing for inverse text tokens.** Text tokens matching `color/text/on-{surface}` are now tested only against background variables where `{surface}` appears as a name segment (e.g., `color/text/on-accent` × `color/bg/accent`, `color/bg/accent-subtle`). Pairing against unrelated surfaces like `color/bg/card` is skipped — these pairs are not design bugs, they're combinations that would never be used in practice. On the test file this eliminated 10 false-positive contrast failures. A new `contrast.skippedInverseMismatches` count is included in the output.
- **Foundations / Cover / Components page checks downgraded to info-level.** Product design files that don't follow library structure no longer receive warnings for missing documentation pages. The info-level output still surfaces when pages are absent, so teams building a library can still see the gap — it just doesn't inflate the warning count for product files.
- **`use_figma` compatibility.** The script is now structured as a named `runAudit()` async function with a top-level `return await runAudit()`. Under `use_figma`, which wraps scripts in an async context, this returns the audit report directly. No more need for agents to manually unwrap an IIFE or swap `closePlugin` calls. For standalone plugin usage, replace the final `return` with `runAudit().then((r) => figma.closePlugin(JSON.stringify(r)))`.
- **`figma.loadAllPagesAsync` fallback.** If the method is unavailable in the current API surface, the script falls back to iterating `figma.root.children` with `setCurrentPageAsync` per page. This was the adaptation Claude Code made manually during v1.3.0 testing — now it's built in.

### Changed

- **Added "info" severity level** to the audit output, in addition to "error" and "warning". Summary now reports errors, warnings, and info counts separately. Info items don't count against audit cleanliness.
- **SKILL.md and README.md cleaned up.** Removed references to four helper scripts (`createComponentWithVariants.js`, `bindVariablesToComponent.js`, `auditComponentBindings.js`, `validateCreation.js`) that were introduced as names in v1.2.0 text but never existed as files in the repo. Phase 4 workflow steps now describe what to do inline rather than pointing to non-existent files. The inline audit pattern from Phase 1c is now the single source for binding coverage checks. File structure tree in README corrected to show the one script that actually exists. Agents were already handling this correctly by writing ad-hoc scripts; the cleanup prevents confusion for new users reading the docs.
- **README gained two new "Design decisions" entries:** "Why scope-aware contrast pairing?" and "Why domain-grouped duplicate detection?" — documenting the rationale for the v1.3.1 audit logic changes.
- **SKILL.md gained one edge case:** "Inverse text tokens (color/text/on-{surface})" — explains the naming pattern the audit script recognizes and what happens when a token is named outside the pattern.

### Validated on

- A 138-variable design-system file (77 components, 6 component sets, 10 pages). Audit completed without errors. After v1.3.1 fixes, the previous 16 false-positive warnings (6 cross-domain duplicates, 10 inverse-surface contrast mismatches) are eliminated.

### Notes

No workflow changes. v1.3.1 is a bug-fix release on top of v1.3.0 — all added checks (WCAG contrast, codeSyntax coverage, TEXT property audit) continue to work as described, just with fewer false positives.

## 1.3.0 — 2026-04-17

### Added

- **WCAG AA contrast validation** in `validate-design-system.js`. Checks all `color/text/*` × `color/bg/*` pairs in both Light and Dark modes. Surfaces up to 10 worst failures as individual warnings; the full contrast matrix is returned in the script output under `contrast.worstLight` / `contrast.worstDark` for detailed review.
- **codeSyntax.WEB coverage check.** Flags variables missing a WEB code alias — these break `get_design_context` and the design-to-code bridge.
- **Duplicate primitive detection.** Flags primitive variables sharing identical raw values under different names (surfaces the "we have 4 variables that all resolve to `#0000FF`" case).
- **Mode parity check.** Flags variables that lack a value in any mode of their collection.
- **Text style binding audit.** Flags text styles without variable bindings on `fontSize`, `lineHeight`, `fontFamily`, or `fontWeight`. Respects Critical Rule #4 (v1.2.0) — text styles using percent line-heights that can't bind are not false-flagged as long as at least one other field is bound.
- **TEXT component property audit.** Flags text nodes inside components without `componentPropertyReferences.characters` (label overrides revert on component update). Skips nodes whose names start with `.` or `_` (private/decorative by convention) and strings of 2 or fewer characters (icons, glyphs).
- **Hardcoded stroke detection.** Mirrors hardcoded fill detection for `node.strokes`.
- **Alias resolution** for contrast checks, with mode-name preference across collections, loop-safe via a visited set, memoized for performance.
- **Positioning section in README** clarifying when to use this skill: it puts the system into Figma with full Plugin API rigor for teams where Figma is the canonical source of truth, as opposed to tools that extract a design system into their own prototyping environment.
- **WCAG contrast validation rationale** added to the "Design decisions" section in README.

### Changed

- **`validate-design-system.js` rewritten end-to-end.** All checks declared in SKILL.md Phase 1c are now implemented in the script. Previous versions covered roughly one third of the promised audit scope; the remainder was executed ad-hoc by the agent.
- **`figma.loadAllPagesAsync()` called before iteration.** Required for dynamic-page mode used by the Figma MCP server.
- **Component walking switched to `page.findAllWithCriteria({ types: ['COMPONENT', 'COMPONENT_SET'] })`.** Faster than full-tree recursion, and correctly scopes hardcoded-color checks to component trees. Removes false positives from documentation frames on Foundations pages that intentionally use literal colors (swatches, specimens).
- **Hardcoded fill detection now actually works.** The previous check inspected `node.fills[i].boundVariables` as an object with `Object.keys().length === 0` condition on the wrong node types (`COMPONENT` and `INSTANCE` roots, which rarely have direct fills). The new check inspects each paint via `paint.boundVariables.color` with a fallback to node-level `node.boundVariables.fills[idx]`, across all fillable node types (`RECTANGLE`, `FRAME`, `TEXT`, `VECTOR`, `ELLIPSE`, and others).
- **Missing "Semantic" collection downgraded from error to warning.** Aligns with v1.2.0 flexible architecture — flat domain-based collections (Colors, Spacing, Radius) are valid for single-brand systems and existing file rebuilds.
- **Hardcoded detection scope limited to colors.** Per Critical Rule #3 in v1.2.0, component-specific pixel dimensions outside the spacing scale are acceptable. The script flags unbound color fills and strokes only, not unbound spacing or radius values.
- **Issue cap raised from 50 to 100** to accommodate new check categories.

### Fixed

- **`figma.getLocalTextStyles()` → `getLocalTextStylesAsync()`**, and same for `getLocalEffectStyles()`. The sync versions throw in dynamic-page mode used by the MCP server.
- **Invisible fills and strokes** (`visible: false`, or `opacity: 0` on fills) no longer false-flagged as hardcoded.
- **Fills/strokes check now walks internal nodes**, not just the component root. Previously most hardcoded fills and strokes lived on internal `RECTANGLE` and `FRAME` nodes and were silently skipped.

### Notes

Version bumped to 1.3.0 reflecting broadened audit scope and the addition of accessibility validation. No breaking changes to SKILL.md workflow — the script is still invoked the same way in Phase 1c and Phase 5a.

## 1.2.0 — 2026-04-06

### Changed

- **Reframed skill description and positioning.** The skill now clearly communicates that it works for extending existing files (not just building from scratch). This fixes the primary issue where agents didn't load the skill when variables already existed.
- **Added "Extend" workflow path.** When foundations exist, agents can skip Phases 2-3 and go directly to components. The mandatory sequential phases are now three paths: Full build, Extend, Audit only.
- **3-tier token architecture is now a recommendation, not a requirement.** Flat domain-based collections (Colors, Spacing, Radius, Typography) are documented as equally valid for single-brand systems or rebuilds.
- **Relaxed "zero hardcoded values" rule.** Component-specific dimensions outside the spacing scale (e.g., 3px toggle track padding) are acceptable. Documented as Critical Rule #3.
- **Fixed-width page wrappers (996px).** All component pages now use consistent dimensions instead of AUTO width that shrinks to content.

### Added

- **Critical rules section.** Eight numbered rules at the top of Instructions covering: incremental work, validation before building, variable binding, lineHeight pixel gotcha, codeSyntax, scopes, TEXT property merge behavior, TEXT component properties.
- **lineHeight variable gotcha.** Documented that Figma variables interpret lineHeight as pixels, not percentages. Added conversion guidance.
- **TEXT property merge warning.** Documented that same-named TEXT properties merge across variants when using combineAsVariants.
- **Decision guide in Phase 1c.** After audit, the skill now recommends: build in place, new file, or hybrid path.
- **Reusable Page Title component.** Phase 3 now creates a shared Page Title component instead of manual frames per page.
- **Helper script references in Phase 4.** Workflow steps now point to specific scripts: createComponentWithVariants.js, bindVariablesToComponent.js, auditComponentBindings.js, validateCreation.js.
- **Audit script pattern.** Phase 1c now includes an inline binding audit script for checking variable coverage.
- **Supported inputs table in README.** Documents .md, .json, screenshots, URLs, verbal specs, codebases.
- **Compatibility section in README.** Lists confirmed and expected-to-work MCP clients.
- **Example 4 in SKILL.md.** "Variables exist, need components only" workflow.
- **Component numbering divergence.** Documented in Phase 1d and Common edge cases.

## 1.1.0 — 2026-03-31

### Added

- Phase 1c: Audit path for existing Figma files
- Component numbering convention (C{section}.{number} {Name})
- Spec wrapper frames with state/size labels
- TEXT component property requirement
- codeSyntax.WEB enforcement on all variables
- Page wrapper structure with consistent layout

### Changed

- Component list is now user-confirmed, not hardcoded
- File structure uses branded title headers per component page

## 1.0.0 — 2026-03-25

Initial release. Five-phase workflow: Discovery → Foundations → File Structure → Components → QA.
