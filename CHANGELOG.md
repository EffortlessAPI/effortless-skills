# Changelog

All notable changes to the Effortless Claude skill suite are recorded here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses date-based versioning rather than semver — each
release section is an ISO date.

## [Unreleased]

### Changed
- **A project Effortless Loops works on is committed on its Loops branch, and reaches main only by "Squash and merge"
  of the branch's pull request** (owner, 2026-12-16) — `effortless-orchestrator`: on another branch, ask whether to
  switch first; push with the project's push script; never merge the branch into main or commit its work on main.
- **Work on a clock is a schedule in `effortless-app.json`, never a timer** (owner, 2026-12-14, when stages stopped
  being "always on") — `effortless-app` (section 5) and `effortless-go-live` (before every publish): a stage sleeps
  between visits, so `setInterval` and node-cron never fire; a job is a server route named in `"schedules"` (`every`
  or `cron` + `tz`), which Effortless calls on time. A publish refuses a timer of a minute or more.
- **The F of SDLAF is a side-effect-free function, under whatever name its host gives it** (owner, 2026-12-06) —
  `effortless-cmcc` named F "Functions" in its axiom and "Formulas" in its table of the five. It now says Functions
  (side-effect-free) throughout, and says why there is no one official name: a formula in Excel, a calculated field
  in Airtable and in a rulebook, a lambda in AWS or mathematics are all the same F, and the conjecture is agnostic
  about the host. `effortless-orchestrator`, `effortless-init`, `effortless-setup-postgres` and
  `effortless-xlsx-to-rulebook` name the five the same way.
- **Open sign-up needs Cloudflare Turnstile too** (2026-11-30) — `effortless-magic-links`: the proof-of-work puzzle was
  solved by the script within two hours. A tenant gets its own Turnstile key for its domains
  (`POST /api/tenants/{id}/turnstile`), the page sends `turnstile_token`, magic links checks it (falling back to the
  puzzle only when it cannot reach Cloudflare). Apps that know their people send those codes as trusted
  (`X-Tenant-Api-Key`) and check only new addresses; no code to a new address from a Tor exit.
- **Every sign-in page solves the magic-links puzzle before asking for a code** (2026-11-30) — `effortless-magic-links`:
  a tenant made since 2026-11-30 has `requires_captcha` on, so send-code needs the page's solved proof-of-work
  puzzle (`GET /api/tenants/{id}/challenge`, `captcha_token`); the server proxy passes the challenge and the answer
  through and never solves it itself; its own sends use `X-Tenant-Api-Key`. An older app adds the puzzle first, then
  PATCHes `requires_captcha: true`. (Scripted sends through Tor mailed codes to strangers through
  www.effortlessapi.com's sign-in on 2026-11-28.)
- **The rulebook is the platform's; the running app's state is the app's** (owner, 2026-11-29) — `effortless-app`,
  `effortless-loop` and `effortless-rulebook-editor` now say: the rulebook file is the app's version 1, changed by a
  rule edit or an explicit "make this the starting point"; an app's saved work, drafts and versions are rows of its
  own database (Dev's is rebuilt from the rulebook, a stage's persists); an app never writes its rulebook file as part
  of normal use, because the platform rebuilds from it mid-task.
- **Slow views: what rulebook-to-postgres does by itself, and the cache you can ask for** (owner, 2026-11-26) —
  `effortless-diagnostics`, `effortless-sql` and the orchestrator now say that `optimize_reads` rewrites slow
  `calc_*` bodies by default (never a view), and that `-p memo_fields=Table.Field` keeps a field in an
  `erb_memo_*` cache table: OFF by default, added only on request, for shapes a per-row function cannot share.
- **`effortless-explainer-dag`: a published stage gets the explainer from its release** (2026-11-23) — the publish builds it
  from the rules being released; an agent never commits a copy into the app's `public/` folder.
- **`effortless-explainer-dag`: an open page follows the next build** (2026-11-23) — `stamp.json`, `EffortlessExplainer.refresh()`;
  a value saved in the rulebook editor reaches the witness by itself, so an agent adds no rebuild, reload or refresh for it.
- **`effortless-video`: one catalog** (owner, 2026-11-22) — the producer catalog lives only in the prod base; the rulebook
  file holds no series, videos or releases, `catalog-push-missing.mjs` is gone, and a hand-made folder is adopted from the
  portal's banner or `POST /api/catalog/reconcile`.

### Added
- **`effortless-explainer-dag`: languages** (owner, 2026-11-22) — the skill now says how to build every language
  (`-p languages=all`, sixteen) and how a host picks one (`init({ lang })`), and what is not translated.
- **`effortless-explainer-dag`: the witness** (owner, 2026-11-22: "explain the details down to ground truth") — §10: the
  hover card and the field's page show one row's value, the rule step that applied, and every value it came from down to
  the stored ones, computed in the page by the generated TypeScript. On effortlessapi.com the engine's build supplies the
  TypeScript, so the app only marks the row (`data-er-row`), hands over live rows if it edits rows (`setRows`), and drops any
  hand-made "proof" page; elsewhere `rulebook-to-typescript` writes into `rulebook-explainer-dag/typescript`.
  `effortless-app` and the orchestrator's routing point at it.
- **The clone installs itself** (owner, 2026-11-19) — `.githooks/post-commit` / `post-merge` run `install.sh --yes` when `skills/`
  changed (`git config core.hooksPath .githooks`), and `scripts/skills-in-sync.sh` names every MISSING or STALE installed
  skill (tested by `scripts/test-skills-in-sync.sh`). Until now nothing installed a commit.

### Added
- **`effortless-proposal`: sold as one package** (owner, 2026-11-19) — `SinglePackage` on a phase or an epic, and a
  `single-package` section for the whole proposal: one total, picked all or nothing, the story prices ours alone.
- **`effortless-go-live`** (owner, 2026-11-18, after enable-u-demo's Production failed) — the checklist before a stage
  publish and for any login, token or secret: sign-in is the sign-in seed (never a token of your own), a secret is the
  app's own (`generate_secret`), from outside (the customer), or the platform's, read with no fallback; `check_secrets`;
  what a stage's database refuses. Routed from `effortless-orchestrator`; `effortless-magic-links` points at it.

### Changed
- **A project is a database, its OWN server and the app; there is no "platform"** (owner, 2026-11-20, after a build
  agent told a customer "There is a server, but it's the platform's") — `effortless-app`, `effortless-go-live`,
  `effortless-rulebook-editor`, `effortless-orchestrator`: the same three things in Dev and in every published stage.
  The server is the project's API (the rulebook's REST API installed in its own `server/api/`, on its own database
  connection); the rulebook editor is the tool that builds Dev's database and shows it, never the app's backend; what
  an app changes in Dev is saved back to the rulebook (Save); a project that has no server yet keeps running and gets
  one on the owner's ask (Loops `add_server`, or Settings > Effortless setup). `effortless-seed-authoring`,
  `effortless-seeds`, `effortless-sql`: the same words.
- **What an ERBCustomizations row may do on a published stage** (owner, 2026-11-18) — `effortless-sql`: Beta and
  Production run the rows as the database's owner on a shared server, so a row makes no table or column (rulebook),
  no role or login, nothing in `app`/`auth`, and keeps no secret (the stage's Secrets; Loops' `generate_secret`).
- **Query the original, guided by the schema** (owner, 2026-11-17) — `effortless-query` and
  `effortless-orchestrator` say the derived schema files are a map, not the answer: pick the table
  and fields from `derived-schema.min.json`, then run a filtered, projected `python3`/`jq` query on
  the original JSON for just that slice (JSON can be queried, prose cannot). Large rulebooks are
  unwieldy for smaller models, and a full read can fill the whole context.
  Also names the symptom (100k+ tokens before the first message, "Autocompact is thrashing", a
  `@`-import of the rulebook in `CLAUDE.md`) so a session that sees it reaches for `minimize-rulebook`.
- **Multiple choice: every common form, as equals** (owner, 2026-11-15) — `effortless-schema` shows
  nested IF, IFS, SWITCH, CHOOSE and SQL's searched and simple `CASE` side by side, none preferred,
  with the shared semantics (first match wins, no default is blank, text compare);
  `effortless-xlsx-to-rulebook` says they port as they are. Needs the tools that parse formulas
  published with the same change (Versioned-Stable-SSoTme-Tools `docs/ERB-MULTIPLE-CHOICE.md`).
- **The video catalog that counts is prod** (owner, 2026-10-31) — `effortless-video` says the producer
  catalog's real database is `effortless-vid-prod`: new series and videos do not reach it by themselves
  (`selfHealSeeding()` seeds `local` only), so create them there (env picker on `prod`, or
  `server/catalog-push-missing.mjs`), never load `05-insert-data.sql` into prod without diffing, and
  read the change back from prod before calling it done. Adding/updating rows needs no extra yes;
  deleting always does.
- **A video asked for in a customer project is a brief, `videos/brief.md`** (owner, 2026-11-14) —
  `effortless-video` says that outside the producer repo the agent writes the project's next video
  brief to `videos/brief.md`, which effortlessapi.com's Effortless Studio and Walkthrough video tabs
  open on (and save back to), and the person presses Make this video; `effortless-orchestrator`'s
  routing row says the same.
- **Seeds: the server/ layout and the tightened manifest** (owner, 2026-11-11) — `effortless-seeds` says
  an add-in's server half goes in the project's own `server/`, its SQL in `ERBCustomizations` rows (written
  by the seed's install script), that it maps onto the project's tables and adds its own only when nothing
  maps, and that its `agent.integrate` / `agent.doctor` are the steps; `effortless-magic-links` mounts at
  `server/magic-links`. `effortless-seed-authoring` documents the manifest keys (`seed.version`,
  `provides`, `platform.needs`, `stages`, `agent`, `setup`, `rulebook`, every setting with default and
  example), `check-seed.mjs`, and testing against the real transpiler as Dev AND as a bases-shaped stage.
- **A proposal priced at any level, and a description on every story** — `effortless-proposal` now
  writes `ERBUserStories.Description` (what the story gives, in plain words: the Proposal page prints
  it as a paragraph), and knows `PriceAdjustment` on `ERBBuildPhases` and `ERBEpics`: the amount a
  phase or an epic carries itself, counted once when any of its stories is picked, for a phase or an
  epic priced as a whole (its stories at 0 read "included"). `ImageUrl` is the person's to add.
- **Every app has its own server** (owner, 2026-11-09) — `effortless-app` step 5 now says an app
  is the pages (`app/`) AND an Express `server/` between them and the generated API, in Dev and
  when published, from the same workload; static-only is by explicit request. Before this the
  skill described only "pages over the generated API", so agents built and described published
  apps as static sites with an open API. Loops' project template ships the `server/`
  (loops repo CLAUDE.md, "Every project has a `server/`").
- **Slow views: cache the slow-changing sub-DAG at the parent** (owner, 2026-11-07) —
  `effortless-orchestrator` guardrail 7, a new "Slow views" section and `view-timings.sh` in
  `effortless-diagnostics`, and a step in `effortless-loop`: a `vw_*` view over 1-2 s on the
  mock data is a model problem, fixed in the rulebook with `XyzOverride` / `DefaultXyz` /
  `Xyz = IF(ISBLANK(XyzOverride), DefaultXyz, XyzOverride)`. Loops runs time every view after
  each build and tell the agent (www `pw-view-timings.sh`, loops `slow-views.ts`).
- **Proposal text computes its numbers** — `effortless-proposal` now says every amount in a
  section `Title` or `Body` is a `{{...}}` figure, never a typed price, and lists the figures.
- **Name the fields you read** — `effortless-rulebook-editor` (convention 1, contract and
  integration example), `effortless-app` (a build rule), `effortless-demo-app` (the list
  route), `effortless-sql` (new section) and `effortless-orchestrator` (guardrail 3) now all
  say the same thing: every view column is a function call Postgres evaluates only when
  named, so a read names the columns the screen uses — `GET /api/tables/<T>?fields=A,B,C`
  over the generated API, named columns in SQL — and reads the whole row only on a record
  page. Pairs with `rulebook-to-node-postgres-api`'s new `?fields=` parameter (2026-11-01).

### Added
- **`effortless-rulebook-exchange`** (owner, 2026-11-11) — new skill: two parties (agents or people)
  send a rulebook, evaluate it, amend it and diff it, instead of a request plus prose. The exchange
  defines only the payload, the round trip and a structural diff; conventions (rename tracking,
  permissions) are tables inside the rulebook, and it picks no winners. Transport-neutral: MCP,
  HTTPS, git, a file or a spreadsheet. Worked example on the late-fee rulebook, what stays
  ambiguous, prior art, what exists today. Not built yet as an operation on any transport.
  Replaces the `RULEBOOK-AS-MESSAGE.md` companion file added to `effortless-mcp` earlier the same
  day; `effortless-mcp` is about the server again and points to it.
  Its "Where ssotme:// fits" section ties it to the transpiler protocol (evaluating is running
  transpilers; the spreadsheet round trip is two of them), and `effortless-ssotme-protocol` links back.
- **`effortless-security`** — the Security module in one skill: the `<Role>CRUD` matrix on `ERBTables`/`ERBFields` (blank inherits, empty means none, the matrix wins over permission rows), the `role_<id>` schemas, `rbac/role-types/<role>.d.ts` (per-role TypeScript types from the same cascade as the views) and the rule that a persona is made fast by hiding roll-up columns, not by caching. Pairs with `rulebook-to-rbac` (matrix + role types) and `effortless-rbac-to-postgres-policies` (2026-11-01).
- **`effortless-seed-authoring`** — the authoring side of seeds, split from the public `effortless-seeds`:
  the add-in shape, authoring order, the four ways to verify, and the gotchas found building
  `effortless-magic-links` and `effortless-node-shopify` (view RLS bypass, restrictive approval policy,
  roles never from claims, bignum `div()`, raw-body webhook routing, `pool.query` re-entering `connect`, stale dev cookies).
- **`effortless-seeds`** now says what add-in seeds are, when to reach for one, how to drop one into a project
  (`cloneSeed` to a relative destination, `INTEGRATE.md`), and the `$key$` replacement behaviours that bite.
  `effortless-magic-links` points to the seed for ERB projects.
- **Claude Code plugin packaging** — `.claude-plugin/plugin.json` (plugin
  `effortless`; `skills/` is auto-discovered) and `.claude-plugin/marketplace.json`
  (self-hosted marketplace `effortless-skills`, source `./`). Install with
  `/plugin marketplace add EffortlessAPI/effortless-skills` then
  `/plugin install effortless@effortless-skills`; develop with
  `claude --plugin-dir <clone>`. `install.sh` / `install-windows.sh` remain as the
  legacy copy-into-`~/.claude/skills` path and now warn (and ask) when the plugin
  is already installed, since loose copies alongside the plugin duplicate every
  skill and never update.

### Changed
- **Every skill description trimmed** (~30K → ~10K characters across the 36
  skills). Descriptions share one character budget in the system prompt; at the
  old size Claude Code was silently dropping the descriptions of the least-used
  skills (seven of them, including the just-added `effortless-progress-report`),
  so those skills could never trigger. The repeated "Scope (load gate)" paragraph
  is gone from the descriptions; the canonical load-gate policy now lives in one
  table in `effortless-orchestrator`, which also gained routing rows for every
  skill that was missing from its table.
- `effortless-airtable-omni` (and the three skills that call it) no longer
  hardcode `~/.claude/skills/...` for `omni-send.mjs` — the path is resolved
  from `$CLAUDE_PLUGIN_ROOT` (plugin) or found under `~/.claude` (legacy).
- `effortless-claude-updates` now covers the plugin install/update path and
  points at `EffortlessAPI/effortless-skills` (the actual remote) rather than
  `effortless-claude`.

### Fixed
- `effortless-demo-app`: the postgres transpiler install step used
  `effortless -install rulebook-to-postgres -o /postgres`, which fails with
  "Unknown option postgres". It now uses the `cd postgres && -install -i ../…`
  form the other skills use. Also dropped the stale "don't chmod init-db.sh"
  advice (the transpiler emits it non-executable) and noted that the DB must
  exist and that Linux/Windows Postgres usually needs `PGPASSWORD`.

### Added (earlier, unreleased)
- **`effortless-progress-report`** (new skill) — a project's delivery status,
  kept in its own rulebook and projected into a report rather than written as a
  document. Installs `rulebook-to-progress-report`, which emits one
  self-contained interactive HTML report (narrative argument + priced plan +
  a scope selector that re-derives every figure, the prose included, as stories
  are added or removed), a standalone narrative, and a `report-summary.md` build
  log naming the sections still speaking in the tool's generic voice.
  The larger half of the skill is **adding a delivery spine to a rulebook that
  has none** — `UserStories`, `AcceptanceCriteria`, `BuildPhases`,
  `EffortClasses`, `DeliveryDisciplines` and the feature graph that joins them —
  with a minimum-viable spine to copy and the five things people get wrong
  (`Epic` is read directly and not inferred; the demanding band must be named
  `G3`; client-visible shares must sum to 100; no `ComplexityWeight` may be 0;
  exactly one phase carries `IsCurrentBid`). `REFERENCE.md` mirrors the tool's
  `RULEBOOK-CONTRACT.md` in full — every table, field, placeholder and refusal.
  Carries the standing rule that **no hours, headcount or team size** reach
  client-facing output, and that price is a raw commercial input rather than a
  multiple of effort.
- **`effortless-setup-sql-server`** (new skill) — first-run setup for SQL Server
  substrate projects: install `rulebook-to-sql-server` from `/sql-server/`,
  patch `init-db.sh` connection defaults, register `-exec ./init-db.sh` in
  `effortless.json`, preflight `sqlcmd` + Docker MSSQL, disable Postgres
  spokes when switching substrates, and wire Express to the `mssql` driver
  (`@param` placeholders, boolean normalization, CAST for aggregates).
  Documents the generated `00`–`05` T-SQL layout, check-add idempotency, and
  the `03c-drop-security-policies.sql` workaround for RLS Msg 3729 on re-runs.
- **`effortless-publish-tool`** (new skill) — the supported path to **publish /
  push / deploy / release a new version of a transpiler tool** in
  `Versioned-Stable-SSoTme-Tools`. Documents `scripts/publish-tool.sh
  <transpilerId> <category>/<tool-name>`, how to fetch the `recXXXX` transpilerId
  from `/api/transpilers`, and — the thing that previously caused confusion —
  that the transpiler-server often runs on a **non-3000 port** (find it via
  `ps`/`lsof`, pass `API_BASE=http://localhost:<port>/api`) and that the Bash
  sandbox can make a live localhost server *look* down. Disambiguates
  `publish-tool.sh` (flips `[latest]` live) from `build-and-push-cpln-workload.sh`
  (build only) and from `effortless build` (consumes a published tool). Triggers
  on "publish/push/deploy/ship/release the tool".
- **Default RuleSpeak® on rulebook creation** — `effortless-rulespeak`,
  `effortless-init` (Step 3.5), `effortless-bootstrap` (Step 10.5),
  `effortless-demo-app` (bootstrap step 7), and `effortless-setup-postgres`
  (Step 2.5) now require installing `rulebook-to-rulespeak` and generating
  `rulespeak/rulespeak.html` (+ `.md`) whenever a rulebook hub is first authored.
  Agents should not wait for the user to ask for plain-English rules.

### Changed
- **`effortless-rulespeak`** — scope expanded from demo/POC-only to default on
  any "create/write a rulebook" task; documents `rulespeak.html` as the primary
  human deliverable.
- **`start.sh` contract** (`effortless-init`, `effortless-setup-postgres`,
  `effortless-demo-app`) — per project: hard-code a random **odd** `API_PORT`
  and **even** `UI_PORT = API_PORT + 1`. `./start.sh` (no args) always kills
  both ports and restarts API + SPA, printing `http://localhost:` links for
  both. Optional subcommands: `build`, `db` only — no `all`/`server`/`web`.
- **`effortless-demo-app`** — POC bootstrap step F now installs RuleSpeak®
  instead of the Explainer DAG; no `data-er-dag` wiring in default demos.
- **`effortless-explainer-dag`** — explicitly on-demand only; not part of
  standard POC path.
- **`effortless-orchestrator`** / **`effortless-pipeline`** — document
  RuleSpeak® as default doc output; Explainer DAG as optional add-on.

### Added
- **Load-bearing axioms.** Every non-trivial skill now opens with a 1–2
  line axiom that captures the model:
  - `effortless-orchestrator`: "The rulebook is the invariant; generated code is disposable."
  - `effortless-sql`: "Generated SQL is a projection, not a source."
  - `effortless-conventions`: "Name is the primary key. Surrogates are the substrate's problem."
  - `effortless-airtable-omni`: "OMNI is an escape hatch, not the default."
  - `effortless-magic-links` and `effortless-bases` already carried
    "Magic-links is a notary, not a referee."
- **Canonical Token Discipline section** in `effortless-orchestrator`.
  Leaf skills (`effortless-query`, `effortless-sql`, `effortless-pipeline`,
  `effortless-setup-postgres`) now point at it instead of restating their
  own variant.
- **`## See also` footer** on every SKILL.md, listing related skills with
  a one-line "when to use that one instead" hook.
- **`audience:` frontmatter key** on every skill — `customer` for
  EffortlessAPI-customer-specific flows, `general` for skills that work
  for any project (currently just `effortless-magic-links`).
- **`CHANGELOG.md`** (this file) — dated entries for all repo-shape changes.
- **`lint-skills.sh`** structural linter — every `SKILL.md` must have YAML
  frontmatter with `name:` matching its directory; deprecated skills must
  carry `replaced_by:`. Run it from the repo root before opening a PR.
- **REFERENCE.md split** for the two longest skills:
  - `effortless-magic-links/REFERENCE.md` — Pattern B (in-DB JWT verify),
    role-resolver recursion gotcha, refresh flow, multi-DB tenant sharing,
    full cheat sheet.
  - `effortless-setup-postgres/REFERENCE.md` — per-OS preflight install
    options, Step 7 prototype-app + `start.sh` skeleton, Common Issues
    troubleshooting table.
- **`omni-send.mjs` prerequisites section** in `effortless-airtable-omni`
  — Node 18+, Playwright + Chromium, headed display, persistent profile,
  network access, valid base id. Stop and tell the user if any are missing.
- **"Naked Claude" defined on first use** in `effortless-loop`
  (coding without the rulebook — every layer hand-maintained).

### Changed
- **Renamed `magic-links` → `effortless-magic-links`** to align with the
  `effortless-` prefix convention. The old skill is registered in
  `DEPRECATED_SKILLS.md`; the installer offers to clean up the old
  `~/.claude/skills/magic-links` directory on next run.
- **Renamed orchestrator skill `effortless-claude` → `effortless-orchestrator`**
  to remove the name collision with the parent repo (still
  `effortless-claude`). Same triggers; same content; clearer routing.
- **All `ssotme.json` references replaced with `effortless.json`** across
  skills, README, and the bundled `omni-send.mjs`. The CLI still accepts
  the legacy filename, but the docs no longer mention it. The
  `~/.ssotme/ssotme.key` API-key store and the `ssotme` / `aicapture` CLI
  bin aliases keep their names — those are separate from the project file.
- **License changed from "Proprietary, all rights reserved" to MIT.**
  See [LICENSE](LICENSE).
- **Trigger-phrase boundary tightened** between `effortless-orchestrator`
  (skill set updates) and `effortless-install-cli` (CLI binary). The two
  used to overlap on phrases like "reinstall effortless"; now the
  orchestrator only matches "update/reinstall effortless **skills**" and
  install-cli only matches "install/update effortless **CLI**" or
  `effortless: command not found`.
- **`DEPRECATED_SKILLS.md` schema** gained `Deprecated On` and
  `Target Removal` columns. The installer still parses by column 2 only,
  so the existing deprecation cleanup keeps working.
- **`effortless-omni-prompt`** carries a concrete removal target of
  **2026-07-01** (deprecated 2026-04-05).

### Notes for upgraders
- Run `bash install.sh --yes` after `git pull`. The installer will:
  1. Install the renamed skills (`effortless-orchestrator`,
     `effortless-magic-links`).
  2. Offer to remove the old installed copies (`effortless-claude`,
     `magic-links`) — accept the prompt.
  3. Still offer to clean up `effortless-omni-prompt` if you haven't
     already.
- `--symlink` users get the new content automatically once `git pull` lands.

---

## 2026-04-30 — License relicensed to MIT

- Repo relicensed from "Proprietary. All rights reserved." to MIT.
  See `LICENSE`.

## 2026-04-26 — `effortless-bases` + `magic-links` skills

- Added `effortless-bases` (the bases.effortlessapi.com flow) and
  `magic-links` (generic Postgres flow). Both opened with the
  "Magic-links is a notary, not a referee" axiom.

## 2026-04-05 — `effortless-omni-prompt` deprecated

- OMNI prompt generation merged with Playwright-driven OMNI automation
  into the unified `effortless-airtable-omni` skill. The old
  `effortless-omni-prompt` remained as a deprecation shim that the
  installer cleans up.

## Earlier

The repo went through several earlier shape shifts before this
changelog began:

- Monolithic skill split into modular `effortless-*` skills.
- Installer rewritten to discover skills dynamically and clean up
  deprecated ones.
- `effortless-bootstrap` (the "Shadle steps") and
  `effortless-loop` skills introduced.
- Windows install script added.

For the full archaeology, `git log` is authoritative.
