# Current State

Updated: 2026-11-20
Branch/worktree: `main` in the iCloud tree `~/Documents/GitHub/OpenCone`
Last verified commit: bdfaf67 (App Store build 27 is 4d3abee)

## Objective
Gunnar, 2026-11-19: "also, please normalize and match my github release for this apps version.  i want this on the
app store". OpenCone 3.2 is 3.1 plus the App Store rating request (fe9d398) and the version bump (4d3abee).

## Status
Done. 3.2 is live: READY_FOR_SALE in App Store Connect, and the App Store lookup gives version 3.2 released
2026-11-20T03:18:42Z (November 19, Pacific). Build 27 (Xcode Cloud run 27, commit 4d3abee). The GitHub release
"OpenCone 3.2" is Latest and its first line says "Released November 19, 2026.".

| What | Value |
|---|---|
| What's New | `scripts/asc/listing-3.2.json` (the plain version from 2026-11-19, after Gunnar called the first one cringe), laid out like OpenIntelligence's `fastlane/metadata/en-US/release_notes.txt` (a summary line, CAPS sections, spaced bullets, a closing line), saved and read back |
| Description | 3.1's plus one bullet under ANSWER SETTINGS: new OpenAI models show up on their own, and models being shut down leave 30 days ahead (2,723 characters), saved while in review and read back |
| Review notes | `scripts/asc/review-steps-3.2.txt`: 3.1's steps plus step 6, the rating sheet and "Rate OpenCone"; the 8 credential lines kept |
| Age rating | four new questions answered No on the 3.2 app info (`socialMedia`, `socialMediaAgeRestricted`, `sharedLocation`, `datingAndRelationships`); the first submit failed with "You must provide a value for the attribute 'socialMedia'". Rating still 4+ |
| Screenshots | the 8 from 3.1, carried over by App Store Connect |
| China mainland | not sold there (`CANNOT_SELL`), so the AIGC and Security Assessment rows stay empty |
| GitHub | "Release 3.1" renamed "OpenCone 3.1" with the backfilled releases' format; tag `v3.1` moved from 04267d1 to eeec127 (run 25's commit). "OpenCone 3.2" at 4d3abee, Latest since 2026-11-19 |

## Where this work is recorded (2026-11-20)
The rating request and the 3.2 release were started from an OpenIntelligence session (2026-11-14) but ran in this
repo; the transcript is under this repo's Claude project. Everything durable now lives here: this file, `CLAUDE.md`,
the auto memory for this folder, and three Notion rows: "OpenCone 3.2 on the App Store", "Ask for an App Store rating
with Apple's sheet", and the trap "Going live gives the app a new App Info and new ids". 3.1's row is closed (live 2026-10-02).

## Active Constraints
- Simulator `OpenCone` `C79C772B-967A-4E85-B0A8-57B420CD63F1` (created 2026-11-14; another session tested on 55AF7E43 on 2026-11-17).
  `OpenCone demo` and `OpenCone shots` were gone on 2026-11-14 and were not recreated.
- `.gitignore` has an uncommitted change that is not this work; `.claude/.state/` is untracked. Both left alone.
- A test run rewrites `OpenConeTests/Core/Settings/PineconePreferenceResolverTests.swift.plist`; restore it before committing.
- Every push to `main` without `[ci skip]` starts an Xcode Cloud archive. Push, ship and submit only at Gunnar's word.

## Verification
- `zsh -ic 'python3 scripts/asc/release.py submit --go'` -> "submission 60bdbed2-... is WAITING_FOR_REVIEW; version 3.2 is WAITING_FOR_REVIEW".
- `release.py notes ... --go` -> "saved: kept credential lines intact (1596 characters)"; `attach 27 --go` -> "attached: 27".
- Tests for the rating request: 217 passed, 0 failed (2026-11-14, simulator C79C772B); TEST SUCCEEDED (2026-11-17, 55AF7E43).
- `gh release list` shows OpenCone 1.0, 2.0, 2.2, 3, 3.1, 3.2 (Latest); `git ls-remote --tags` has v3.1 at eeec127 and v3.2 at 4d3abee.

## Blockers / Unknowns
- The rating sheet itself has not been seen on a device.
- Unchanged from before: chunk size/overlap unwired; Pinecone control/data planes on 2024-07; unused `fetchVectors`.

## Exact Next Action
None for 3.2. Next release: point `release.py`'s `VERSION`, `VERSION_LOC` and `REVIEW_DETAIL` at the new version, write
`listing-<v>.json` (What's New in OpenIntelligence's layout, plain for a small update), and ask Gunnar what goes in it.
3.3 exists in App Store Connect since 2026-12-25 (Gunnar: "yes, create both versions and put the keywords in"), not submitted
and with no build: `VERSION` `e5da3330-7683-4931-98f6-705c9b190b3c`, `VERSION_LOC` `bb64a43c-4007-439f-9b93-ed52bf2fb006`,
`REVIEW_DETAIL` `babb1c1c-848b-41bf-9b82-c47b72fb8dfd`; the app info has a new id too (`42142cf3-d3ec-4365-9152-eae224b82f7d`), so look up
`APP_INFO_LOC` again. Its keywords are the approved line in `scripts/asc/listing-next.json` (98 of 100), read back. Everything
else, including What's New, is still 3.2's text. `release.py` still points at 3.2, and the Xcode project still says 3.2.
`python3 ~/ASC/listing-check.py OpenCone` lists what is left; since 2026-12-27 `release.py submit` runs it first and stops if anything is.
