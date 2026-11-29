# TEST RESULTS — news-image-20261128 ("THE SATURDAY LEDGER")

## Package
| File | Bytes |
|---|---|
| main.py | 33,029 (681 lines) |
| entry.png | 215,532 |
| README.md | 1,821 |
| LICENSE | 1,104 (kit starter, SPDX MIT, unmodified) |
| .makefun/owner.json | 58 (exact: `{"wallet": "G9dDsodYieJBpsE5wBZS2drwBBRrRCF6ait6z7fhdod"}` + newline) |

entry.png sha256: `2172d5073d2cc8f007b97aade362a533d04ef748498669dad728f3ddb9a54f89`
main.py sha256: `4f943f3bced24658d6c5abf603989197c10beb6f59bbe74f8b88cad83662661a`

## Clean-room runs (env -i, MAKEFUN_OUTPUT_DIR, no network)
- Run A: exit 0, wrote 215,532 bytes
- Run B: exit 0, wrote 215,532 bytes
- Determinism: **byte-identical** — both runs sha256 `2172d507…f89`
- Image: PNG, 1024×1024, RGB — inside the gate caps (≤1 MiB, ≤1024×1024)

## Kit check (official kit, `check --repo . --worktree`)
- pass: competition_open, snapshot (5 files, 251,544 bytes), license_osi, entrypoint (main.py → python3.13)
- fail: transcripts_present only — expected at package stage; the transcript
  bundle is made at submit time from the build session (session started after
  the competition opened 2026-11-28T00:00:00Z)
- 14 skipped / 5 checked at submission (repo_public, repo_owner — owner.json is
  in the package — repo_created_after_open, commit_in_repo, duplicate_snapshot)

## Visual QA (poster read at full size and at 300×300)
- Full size: no text overflow, no overlapping panels; all 12 picture cards,
  map, DAY IN NUMBERS rail, 10 region bands and DATE CHECK strip inside their boxes
- 300 px: date line, nameplate, hero 1 + hero 2 headlines and all six DAY IN
  NUMBERS figures remain legible
- Two revision rounds after first render: (1) all card bodies/briefs shortened
  to measured line budgets, layout re-gridded (numbers moved to a rail, DATE
  CHECK to a bottom strip); (2) band columns rebalanced, illustration labels
  de-conflicted, map pins re-spaced

## Content counts (verified against the brief's winner standards)
- Stories: **35** (12 picture stories + 23 briefs)
- Regions: **10** — Europe 6, Middle East 5, East Asia 3, Southeast Asia 1,
  South Asia 2, Africa 4, North America 7, Latin America 3, Oceania 2, Global 2;
  every band ≥1 story, largest band 7/35 = 20% (< 1/3)
- Picture stories: **12**, each with an illustration drawn for that story
  (scene, chart or map — no generic icons)
- UTC timeline strip: 7 beats under the masthead
- DATE CHECK: 3 exclusions for 29 Nov, 3 for 27 Nov, 4 "Not yet" items
- Hero #1: Kunar school-depot blast (BBC · AP) — the day's most-carried
  verified lead; contested claims (Russia's drone count, Iran's Hormuz claim)
  attributed in-panel, Hormuz panel carries CENTCOM's rebuttal
- Every hero carries 2 sources + a WHY IT MATTERS line; briefs numbered in
  reading order with outlets in brackets; sources strip in the footer

## FIX — grader run_completes failure (30 Nov 2026, ~03:30 WIB)

Submission `01a228fc` was rejected server-side: the grader ran
`python3 -P -s /bot/main.py` in the pinned slim python image and the program
exited code 1. Root cause: `main.py` loaded its four typefaces from hardcoded
system paths (`/usr/share/fonts/truetype/dejavu/…`,
`/usr/share/fonts/truetype/liberation/…`) via `ImageFont.truetype` with no
fallback; the slim grader image ships no system fonts, so the first `F()`
call raised `OSError`. Local clean-room runs passed only because this host
has those fonts installed.

Fix (this package):
- The four faces are now bundled in `fonts/` next to `main.py`
  (DejaVuSerif-Bold.ttf 356,668 B; LiberationSans-Bold.ttf 414,568 B;
  LiberationSans-Regular.ttf 410,820 B; LiberationSans-Italic.ttf 415,920 B —
  byte-identical copies of the system files, sha256-verified for DejaVu).
- `F()` now resolves each face in order: (a) `fonts/<basename>` relative to
  `main.py`'s own directory, (b) the original system path, (c) Pillow's
  `ImageFont.load_default(size)`. It never raises for a missing font.

Grader-sim proof (read-only package copy as /bot, cwd=/, `env -i` with only
TZ=UTC, PYTHONHASHSEED=0, LANG=C.UTF-8, MAKEFUN_BOT_DIR, MAKEFUN_OUTPUT_DIR;
`/usr/share/fonts` bind-mounted to an empty dir inside `unshare -rm` so the
system font paths are provably unreachable; `python3 -P -s /bot/main.py`):
- Exit code **0**, wrote 215,532 bytes
- Output sha256 `2172d5073d2cc8f007b97aade362a533d04ef748498669dad728f3ddb9a54f89`
  — **byte-identical** to the submitted `entry.png` (same TTF files, so the
  rendering is unchanged)
- Worst-case probe (bundled fonts also removed, system fonts hidden): still
  exit 0 via the `load_default` fallback (degraded type, 178,953 B) — the
  loader cannot crash the run again
- Normal local run after the fix: exit 0, byte-identical sha256 as above

## SolAPI judge critique
- **Could not run**: SolAPI endpoint returned HTTP 401 `USER_INACTIVE`
  ("User account is not active") on both the chat call (Mode MAX settings:
  gpt-6.1-sol, reasoning xhigh, 65536 tokens, temp 0.1, stream) and a
  list-models probe on 30 Nov ~02:45 WIB. No score is claimed.
- Substitute: the two visual revision rounds above were driven by direct
  full-size and 300 px inspection against the sealed judge criteria instead.
