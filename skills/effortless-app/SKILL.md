---
name: effortless-app
description: >
  Build the app people use on top of a rulebook: personas, user stories per persona,
  routes, then a phone-first app on the project's own server, with provenance on derived
  values and a persona picker. Triggers: "build an app for …", "make this an app",
  "build the screens", "who uses this", "add a page for …". ERB projects.
audience: customer
---

# Effortless App: from a description to the app people use

A rulebook alone is a model. This skill turns it into the app the people
named in the description actually open: who they are, what each of them does,
which screens that takes, and those screens, built on the project's own API
(the rulebook's REST API, in its own server) so every number can explain itself.

Use it whenever someone describes what they want, asks for an app or new
screens, or a new kind of user appears. Run the steps in order; each writes
something the next one reads. Keep going without asking, and state each
assumption in one line.

## 1. The rulebook first

- No rulebook yet → build it from the description with `effortless-bootstrap`
  (vocabulary, glossary, narrative, mock data, normalized schema).
- **Inferences at least as many as raw facts.** Count raw fields against
  calculated, lookup and aggregation fields (the abstract derivative share):
  aim for about 1:1. Every status, total, due date, flag and "how many" a
  screen will show is a field in the rulebook, often several hops from the
  raw facts (`Owners.OverdueHorseCount` from `Horses.IsOverdueForFarrier`
  from the last `FarrierVisits.VisitDate`). This is what makes the app worth
  having: a screen shows a value six hops away with no query written for it.
- 5-10 mock rows per table, enough that every status and branch shows.
- Check the build is clean before any screen (view health, build errors).

## 2. Personas

Who uses this, in their own words. Usually 2-4.

For each: a short `key`, a name people would say ("Barn manager", not
"Admin user"), and one line on who they are and what they come to do.
A persona is a kind of person with a different job, not a permission level.

## 3. User stories per persona

For each persona, 3-8 stories: "As a barn manager I see which horses are
overdue for the farrier, so I can book him this week." Each names the value
or action it needs. A story that needs a number the rulebook does not have
→ add that field to the rulebook now (step 1), not to the app.

Keep acceptance criteria out unless asked; the stories drive the routes.

## 4. Routes

The addresses of the app, nested two levels at most:

```
/horses                 every horse, its stall and farrier status          barn manager
/horses/:id             one horse: owner, feeding, vet and farrier visits  barn manager, owner
/owners/:id/bill        what one owner owes this month and why             owner
```

For each route: the path, one line on what it shows, the stories it serves,
and the personas who see it. Lists get a detail route (`/x/:id`) when a
record has things under it. The first route each persona sees is the one
they would open every morning, with the few numbers that matter on top.

Write steps 2-4 down where the project keeps docs (`app/APP.md` in Loops,
`docs/app.md` elsewhere): personas, stories, routes. The next change reads
it before touching a screen.

## 5. The app

Build exactly the routes from step 4. **A project is three things, in Dev and
in every published stage alike: the database, its own server (`server/`,
Express) and the pages (`app/`, or `web/`).** The pages call only `/api/...`
on the server. The server IS the project's API: its own routes, sign-in, and
the rulebook's REST API (read the `vw_*` views, write base fields), installed
in its own `server/api/` folder and run in its process on its own database
connection.

```
browser -> app/ (pages) -> /api/... -> server/ (the project's API) -> Postgres
```

- **Nothing else is behind a project.** The rulebook editor is the tool that
  builds Dev's database from the rulebook and shows the rules and the data:
  the app never calls it, and a published stage has none. Never say a thing
  is done by "the platform" or "the platform's server".
- **The rulebook is the platform's; the app's own state is the app's.** The
  rulebook file is what the platform builds from: the app's version 1 (rules
  and starting rows), changed by a rule edit or an explicit "make this the
  starting point" (Save in the preview or the editor). What the app does while
  people use it (saved work, drafts, versions 2 and up, settings) is rows of
  its own database, in a table the rulebook declares. Dev's database is rebuilt
  from the rulebook on every build (a scratch copy); a stage's persists. Never
  make the app write its rulebook file, or any file the build reads, as part
  of normal use: the platform rebuilds from it mid-task whenever it changes.
- **`server/api/` is installed, never edited** (not in git): in Dev the server
  takes it from the editor at every start and rebuild; a release carries its
  own build. What a table answers changes in the rulebook.
- **Custom code goes in the server**, one file per resource under
  `server/src/routes/`: a webhook, a call to another service with a secret
  key, an email, who may call what. Secrets live there, never in the pages.
- **Rules never go in the server** any more than in the pages.
- **Work on a clock is a schedule, never a timer.** A published stage (and
  the Build Engine) sleeps between visits, so `setInterval`, node-cron and
  the like never fire there. Write the job as a server route that does the
  work once and is safe to call twice, and name it in `effortless-app.json`:
  `"schedules": [{ "every": "15m", "path": "/api/jobs/sync" }, { "cron":
  "0 9 * * 1-5", "tz": "America/New_York", "path": "/api/jobs/remind" }]`
  (POST unless `"method": "GET"`; `every` is m/h/d, a minute to a week;
  `cron` five fields, UTC unless `tz`). Effortless calls it on time and
  wakes the stage for it; in a stage only that call carries the header
  `x-effortless-schedule` (the schedule's name). A publish refuses a timer of
  a minute or more and gives it back to you; a timer that is not work on a
  clock is marked `// effortless: not-a-schedule`.
- **A project with no server yet** (an older one, or a repository brought in
  with its own app) calls the rulebook's API directly and keeps running that
  way. Never build a NEW app like that, and never add a server in the middle
  of another ask. Add it when the owner asks, or agrees because what they
  want needs one (sign-in, a secret, a route of its own): in Loops
  `mcp__rulebook__add_server`; on effortlessapi.com, Settings > Effortless
  setup > Add the project's server. Then point the app at it
  (`effortless-app.json` `env`: the app's API variable =
  `http://127.0.0.1:$SERVER_PORT`; a built app calls `/api` on its own address).


- **Phones first.** Every route works at 360px wide: lists become one card
  per record, forms take the whole screen, the menu collapses. People use it
  standing in a barn, a shop or a car.
- **Never compute a rule in the app.** No sums, counts, dates or statuses
  worked out in a page; read them from view columns. Missing → rulebook.
- **Name the fields every read uses.** `GET /api/tables/<T>?fields=A,B,C`:
  the API evaluates only those columns (every view column is a function
  call; see `effortless-rulebook-editor`, convention 1). A list names its
  columns, a card names what it shows, a picker asks for `Name`; only a
  record page reads the whole row. A screen that fetches a whole table to
  use two columns is a defect, and the one that makes a wide view slow.
- **Provenance markers on the derived values.** Every calculated, lookup or
  aggregation value on the landing pages and the main pages is marked
  (`data-er-dag="Table.Field"`, the rulebook's PascalCase names, plus
  `data-er-row` = the row's key), always. Whether the explainer reads them is the
  project's switch, OFF by default (owner, 2026-12-10: its graph was 11 MB on every
  visit, and a customer app did not need it): on effortlessapi.com it is the
  Provenance switch in the preview's Status menu (the app's `public/project.json` `provenance`),
  English unless more languages are picked there. Do not install or load the
  explainer yourself; a customer who asks where a number comes from is pointed to
  that switch. Elsewhere, install it with `effortless-explainer-dag` only when asked.
- **A persona picker.** With more than one persona, the app opens on "Who are
  you?" and each persona then sees only its routes; a switch in the header
  changes persona. This is not sign-in (anyone can pick any persona). Real
  sign-in is `effortless-magic-links`, only when asked.
- **Leave the rulebook's bookkeeping out**: ERB* tables and `__meta__` are
  never a route, a column or a menu entry.
- Prove it: the type check passes and one row from each view a route reads
  has the columns it uses.

### In Effortless Loops (the `app/` template)

The template already has the parts; use them, do not write your own tables,
forms or fetch code. `app/README.md` has the details.

- The server → `server/` runs beside the app in Dev and in every published
  stage (`server/README.md`). Add routes to it; do not start it, replace it
  or remove it. A project without one: section 5's last point.
- Personas → `app/src/personas.ts` (`PERSONAS`); the template shows the
  picker and the header switch when the list is not empty.
- Routes → `app/src/routes.tsx` (`ROUTES`): `path` ('horses/:id'), `label`
  for the menu (none for detail routes), `personas`, `render(params)`.
- A list route → `<TablePage table="Horses" columns={[...]} formFields={[...]} detail="horses" />`.
- A detail route → `<RecordPage table="Horses" id={id} back="horses" fields={[...]}>` with
  its child records under it as `<ChildList table="VetVisits" parent={{ field: 'Horse', id }} ... />`
  (Add links the new record to the parent by itself).
- Filter and order with `where` and `sortBy` on view columns (`IsToday`, `ScheduledDate`).
- `RecordList` (and so `TablePage` and `ChildList`) puts provenance on derived columns by itself; anywhere else,
  wrap the value in `<span data-er-dag="Table.Field" data-er-row={rowKey}>`. `data-er-row` (the row's key, its
  `...Id` value) is what lets the hover card show THAT row's actual values down to the stored ones (the witness).
- The explainer is already loaded; do not install it again. For the witness, live rows, or replacing a hand-made
  "proof" page: read `~/.claude/skills/effortless-explainer-dag/SKILL.md`, §10, and do only what it says.

## 6. Tell them

In a few short sentences: who the app is for, what each persona opens first,
and one value to hover to see why it is what it is. Then invite the next
change.

## Changing the app later

A request names a new person → step 2 again. A new need → a story (step 3),
its field in the rulebook if needed, then its route. Update `APP.md` in the
same change, so it keeps matching the app.
