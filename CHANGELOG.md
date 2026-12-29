# Changelog

All notable changes to the `product-on-purpose` marketplace **registry** are documented here. This tracks the registry's own version line (`metadata.version` in `.claude-plugin/marketplace.json`), which is independent of any listed plugin's version.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this registry adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- `AGENTS.md` and `standards/GOVERNANCE.md` no longer present the toolkit's tiers as current. The registry is asked to show a plugin's Standard version, and no longer its `tier`. Registry data unchanged.
- `repin-watch` now pushes its prepared branch and opens an **issue** carrying the checklist and a compare link, instead of opening the pull request itself. **This is a refusal, not a workaround.** Its first real run pushed cleanly and then failed with `GitHub Actions is not permitted to create or approve pull requests`, which is the repository setting `can_approve_pull_request_reviews`. GitHub bundles CREATE and APPROVE into that one toggle, so enabling it would let any workflow here approve a pull request. `main` requires no reviews today, so the approve half is inert, and that is exactly what makes enabling it the wrong trade: it would become a self-approval hole on the day someone adds a review requirement, silently, with nothing connecting the two changes. Pushing a branch needs only `contents: write` and costs one click. Job permissions drop `pull-requests: write` for `issues: write`. Registry data unchanged.
- Added `repin-watch`: a daily workflow and the portable `scripts/check-registry-pins.mjs` behind it, which compares every pinned member against that repository latest GitHub release and opens the re-pin pull request when one is behind. **The prompting case:** `agent-skills-toolkit` GitHub-released v1.16.2 and v1.16.3 on 2026-08-25 and this registry was still pinned to v1.16.1 three days later, so fixes written for consumers of its reusable Action had reached them by no route at all. `validate-registry` would not have caught it and should not have, because it asks whether a pin is VALID and a pin to an older release is perfectly valid; **valid and current are different questions.** On its first real run the detector also found `product-lifecycle-templates` pinned at v0.3.1 against a released v0.4.0, which nobody had reported. It opens **one member per pull request** and **never merges**: the CONTRIBUTING.md Section 7 checklist rides in the PR body, because a member can ship a release this registry deliberately skips. A PR opened with the built-in `GITHUB_TOKEN` does not trigger this repository own workflows, so the job runs `validate-registry.mjs` against the edited tree itself before opening anything and says so in the body. Registry data unchanged.
- Upgraded `CONTRIBUTING.md` into the Standard-bound thin listing contract (clauses L1-L6, the re-pin checklist, and the enforcement ratchet), per `standards/GOVERNANCE.md` Section 2. Committed the program roadmap and convergence packet docs (written 2026-06-07) and queued the family conformance audit (`docs/internal/convergence/audit-plan.md`: one packet per member, writing-style-catalog first). Registry data unchanged.
- Ran the family conformance audits (2026-06-10): packets added for `agent-skills-toolkit` (audited @ `1fd44b7`, L1-L6 PASS, P0: 0), `thinking-framework-skills` (audited @ `d0b4a33`, L1-L6 PASS, P0: 0), and `pm-skills` (audited @ `ac0acfb`, P0: 2 - no `library.json`, embedded marketplace). Executed the `writing-style-catalog` convergence packet (its repo PR #19, open: `library.json` at tier universal / standard 0.11, skill slug canonicalized, embedded marketplace removed). Applied the audits' contract corrections to `CONTRIBUTING.md`: L2 scoped to machine-readable marketplace association (install docs are expected, not violations), L1 defers frontmatter law to the pinned Standard, L4 version agreement covers every emitted native manifest, L6 lineage note refreshed with the observed cross-member variance. Registry data unchanged.

### Fixed

- `repin-watch` no longer mistakes any issue that mentions a member for that member's open re-pin issue. Its skip step searched open issues for the branch name without quotes. GitHub splits an unquoted `repin/<name>` into separate words and matches any issue body that contains all of them. The open bug report about the watch, #117, names every member, so from 2026-10-05 to 2026-10-13 the watch logged `agent-skills-toolkit` as behind on nine daily runs and skipped each time; #120 re-pinned it by hand. The search now quotes the branch. Measured on 2026-10-14: the quoted search matches no open issue for any of the six members, and against closed issues it still finds every real re-pin issue (#98, #92 and #90 for `agent-skills-toolkit`, #88 for `product-lifecycle-templates`). This is the third defect recorded on #117; the other two are not fixed here. Registry data unchanged.

## [1.151.0] - 2026-12-29

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.30.1`** (`6bad1b0`) to **`v0.31.0`** (`7b610d8`).
  The release catches unresolved placeholders and unterminated guidance in the fill tools.
  The pin retains strict validation for this member.

## [1.150.0] - 2026-12-27

### Changed

- Re-pinned `critique-skills` from **`v0.4.1`** (`87b2d67`) to **`v0.4.2`** (`cee7125`).

  ```
  sha              87b2d67 -> cee7125
  entry version    0.4.1   -> 0.4.2
  metadata.version 1.149.0 -> 1.150.0
  ```

  A patch release on the member's side. The scripted HTML checks no longer raise five false alarms that ordinary
  pages set off, which moves `critique-accessibility` to 0.2.3 and `critique-usability` to 0.1.3, and the first-run
  pages now lead from install to a first critique. No criterion is added, and the listing description and the README
  row name no skill version, so neither moves. Applied with `check-registry-pins.mjs --apply critique-skills`, then
  this entry was rewritten by hand on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.149.0] - 2026-12-27

### Changed

- Re-pinned `agent-skills-toolkit` from **`v2.0.0`** (`b45d7b3`) to **`v2.0.1`** (`75efac0`).

  ```
  sha              b45d7b3 -> 75efac0
  entry version    2.0.0   -> 2.0.1
  metadata.version 1.148.0 -> 1.149.0
  ```

  This is a patch, named "fewer false alarms". Rule U11 (MCP servers) accepts the shapes of `.mcp.json` that Claude Code loads, and four more rules report fewer false alarms. A dead link in a folder no longer stops the commands, `gen-manifest` leaves out a missing field instead of writing `null`, and the GitHub Action sets its outputs when the check cannot start. No rule was added, and no rule became stricter.

## [1.148.0] - 2026-12-27

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.24.0`** (`b703d79`) to **`v2.0.0`** (`b45d7b3`).

  ```
  sha              b703d79 -> b45d7b3
  entry version    1.24.0  -> 2.0.0
  metadata.version 1.147.0 -> 1.148.0
  ```

  This is a major version, named "core rules for everyone". Every plugin is checked against the same 13 core rules, and a `tier` in `library.json` no longer chooses anything. The 22 house rules run when a plugin or the caller asks for them. No rule was added, and no rule became stricter. The release notes say which two kinds of plugin can fail now, and what replaces each command, option and report field that is gone.

## [1.147.0] - 2026-12-25

### Changed

- Re-pinned `pm-skills` from **`v2.36.0`** (`b9005a5`) to **`v2.36.1`** (`2e278cc`).

  ```
  sha              b9005a5 -> 2e278cc
  entry version    2.36.0  -> 2.36.1
  metadata.version 1.146.0 -> 1.147.0
  ```

  A patch release on the member's side: the plugin no longer declares a quality tier, and it runs the toolkit's core
  rules instead. No skill, command, sub-agent or hook changed, and the listing description and the README row do not
  move. The maintainer chose to build this patch from `v2.36.0` plus only that change, so the tagged commit is on the
  branch `release/v2.36.1` and not on the member's `main`. An install by this commit was tested before the tag was
  made. Released and re-pinned under the maintainer's approval of the plan that retires the tiers. `strict: true`
  preserved; no other member entry moves.

## [1.146.0] - 2026-12-25

### Changed

- Re-pinned `writing-style-catalog` from **`v0.15.0`** (`5ac3922`) to **`v0.15.1`** (`6650562`).

  ```
  sha              5ac3922 -> 6650562
  entry version    0.15.0  -> 0.15.1
  metadata.version 1.145.0 -> 1.146.0
  ```

  A patch release on the member's side: the plugin no longer declares a quality tier, and it runs the toolkit's core
  rules instead. No skill, style, tone or voice file changed, and the listing description and the README row do not
  move. The maintainer chose to build this patch from `v0.15.0` plus only that change and a README badge correction,
  so the tagged commit is on the branch `release/v0.15.1` and not on the member's `main`. An install by this commit
  was tested before the tag was made. Released and re-pinned under the maintainer's approval of the plan that retires
  the tiers. `strict: true` preserved; no other member entry moves.

## [1.145.0] - 2026-12-25

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.30.0`** (`0e0a4dc`) to **`v0.30.1`** (`6bad1b0`).

  ```
  sha              0e0a4dc -> 6bad1b0
  entry version    0.30.0  -> 0.30.1
  metadata.version 1.144.0 -> 1.145.0
  ```

  A patch release on the member's side: the plugin no longer declares a quality tier, and it names the house rules
  it keeps instead. No skill description or instruction changed, no template or MCP tool changed, and the listing
  description and the README row do not move. The maintainer chose to build this patch from `v0.30.0` plus only that
  change, so the tagged commit is on the branch `release/v0.30.1` and not on the member's `main`. An install by this
  commit was tested before the tag was made. Released and re-pinned under the maintainer's approval of the plan that
  retires the tiers. `strict: true` preserved; no other member entry moves.

## [1.144.0] - 2026-12-25

### Changed

- Re-pinned `critique-skills` from **`v0.4.0`** (`9d7f31f`) to **`v0.4.1`** (`87b2d67`).

  ```
  sha              9d7f31f -> 87b2d67
  entry version    0.4.0   -> 0.4.1
  metadata.version 1.143.0 -> 1.144.0
  ```

  A patch release on the member's side: the plugin no longer declares a quality tier, and it names the house rules
  it keeps instead. No skill version, criterion or published figure changed, and the listing description and the
  README row do not move. Released and re-pinned under the maintainer's approval of the plan that retires the
  tiers. `strict: true` preserved; no other member entry moves.

## [1.143.0] - 2026-12-25

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.27.1`** (`dd2a062`) to **`v0.27.2`** (`4a084e9`).

  ```
  sha              dd2a062 -> 4a084e9
  entry version    0.27.1  -> 0.27.2
  metadata.version 1.142.0 -> 1.143.0
  ```

  A patch release on the member's side: the plugin no longer declares a quality tier, and it names the house rules
  it keeps instead. No skill instruction changed, no evidence grade changed, and the listing description and the
  README row do not move. Released and re-pinned under the maintainer's approval of the plan that retires the
  tiers. `strict: true` preserved; no other member entry moves.

## [1.142.0] - 2026-12-25

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.23.0`** (`eb6bfc3`) to **`v1.24.0`** (`b703d79`).

  ```
  sha              eb6bfc3 -> b703d79
  entry version    1.23.0  -> 1.24.0
  metadata.version 1.141.0 -> 1.142.0
  ```

  A minor release on the member's side: a plugin no longer needs a tier. The check runs 13 core rules for every
  plugin that declares none, and a plugin switches on house rules by name. The Standard edition moves to 0.18.
  The listing description and the README row change with it, because they named the Bronze, Silver and Gold
  tiers. `strict: true` preserved; no other member entry moves.
- **The listing contract asks for the core rules instead of a tier.** Clause L3 in `CONTRIBUTING.md` said that a
  listed plugin declares a tier of at least universal (Bronze). It now says that the plugin passes the core rules of
  `agent-skills-toolkit` with 0 errors, at the Standard version it pins. `standards/GOVERNANCE.md` quotes the new
  wording. A member that still declares a tier meets the clause too.

## [1.141.0] - 2026-12-24

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.27.0`** (`192ff44`) to **`v0.27.1`** (`dd2a062`).

  ```
  sha              192ff44 -> dd2a062
  entry version    0.27.0  -> 0.27.1
  metadata.version 1.140.0 -> 1.141.0
  ```

  A patch release on the member's side: no skill, library page or worked example sends a user to another library
  any more. No new skills, no governing tier changes, and the listing description and the README row do not move.
  Applied on the maintainer's release approval for v0.27.1. `strict: true` preserved; no other member entry moves.

## [1.140.0] - 2026-12-23

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.26.0`** (`ec55436`) to **`v0.27.0`** (`192ff44`).

  ```
  sha              ec55436 -> 192ff44
  entry version    0.26.0  -> 0.27.0
  metadata.version 1.139.0 -> 1.140.0
  ```

  A minor release on the member's side: its library documents the stakeholder power-interest grid, which brings
  it to 166 evaluated methods, and its discovery files link every method that has a page. On its docs site, wide
  diagrams scroll on a small screen instead of shrinking. No new skills, no governing tier changes, and the
  listing description and the README row do not move. Applied on the maintainer's release approval for v0.27.0.
  `strict: true` preserved; no other member entry moves.

## [1.139.0] - 2026-12-22

### Changed

- Re-pinned `critique-skills` from **`v0.3.3`** (`660b231`) to **`v0.4.0`** (`9d7f31f`).

  ```
  sha              660b231 -> 9d7f31f
  entry version    0.3.3   -> 0.4.0
  metadata.version 1.138.0 -> 1.139.0
  ```

  A minor release on the member's side. A failed gate now lists each finding that failed it, as text, Markdown or
  GitHub annotations, and an em or en dash in the reviewed document no longer stops a critique. No skill version or
  criterion moves, and the listing description and the README row name no skill version, so neither moves. Applied
  with `check-registry-pins.mjs --apply critique-skills`, then this entry was rewritten by hand on the maintainer's
  go. `strict: true` preserved; no other member entry moves.

## [1.138.0] - 2026-12-21

### Changed

- Re-pinned `critique-skills` from **`v0.3.2`** (`c2eb6b5`) to **`v0.3.3`** (`660b231`).

  ```
  sha              c2eb6b5 -> 660b231
  entry version    0.3.2   -> 0.3.3
  metadata.version 1.137.0 -> 1.138.0
  ```

  A patch release on the member's side that ships its E80: below severity 3, scripted findings fill at most three
  of the five places a critique keeps, and the model's findings fill the rest, so neither kind can crowd the other
  out. Every skill's version moves, each re-measured at its own version on both pinned model tiers. No criterion is
  added, and the listing description and the README row name no skill version, so neither moves. Applied with
  `check-registry-pins.mjs --apply critique-skills`, then this entry was rewritten by hand on the maintainer's go.
  `strict: true` preserved; no other member entry moves.

## [1.137.0] - 2026-12-19

### Changed

- Re-pinned `critique-skills` from **`v0.3.1`** (`929cd95`) to **`v0.3.2`** (`c2eb6b5`).

  ```
  sha              929cd95 -> c2eb6b5
  entry version    0.3.1   -> 0.3.2
  metadata.version 1.136.0 -> 1.137.0
  ```

  A patch release on the member's side: three scripted checks stop reporting things the document does not hold.
  `critique-accessibility` 0.2.1 no longer measures contrast against a CSS-variable or gradient background it cannot
  see, `critique-clarity` and `critique-argument` 0.1.2 no longer grade tables and code as prose, and
  `critique-microcopy` 0.1.2 reports input that is not in its format instead of grading it. No criterion is added,
  and the listing description and the README row name no skill version, so neither moves. Applied with
  `check-registry-pins.mjs --apply critique-skills`, then this entry was rewritten by hand on the maintainer's go.
  `strict: true` preserved; no other member entry moves.

## [1.136.0] - 2026-12-13

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.25.0`** (`0b31d04`) to **`v0.26.0`** (`ec55436`).

  ```
  sha              0b31d04 -> ec55436
  entry version    0.25.0  -> 0.26.0
  metadata.version 1.135.0 -> 1.136.0
  ```

  A minor release on the member's side: its docs site now draws every evaluated method on an evidence atlas,
  opens each framework page with a method label, lists the methods folded into each skill and shows each
  recipe's chain as a relay. Its registry grows from 150 to 165 evaluated methods. No new skills, no governing
  tier changes, and the listing description and the README row do not move. Applied on the maintainer's
  release approval for v0.26.0. `strict: true` preserved; no other member entry moves.

## [1.135.0] - 2026-12-12

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.24.0`** (`431bb32`) to **`v0.25.0`** (`0b31d04`).

  ```
  sha              431bb32 -> 0b31d04
  entry version    0.24.0  -> 0.25.0
  metadata.version 1.134.0 -> 1.135.0
  ```

  A minor release on the member's side: its first fresh routing run under the final `none` answer key is measured
  and on its trust page, the last preliminary registry row (`structured-self-critique`) is admitted, and
  `think-red-team-light` gains an optional seed list of seven questions. No new skills, no governing tier changes,
  and the listing description and the README row do not move. Applied by hand on the maintainer's go.
  `strict: true` preserved; no other member entry moves.

## [1.134.0] - 2026-12-10

### Changed

- Re-pinned `pm-skills` from **`v2.35.1`** (`38511f6`) to **`v2.36.0`** (`b9005a5`).

  ```
  sha              38511f6 -> b9005a5
  entry version    2.35.1  -> 2.36.0
  metadata.version 1.133.0 -> 1.134.0
  ```

  An additive minor on the member's side. It adds machine-readable output schemas for three
  skills with an opt-in checker, an optional path in its competitive analysis skill for pricing
  pages that render with JavaScript, and two community-contributed AI PRD samples. Links in its
  release ZIP now resolve to the published docs site. The catalog stays 68 skills and 6
  sub-agents, so the listing description and the README row do not move.

## [1.133.0] - 2026-12-06

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.23.0`** (`6f3ead9`) to **`v0.24.0`** (`431bb32`).

  ```
  sha              6f3ead9 -> 431bb32
  entry version    0.23.0  -> 0.24.0
  metadata.version 1.132.0 -> 1.133.0
  ```

  A minor release on the member's side: nine vetted wave-4 fold rows are admitted to its registry with full
  documentation pages, four skills carry the wording those decisions approved, and its eval answer key for `none`
  is final. No new skills, no governing tier changes, and the listing description and the README row do not move.
  Applied by hand on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.132.0] - 2026-12-03

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.29.0`** (`1d405f7`) to **`v0.30.0`** (`0e0a4dc`).

  ```
  sha              1d405f7 -> 0e0a4dc
  entry version    0.29.0  -> 0.30.0
  metadata.version 1.131.0 -> 1.132.0
  ```

  A minor release on the member's side: it adds two single-size bundles, the business model canvas and the value
  proposition canvas, taking the library from 59 to 61 templates and its researched catalog from 214 to 215 types.
  The listing description moves five parts (the template count, the catalog count, the Tier-2 count, "for 48 of the
  61" full variants, and 114 template variants) and appends both types to its list; the README row moves its
  template count. Applied by hand on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.131.0] - 2026-11-30

### Changed

- Re-pinned `critique-skills` from **`v0.3.0`** (`ff8a1f3`) to **`v0.3.1`** (`929cd95`).

  ```
  sha              ff8a1f3 -> 929cd95
  entry version    0.3.0   -> 0.3.1
  metadata.version 1.130.0 -> 1.131.0
  ```

  A patch release on the member's side: skills no longer crash on Windows when a finding quotes a non-Latin-1
  character, contract documents saved as UTF-16 or piped through a Windows console are read correctly, `--gate`
  usage errors exit 4 instead of a quality-failure code, and large documents check in seconds. No skill version or
  criterion changes, and the listing description and the README row do not move. Applied with
  `check-registry-pins.mjs --apply critique-skills`, then this entry was rewritten by hand on the maintainer's go.
  `strict: true` preserved; no other member entry moves.

## [1.130.0] - 2026-11-30

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.22.0`** (`47e2432`) to **`v0.23.0`** (`6f3ead9`).

  ```
  sha              47e2432 -> 6f3ead9
  entry version    0.22.0  -> 0.23.0
  metadata.version 1.129.0 -> 1.130.0
  ```

  A minor release on the member's side: three new installable skills ship, a causal DAG adjustment check,
  objectives-first alternative generation and draft-blind verification, each measured before release. Its eval
  harness gains a separate answer-key file for what `none` means. No governing tier changes, and the listing
  description and the README row do not move. Applied by hand on the maintainer's go. `strict: true` preserved; no
  other member entry moves.

## [1.129.0] - 2026-11-30

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.28.1`** (`7358fd6`) to **`v0.29.0`** (`1d405f7`).

  ```
  sha              7358fd6 -> 1d405f7
  entry version    0.28.1  -> 0.29.0
  metadata.version 1.128.0 -> 1.129.0
  ```

  A minor release on the member's side: its skills split into four by family group, so each skill description has
  room for new types again. Two new skills, `plt-fill-engineering-doc` and `plt-grade-engineering-doc`, load for the
  engineering-group types, and any of the four still fills or grades all 59. No bundle was added, so the listing
  description and the README row do not move. Applied by hand on the maintainer's go. `strict: true` preserved; no
  other member entry moves.

## [1.128.0] - 2026-11-29

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.21.0`** (`8ce0429`) to **`v0.22.0`** (`47e2432`).

  ```
  sha              8ce0429 -> 47e2432
  entry version    0.21.0  -> 0.22.0
  metadata.version 1.127.0 -> 1.128.0
  ```

  A minor release on the member's side. Its research subagent gains `WebFetch` for reading sources only,
  the two wave-4 documentation candidates are vetted and admitted as document only, its gate checks each
  skill's anatomy files, and its docs-site dependencies are current. It adds no skills and changes no
  governing tier, so the catalog stays 56 core + 7 contested. The Standard edition stays 0.17. The listing
  description and the README row do not move. Applied by hand, the day the member released, on the
  maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.127.0] - 2026-11-26

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.28.0`** (`3d90ebc`) to **`v0.28.1`** (`7358fd6`).

  ```
  sha              3d90ebc -> 7358fd6
  entry version    0.28.0  -> 0.28.1
  metadata.version 1.126.0 -> 1.127.0
  ```

  A patch release on the member's side: both of its skill descriptions now name competitive analysis, so a
  request worded that way reaches the skills. No bundle changed, so the listing description and the README row do
  not move. Applied by hand on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.126.0] - 2026-11-25

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.27.0`** (`f3674a0`) to **`v0.28.0`** (`3d90ebc`).

  ```
  sha              f3674a0 -> 3d90ebc
  entry version    0.27.0  -> 0.28.0
  metadata.version 1.125.0 -> 1.126.0
  ```

  A minor release on the member's side with one new bundle, `competitive-analysis`, its 59th, in lean and full
  sizes. The listing description moves from 58 to 59 templates, from thirty-two to thirty-three Tier-2 types, from
  "47 of the 58" to "48 of the 59" full variants and from 110 to 112 template variants, and its list of types gains
  competitive analysis. The catalog stays at 214 types, because the type already had catalog entry 11. The README
  row moves from 58 to 59 templates and from 47 to 48 full variants.

## [1.125.0] - 2026-11-22

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.26.0`** (`46da105`) to **`v0.27.0`** (`f3674a0`).

  ```
  sha              46da105 -> f3674a0
  entry version    0.26.0  -> 0.27.0
  metadata.version 1.124.0 -> 1.125.0
  ```

  A minor release on the member's side with two new bundles, `design-principles` and `product-principles`, its
  57th and 58th, each in one lean size. The listing description moves from 56 to 58 templates and from a 212-type
  to a 214-type catalog, because the types gained catalog entries 213 and 214. It moves from thirty to thirty-two
  Tier-2 types, from "47 of the 56" to "47 of the 58" full variants and from 108 to 110 template variants, and its
  list of types gains design principles and product principles. The README row moves from 56 to 58 templates; its
  full-variant count stays at 47.

## [1.124.0] - 2026-11-13

### Changed

- Re-pinned `pm-skills` from **`v2.35.0`** (`9236f26`) to **`v2.35.1`** (`38511f6`).

  ```
  sha              9236f26 -> 38511f6
  entry version    2.35.0  -> 2.35.1
  metadata.version 1.123.0 -> 1.124.0
  ```

  A documentation patch on the member's side. Its README and docs homepage now state what its
  tests found, including where a skill adds nothing, and its evals page summarizes every no-skill
  comparison to date. No skill changes; the catalog stays 68 skills and 6 sub-agents, so the
  listing description and the README row do not move.

## [1.123.0] - 2026-11-13

### Changed

- Re-pinned `critique-skills` from **`v0.2.0`** (`53eac2b`) to **`v0.3.0`** (`ff8a1f3`).

  ```
  sha              53eac2b -> ff8a1f3
  entry version    0.2.0   -> 0.3.0
  metadata.version 1.122.0 -> 1.123.0
  ```

  A minor release on the member's side. It adds `critique-revision-loop`, a workflow that runs a
  critique, records the reader's accept, reject or defer decision on each finding, writes a
  revision brief, and compares the next run against the last. The finding contract moves to 1.1.0,
  which only adds fields. The merge step now runs each skill's own scripted checks instead of
  trusting the model's copy of them, and `critique-accessibility` now checks 27 of WCAG 2.2's 55
  Level A and AA success criteria. Every skill was re-measured on both pinned model tiers before its
  version moved. The listing description still names the same seven domains and does not move.
  Applied by hand with `check-registry-pins.mjs --apply`, the day the member released, on the
  maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.122.0] - 2026-11-13

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.25.0`** (`e846c59`) to **`v0.26.0`** (`46da105`).

  ```
  sha              e846c59 -> 46da105
  entry version    0.25.0  -> 0.26.0
  metadata.version 1.121.0 -> 1.122.0
  ```

  A minor release on the member's side with one new bundle, `platform-device-support-matrix`, its 56th, in one
  lean size. The listing description moves from 55 to 56 templates and from a 211-type to a 212-type catalog,
  because the type gained catalog entry 212. It moves from twenty-nine to thirty Tier-2 types, from "47 of the 55"
  to "47 of the 56" full variants and from 107 to 108 template variants, and its list of types gains the platform
  and device support matrix. The README row moves from 55 to 56 templates; its full-variant count stays at 47.
  Applied by hand, the day the member released, on the maintainer's go. `strict: true` preserved; no other member
  entry moves.

## [1.121.0] - 2026-11-07

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.20.0`** (`85c1dd4`) to **`v0.21.0`** (`8ce0429`).

  ```
  sha              85c1dd4 -> 8ce0429
  entry version    0.20.0  -> 0.21.0
  metadata.version 1.120.0 -> 1.121.0
  ```

  A minor release on the member's side: its routing eval now tells its agents to read the whole catalog,
  and framework routing has a new baseline on that prompt (376/376 top-1, 0 false fires on 379 anti
  cases). Earlier in the release, #233 regenerated the shipped advisor catalog, recommendable.json. It
  adds no skills and changes no governing tier, so the catalog stays 56 core + 7 contested. The Standard
  edition stays 0.17. The listing description and the README row do not move. Applied by hand, the day the
  member released, on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.120.0] - 2026-11-07

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.24.0`** (`aa4544c`) to **`v0.25.0`** (`e846c59`).

  ```
  sha              aa4544c -> e846c59
  entry version    0.24.0  -> 0.25.0
  metadata.version 1.119.0 -> 1.120.0
  ```

  A minor release on the member's side with one new bundle, `requirements-traceability-matrix`, its 55th and
  its first built Tier 3 type, in lean and full sizes. The listing description moves from 54 to 55 templates,
  gains "and one Tier-3 type" after its twenty-nine Tier-2 types, moves from "46 of the 54" to "47 of the 55"
  full variants and from 105 to 107 template variants, and its list of types gains the requirements traceability
  matrix. The catalog stays at 211, because the type already had a row. The README row moves from 54 to 55
  templates and from 46 to 47 full variants. Applied by hand, the day the member released, on the maintainer's
  go. `strict: true` preserved; no other member entry moves.

## [1.119.0] - 2026-11-06

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.19.0`** (`244f99e`) to **`v0.20.0`** (`85c1dd4`).

  ```
  sha              244f99e -> 85c1dd4
  entry version    0.19.0  -> 0.20.0
  metadata.version 1.118.0 -> 1.119.0
  ```

  A minor release on the member's side: its trust page corrects three claims about the skill-selection
  eval, two skills change their procedure, and three vetted candidates gain dossier pages. It adds no
  skills and changes no governing tier, so the catalog stays 56 core + 7 contested. The Standard edition
  stays 0.17. The listing description and the README row do not move. Applied by hand, the day the member
  released, on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.118.0] - 2026-11-01

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.22.0`** (`49a03e0`) to **`v1.23.0`** (`eb6bfc3`).

  ```
  sha              49a03e0 -> eb6bfc3
  entry version    1.22.0  -> 1.23.0
  metadata.version 1.117.0 -> 1.118.0
  ```

  A minor release on the member's side: its evaluation report gains a health number beside the grade, in
  five categories, and a fourth advisory screen that looks for substance. Neither can change a grade or a
  badge. The Standard edition stays 0.17. The listing description and the README row do not move,
  because the release does not change what the member offers in those terms. Applied by hand, the day
  the member released, on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.117.0] - 2026-10-30

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.23.0`** (`7fcea68`) to **`v0.24.0`** (`aa4544c`).

  ```
  sha              7fcea68 -> aa4544c
  entry version    0.23.0  -> 0.24.0
  metadata.version 1.116.0 -> 1.117.0
  ```

  A minor release on the member's side with two new bundles, `lean-ux-canvas` and `lean-canvas`, its 53rd and
  54th. Each ships one size. The listing description moves from 52 to 54 templates, from a 210-type to a 211-type
  catalog, from twenty-seven to twenty-nine Tier-2 types, from "46 of the 52" to "46 of the 54" full variants and
  from 103 to 105 template variants, and its list of types gains the Lean UX Canvas and the Lean Canvas. The
  catalog grows by one because the Lean UX Canvas was added as entry 211; the Lean Canvas already had a row. The
  README row moves from 52 to 54 templates; its full-variant count stays at 46. Applied by hand, the day the
  member released, on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.116.0] - 2026-10-30

### Changed

- Re-pinned `pm-skills` from **`v2.34.0`** (`31e4692`) to **`v2.35.0`** (`9236f26`).

  ```
  sha              31e4692 -> 9236f26
  entry version    2.34.0  -> 2.35.0
  ```

  A quality minor on the member's side. It adds a `library.json` that declares Standard 0.17 at Bronze, and
  two skill patches bring templates back in line with their own skills. The catalog stays 68 skills and 6
  sub-agents, so the listing description and the README row do not move.
- Re-pinned `thinking-framework-skills` from **`v0.18.6`** (`ecea97e`) to **`v0.19.0`** (`244f99e`).

  ```
  sha              ecea97e -> 244f99e
  entry version    0.18.6  -> 0.19.0
  ```

  A minor release on the member's side: it pins Standard 0.17, its CI grades it with `agent-skills-toolkit`
  v1.22.0, and 14 skills gain procedure content. The listing description and the README row do not move.
- `metadata.version` moves from 1.115.0 to 1.116.0, one bump for both re-pins. Applied by hand, the day both
  members released, on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.115.0] - 2026-10-29

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.22.1`** (`879bd4d`) to **`v0.23.0`** (`7fcea68`).

  ```
  sha              879bd4d -> 7fcea68
  entry version    0.22.1  -> 0.23.0
  metadata.version 1.114.0 -> 1.115.0
  ```

  A minor release on the member's side with one new bundle, `user-research-report`, its 52nd. It completes
  the member's `research-docs` family. The listing description moves from 51 to 52 templates, from
  twenty-six to twenty-seven Tier-2 types, from 45 to 46 full variants and from 101 to 103 template variants,
  and its list of types gains the user research report. The catalog stays at 210 types, because the report
  already had a catalog row. The README row moves from 51 to 52 templates and from 45 to 46 full variants.
  Applied by hand, the day the member released, on the maintainer's go. `strict: true` preserved; no other
  member entry moves.

## [1.114.0] - 2026-10-29

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.21.0`** (`9067dcb`) to **`v1.22.0`** (`49a03e0`).

  ```
  sha              9067dcb -> 49a03e0
  entry version    1.21.0  -> 1.22.0
  ```

  A minor release on the member's side: an advisory layer of three screens that report beside the grade
  without changing it, and the `askit-onboard` skill. The Standard edition stays 0.17. The listing
  description and the README row do not move.
- Re-pinned `product-lifecycle-templates` from **`v0.22.0`** (`3d03db6`) to **`v0.22.1`** (`879bd4d`).

  ```
  sha              3d03db6 -> 879bd4d
  entry version    0.22.0  -> 0.22.1
  ```

  A patch release on the member's side: its `library.json` pins Standard 0.17, up from 0.12, and its CI
  grades it with `agent-skills-toolkit` v1.22.0. No bundle changed, so the listing description and the
  README row do not move.
- `metadata.version` moves from 1.113.0 to 1.114.0, one bump for both re-pins. Applied by hand, the day both
  members released, on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.113.0] - 2026-10-28

### Changed

- Re-pinned `writing-style-catalog` from **`v0.14.0`** (`09bd34a`) to **`v0.15.0`** (`5ac3922`).

  ```
  sha              09bd34a -> 5ac3922
  entry version    0.14.0  -> 0.15.0
  metadata.version 1.112.0 -> 1.113.0
  ```

  A minor release on the member's side that adds the `marketer` voice, its first voice for writing that sells (landing pages, launch copy, and outreach to a reader deciding whether to buy or try something), rendered on all twelve anchor topics. The release also opens the member's adherence evidence page with all three of its results and pins edition 0.17 of the Advanced Skill Library Standard. The listing description, mirrored byte-for-byte from the released `plugin.json`, moves from 97 to 98 entries and from 1193 to 1205 worked examples. The README row carries no counts and does not move. Applied by hand, the day the member released, on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.112.0] - 2026-10-26

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.21.0`** (`7c8db5a`) to **`v0.22.0`** (`3d03db6`).

  ```
  sha              7c8db5a -> 3d03db6
  entry version    0.21.0  -> 0.22.0
  metadata.version 1.111.0 -> 1.112.0
  ```

  A minor release on the member's side with one new bundle, `user-research-plan`, its 51st and the first
  member of a new `research-docs` family. The release also publishes the member's fifth efficacy run and
  applies seven sourced fixes to eight existing bundles. The listing description moves from 50 to 51
  templates, from a 209-type to a 210-type catalog, from twenty-five to twenty-six Tier-2 types, from 44 to
  45 full variants and from 99 to 101 template variants, and its list of types gains the user research plan.
  The README row moves from 50 to 51 templates and from 44 to 45 full variants. Applied by hand, the day the
  member released, on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.111.0] - 2026-10-24

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.20.0`** (`208494d`) to **`v1.21.0`** (`9067dcb`).
  `strict: true` preserved; no other member entry moves.
- Opened automatically by `repin-watch`, which noticed that product-on-purpose/agent-skills-toolkit had published v1.21.0 while this registry was still pinned to v1.20.0. The re-pin checklist in `CONTRIBUTING.md` Section 7 is in the pull request body and is the maintainer's to complete; this automation does the noticing, not the deciding.

## [1.110.0] - 2026-10-22

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.20.1`** (`c218b69`) to **`v0.21.0`** (`7c8db5a`).

  ```
  sha              c218b69 -> 7c8db5a
  entry version    0.20.1  -> 0.21.0
  metadata.version 1.109.0 -> 1.110.0
  ```

  A minor release on the member's side with one new bundle, `design-brief`, its 50th and its second at
  `define`. The listing description moves from 49 to 50 templates, from a 207-type to a 209-type catalog, from
  twenty-four to twenty-five Tier-2 types, from 43 to 44 full variants and from 97 to 99 template variants, and
  its list of types gains the design brief. The README row moves from 49 to 50 templates and from 43 to 44 full
  variants. Applied by hand, the day the member released, on the maintainer's go. `strict: true` preserved; no
  other member entry moves.

## [1.109.0] - 2026-10-22

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.20.0`** (`c16e58a`) to **`v0.20.1`** (`c218b69`).

  ```
  sha              c16e58a -> c218b69
  entry version    0.20.0  -> 0.20.1
  metadata.version 1.108.0 -> 1.109.0
  ```

  A patch release on the member's side with no new bundle. `problem-statement` drops the alias "opportunity
  statement" and gains "point of view statement", the opportunity statement becomes the member's catalog
  entry 207, and two decision records specify a design brief and add a fifth admission check. The listing
  description's catalog count moves from 206 to 207 types; its template, variant and Tier-2 counts do not
  change, and neither does the README row. Applied by hand, the day the member released, on the
  maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.108.0] - 2026-10-21

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.19.0`** (`b95a5d9`) to **`v0.20.0`** (`c16e58a`).

  ```
  sha              b95a5d9 -> c16e58a
  entry version    0.19.0  -> 0.20.0
  metadata.version 1.107.0 -> 1.108.0
  ```

  A minor release on the member's side carrying two bundles: `test-strategy`, the 48th, and
  `positioning-statement`, the 49th, which bring the Tier-2 types to twenty-four. The member's build-cost
  reports now also count the agents a build runs outside its workflows. The listing description moves
  with it (49 templates, twenty-four Tier-2 types, a full variant for 43 of the 49, 97 template
  variants), and the README row the same way. Applied by hand with `check-registry-pins.mjs --apply`,
  the day the member released, on the maintainer's go. `strict: true` preserved; no other member entry
  moves.

## [1.107.0] - 2026-10-19

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.18.5`** (`96def02`) to **`v0.18.6`** (`ecea97e`).

  ```
  sha              96def02 -> ecea97e
  entry version    0.18.5  -> 0.18.6
  metadata.version 1.106.0 -> 1.107.0
  ```

  A patch release on the member's side with no catalog change and no governing-tier change (56
  core skills + 7 contested lenses). The member resolved its last two deferred "confirm before a
  public claim" dossier notes and graded the premortem's confidence effect M rather than
  S-leaning, because its one peer-reviewed study measured confidence in a deliberately flawed plan,
  not overconfidence. What installs changes: `skills/think-premortem/SKILL.md` (the Evidence
  section no longer says the premortem "reduces overconfidence in a plan"), three skill evidence
  dossiers (`think-issue-tree`, `think-pyramid-principle`, `think-premortem`), and
  `skills/think-framework-advisor/references/EXAMPLE.md`. No eval answer key or
  `recommendable.json` changed. On the library side, `frameworks/premortem/dossier.md` and a
  showcase page changed, along with internal research and backlog records. The listing
  description and README row are unchanged, because the member's manifest description did not
  move.

## [1.106.0] - 2026-10-19

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.18.4`** (`d1e3264`) to **`v0.18.5`** (`96def02`).

  ```
  sha              d1e3264 -> 96def02
  entry version    0.18.4  -> 0.18.5
  metadata.version 1.105.0 -> 1.106.0
  ```

  A patch release on the member's side with no catalog change and no evidence-tier change (56 core
  skills + 7 contested lenses). The member checked nine of its eleven deferred "confirm before a
  public claim" dossier notes against their sources. The checks found that the premortem study
  measured confidence rather than calibration, so the premortem pages no longer claim better
  calibration. They also corrected a shareholder-letter year, a misquote, three titles and a
  co-author's name. What installs changes: eight skill evidence dossiers
  (`think-abstraction-laddering`, `think-affinity-mapping`, `think-backcasting`,
  `think-decision-journal`, `think-iceberg-model`, `think-one-way-vs-two-way-door`,
  `think-premortem`, `think-problem-restatement`). No `SKILL.md`, eval answer key or advisor
  file changed. On the library side, `frameworks/premortem/dossier.md` changed, two source links
  and a header comment in `frameworks/registry.mjs` changed, and the member added two maintainer
  research tools under `scripts/`. The listing description and README row are unchanged, because
  the member's manifest description did not move.

## [1.105.0] - 2026-10-17

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.18.3`** (`9337b00`) to **`v0.18.4`** (`d1e3264`).

  ```
  sha              9337b00 -> d1e3264
  entry version    0.18.3  -> 0.18.4
  metadata.version 1.104.0 -> 1.105.0
  ```

  A patch release on the member's side with no catalog change and no evidence-tier change (56 core
  skills + 7 contested lenses). The member's maintainer decided the six items its two figure audits
  had left open: a retracted 2002 study is flagged and no longer counted as evidence, four skills
  gained checked caveats, the premortem "30%" wording was corrected, three citations were fixed,
  four eval answer keys were widened, and the member's gate now ratchets deferred "confirm before a
  public claim" notes. What installs changes: files in twelve skills, namely four `SKILL.md`
  Evidence sections (`think-premortem`, `think-natural-frequency-bayesian`, `think-woop`,
  `think-interval-calibration-check`), six skill evidence dossiers, six `eval/cases.md` files, and
  `think-framework-advisor`'s worked example and `recommendable.json`. Eight library dossiers under
  `frameworks/`, which the member's docs site renders, also changed. The listing description and
  README row are unchanged, because the member's manifest description did not move.

## [1.104.0] - 2026-10-17

### Changed

- Re-pinned `pm-skills` from **`v2.33.0`** (`7a42570`) to **`v2.34.0`** (`31e4692`).
  `strict: true` preserved; no other member entry moves.
- Opened automatically by `repin-watch`, which noticed that product-on-purpose/pm-skills had published v2.34.0 while this registry was still pinned to v2.33.0. The re-pin checklist in `CONTRIBUTING.md` Section 7 is in the pull request body and is the maintainer's to complete; this automation does the noticing, not the deciding.

## [1.103.0] - 2026-10-16

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.18.0`** (`cc49ea5`) to **`v0.19.0`** (`b95a5d9`).

  ```
  sha              cc49ea5 -> b95a5d9
  entry version    0.18.0  -> 0.19.0
  metadata.version 1.102.0 -> 1.103.0
  ```

  A minor release on the member's side carrying two bundles: `use-case-specification`, the 46th, and
  `trade-study`, the 47th, which bring the Tier-2 types to twenty-two. The member's gate now checks every
  citation in a companion that has a subsection named References. The listing description moves with it
  (47 templates, twenty-two Tier-2 types, a full variant for 43 of the 47, 95 template variants), and the
  README row the same way. Applied by hand with `check-registry-pins.mjs --apply`, the day the member
  released, on the maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.102.0] - 2026-10-15

### Changed

- Re-pinned `critique-skills` from **`v0.1.6`** (`30ec617`) to **`v0.2.0`** (`53eac2b`).

  ```
  sha              30ec617 -> 53eac2b
  entry version    0.1.6   -> 0.2.0
  metadata.version 1.101.0 -> 1.102.0
  ```

  A minor release on the member's side. It adds `critique-forms`, the seventh skill, and its
  benchmark harness now runs each skill against a copy of the plugin with no answer keys in it,
  under a pinned Claude Code CLI. `critique-accessibility` now says it checks 22 of WCAG 2.2's 55
  Level A and AA success criteria. The listing description moves with it: it named three domains,
  the launch skills, and now names all seven, matching the member's own `library.json` at the tag.
  The README row names no domains and does not move. Applied by hand with
  `check-registry-pins.mjs --apply`, the day the member released, on the maintainer's go.
  `strict: true` preserved; no other member entry moves.

## [1.101.0] - 2026-10-15

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.17.0`** (`8bebf69`) to **`v0.18.0`** (`cc49ea5`).

  ```
  sha              8bebf69 -> cc49ea5
  entry version    0.17.0  -> 0.18.0
  metadata.version 1.100.0 -> 1.101.0
  ```

  A minor release on the member's side carrying one bundle: `data-dictionary`, the 45th and the
  twentieth Tier-2 type. Both of the member's skill descriptions now name every document type it builds.
  The listing description moves with it (45 templates, twenty Tier-2 types, a full variant for 41 of the
  45, 91 template variants), and the README row the same way. Applied by hand with
  `check-registry-pins.mjs --apply`, the day the member released, on the maintainer's go.
  `strict: true` preserved; no other member entry moves.

## [1.100.0] - 2026-10-15

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.18.2`** (`5304a9e`) to **`v0.18.3`** (`9337b00`).

  ```
  sha              5304a9e -> 9337b00
  entry version    0.18.2  -> 0.18.3
  metadata.version 1.99.0  -> 1.100.0
  ```

  A patch release on the member's side with no catalog change and no evidence-tier change (56 core
  skills + 7 contested lenses). A second audit checked the other 199 published figures in the
  member's dossiers and corrected 21 errors. What installs changes: the Evidence lines in three
  `SKILL.md` files (`think-analysis-of-competing-hypotheses`, `think-fermi-estimation`,
  `think-minimax-regret`) and six skill evidence dossiers. The other seventeen corrections are in
  library dossiers under `frameworks/`, which the member's docs site renders. The listing
  description and README row are unchanged, because the member's manifest description did not move.

## [1.99.0] - 2026-10-15

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.18.1`** (`4e4d8ee`) to **`v0.18.2`** (`5304a9e`).

  ```
  sha              4e4d8ee -> 5304a9e
  entry version    0.18.1  -> 0.18.2
  metadata.version 1.98.0  -> 1.99.0
  ```

  A patch release on the member's side with no catalog change and no evidence-tier change (56 core
  skills + 7 contested lenses). The member audited its own published figures and corrected ten.
  What installs changes: the Evidence lines in nine `SKILL.md` files, fourteen evidence dossiers,
  one eval file's baseline prose, and the `think-woop` sidecar. Two corrections change what a user is told about effect size: WOOP rests
  on 21 controlled field studies with a small-to-medium effect, not "25+ RCTs", and natural
  frequencies lift accuracy from 16% to 46% in the original study, not "10% to 50-90%". The listing
  description and README row are unchanged, because the member's manifest description did not move.

## [1.98.0] - 2026-10-15

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.18.0`** (`46b9801`) to **`v0.18.1`** (`4e4d8ee`).

  ```
  sha              46b9801 -> 4e4d8ee
  entry version    0.18.0  -> 0.18.1
  metadata.version 1.97.0  -> 1.98.0
  ```

  A patch release on the member's side with no catalog change (56 core skills + 7 contested lenses).
  What installs changes in two places. `think-research-framework` now dispatches to the namespaced
  subagent type a plugin install registers; the bare name failed under a plugin install with
  "Agent type not found". Three tier-C skills' artifact templates now print their evidence tier.
  The listing description and README row are unchanged, because the member's manifest description
  did not move in this release.

## [1.97.0] - 2026-10-15

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.16.0`** (`bc79a55`) to **`v0.17.0`** (`8bebf69`).

  ```
  sha              bc79a55 -> 8bebf69
  entry version    0.16.0  -> 0.17.0
  metadata.version 1.96.0  -> 1.97.0
  ```

  A minor release on the member's side carrying two bundles: `north-star-metrics`, the 43rd, and
  `business-continuity-plan`, the 44th, the eighteenth and nineteenth Tier-2 types. The listing
  description moves with them (44 templates, nineteen Tier-2 types, a full variant for 40 of the 44,
  89 template variants), and the README row the same way. Applied by hand with
  `check-registry-pins.mjs --apply`, the day the member released, on the maintainer's go.
  `strict: true` preserved; no other member entry moves.

## [1.96.0] - 2026-10-15

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.17.0`** (`b8c6cb9`) to **`v0.18.0`** (`46b9801`).

  ```
  sha              b8c6cb9 -> 46b9801
  entry version    0.17.0  -> 0.18.0
  metadata.version 1.95.0  -> 1.96.0
  ```

  A minor release on the member's side with no catalog change (56 core skills + 7 contested lenses).
  Every eval run must now name its model, and every new scorecard records the model and a
  fingerprint of the cases it measured. The member's trust page now says that its anti-case
  routing figure was measured open-book. `catalog.json` also annotates the three components that
  run as Claude Code subagents. What installs changes in one place: the advisor's routing corpus
  gains 16 `overlaps` links across 11 skills. The listing description and README row are
  unchanged, because the member's manifest description did not move in this release.

## [1.95.0] - 2026-10-14

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.19.0`** (`417afed`) to **`v1.20.0`** (`208494d`).
  `strict: true` preserved; no other member entry moves.

  ```
  sha              417afed -> 208494d
  entry version    1.19.0  -> 1.20.0
  metadata.version 1.94.0  -> 1.95.0
  ```

  v1.20.0 moves the member to Standard 0.17: three warning windows close, two clauses are relaxed to what the tooling can honestly promise, and `U18` (command size cap) becomes permanently `warn`. It also adds a generated page showing which Standard rules have a check behind them, and its npm publish now asks the registry whether the release landed. The listing description is unchanged: nothing in the release changes what the plugin is for, and the listing contract's L4 (release hygiene) in `CONTRIBUTING.md` requires version agreement, not description agreement.

- Applied by hand with `node scripts/check-registry-pins.mjs --apply agent-skills-toolkit`, not by `repin-watch`. The watch logged `BEHIND agent-skills-toolkit pinned v1.19.0 (417afed) latest v1.20.0` on every daily run from 2026-10-05 to 2026-10-13 and skipped the re-pin each time. Its skip step searches open issues with the member's branch name unquoted, and GitHub splits that query into separate words. #117 (the open bug report about `repin-watch`) contains all of those words, so it matched every run. That is a third defect, recorded as a comment on #117.

## [1.94.0] - 2026-10-11

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.15.0`** (`59d0bee`) to **`v0.16.0`** (`bc79a55`).

  ```
  sha              59d0bee -> bc79a55
  entry version    0.15.0  -> 0.16.0
  metadata.version 1.93.0  -> 1.94.0
  ```

  A minor release on the member's side carrying four bundles at once: `experiment-design-doc`, the 39th,
  `experiment-readout`, the 40th, `tracking-plan`, the 41st, and `problem-statement`, the 42nd, the
  fourteenth to seventeenth Tier-2 types. The listing description moves with them (42 templates, a 206-type
  catalog, seventeen Tier-2 types, a full variant for 38 of the 42, 85 template variants), and the README row
  the same way. Applied by hand with `check-registry-pins.mjs --apply`, the day the member released, on the
  maintainer's go. `strict: true` preserved; no other member entry moves.

## [1.93.0] - 2026-09-30

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.14.0`** (`34685bd`) to **`v0.15.0`** (`59d0bee`).

  ```
  sha              34685bd -> 59d0bee
  entry version    0.14.0  -> 0.15.0
  metadata.version 1.92.0  -> 1.93.0
  ```

  A minor release on the member's side carrying three bundles at once: `change-log`, the 36th,
  `production-readiness-review`, the 37th, and `project-brief`, the 38th, the eleventh to thirteenth Tier-2
  types. The listing description moves with them (38 templates, thirteen Tier-2 types, a full variant for 34
  of the 38, 77 template variants), and the README row the same way. Applied by hand with
  `check-registry-pins.mjs --apply`, the day the member released. `strict: true` preserved; no other member
  entry moves.

## [1.92.0] - 2026-09-27

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.17.1`** (`4ba1ae6`) to **`v1.19.0`** (`417afed`).
  `strict: true` preserved; no other member entry moves.

  ```
  sha              4ba1ae6 -> 417afed
  entry version    1.17.1  -> 1.19.0
  metadata.version 1.91.0  -> 1.92.0
  ```

  This one re-pin carries two member releases. v1.18.0 documented and renamed the member's GitHub Action and published the full report beside the badge; it changed no check. v1.19.0 brought the member current with Claude Code and Codex: a new warn-first check for a Codex command that disappears without a trace, two tightened Gold checks, eight audit bug fixes, and the Standard at 0.16. The listing description is unchanged: nothing in either release changes what the plugin is for, and the listing contract's L4 (release hygiene) in `CONTRIBUTING.md` requires version agreement, not description agreement.

- Applied by hand with `node scripts/check-registry-pins.mjs --apply agent-skills-toolkit`, not by `repin-watch`. The watch noticed v1.18.0 on 2026-09-04 and opened #98 with a prepared branch, which was never merged. From then on it logged `BEHIND ... latest v1.19.0` every day and did nothing more, because it skips a member while an issue naming that member's branch is open. This entry supersedes #98 and reuses its branch name.

## [1.91.0] - 2026-09-25

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.13.0`** (`afc0554`) to **`v0.14.0`** (`34685bd`).

  ```
  sha              afc0554 -> 34685bd
  entry version    0.13.0  -> 0.14.0
  metadata.version 1.90.0  -> 1.91.0
  ```

  A minor release on the member's side carrying two bundles at once: `announcement-internal-comms`, the
  34th, and `change-request`, the 35th, the ninth and tenth Tier-2 types, both in its `delivery-docs`
  family. The listing description moves with them (35 templates, ten Tier-2 types, a full variant for 31
  of the 35, 71 template variants), and the README row the same way. `announcement-internal-comms` ships
  lean only, which is why the full-variant count rises by one for two bundles.

## [1.90.0] - 2026-09-24

### Changed

- Re-pinned `thinking-framework-skills` from **`v0.16.0`** (`a08c4e6`) to **`v0.17.0`** (`b8c6cb9`).

  ```
  sha              a08c4e6 -> b8c6cb9
  entry version    0.16.0  -> 0.17.0
  metadata.version 1.89.0  -> 1.90.0
  ```

  A minor release on the member's side with no catalog change (56 core skills + 7 contested lenses).
  It adds two reasoning subagents, `think-stress-test-decision` and `think-audit-reasoning`, each
  of which runs its recipe's whole chain in its own context and returns only the finished artifact.
  They are Claude Code only (Codex plugins cannot ship subagents), so what installs on Codex does not
  change. The listing description and README row are unchanged: the member's manifest description
  did not move in this release.

## [1.89.0] - 2026-09-23

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.12.0`** (`2cb0530`) to **`v0.13.0`** (`afc0554`).

  ```
  sha              2cb0530 -> afc0554
  entry version    0.12.0  -> 0.13.0
  metadata.version 1.88.0  -> 1.89.0
  ```

  A minor release on the member's side carrying two bundles at once: `issue-log`, the 32nd, and
  `definition-of-ready`, the 33rd, the seventh and eighth Tier-2 types. The listing description moves
  with them (33 templates, eight Tier-2 types, a full variant for 30 of the 33, 68 template variants),
  and the README row the same way. `definition-of-ready` ships lean only, which is why the full-variant
  count rises by one for two bundles.

## [1.88.0] - 2026-09-23

### Changed

- Re-pinned `writing-style-catalog` from **`v0.13.0`** (`00e4884`) to **`v0.14.0`** (`09bd34a`).

  ```
  sha              00e4884 -> 09bd34a
  entry version    0.13.0  -> 0.14.0
  metadata.version 1.87.0  -> 1.88.0
  ```

  A minor release on the member's side, and a correction to what it claims: the 97 shipped
  entries move from `stable` to a new `machine-verified` review status (the member's ADR 0021),
  because `stable` there means the maintainer read the entry and that reading had not happened.
  What installs does not change. The listing description follows the member's manifest
  byte-for-byte, which drops "curated" from "97 curated entries". The README row is corrected
  too: it named a `compose-instruction` skill, which was renamed, and the plugin now ships three.

## [1.87.0] - 2026-09-23

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.11.2`** (`1b96a04`) to **`v0.12.0`** (`2cb0530`).

  ```
  sha              1b96a04 -> 2cb0530
  entry version    0.11.2  -> 0.12.0
  metadata.version 1.86.0  -> 1.87.0
  ```

  A minor release on the member's side: a 31st bundle, `launch-coordination-checklist`, the sixth
  Tier-2 type. The listing description moves with it (31 templates, six Tier-2 types, 65 template
  variants) and corrects one sentence that was already untrue at `v0.11.2`: it said every bundle ships
  a lean and a full template, where two ship lean only, which is what the member's own `library.json`
  says. The README row is corrected the same way.

## [1.86.0] - 2026-09-22

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.11.1`** (`8304568`) to **`v0.11.2`** (`1b96a04`).

  ```
  sha              8304568 -> 1b96a04
  entry version    0.11.1  -> 0.11.2
  metadata.version 1.85.0  -> 1.86.0
  ```

  A correctness patch on the member's side. The build-cost reports it shipped in `v0.11.0` counted
  every API response two or three times, because the harness writes one transcript record per content
  block and each repeats the response's whole usage block; the reports are recounted, each now carries
  a list-price figure, and every document that quoted the old numbers is corrected. Nothing
  user-facing changed shape: no template, no bundle, no MCP tool and no install route is different, so
  consumers see the same surface as `v0.11.1`. The listing description is unchanged because nothing it
  states moved.

## [1.85.0] - 2026-09-22

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.11.0`** (`d60096f`) to **`v0.11.1`** (`8304568`).

  ```
  sha              d60096f -> 8304568
  entry version    0.11.0  -> 0.11.1
  metadata.version 1.84.0  -> 1.85.0
  ```

  **The second re-pin of this member in one day, and the reason is worth recording.** `1.84.0` pinned
  `v0.11.0` because clause L4 requires the pinned sha to sit on a release tag and the member's `main`
  was then two documentation-only PRs ahead of its newest tag. The member has since tagged `v0.11.1`,
  which carries those changes, so the pin moves to it.

  A documentation and correctness patch on the member's side. Nothing user-facing changed shape: no
  template, no bundle, no MCP tool and no install route is different, so consumers see the same
  surface as `v0.11.0`. What it corrects is what that repository says about itself, including a live
  page claiming the library spans six families against a tree of nine.

## [1.84.0] - 2026-09-22

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.10.0`** (`948ac4b`) to **`v0.11.0`** (`d60096f`).

  ```
  sha              948ac4b -> d60096f
  entry version    0.10.0  -> 0.11.0
  metadata.version 1.83.0  -> 1.84.0
  ```

  **A routine re-pin.** The member's `v0.11.0` replaced two estimated per-bundle build costs with a
  measured one, and both estimates were wrong by between 20 and 30 times. Nothing in it changes the
  member's install surface, its five MCP tools, or the shape of anything a consumer calls, so unlike
  `1.83.0` this carries no correctness urgency.

  **The pinned sha is the release commit, not the member's current `main`.** Clause L4 requires the
  pinned sha to sit on a release tag, and the member has since merged two documentation-only PRs that
  are not yet tagged. They arrive with its next release.

## [1.83.0] - 2026-09-21

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.9.0`** (`b1b36bd`) to **`v0.10.0`** (`948ac4b`).

  ```
  sha              b1b36bd -> 948ac4b
  entry version    0.9.0   -> 0.10.0
  metadata.version 1.82.0  -> 1.83.0
  ```

  **The member's MCP server could not start from a `git clone` and had not since it shipped**, which
  makes this a correctness re-pin rather than a routine one. Its `.mcp.json` located the server with
  `${CLAUDE_PLUGIN_ROOT}`, a variable Claude Code sets only for a plugin-provided config; opened as an
  ordinary project the variable is absent and the path never resolved. **The plugin install route was
  unaffected** - that is the context where the variable does resolve - so anyone who installed through
  this registry had a working server, and anyone who cloned the repository did not.

  Also in this release: all five MCP tools now return a uniform `{ok, data?, error?}` envelope as
  typed `structuredContent`, **a breaking change to a shipping wire format**, taken while nothing
  external calls the server. The listing description notes it, because a consumer reading the entry
  should know the response shape changed.

  L1-L4 verified AT THE TAG, with all three checks green on the pinned commit (`gate`, `build`,
  `deploy`). The pinned sha is the COMMIT the tag points at (`948ac4b`), not the annotated tag object
  (`927ccbe`).

  L5 remains satisfied: the member's documentation site is live and its clause-14.11 guards run
  between `astro build` and `upload-pages-artifact`.

## [1.82.0] - 2026-09-21

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.8.0`** (`f0feef9`) to **`v0.9.0`** (`b1b36bd`).

  ```
  sha              f0feef9 -> b1b36bd
  entry version    0.8.0   -> 0.9.0
  metadata.version 1.81.0  -> 1.82.0
  ```

  **The member now has a documentation site, so L5 changes status.** The 1.80.0 re-pin recorded L5
  as "still not satisfied and not treated as if it were: no documentation site, a ratified plan and
  an adopting ADR, which is a stated path and not a site." That path has been walked:
  <https://product-on-purpose.github.io/product-lifecycle-templates/> serves all 30 bundles,
  generated from the member's own tree, and it ships the clause-14.11 guards rather than only
  claiming them. Its four link, route, edit-link and favicon guards run **between `astro build` and
  `upload-pages-artifact`**, so the artifact that is checked is the artifact that deploys - which is
  the one thing the family's reference implementation does not do.

  **Two facts in the listing description were true at `v0.8.0` and false at `v0.9.0`**, and both are
  corrected here rather than left to rot: the member ships **five** Tier-2 types, not three, and the
  MCP server addresses **63** template variants, not 58. The description also now names the site.

  L1-L4 verified AT THE TAG. The pinned sha is the COMMIT the tag points at (`b1b36bd`), not the
  annotated tag object (`cf91624`), which for this member are again two different objects. CI at
  that sha is green on all three checks: `gate`, `build` and `deploy`.

### Added

- **`validate-registry.mjs` check 8: `metadata.version` must have a matching `CHANGELOG.md` section.**

  **This is the check the 1.80.0 re-pin asked for, and it is overdue.** That entry said: "A gap
  reported twice and recurring a third time is a process defect, not an oversight, and the honest
  fix is a check that fails when `metadata.version` moves without a matching section - not a fourth
  apology in a fourth re-pin." It then recurred anyway: **1.81.0** bumped the registry and wrote no
  section, so the holes now stand at **1.76.0, 1.78.0 and 1.81.0**.

  The check is **enforcing**, because an advisory version of it is the reminder that already failed
  three times. Its scope is deliberately narrow: it asserts a section exists for the **current**
  version only. It does not backfill history and does not fail on the three existing holes, because
  failing CI on a past omission would block every unrelated pull request until someone invented a
  changelog entry for a bump they did not make.

  Verified by running it against this tree **before** the section above existed, and observing it
  fail. A check that has never gone red is a report, not a gate.

## [1.80.0] - 2026-09-14

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.7.0`** (`b5c2a43`) to **`v0.8.0`** (`f0feef9`).
  No other member entry moves.
- **The member grew from 27 to 30 bundles**, adding a spike report, a project/milestone retrospective and a
  test summary report, so the listing description moves with it. All three are Tier-2 types built after that
  member's Tier-1 floor closed.
- Contract check before pinning: clauses **L1 through L4 are MUST and the pinned tree satisfies all four**,
  verified at the tag rather than at the member's `main`. **The pinned `sha` is the commit the tag points at
  (`f0feef9`), not the annotated tag object (`43e374d`)**, which for this member are again two different
  objects.
- **L5 is still not satisfied and is still not treated as if it were.** No documentation site; a ratified
  plan and an adopting decision record, which is a stated path and not a site.
- **The two-release-old housekeeping gap is now three.** `metadata.version` reached `1.76.0` and `1.78.0`
  through `thinking-framework-skills` re-pins that wrote no section here, and this file has jumped 1.75.0 to
  1.77.0 to 1.79.0 to 1.80.0 around those holes. Flagged in two previous re-pin entries. **A gap reported
  twice and recurring a third time is a process defect, and the fix is a check that fails when
  `metadata.version` moves without a matching section - not a fourth apology in a fourth re-pin.**

## [1.79.0] - 2026-09-12

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.6.0`** (`ca174fc`) to **`v0.7.0`** (`b5c2a43`).
  No other member entry moves.
- **This re-pin carries a fix that had reached no user.** The member's `v0.6.0` shipped install
  instructions for its MCP server that could not work - `pip install mcp` resolves to an SDK major the
  server cannot import - and this registry was pinned to exactly that tree, including through yesterday's
  re-pin, which moved the listing from `v0.5.0` to `v0.6.0` and so moved it onto the broken advice. The
  member merged the fix on 2026-09-11 and released it today; **a merge is not a release, and a release is
  not a re-pin.** Anyone who installed from this listing between 2026-09-06 and today was told to run a
  command that leaves the server unable to start; the fix for them is `python3 -m pip install "mcp<2"`.
- Contract check before pinning: clauses **L1 through L4 are MUST and the pinned tree satisfies all four**,
  verified at the tag rather than at the member's `main`. **The pinned `sha` is the commit the tag points
  at (`b5c2a43`), not the annotated tag object (`e692c8b`).** The member's own release process now states
  that distinction in writing, after it was nearly got wrong here yesterday.
- **L5 is still not satisfied and is still not treated as if it were.** The member has no documentation
  site; it has a ratified plan and an adopting decision record, which is a stated path and not a site.
- **Housekeeping this entry again does not do, and it has now recurred.** `metadata.version` reached
  `1.76.0` and `1.78.0` through two `thinking-framework-skills` re-pins and **neither wrote a section
  here**, so this file jumps 1.75.0, 1.77.0, 1.79.0 with two holes. Yesterday's entry flagged the first.
  A gap that recurs after being reported is a process defect rather than an oversight, and the honest fix
  is a check that fails when `metadata.version` moves without a matching section - not a third apology.

## [1.77.0] - 2026-09-11

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.5.0`** (`aaa1bc2`) to **`v0.6.0`** (`ca174fc`).
  No other member entry moves.
- **The listing served `v0.5.0` for five days after `v0.6.0` released.** The member tagged `v0.6.0` on
  2026-09-06 and this registry was never moved, so anyone installing in that window received a tree
  without the release's entire headline feature. `repin-watch` did not open this one; it was done by
  hand, at the member maintainer's direction.
- The member's `description` gains its MCP server, which is what `v0.6.0` is for: five tools that let an
  agent search the catalog, fetch any of the 58 template variants, fetch a grading pack, and validate or
  stamp a filled document. The old description sold the 27-bundle floor alone and would have gone on
  describing a release behind the pinned one.
- Contract check before pinning: clauses **L1 through L4 are MUST and the pinned tree satisfies all four**,
  verified at the tag rather than at the member's `main`: native plugin at the root
  (`.claude-plugin/plugin.json` at `0.6.0`), root `library.json` binding the Standard at `advanced`
  (`standard: 0.12`), versions agreeing across the tag, `library.json` and the native manifest, and a
  `CHANGELOG.md` entry for the release. **The pinned `sha` is the commit the tag points at (`ca174fc`),
  not the annotated tag object (`bf2ef73`)**, which for this member are two different objects.
- **L5 is still not satisfied and is still not being treated as if it were.** The member has no
  documentation site. What changed on 2026-09-11 is that it now has a ratified plan for one and a
  decision record adopting it, which is a stated path and not a site; L5 is a SHOULD on a stated path to
  MUST, so this does not block the listing and does not discharge the clause either.
- **Housekeeping this entry does not do.** `metadata.version` was bumped to `1.76.0` by the
  `thinking-framework-skills` re-pin and **no `[1.76.0]` section was ever written here**, so this file
  jumps `1.75.0` to `1.77.0`. That gap is left for whoever made it rather than reconstructed from a
  commit title inside an unrelated re-pin.

## [1.75.0] - 2026-09-03

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.4.0`** (`e501e04`) to **`v0.5.0`** (`aaa1bc2`).
  No other member entry moves.
- **This re-pin skips no release, but the previous one did.** The member released `v0.4.0` on 2026-08-21
  and it was pinned; `repin-watch` had earlier caught the same repository sitting at `v0.3.1` against a
  released `v0.4.0`, which is recorded under Unreleased above. This entry moves it current again, by hand
  rather than by the watcher, because the release and the re-pin were done in one sitting.
- The member's `description` moves from 26 to 27 templates and names `epic` in the type list, and the
  README row follows. `v0.5.0` adds the `epic` bundle, the first template the member built under its own
  maintainer-preference build order rather than from a plan.
- Contract check before pinning: clauses **L1 through L4 are MUST and the pinned tree satisfies all four**
  (native plugin at the root, root `library.json` binding the Standard at Advanced, versions agreeing
  across the tag, `library.json` and every native manifest, and a `CHANGELOG.md` entry for the release).
  The pinned `sha` is the **commit** the tag points at, not the annotated tag object.
- **L5 is not satisfied by this member and is not being treated as if it were.** It has no documentation
  site at all. L5 is a SHOULD on a stated path to MUST, so this does not block the listing, but the
  clause's own prose still says "all four current members conform today" while this registry now lists
  **six**. That sentence is this repository's to correct, and is left alone here rather than edited
  inside a re-pin.

## [1.74.0] - 2026-09-02

### Changed

- Re-pinned `pm-skills` from **`v2.32.0`** (`e8a641c`) to **`v2.33.0`** (`7a42570`).
  `strict: true` preserved; no other member entry moves.
- Opened automatically by `repin-watch`, which noticed that product-on-purpose/pm-skills had published v2.33.0 while this registry was still pinned to v2.32.0. The re-pin checklist in `CONTRIBUTING.md` Section 7 is in the pull request body and is the maintainer's to complete; this automation does the noticing, not the deciding.

## [1.73.0] - 2026-09-01

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.17.0`** (`fd5286b`) to **`v1.17.1`** (`4ba1ae6`).
  `strict: true` preserved; no other member entry moves.
- Opened automatically by `repin-watch`, which noticed that product-on-purpose/agent-skills-toolkit had published v1.17.1 while this registry was still pinned to v1.17.0. The re-pin checklist in `CONTRIBUTING.md` Section 7 is in the pull request body and is the maintainer's to complete; this automation does the noticing, not the deciding.

## [1.72.0] - 2026-08-28

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.16.3`** (`249513b`) to **`v1.17.0`** (`fd5286b`).
  `strict: true` preserved; no other member entry moves.
- Opened automatically by `repin-watch`, which noticed that product-on-purpose/agent-skills-toolkit had published v1.17.0 while this registry was still pinned to v1.16.3. The re-pin checklist in `CONTRIBUTING.md` Section 7 is in the pull request body and is the maintainer's to complete; this automation does the noticing, not the deciding.

## [1.71.0] - 2026-08-28

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.3.1`** (`ad42e75`) to **`v0.4.0`** (`e501e04`).
  `strict: true` preserved; no other member entry moves.
- Opened automatically by `repin-watch`, which noticed that product-on-purpose/product-lifecycle-templates had published v0.4.0 while this registry was still pinned to v0.3.1. The re-pin checklist in `CONTRIBUTING.md` Section 7 is in the pull request body and is the maintainer's to complete; this automation does the noticing, not the deciding.

## [1.70.0] - 2026-08-28

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.16.1`** (`1da4d16`) to **`v1.16.3`** (`249513b`).
  `strict: true` preserved; no other member entry moves.
- Opened automatically by `repin-watch`, which noticed that product-on-purpose/agent-skills-toolkit had published v1.16.3 while this registry was still pinned to v1.16.1. The re-pin checklist in `CONTRIBUTING.md` Section 7 is in the pull request body and is the maintainer's to complete; this automation does the noticing, not the deciding.

## [1.69.0] - 2026-08-24

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.16.0`** (`87108ba`) to **`v1.16.1`** (`1da4d16`), a patch.
  `strict: true` preserved; no other member entry moves.
- **What the patch is.** The Standard stays at **0.15** and the spine stays at **34 checks**: none added,
  none removed. One existing check stopped refusing a command it should always have accepted. `G2`
  (self-hosting CI) recognised only `node scripts/check.mjs`, a path that exists solely in a clone, so a
  plugin that installed from npm or from this marketplace could not satisfy it and **Gold was unreachable**
  for it. `G2` now also accepts the npx form, the installed bin, an `agent-skills-toolkit` GitHub Action,
  and npm scripts running any of them.
- **No listed member's grade can move.** The change is strictly loosening - it can take a plugin from
  failing to passing and never the reverse - and five sibling plugins were graded before and after with
  identical results.
- **Also fixed:** three defects in the toolkit's own guards, including a vendor-claim watcher that reported
  a clean run on a claim nothing could ever check. Plus a plain-language documentation pass: 88 commands
  across 37 public pages named a path their readers do not have.
- **Verified from published state**, per the re-pin checklist: the pinned sha is the `v1.16.1` tag, CI there
  has zero failures, and `library.json`, `package.json` and both native manifests all read `1.16.1`.
## [1.68.0] - 2026-08-24

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.15.0`** (`9133014`) to **`v1.16.0`** (`87108ba`), an additive minor.
  `strict: true` preserved; no other member entry moves.
- **What the minor is.** The Standard stays at **0.15** and the spine stays at **34 checks**: none added, none
  removed. The release gives the evidence the Standard rests on an address, a repo-root `foundation/` tree in
  three layers (verified first-party sources, machine-checkable claims, and the conclusions drawn from them),
  plus `tier-basis.md`, which records per tier boundary which vendor fact it depends on and whether that fact
  is pinned anywhere. All six reference-family plugins were graded before and after and came back
  **byte-identical**, so no listed member's grade can move as a result of this re-pin.
- **What the release found and did not fix.** Every pinned claim in that repository sources from a Claude Code
  page: none pins a Codex fact or a Cowork fact, so the Convergent tier, defined as what both agents support,
  has pinned evidence for one of them. Each gap is filed rather than closed, because moving a tier is its own
  decision with its own migration window.
- **A documentation correction worth knowing about.** That repository's README described the Universal tier as
  12 checks ending at `U13`; it ships **16**, `U1-U9` and `U11-U17`. Four checks had no description in the
  README at all. Corrected before the tag, and a guard now compares every check range in its public docs
  against the live registry.
- **Verified from published state**, per the re-pin checklist: the pinned sha is the `v1.16.0` tag, CI at that
  sha is green, and `library.json`, `package.json` and both native manifests all read `1.16.0` there.
## [1.67.0] - 2026-08-21

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.14.0`** (`90ceea8`) to **`v1.15.0`** (`9133014`), an additive minor.
  `strict: true` preserved; no other member entry moves.
- **What the minor is.** Standard 0.14 to 0.15, spine unchanged at 34 checks. Two windowed requirements graduate
  from `warn` to gate-failing `error` - the workflow half of the components mirror (`S3`) and `U17`
  catalogue-manifest-shape - plus a fifth release gate, `action-pin-watch`, and a three-skill capability family.
  **No family verdict moves and no member sees a new gate failure without re-pinning**, measured per member
  before and after rather than argued.
- **The graduations needed no code change**, which was the point of windowing them: `until: "0.15"` was already
  committed in both check modules and the Standard ceiling resolves it against each consumer's own pin.
- **A migration window was observed working end to end for the first time.** `thinking-framework-skills` declared
  its nine previously-undeclared workflows one day after the ADR that windowed the requirement was ratified,
  inside the window that ADR created. A warning raised, understood and discharged before its deadline.
- **Reviewed seven times before the tag.** Adversarial wave 1 returned 10 findings (5 HIGH); five
  repository-reading rounds over the FIX CODE returned 38 more; adversarial wave 2 returned 5 (1 HIGH).
  **Fifty-three findings, all closed**, each with a dated closure note. Every round found defects in the previous
  round's fix code - including a release gate that could not see a stated count wrapped in markdown bold, in the
  guard whose whole justification is that same drift recurring.
## [1.66.0] - 2026-08-17

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.13.0`** (`b95fe7a`) to **`v1.14.0`** (`90ceea8`), an additive minor.
  `strict: true` preserved; no other member entry moves.
- **What the minor is.** Standard 0.13 to 0.14, spine 31 to 34 checks. Seven decisions ratified as a pack, each
  measured against the whole reference family before ratification - **three of the seven were overturned by their
  own measurement.** Four false-report bugs closed, and three checks added for files the runtime loads and the
  gate never read.
- **The false reports are the substance.** The gate was telling authors a workflow did not exist when it did, that
  an honestly-declared agent file was not on disk when it was, and that a description failed to say when to use it
  when it said exactly that in French. **A grading tool's worst failure is not missing a defect; it is reporting
  one that is not there**, because the author who trusts it changes correct code and the author who does not stops
  reading it.
- **Nothing moves red-ward without a pin change.** Every new check carries `since: "0.14"`, so a plugin pinned at
  or below 0.13 sees no new gate failure. `U17` carries `since` **and** a finding-level `until: "0.15"`, the first
  check in that spine to hold both. The four bug fixes move green-ward only: each removes a finding that was never
  true. Measured per member before and after every change - **no family verdict moved at any step.**
- **What the member added that is not a check.** A vendor-claim watch. Its Standard and four of its checks cite
  Claude Code behaviour as fact, and every citation was a page somebody read once and a date they wrote down; one
  day before the release that cost a ratified decision whose premise the vendor's own docs contradict. Those
  sentences are now pinned and re-checked against the live pages on a schedule and at every release, by a watcher
  that is write-incapable by construction.
- **What the member states as found late, carried here rather than quietly dropped.** Two defects surfaced by
  pre-tag verification rather than by its two adversarial review waves: its published tarball shipped 16.5 kB of
  library code nothing in the package could reach, and its own release gate would have jammed on 2026-09-14 on a
  freshness rule whose only remedy was the thing its documentation forbids. Both are fixed **in** 1.14.0 rather
  than deferred to a patch, and both are now guarded on the class rather than the instance.
- **Collection state after this re-pin.** Verified at the pinned sha and from the published npm package installed
  into a clean directory outside the repository: `agent-skills-toolkit` declares `tier: advanced` and its gate
  reports **0 errors and 0 warnings**, with all 34 checks present including the three new ones. The tracked
  advisory gaps for other members are untouched by this re-pin.

## [1.65.0] - 2026-08-16

### Changed

- Re-pinned `critique-skills` from **`v0.1.5`** (`272496a`) to **`v0.1.6`** (`30ec617`), a patch. `strict: true` preserved; no other member entry moves.
- **What the patch fixes, and why it is worth a re-pin rather than waiting.** A critique could hang instead of finishing. Each skill delegates to a clean-context critic subagent, and that subagent was told to locate the skill's own scripts by a repository-root-relative path. From any other working directory, which is where a user always is, it could not resolve them. It did not stop and report; it searched the filesystem, and in the member's own test it escalated to scanning two entire drives and never returned. The subagent is now passed the skill's absolute directory and told in as many words to stop and say it does not know rather than go looking.
- **The provenance point worth keeping.** That defect is the same one the member's v0.1.5 fixed one layer up: that release moved a script "because that path resolves", rewrote six files to match, and left the subagent's own instructions pointing at the old location. Its recorded lesson was that the instruction a run follows is the one it reads, and it did not apply that to itself. The member added a test that asserts the fenced commands rather than the prose beside them.
- **Two measurement-side fixes ride along**, neither changing a published number. The member's benchmark workflow could never have run: it passed no output directory, so it exited at its own immutability guard before reaching a model, on every attempt, and had never been tried because dispatching it costs money. And every published score now ships its measured run-to-run spread, computed from committed evidence with no new runs, which makes visible that the cheaper model tier is markedly less consistent than the expensive one and that the run-to-run agreement figure carries no error bar at all.
- **What the member states as still open**, carried here rather than quietly dropped: its benchmark can currently reproduce only the cheaper tier's half of its published figures. The expensive tier hits a second instance of the same path-searching problem in a different place, and no run on it has completed. The published figures remain the originally measured ones and nothing claims otherwise.
- **Collection state after this re-pin:** unchanged. `critique-skills` declares `tier: convergent` and its gate reports 0 errors and 0 warnings at the pinned sha; the tracked advisory gaps for other members are untouched by this re-pin.

## [1.64.0] - 2026-08-14

### Changed

- Re-pinned `pm-skills` from **`v2.31.1`** (`32e2837`) to **`v2.32.0`** (`e8a641c`), an additive minor. `strict: true` preserved; no other member entry moves.
- **What the minor adds:** opt-in project memory. A gitignored `.claude/pm-skills.local.md` records a Triple Diamond phase and current initiative once, its SessionStart phase router reads the declared phase instead of guessing from branch names, and eight skills read the file as context so a second skill in a session can use what the first produced. With no file present, every skill and both hooks behave exactly as at v2.31.1, and writes are proposed for confirmation rather than applied. Alongside it, trigger-eval coverage closes as an accounting: 53 skills carry a fixture pack, 15 are excluded by design, 68 accounted for.
- **Catalog is unchanged at 68 skills and 6 sub-agents**, so nothing this registry advertises about the member's size moves.
- **The tracked conformance gaps are unchanged by this re-pin**, stated rather than quietly carried: `pm-skills` still ships no `library.json` (the L3 advisory gap) and still retains its embedded self-listing marketplace (the L2 gap, a recorded deliberate back-compat retention, decision D6 in its convergence packet). v2.32.0 did not scope either; both remain where the audit put them.
- **Collection state after this re-pin:** unchanged for the same member reasons published with 1.63.0. `pm-skills` declares no tier, and nothing in v2.32.0 declares one.
- **Provenance note worth keeping.** The pinned sha `e8a641c` is the third SHA considered for this tag. Two earlier candidates were verified green and then superseded, because successive adversarial review rounds on the member's own release found defects worth fixing before tagging (a published config example that did not parse, a coverage claim its test suite did not actually assert, and a bypass in the validator added to fix the second). The pinned sha is the one that survived all three rounds.

## [1.63.0] - 2026-08-12

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.12.0`** (`69810cc`) to **`v1.12.1`** (`13f96bd`), a patch resolving a second adversarial review round. **No plugin's tier or exit code moves:** no check was added, removed or tightened, the spine stays at 30, and the Standard pin stays at v0.12.
- **Why the patch exists, because the process point is the useful part.** v1.12.0 shipped after one review round. A second was run afterwards on the observation that the code written *in response to* round 1 had never itself been reviewed - four fixes, one of them to the validator-parity harness that had just started gating every pull request. Round 2 returned four findings, three of them high, every one in code round 1 had caused to exist.
- **What that second round caught.** The parity harness's exception fingerprint was tested against a validator's entire output, so a second unrelated defect in the starter template would have been waved through on a gating check. The marketplace member-identity check could be fooled by a lookalike remote URL, and a folder with no git metadata could beat the correct checkout. The plugin-versus-catalogue test was missing four component surfaces, so a plugin shipping only hooks or MCP servers could have been graded as a catalogue and skipped its own checks.
- **Collection state after this re-pin:** unchanged and still **RED**, for the two member reasons published with v1.12.0 (`thinking-framework-skills` declares Gold and earns Silver over a `G4` this toolkit caused; `pm-skills` declares no tier). Zero collection-level errors once the entry version agrees with the member's manifest again, which is what this re-pin restores.

## [1.62.0] - 2026-08-12

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.11.1`** (`f57aa3f`) to **`v1.12.0`** (`69810cc`), a minor release adding a third evaluation scope. **No plugin's tier or exit code moves:** the check spine stays at 30, the Standard pin stays at v0.12, and no check was added, removed or tightened.
- **What the new scope does, and why this registry is its first subject.** Until now the gate graded one plugin or one skill at a time, so this catalogue was graded by running it once per member. That loop is blind to everything that exists only between members: two members shipping the same skill name, an entry that resolves to nothing while every member that did resolve grades green, and a registry version that disagrees with the member's own manifest. Marketplace scope grades every member at **its own** declared tier and **its own** Standard pin, and the collection is red if any member fails **its own** claim.
- **Run against this registry, the collection is RED, and both reasons are real.** `thinking-framework-skills` declares Gold and earns Silver over a single `G4` index-drift error that the toolkit's own v1.10.0 generator fix caused; `pm-skills` declares no tier at all and carries 235 errors. The other four members satisfy their own claims. The toolkit published the result rather than tuning the rule, and a graded findings report for `thinking-framework-skills` ships in the release packet without that repository being edited.
- **The version-agreement check would have caught this re-pin being skipped.** Between the tag and this commit, the catalogue advertised `1.11.1` while the member's own manifest said `1.12.0`, and a collection run reported exactly that disagreement. It is the cheapest instance of this program's recurring defect class - a record drifting from the thing it describes - and it is now checked rather than remembered.

### Fixed

- **`.gitignore` no longer un-ignores session logs.** Lines 12-13 read `_agent-context/*` followed by `!_agent-context/session-logs/`, which deliberately committed session logs to this repository against the standing rule that they are local-only working notes carrying machine paths and candid per-session narrative. It also had a concrete cost: because those paths were stageable, a `git add -A` swept a session log into a re-pin commit, caught before the PR existed but leaving the trap armed. The negation is removed, so not-shipping-them is now the default. **Three session logs committed before this change remain tracked** and are untouched here - removing them from `HEAD` would not remove them from history, so that is a separate decision rather than a side effect of a re-pin.

## [1.61.0] - 2026-08-12

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.11.0`** (`246fd14`) to **`v1.11.1`** (`f57aa3f`), a test-harness portability patch. No source file outside `tests/` changed: the spine stays at 30 checks, the Standard pin stays at v0.12, and **no plugin's tier or exit code moves**.
- **Why it exists, because the finding is more useful than the fix.** v1.11.0 shipped a test that resolved `bash` through `PATH`. On Windows that resolution depends on the invoking shell: from Git Bash it finds a bash sharing the Windows filesystem, and from PowerShell it finds the Windows Subsystem for Linux launcher, which does not inherit Windows environment variables. A variable the test had just set vanished crossing that boundary, the script wrote to a path that resolved to a Linux root, and it died before producing output. Since the publish step runs the test suite first, **the project could not be published from the default Windows shell at all**.
- **No amount of CI would have caught it.** Every Linux build machine has a real `bash`, so the test passes there forever. It surfaced only because a maintainer ran the published instructions in their own terminal.
- The fix asks each candidate shell to prove itself rather than judging it by its path: it must exit 0 after echoing back a randomly-named environment variable and writing a randomly-named token where the calling process can read it. Cut behind four review rounds and seven findings, four of them in the fix for the fix.
- **L4 version agreement verified before the re-pin** across all five places the version is written: the tag, `library.json`, `package.json`, `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`, all `1.11.1`. `246fd14` was confirmed to be exactly the `v1.11.0` tag commit before it was replaced.
- **L3 unchanged at Gold (advanced)**, re-verified at the new pin: Advanced, 0 errors, 0 warnings, 948 tests, 0 failures.
- **Also now on npm.** `agent-skills-toolkit@1.11.1` is published to the public registry, verified from a consumer position by installing from the registry into a clean directory outside the repository and grading a plugin with `npx agent-skills-toolkit <path>`. This registry entry and the npm package are independent distribution channels for the same pinned commit; nothing here depends on the npm publication.

## [1.60.0] - 2026-08-11

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.10.1`** (`ad507e2`) to **`v1.11.0`** (`246fd14`), a MINOR that makes the gate consumable outside its own repository. The spine stays at 30 checks, the Standard pin stays at v0.12, and **no plugin's tier or exit code moves** as a result of installing it.
- **What an installer gets that they did not have:** the gate is now runnable without a permanent install (`npx agent-skills-toolkit <path>`, once published); it emits **SARIF 2.1.0** so findings land in the GitHub Security tab, and GitHub Actions annotations so they appear inline on a pull request diff; there is a published **Action** that takes a path and hands back the earned tier and counts; and the tier badge is now generated in CI carrying the tier, the graded sha, the Standard pin and the date, rather than being typed by a human.
- **Provenance is now visible in every output.** Each finding states whether the rule behind it is an objective fact, something a vendor documents, or that Standard's own opinion. The distinction was computed internally for a long time and never shown, and it is the one that tells a reader what "30 checks passed" actually means.
- **L4 version agreement verified before the re-pin**, across all five places the version is written in that repository: the tag, `library.json`, `package.json`, `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`. All read `1.11.0`, and `ad507e2` was confirmed to be exactly the `v1.10.1` tag commit before it was replaced.
- **L3 unchanged at Gold (advanced)**, re-verified at the new pin by running that repository's own conformance gate: Advanced, 0 errors, 0 warnings, 939 tests, 0 failures.
- **Cut behind five adversarial review rounds producing fourteen findings, three of them critical**, two of which were in its publishing surface: a script injection that ran upstream of the workflow's own dry-run guard, and an ancestry gate that validated a candidate commit using verifier scripts checked out from that same candidate. Both are closed, and neither was ever exploitable, since that repository holds no publishing credential of any kind.

## [1.59.0] - 2026-08-11

### Changed

- Re-pinned `agent-skills-toolkit` from **`v1.10.0`** (`4f3168c`) to **`v1.10.1`** (`ad507e2`), a trust patch. No new capability, no new check, and no Standard movement: the spine stays at 30 checks, the Standard pin stays at v0.12, and **no plugin's tier or exit code moves** as a result of installing it. The release's subject is the toolkit correcting claims it was making about itself and then arranging for a machine to check them.
- **The headline fix repairs a defect the previous pin shipped.** `v1.10.0` had moved the delegation-chain declaration under the `metadata` namespace to satisfy the agentskills.io frontmatter vocabulary. That cleared a hard rejection and introduced a silent one: the specification defines `metadata` values as strings, and its reference implementation enforces that by **coercion rather than rejection**, so the YAML list survived as a string containing a printed list while `agentskills validate` reported "Valid skill" for all 24 skills throughout. The declaration is now a delimited string that round-trips unchanged, and the reading check accepts the older shapes so nothing anyone has written stops working.
- **L4 version agreement verified before the re-pin**, across all five places the version is written in that repository: the tag, `library.json`, `package.json`, `.claude-plugin/plugin.json`, and `.codex-plugin/plugin.json`. All read `1.10.1`, and `4f3168c` was confirmed to be exactly the `v1.10.0` tag commit before it was replaced.
- **L3 is unchanged at Gold (advanced)**, re-verified at the new pin by running that repository's own conformance gate: tier Advanced, 0 errors, 0 warnings, 743 tests, 0 failures.
- The one behavioural change in a check is deliberately scheduled rather than immediate. A delegation chain written as a single string was previously read as no declaration at all; it is now read, which means the chain-contract check can newly fire on a plugin it was blind to. Because a patch is the wrong place to tighten anything, findings from that shape are **warnings** until the Standard reaches 0.13, and they cannot be escalated by a consumer's per-rule configuration.

## [1.58.0] - 2026-08-10

### Changed

- Re-pinned `critique-skills` from **`v0.1.4`** (`afcebaa`) to **`v0.1.5`** (`272496a`). *(Backfilled 2026-08-11: this entry was missing. The registry's `metadata.version` had been bumped to 1.58.0 in the serving commit without a corresponding changelog section, so the registry's own version line and its written history disagreed.)*

## [1.57.0] - 2026-08-10

### Changed

- Re-pinned `critique-skills` from **`v0.1.3`** (`3f5b623`) to **`v0.1.4`** (`afcebaa`). *(Backfilled 2026-08-11, same omission as 1.58.0 above.)*

## [1.56.0] - 2026-08-08

### Changed

- Re-pinned `product-lifecycle-templates` from **`v0.3.0`** (`2264820`) to **`v0.3.1`** (`ad42e75`). A documentation patch in that repository, cut because the `v0.3.0` tag shipped four documents telling readers "there are no efficacy evaluations" inside a tree containing two of them: the doc-honesty sweep landed one commit after the tag, and a published tag is not moved. The previous pin therefore handed every user of this registry a tree that disagreed with itself about that repository's central quality claim.
- **L4 version agreement verified before tagging**, across all six places the version is written in that repository: the tag, `library.json` (library and component), `.claude-plugin/plugin.json`, the skill's `metadata.version`, `INDEX.md` and the `README` badge. The skill's `metadata.version` is load-bearing rather than cosmetic, because the installed skill fetches its templates from the release tag matching it.
- **L3 is unchanged at Gold (advanced)**, re-verified against the new pin by running the Standard's own conformance gate: tier advanced, 0 errors, 0 warnings. No bundle content, template, schema or gate check changed in the pinned repository, so this re-pin carries no behavioural change for anyone who installed the previous pin.

## [1.55.0] - 2026-08-08

### Changed

- Re-pinned `product-lifecycle-templates` from `v0.2.1` (`d0ac358`) to **`v0.3.0`** (`2264820`). The pinned tree reaches **Gold (advanced)** on the Advanced Skill Library Standard, measured by the Standard's own gate running in that repository's CI rather than declared, which strengthens its L3 position from tier universal at the previous pin. L4 version agreement verified before tagging: the tag, `library.json`, the skill component entry and `.claude-plugin/plugin.json` all read `0.3.0`.
- The re-pin matters beyond the version. At the previous pin, `npx skills add` against that repository installed **two** skills, the second being a maintainer-internal build harness. That is fixed at this pin and gated by a check on the published skill surface, so the listing no longer points at a tree that ships a component its own manifest does not declare.

### Fixed

- The `product-lifecycle-templates` row in `README.md` was missing its **Repo** and **Status** columns, which had been the case since the entry was first listed in #69.

## [1.54.0] - 2026-08-08

### Added

- **Listed `product-lifecycle-templates` v0.2.1** (pinned `d0ac358`), the registry's sixth plugin and its
  first document-template library rather than a skill collection. 26 researched document bundles covering
  the complete Tier-1 floor of a 205-type product-artifact catalog.

  **L1-L4 verified before listing, not asserted.** L1: a valid native plugin at the repo root
  (`.claude-plugin/plugin.json`). L2: independently valid, no embedded self-listing marketplace. L3: root
  `library.json` pinning Standard `0.12` at tier **universal**, and the tier was **measured** by running
  the Standard's own gate against the repository (exit 0) rather than self-declared. L4: the pinned sha
  sits on release tag `v0.2.1`, and the registry entry version, the tag, `library.json` and
  `.claude-plugin/plugin.json` all read `0.2.1`.

  **L3 was the reason the listing did not happen at v0.2.0.** That tag was cut before the listing contract
  was read and its tree carries no `library.json`, which makes a repository "loose components" under the
  Standard and ineligible. The member re-cut as `v0.2.1` rather than moving a published tag.

  **Recorded convergence backlog:** the Standard's gate reports findings at the *convergent* tier, above
  the member's declared universal ceiling, so none gates. The largest is 25 decision records carrying no
  `## TL;DR` block. Noted here so the audit program has it rather than discovering it later.

## [1.53.0] - 2026-08-08

### Changed

- Re-pinned `critique-skills` from `v0.1.2` (`db750e8`) to **`v0.1.3`** (`3f5b623`); entry `version` 0.1.2 -> 0.1.3. Registry `metadata.version` 1.52.0 -> 1.53.0. **A dependency-hygiene release, and the reason it is not batched is that the listed version misrepresents what installing this plugin costs you.** `requirements.txt` carried the Anthropic API client alongside `jsonschema`, so the obvious install command pulled an API client into every environment that installed the plugin, including the overwhelming majority that will never run its benchmark. A reader reasonably concluded the library expected them to bring an API key. It does not, and never did: a skill is a set of instructions read by the agent already in use and never places a call of its own, so there is nothing for it to authenticate. The SDK moved to a new `requirements-bench.txt`, needed only by someone re-running the measurement grid live; `requirements-dev.txt` inherits the runtime file and so no longer pulls it either. Verified on a machine with `jsonschema` and no `anthropic` package: all six skills produce contract-valid envelopes and the harness dry-run plans the full grid without a key. The release also adds a public explanation page for the benchmark harness, which answers the API-key question in its first line, and scores the plugin's joint-routing eval on its second pinned model tier (18/18 at k=3, matching the first). **No skill behavior changed and no catalog entry was added, removed, or re-scored**; the six skills, 96 criteria, and every published measurement figure are the v0.1.0 ones. Listing `description` unchanged.

## [1.52.0] - 2026-08-07

### Changed

- Re-pinned `critique-skills` from `v0.1.1` (`0ffbf0d`) to **`v0.1.2`** (`db750e8`); entry `version` 0.1.1 -> 0.1.2. Registry `metadata.version` 1.51.0 -> 1.52.0. **The version this replaces shipped a subagent nobody wrote.** Claude Code discovers subagents by scanning `agents/` for `*.md` and loads every one it finds, and the plugin carried an `agents/README.md` folder guide there, so a `README` subagent with no name and no description registered silently on every install. The cause was upstream in `agent-skills-toolkit`, whose `G8` check **required** that file, so following the family Standard produced the defect; it was withdrawn in toolkit v1.10.0 (registry 1.51.0) and this pin carries the plugin's adoption of it. v0.1.2 also adds a `smoke` CI job that runs every skill from a bare checkout with nothing installed, which is the check whose absence let v0.1.1 ship an install crash; closes a fourth skill-description collision found by measurement rather than review, on a case the plugin's own fixture had labelled an unambiguous control; scores its joint-routing eval at 18/18 on sonnet at k=3, having established that routing is stochastic and a single run proves nothing; and accepts its ADR 0030, which establishes that a CI benchmark run can authenticate from a Claude subscription rather than an API key. Above-tier conformance findings went from five to zero, four of which were grader bugs fixed upstream rather than plugin defects; the plugin stays at the Convergent tier deliberately. **No skill behavior changed and no catalog entry was added, removed, or re-scored**; the six skills, 96 criteria, and every published measurement figure are the v0.1.0 ones. Listing `description` unchanged.

## [1.51.0] - 2026-08-07

### Changed

- Re-pinned `agent-skills-toolkit` from `v1.9.0` (`395b93b`) to **`v1.10.0`** (`4f3168c`); entry `version` 1.9.0 -> 1.10.0. Registry `metadata.version` 1.50.0 -> 1.51.0. **This re-pin withdraws a rule that was creating a real defect in every plugin that followed it.** `G8` required a folder README in `agents/`, and Claude Code discovers subagents by scanning that directory for `*.md` and loads every one it finds, so a conforming plugin silently registered a phantom subagent with no name and no description. Established empirically rather than reasoned about: a probe plugin holding `real-agent.md`, `README.md`, `_README.md` and `README.txt` was loaded with `claude --plugin-dir` and returned three subagents. The underscore prefix does not protect a file. Two plugins had shipped one, including the toolkit itself, which is why this pin matters to anyone installing the toolkit as a plugin rather than pinning it in CI. Two further grader defects are fixed in the same release, both reported by `critique-skills` as the first plugin built against the Standard from scratch: `SKIP_DIRS` covered the Node ecosystem's scratch directories and not Python's, so the folder-README check walked into `__pycache__` and reported findings no plugin could act on; and `gen-index` emitted the toolkit's own file list into every consuming plugin's `INDEX.md`, a failure that hid itself because the drift check compares an index against the same generator that wrote it. **Minor rather than patch on the toolkit's own line, deliberately:** two checks changed what they require, which is a behaviour change for anyone grading against them, and a plugin previously reported as failing may now pass. Nothing that passed before newly fails; the spine stays 30 checks and the Standard stays v0.12. The release also ships two new public pages, a working practice for running more than one plugin and a statement of what the toolkit cannot do. Listing `description` unchanged.

## [1.50.0] - 2026-08-07

### Changed

- Re-pinned `writing-style-catalog` from `v0.12.0` (`4fcd0ee`) to **`v0.13.0`** (`00e4884`); entry `version` 0.12.0 -> 0.13.0. Registry `metadata.version` 1.49.0 -> 1.50.0. The release completes diff-pair coverage: all twelve anchor topics now carry side-by-side pairs, up from five, at 158 pairs total with authored commentary on every one. It also re-grounds every count the plugin publishes about itself in the files those counts describe. The listing `description` is updated in the same pass and for the same reason: it advertised 1164 worked examples and 134 diff-pairs, two figures that were already stale and that disagreed with the plugin's own manifest, which said 130. All three now read 1193 and 158, each verified by counting files rather than by copying from another document. No skill behavior changed and no catalog entry was added, removed, or promoted; the 97 stable entries are the v0.12.0 ones.

## [1.49.0] - 2026-08-06

### Changed

- Re-pinned `critique-skills` from `v0.1.0` (`aed5984`) to **`v0.1.1`** (`0ffbf0d`); entry `version` 0.1.0 -> 0.1.1. Registry `metadata.version` 1.48.0 -> 1.49.0. **This re-pin fixes a defect that made the listed version crash on a fresh install**, which is the reason it is not batched. `contract/validate.py` imported `jsonschema` at module load, and every skill's scripted lane reaches that module, so on any machine without the package a freshly installed plugin answered step 2 of every skill's protocol with a raw `ImportError` traceback. Claude Code's `/plugin install` clones a repository; it does not run `pip`. Because this registry pins a commit, every install between the 2026-08-04 listing and this entry served the broken commit: the fix landing on `main` reached nobody until the pin moved. The import is now lazy and both CLI boundaries report the exact install command with no traceback. Also in v0.1.1: `python` corrected to `python3` in the `critique-critic` subagent (the documented commands did not resolve on stock Linux or macOS); `.gitattributes` widened after all 22 recorded example-artifact hashes were found to be wrong on any Windows checkout, with a test added that recomputes them; sibling boundary clauses added to the descriptions of three colliding skill pairs (`critique-argument`/`critique-clarity`, `critique-microcopy`/`critique-usability`, `critique-accessibility`/`critique-docs`) after an external review found nothing in the pipeline tested cross-skill discrimination; a new `evals/joint-routing.eval.json`, deliberately unscored in CI; an architecture doc pair; and a provenance record for the calibration run set that three separate documents had flagged as missing. `TOOLKIT_REF` was also bumped to adopt `agent-skills-toolkit` PR #189, taking the plugin's above-tier findings from five to zero, so `tier-report` now reports no blockers to Advanced. **No skill behavior changed and no catalog entry was added, removed, or re-scored**; the six skills, 96 criteria, and every published measurement figure are the v0.1.0 ones. Listing `description` unchanged.

## [1.48.0] - 2026-08-04

### Added

- Listed **`critique-skills`**, pinned to its `v0.1.0` release tag (commit `aed5984`), https `url` source, `strict: true`. Registry `metadata.version` 1.47.0 -> 1.48.0. This is the registry's first new listing since `writing-style-catalog` and brings the family to five members. Six skills (`critique-accessibility`, `critique-argument`, `critique-clarity`, `critique-docs`, `critique-microcopy`, `critique-usability`) plus the `critique-critic` sub-agent, each reviewing an artifact against a published external rubric (WCAG 2.2, Nielsen's ten usability heuristics, the Toulmin model, Diataxis, NN/g's error-message guidelines, the Federal Plain Language Guidelines, Williams' *Style*) and reporting criterion-cited structured findings rather than freeform commentary. What separates it from a generic critique prompt is not output quality but accountability: every finding carries a permanent criterion ID traceable to its published source, emits against a frozen JSON Schema contract, and the plugin publishes its own measured recall, precision, and run-to-run consistency against a seeded-defect corpus with known ground truth (502 committed run envelopes across two pinned model tiers). It publishes where it loses as well: precision is the weak axis at 0.155 to 0.38 at criterion level, and `critique-usability` does not qualify on the Sonnet tier. **L1-L4 evidence:** `.claude-plugin/plugin.json` sits at the repo root with every required field; no embedded self-listing marketplace exists anywhere in the repo; `library.json` pins Standard `0.12` and declares tier `convergent` (Silver), above the universal floor, with the repo's own conformance gate returning 0 errors and 0 warnings at that tier; versions agree across the release tag, `library.json`, `.claude-plugin/plugin.json`, and this entry (all 0.1.0); and the plugin repo carries a dated `[0.1.0] - 2026-08-03` CHANGELOG entry. **L5 is not met, and is not waived:** `critique-skills` ships no documentation site yet, so there is nothing for the family site standard to apply to. Its site is scheduled for v0.2, and L5 remains a SHOULD until STANDARD.md Section 14 lands.

## [1.47.0] - 2026-08-02

### Changed

- Re-pinned pm-skills from v2.31.0 (`a0111e8`) to v2.31.1 (`32e2837`); listed version 2.31.0 to 2.31.1. v2.31.1 is a maintenance patch in the plugin repo: the merge-pipeline required-check fix, a dependency security drain (ten open alerts to zero), two documentation-site build repairs, and a validator race fix. No pm-skills catalog change (68 skills / 6 sub-agents).

## [1.41.0] - 2026-07-27

### Changed

- Re-pinned `agent-skills-toolkit` from `v1.7.0` (`8340a6f`) straight to **`v1.9.0`** (`395b93b`); entry `version` 1.7.0 -> 1.9.0. Registry `metadata.version` 1.40.0 -> 1.41.0. This skips a v1.8.0 pin deliberately: two releases landed in quick succession and pinning each in turn would have published an intermediate state nobody would install, so both are described here. **v1.8.0 "deep builders, measured advisory"** made the thirteen builder skills teach rather than merely scaffold: every one now ships working examples, where previously not a single one did, and the four hardest ship three good examples plus a deliberately wrong one each. It also made the optional AI review layer measurable, with a test plugin carrying nine known flaws and three deliberate traps that are not flaws, scored so that a confident wrong answer counts as both a false alarm and a miss and therefore rates worse than saying nothing. **v1.9.0 "standards watch and the decisions discipline"** added the twenty-fourth skill, `askit-standards-watch`, which discharges an obligation the toolkit's own Standard had stated and never implemented: knowing when the upstream agentskills.io spec has moved. It pins a git blob hash per normative artifact rather than a version or a repository head, because the upstream publishes neither tags nor releases and its head moves on unrelated commits. It reports what changed and which checks it lands on, and deliberately refuses to judge whether a prose change matters, because that is a person's call. Alongside it, every decision record now names the exact files that implement it, a discipline which found a real defect on its first application. Also fixed across the two releases: a report that could announce a quality tier the plugin had never declared, and a text-escaping defect found in three independently written places. Spine stays 30 checks and the Standard stays 0.12 throughout: nothing that passed before newly fails. Listing `description` unchanged; no catalog entries were added, removed, or re-scored.

## [1.40.0] - 2026-07-26

### Changed

- Re-pinned `agent-skills-toolkit` to its `v1.7.0` release tag (commit `8340a6f`), from `v1.6.1` (`cd12e10`); entry `version` 1.6.1 -> 1.7.0. Registry `metadata.version` 1.39.0 -> 1.40.0. v1.7.0 is "trust and craft", the first release of that repo's four-release uplift program, and it does two things this registry cares about. First, it makes the toolkit's own claims about itself true and keeps them true: its README advertised a version three releases old and the wrong check count, both now corrected and both now asserted by a check that fails the build if the front page and the manifest ever disagree again. A validator that misreports its own version has a credibility problem before it grades anything. Second, it adds judgment on top of conformance: the skill builder can now run an optional craft review against a written rubric once the deterministic gate is already clean, applying only a closed list of mechanical fixes and only with explicit consent, and structurally unable to move the grade. Also in this release: grading a corpus of real third-party libraries became one command that refuses a drifted, empty, or dirty checkout rather than silently grading nothing; checks that were never exercised now report "not applicable" instead of "passed"; and CI gained Dependabot, a real Node version matrix, a blocking dependency audit, commit-pinned third-party actions, and static security analysis, which found two genuine high-severity escaping defects on its first day. Spine stays 30 checks and the Standard stays 0.12: nothing that passed before newly fails. Listing `description` unchanged: no catalog entries were added, removed, or re-scored.

## [1.39.0] - 2026-07-26

### Changed

- Re-pinned `agent-skills-toolkit` to its `v1.6.1` release tag (commit `cd12e10`), from `v1.6.0` (`c2bcbe2`); entry `version` 1.6.0 -> 1.6.1. Registry `metadata.version` 1.38.0 -> 1.39.0. v1.6.1 is that repo's trust patch, and it matters to this registry because the toolkit is the validator every other member is graded by: pointed at five real repositories, its Mermaid-diagram check turned out to be wrong about two pieces of legitimate notation, and **11 of the 14 diagram errors it reported across those repositories were its own fault**. Sequence-diagram async arrows (`-)`) and entity-relationship cardinality (`||--o{`) are now read as the grammar they are, scoped per diagram type so a genuinely unbalanced bracket still fails. Template-placeholder links (`{{path}}`, `{release-url}`) are no longer counted as broken links. The gate's output also stopped contradicting itself: findings above a plugin's declared tier now print under a heading saying plainly that they cannot affect the grade, instead of appearing as a wall of `[error]` lines directly above a line reading "0 error(s)", and a plugin pinned to an older Standard is now told how many findings that pin is holding back and when they come due. Measured against the audited repositories: 56 -> 43 errors on one, 18 -> 14 on another, landing exactly on the counts that had been hand-verified independently before the fix existed. No Standard implication: spine stays 30 checks, Standard stays 0.12, and nothing that passed before newly fails. Listing `description` unchanged: no catalog entries were added, removed, or re-scored.

## [1.38.0] - 2026-07-16

### Changed

- Re-pinned `writing-style-catalog` to its `v0.7.0` release tag (commit `1456ff5`), from `v0.6.0` (`6a82bd5`); entry `version` 0.6.0 -> 0.7.0. Registry `metadata.version` 1.37.0 -> 1.38.0. v0.7.0 is that repo's audit release: 41 of the 45 findings from its 2026-07-10 six-dimension audit, including every confirmed high-severity one. The change users will actually notice is the `entry-recommender` payload. It returned full field text for every qualifying candidate on every call, which on a real situation meant 106,847 bytes (roughly 27,000 tokens) in a single response, past the tool-response cap the skill has to fit inside; its own documented headline example was unusable as written. Full text now loads only for candidates that clear the relevance bar, and a situation where nothing qualifies no longer pays full price for near-misses (36,302 -> 8,667 bytes). Also in this release: all three skills' documented commands now work in marketplace and ZIP installs rather than only in a repo checkout (they were CWD-relative, so the install path this listing serves was the broken one); `style-profile` enforces where a profile may be written in code rather than in instructions; the test suite went 111 -> 178 and now actually runs in CI; and the manifests declare the dual license (`Apache-2.0 AND CC-BY-4.0`) that ADR 0003 ratified but no machine could read. Listing `description` unchanged: no catalog entries were added, removed, or re-scored.

## [1.37.0] - 2026-07-05

### Changed

- Re-pinned `pm-skills` to its `v2.31.0` release tag (commit `fa0111e8`), from `v2.30.0` (`87e423c5`); entry `version` 2.30.0 -> 2.31.0. Registry `metadata.version` 1.36.0 -> 1.37.0. v2.31.0 is that repo's zero-drift release: v2.30.0 had fixed every live instance of count drift across its surfaces, and this one removes the hand-write path that produced it. A generator now owns the README catalog tables and badges, both quickstarts, the sub-agent compatibility matrix, the three plugin-manifest description headlines, and the release-notes mirrors, each inside a marker pair with a `--check` tripwire that fails CI on a hand edit. Also in this release: release-please runs in shadow (its Release PR observed and diffed, never merged), two CI-hanging shell validators ported to Node, trigger-fixture coverage lifted from 31 to 43 of 68 skills, an output-eval CI lane, a published evals page, and a provenance page in SECURITY.md. Catalog unchanged at 68 skills (30 phase + 11 foundation + 12 utility + 15 tool) and 6 sub-agents; no new skills. Listing `description` unchanged: no catalog entries were added, removed, or re-scored.
- **Backfilled 2026-07-26.** This entry was missing: the `metadata.version` bump to 1.37.0 shipped in PR #51 without a matching CHANGELOG entry, which the following 1.38.0 entry then referenced as its own starting point. Reconstructed from the registry diff at commit `efe67f5` and the pinned repo's own `v2.31.0` release notes. Recorded here rather than silently closed, because the gap is exactly the failure mode the re-pin checklist's fourth item exists to prevent.

## [1.36.0] - 2026-07-05

### Changed

- Re-pinned `writing-style-catalog` to its `v0.6.0` release tag (commit `6a82bd5`), from `v0.5.2` (`ce0aefe`); entry `version` 0.5.2 -> 0.6.0. Registry `metadata.version` 1.35.0 -> 1.36.0. v0.6.0 adds a third skill, `entry-recommender`: describe a writing situation and it scores the stable catalog, picks a voice/tone/style/format combination with a reason quoting each entry's own field language, and composes the prompt in the same step - reusing `writing-instruction-builder`'s existing conflict-detection and composition logic rather than reimplementing either. The new skill went through 8 rounds of design-level adversarial review, 11 rounds against the real implementation, and one independent cross-model verification pass before release (see `docs/internal/entry-recommender-spec.md`'s Revisions section in that repo). Listing `description` updated: entry count corrected 1193 -> 1164 (the prior figure was never accurate; verified against the real file count), and the new skill named alongside `style-profile`.

## [1.34.0] - 2026-07-03

### Changed

- Re-pinned `writing-style-catalog` to its `v0.5.2` release tag (commit `ce0aefe`), from `v0.5.1` (`2869c37`); entry `version` 0.5.1 -> 0.5.2. Registry `metadata.version` 1.33.0 -> 1.34.0. v0.5.2 is a content-accuracy and documentation-hygiene patch (no new taxonomy entries): fixed fictional entry IDs used as copy-pasteable examples in several hand-authored guides, a stale promotion-criteria description superseded by the real Gate 2 system, stale single-anchor-topic framing now that twelve anchor topics exist, and two `AGENTS.md` governance claims (the `docs/internal/` read-only rule and the shipped-skill count) that no longer matched the repo's own demonstrated practice. Listing `description` unchanged - still accurate at 97 entries / 1193 examples / 130 diff-pairs / 14 recipes.

## [1.33.0] - 2026-07-02

### Changed

- Re-pinned `writing-style-catalog` to its `v0.5.1` release tag (commit `2869c37`), from `v0.2.0` (`3685d65`); entry `version` 0.2.0 -> 0.5.1. Registry `metadata.version` 1.32.0 -> 1.33.0. This catches up four releases at once (v0.3.0 through v0.5.1) - the listing had never been re-pinned since its initial v0.2.0 launch. v0.5.1 ships 97 curated entries (up from 60: a gated Stream-B breadth program promoted 37 new format entries across two waves), 1193 worked examples across twelve anchor topics (up from 195 across three), a `style-profile` skill, conflict-aware composition, and an agentic generation factory for scaling the catalog. Also corrected the listing `description`, which still named the pre-rename `compose-instruction` skill and v0.2.0-era counts.

## [1.25.0] - 2026-06-16

### Changed

- Re-pinned `thinking-framework-skills` to its `v0.9.0` release tag (commit `c9ce723`), from `v0.8.0` (`650e3a0`); entry `version` 0.8.0 -> 0.9.0. Registry `metadata.version` 1.24.0 -> 1.25.0. v0.9.0 ("Discoverable by agents") ships a generated, drift-gated machine-readable discovery surface at the site root - `llms.txt` (the llmstxt.org index), `catalog.json` (the 69 invokable skills, tools, and recipes with routing and chaining fields), and `evaluated.json` (all 135 graded methods) - so other agents can find and route to the library, plus the post-v0.8.0 measurement loop and example-coverage ratchet. No new skills; the catalog stays 56 frameworks / 4 tools / 9 recipes.

## [1.24.0] - 2026-06-14

### Changed

- Re-pinned `agent-skills-toolkit` to its `v1.6.0` release tag (commit `c2bcbe2`), from `v1.5.2` (`7b1ba92`); entry `version` 1.5.2 -> 1.6.0. Registry `metadata.version` 1.23.0 -> 1.24.0. v1.6.0 is the manifest-completeness release: a new Universal check `U13` (`skill-registration`) catches a plugin that ships a skill on disk it never registered (invisible to installers), growing the Standard 0.11 -> 0.12 and the spine 29 -> 30 - the first Standard growth since v0.11, shipped under the warn-for-one-minor burndown so no existing plugin newly fails (ADR 0035). It also adds a per-check report glossary and the Bronze `universal-checks.md` reference page.

## [1.23.0] - 2026-06-13

Re-pinned `thinking-framework-skills` to its `v0.8.0` release.

### Changed

- Re-pinned `thinking-framework-skills` to its `v0.8.0` release tag (commit `650e3a0`), from `v0.7.1` (`6d92039`); entry `version` 0.7.1 -> 0.8.0. Registry `metadata.version` 1.22.0 -> 1.23.0. v0.8.0 is the "Learn by example" release: a Showcase of 16 worked prompt-to-artifact journeys (a founder, an engineer, a policy analyst), a "Does this actually work?" page publishing the behavioral-eval numbers (99% routing with 0 false-fires; 99% of output checks), an operating guide, and a prompt gallery. No catalog change (56 frameworks / 4 tools / 9 recipes); documentation and trust only.

## [1.22.0] - 2026-06-12

Re-pinned `agent-skills-toolkit` to its `v1.5.2` release.

### Changed

- Re-pinned `agent-skills-toolkit` to its `v1.5.2` release tag (commit `7b1ba92`), from `v1.5.1` (`6f1d8b0`); entry `version` 1.5.1 -> 1.5.2. Registry `metadata.version` 1.21.0 -> 1.22.0. v1.5.2 is the eval-run patch (the ADR 0033 U5 description-scorer recalibration, the ADR 0034 component-scope gate-config fix, the advisory delegates' doc-fix batch, the eval-run record + methodology + measured token dossier, and the responsive-table render fix); no Standard or spine change.

### Fixed

- Backfilled the missing `[1.20.0]` and `[1.21.0]` entries below (the two `thinking-framework-skills` re-pins, PRs #30 and #31, bumped `metadata.version` without changelog lines).

## [1.21.0] - 2026-06-11

Re-pinned `thinking-framework-skills` to its `v0.7.1` release. (Backfilled 2026-06-12: PR #31 bumped `metadata.version` without a changelog entry.)

### Changed

- Re-pinned `thinking-framework-skills` to its `v0.7.1` release tag; entry `version` 0.7.0 -> 0.7.1. Registry `metadata.version` 1.20.0 -> 1.21.0.

## [1.20.0] - 2026-06-11

Re-pinned `thinking-framework-skills` to its `v0.7.0` release. (Backfilled 2026-06-12: PR #30 bumped `metadata.version` without a changelog entry.)

### Changed

- Re-pinned `thinking-framework-skills` to its `v0.7.0` release tag; entry `version` 0.6.0 -> 0.7.0. Registry `metadata.version` 1.19.0 -> 1.20.0.

## [1.19.0] - 2026-06-10

Re-pinned `agent-skills-toolkit` to its `v1.5.1` release.

### Changed

- Re-pinned `agent-skills-toolkit` to its `v1.5.1` release tag (commit `6f1d8b0`), from `v1.5.0` (`6bd2daa`); entry `version` 1.5.0 -> 1.5.1. Registry `metadata.version` 1.18.0 -> 1.19.0. v1.5.1 is the batch-2 calibration patch (the ADR 0030/0031/0032 grading calibrations plus the token-usage dossier); no Standard or spine change.

## [1.18.0] - 2026-06-10

Re-pinned `pm-skills` to its `v2.26.0` release. (Backfilled: the re-pin shipped in marketplace PR #28.)

### Changed

- Re-pinned `pm-skills` to its `v2.26.0` release tag (commit `c11de12`), from `v2.25.2` (`f7f3622`); entry `version` 2.25.2 -> 2.26.0. Registry `metadata.version` 1.17.0 -> 1.18.0.

## [1.17.0] - 2026-06-10

Re-pinned `pm-skills` to its `v2.25.2` release. (Backfilled: the re-pin shipped in marketplace PR #25.)

### Changed

- Re-pinned `pm-skills` to its `v2.25.2` release tag (commit `f7f3622`), from `v2.25.1` (`2b5044a`); entry `version` 2.25.1 -> 2.25.2. Registry `metadata.version` 1.16.0 -> 1.17.0.

## [1.16.0] - 2026-06-10

Re-pinned `thinking-framework-skills` to its `v0.6.0` release. (Backfilled: the re-pin shipped in marketplace PR #24.)

### Changed

- Re-pinned `thinking-framework-skills` to its `v0.6.0` release tag (commit `d0b4a33`), from `v0.5.0` (`12f4613`); entry `version` 0.5.0 -> 0.6.0. v0.6.0 is the phase-2 catalog expansion (40 -> 47 shipped frameworks, 7 builds + 11 folds + 2 recipes + 6 rejects reconciled). Registry `metadata.version` 1.15.0 -> 1.16.0.

## [1.15.0] - 2026-06-09

Re-pinned `agent-skills-toolkit` to its `v1.5.0` release (outward grading).

### Changed

- Re-pinned `agent-skills-toolkit` to its `v1.5.0` release tag (commit `6bd2daa`), from `v1.4.1` (`01a5fac`); entry `version` 1.4.1 -> 1.5.0. v1.5.0 is the outward-grading release: a `--profile` flag grades a third-party plugin under a chosen profile without writing config into its tree, and `U2` / `U5` are reclassified as house conventions (ADR 0029) so a plain plugin is graded only on portable defects. No spine or Standard change (29 checks, Standard 0.11); a plugin graded the default way is unaffected. Registry `metadata.version` 1.14.0 -> 1.15.0.

## [1.14.0] - 2026-06-09

Re-pinned `thinking-framework-skills` to its `v0.5.0` release. (Backfilled: the re-pin shipped in marketplace PR #22.)

### Changed

- Re-pinned `thinking-framework-skills` to its `v0.5.0` release tag, from `v0.4.0`; entry `version` 0.4.0 -> 0.5.0. Registry `metadata.version` 1.13.0 -> 1.14.0.

## [1.13.0] - 2026-06-09

Re-pinned `agent-skills-toolkit` to its `v1.4.1` release (a hardening patch over v1.4.0). (Backfilled: the re-pin shipped in marketplace PR #21.)

### Changed

- Re-pinned `agent-skills-toolkit` to its `v1.4.1` release tag (commit `01a5fac`), from `v1.4.0` (`da6eded`); entry `version` 1.4.0 -> 1.4.1. v1.4.1 hardens the report renderer (graceful malformed-advisory handling, full Markdown HTML-escaping, invalid-target-tier rejection); no spine or Standard change. Registry `metadata.version` 1.12.0 -> 1.13.0.

## [1.12.0] - 2026-06-09

Re-pinned `agent-skills-toolkit` to its `v1.4.0` release (the designed evaluation report, F2 / E1).

### Changed

- Re-pinned `agent-skills-toolkit` to its `v1.4.0` release tag (commit `da6eded`), from `v1.3.0` (`d8279c2`); entry `version` 1.3.0 -> 1.4.0. v1.4.0 ships the designed evaluation-report renderer: one pure renderer over the `evaluate.mjs` report object emits a self-contained HTML page or a Markdown twin in five report types (conformance, migration, release, review, behavioral). A presentation layer over the deterministic gate, with no spine or Standard change (29 checks, Standard 0.11). Registry `metadata.version` 1.11.0 -> 1.12.0.

## [1.11.0] - 2026-06-09

Re-pinned `thinking-framework-skills` to its `v0.4.0` release (the Framework Library platform).

### Changed

- Re-pinned `thinking-framework-skills` to its `v0.4.0` release tag (commit `0ffda49`), from `v0.3.0` (`f70d7b7`); entry `version` 0.3.0 -> 0.4.0. v0.4.0 ships the Framework Library platform: the registry as a single source of truth with strong CI, the `think-research-framework` engine, the `think-top3` / `think-random-frameworks` applicators, the published Framework Library, a `/tools/` section for the meta-skills, the calibrated advisor gate, and a registry-era documentation refresh. Registry `metadata.version` 1.10.0 -> 1.11.0.

## [1.10.0] - 2026-06-06

Re-pinned `agent-skills-toolkit` to its `v1.3.0` release (the gate-evolution release).

### Changed

- Re-pinned `agent-skills-toolkit` to its `v1.3.0` release tag (commit `d8279c2`), from `v1.2.0` (`c1ecd26`); entry `version` 1.2.0 -> 1.3.0. v1.3.0 makes the deterministic gate standard-version-aware (ADR 0027) and configurable (per-rule severity, named profiles, a suppressions baseline, per-check provenance, and a published-verdict trust clamp); no new spine check, so the spine stays 29 and the Standard stays 0.11. Registry `metadata.version` 1.9.0 -> 1.10.0.

## [1.9.0] - 2026-06-06

Re-pinned `pm-skills` to its `v2.25.1` maintenance release.

### Changed

- Re-pinned `pm-skills` to its `v2.25.1` release tag (commit `2b5044a`), from `v2.25.0`; entry `version` 2.25.0 -> 2.25.1. Registry `metadata.version` 1.8.0 -> 1.9.0.

## [1.8.0] - 2026-06-06

Re-pinned `agent-skills-toolkit` to its `v1.2.0` release.

### Changed

- Re-pinned `agent-skills-toolkit` to its `v1.2.0` release tag (commit `c1ecd26`), from `v1.1.0`; entry `version` 1.1.0 -> 1.2.0. Registry `metadata.version` 1.7.0 -> 1.8.0. v1.2.0 retires the `U10` (no-dashes) check from the Standard spine (Standard v0.11, 29-check spine).

## [1.7.0] - 2026-06-03

Re-pinned `agent-skills-toolkit` to its second Gold release (`v1.1.0`).

### Changed

- Re-pinned `agent-skills-toolkit` to its `v1.1.0` release tag (commit `f3250c0`), from `v1.0.0`; entry `version` 1.0.0 -> 1.1.0. Registry `metadata.version` 1.6.0 -> 1.7.0.

## [1.6.0] - 2026-06-03

> Backfilled (the bump shipped in #13 without a CHANGELOG entry).

### Changed

- Re-pinned `pm-skills` to its `v2.25.0` release tag (commit `23e65da`), from 2.24.0; entry `version` 2.24.0 -> 2.25.0. Registry `metadata.version` 1.5.0 -> 1.6.0.

## [1.5.0] - 2026-06-03

> Backfilled (the bump shipped in #11 without a CHANGELOG entry).

### Changed

- Re-pinned `thinking-framework-skills` to its `v0.2.1` release tag (commit `056dbc8`), from 0.2.0; entry `version` 0.2.0 -> 0.2.1. Registry `metadata.version` 1.4.0 -> 1.5.0.

## [1.4.0] - 2026-06-02

Added `agent-skills-toolkit` at its first Gold release (`v1.0.0`).

### Added

- `agent-skills-toolkit` listed, pinned to its `v1.0.0` release tag (commit `f5291c0`), https `url` source, `version` 1.0.0, `strict: true`. Registry `metadata.version` 1.3.0 -> 1.4.0.

### Changed

- `CONTRIBUTING.md` section 5 example now uses the https `url` source form (the `github` shorthand resolves to an install-breaking SSH clone for users without an authorized key), matching `registry-maintenance.md` and the live entries.

## [1.3.0] - 2026-06-02

Added `writing-style-catalog`.

### Added

- `writing-style-catalog` listed, pinned to its `v0.2.0` release tag (commit `3685d65`), https `url` source, `strict: true`. Registry `metadata.version` 1.2.0 -> 1.3.0.

## [1.2.0] - 2026-06-01

> Backfilled (this bump shipped without a CHANGELOG entry at the time).

### Changed

- Re-pinned `thinking-framework-skills` to the `v0.2.0` tag (commit `2b8731e`), from 0.1.0; entry `version` 0.1.0 -> 0.2.0. Registry `metadata.version` 1.1.0 -> 1.2.0.

## [1.1.0] - 2026-06-01

> Backfilled.

### Added

- `thinking-framework-skills` listed (pinned to the `v0.1.0` commit `df7f90e`), https `url` source, `strict: true`. Registry `metadata.version` 1.0.3 -> 1.1.0.

## [1.0.3] - 2026-06-01

> Backfilled.

### Changed

- Re-pinned `pm-skills` to `v2.24.0` (commit `d3f1549`), from v2.23.0. Registry `metadata.version` 1.0.2 -> 1.0.3.

## [1.0.2] - 2026-05-31

> Backfilled.

### Changed

- Re-pinned `pm-skills` to `v2.23.0` (commit `b54cef0`), from v2.22.0. Registry `metadata.version` 1.0.1 -> 1.0.2.

## [1.0.1] - 2026-05-30

> Backfilled.

### Changed

- Re-pinned `pm-skills` to `v2.22.0` (commit `be1e400`), from v2.21.0. Registry `metadata.version` 1.0.0 -> 1.0.1.

## [1.0.0] - 2026-05-26

First launch configuration of the marketplace, tied to the pm-skills v2.21.0 marketplace launch. Staged and validated while private; the configuration goes public at the launch flip.

### Added

- `scripts/validate-registry.mjs` - enforcing registry validator (JSON, schema, per-entry fields, source shape + pinned sha, sha-on-release-tag, no-placeholder, installability smoke), with transient/rate-limit retry handling.
- `.github/workflows/validate-registry.yml` - runs the validator on push/PR to `main` and on a weekly drift-check cron (catches a pinned tag being deleted/moved in a plugin repo between pushes).
- `docs/internal/registry-maintenance.md` - operations doc (add/bump a plugin, CI contract, go-public checklist, rollback).

### Changed

- Pinned the `pm-skills` entry to the v2.21.0 release tag (commit `1065c3e`), from the v2.17.0 preview pin; entry `version` 2.17.0 -> 2.21.0.
- Bumped registry `metadata.version` 0.1.0 -> 1.0.0.
- Switched the `pm-skills` source from `github` shorthand to an explicit https `url` source. The `github` shorthand made Claude Code clone over SSH (`git@github.com:`), which fails for any user without an authorized SSH key; the https `url` clones over HTTPS and works for everyone. The validator now accepts both `github` and `url` sources.

## [0.1.0] - 2026-05-21

Initial private preview registry.

### Added

- `.claude-plugin/marketplace.json` - thin registry listing `pm-skills` (pinned to the v2.17.0 commit), `metadata.version` 0.1.0.
- `README.md` (Preview banner, quick start, plugins table, migration-during-transition section), `CONTRIBUTING.md` (the listing contract), `LICENSE` (Apache-2.0).
