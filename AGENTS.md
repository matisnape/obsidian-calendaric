# Calendaric — rules for coding agents

Calendaric is an Obsidian plugin (TypeScript, bundled by esbuild into `main.js`) that shows a
calendar and opens daily, weekly, monthly and yearly notes. Read `docs/code-map.md` for the
layout, `docs/backlog/AGENT.md` for how tickets work. This file holds the rules that cost a
review round when they were missed.

## Commands

| What | Command |
|---|---|
| Install | `npm install` |
| Build (typecheck + bundle) | `npm run build` |
| Tests | `npm test` (vitest) |
| Lint | `npm run lint` |
| Acceptance-criteria gate | `npm run check:ac` |
| Release gate (typecheck + lint + test) | `npm run verify` |

- CI (`.github/workflows/ci.yml`) runs on pull requests only: the Actions run-minute budget is
  limited. Keep it one job, and never add a `push` trigger.
- CI does not run lint. `release.yml` does, through `npm run verify`. Lint must stay at 0 errors:
  run it locally and add none.
- Never quote a lint, test or gate count from a note or a brief. Measure the base commit:
  `git archive <ref> | tar -x -C <dir>`, symlink `node_modules` into it, run the check there.
  Compare rule categories, not totals; a new category is a must-fix.

## Tracker

- `docs/backlog/` is the issue tracker. Change a status only with `set_status.py`.
- `docs/backlog/backlog.json` is generated. A feature branch keeps it at its base version, so
  never run `build_backlog.py` on one. `report.py` reads that generated file, so on a feature
  branch it shows the base status; read the epic JSON or `set_status.py`'s transition line instead.
- A module a story delivers is not done until `src/main.ts` reaches it. A criterion about what
  the plugin does cannot be settled by a unit test on a module nothing imports.

## Architecture

- `src/main.ts` builds everything. `src/notes/`, `src/fmt/`, `src/granularity/` are plain logic and
  never import `"obsidian"` at runtime. `src/adapters/` is the only code that calls Obsidian's API.
  `src/arch.test.ts` enforces this.
- Get the clock and moment from `window.moment()`, never `import moment from "moment"`. moment is
  not an esbuild external, so an import bundles the whole library, and the pure modules cannot
  import it from `"obsidian"` either. Tests get `window.moment` from `src/ui/test-setup.ts`.

## Weeks and filenames

- A calendar row's week is what the writer produces for the row's first day:
  `getWeekAnchor(days)` gives the anchor, `getWeekNumber(date, weekFormat)` the number. Never use
  `isoWeekday(1)` or `startOf("week")` for this.
- The format decides the week system: `W`/`WW`/`GGGG` are ISO weeks, `w`/`ww`/`gggg` locale
  weeks. The two disagree near a year boundary (2026-12-28 is ISO 2026-W53, locale 2027-W01).
- moment escapes a token two ways: `[...]` spans and a backslash (`\W` prints "W"). Any token scan
  must skip both. `tokenChars` in `src/notes/noteUtils.ts` is the scanner to reuse.
- A week note's identity cannot be constant across a row for every `weekStart` while filenames
  name ISO Monday–Sunday weeks. Do not try. Keep "which week holds this date" (`src/fmt/`) and
  "which number to display" (`src/ui/calendarUtils.ts`) as separate functions.
- The parser must undo everything the writer (`formatWithWeekTokens`) does: `{{weekday:fmt}}`,
  locale month and weekday names, locale digits (`postformat`/`preparse`), escapes.
- Render a format with the repo's own moment before asserting what it does. Reasoning about
  moment's output was wrong three review rounds in a row.
- Accepted debt, not bugs: odd runs of three or more backslashes, malformed nested brackets
  (`[W[WW]`), and moment's full escape grammar (`\DDD`). The settings UI cannot produce them.

## Tests

- Writer/parser tests round-trip: `parseFilename(formatWithWeekTokens(fmt, date), fmt)`. Never
  assert a hand-written filename.
- Pin the assertion's own locale: `date.format("YYYY-MM-DD")` renders in the active locale too.
- `en-gb` weeks are ISO weeks, so a locale-week test using it cannot fail. Define a synthetic
  locale with `week: { dow: 2 }`.
- Default `weekStart` hides week-format bugs. Use `weekStart: "saturday"` with a date like
  2026-08-01 to make the format observable.
- DOM tests: put `// @vitest-environment happy-dom` on the first line. The default stays `node`.
  `src/__mocks__/obsidianDom.ts` restores Obsidian's `createEl`/`toggleClass`/… patches; derive
  that method set from all of `src/`, not one folder.
- Never credit a test by its title. Break the code it claims to guard and watch it go red.
  Example: a prefix-match test whose format already matched the full filename never exercised
  `allowPrefixMatch`.
- When a test asserts on a CLI failure, set `stdio: ["ignore", "pipe", "pipe"]`. Otherwise
  `execFileSync` also prints the child's stderr into the test output, which reads like a failure.
- `scripts/release-check.test.mjs` commits in temp repos. With global commit signing on, it hangs
  on the signer. Run it with a `HOME` whose `.gitconfig` sets `commit.gpgsign = false`.

## Obsidian API facts

- `registerHoverLinkSource` is a method on `Plugin`, not on `Workspace`. The event is `hover-link`
  (not the pre-1.0 `link-hover`). An unresolved `linktext` is intended: Obsidian's popover says
  the note does not exist yet.
- `addCommand` returns the command with its id prefixed by the plugin id. Keep that object and
  call `removeCommand(command.id)`.
- `loadData()` never throws: a missing file gives `null`, invalid JSON gives `undefined`.
  `saveData()` never rejects, and the desktop write is not atomic. An atomic write needs a temp
  file plus rename.
- `minAppVersion` is `1.13.7`. Never set a Catalyst (early access) version. `versions.json` maps
  each plugin version to one app version: edit the row, never add a second one. Why 1.13.7: see
  README.md. `node_modules/obsidian` types are older, so tsc cannot catch a call that needs a
  newer app.
- Plugin rules: https://docs.obsidian.md/Plugins/Releasing/Plugin+guidelines and
  https://docs.obsidian.md/Developer+policies. No network calls, no telemetry, register every
  listener with `this.register*`.

## GitHub

- This repo is a fork of `obsidianmd/obsidian-sample-plugin`. `gh pr create`, `gh pr view` and
  `gh pr checks` default to the parent: pass `-R matisnape/obsidian-calendaric`.
- Stacked pull requests: use `gh stack`; GitHub rebases children when a parent merges. A branch
  outside a stack gets no CI after a retarget: rebase it and force-push.
- `docs.yml` deploys Pages keyed by commit sha. A cancelled deploy cannot be rerun for that sha:
  land a new commit on `master` matching the `docs.yml` paths filter.
