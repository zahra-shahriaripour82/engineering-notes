## 2026-10-03 · Week 1 Sat

- Learned: a user story needs "so that"; acceptance criteria must be testable
- Confused: how small a story should be
- Mistake I won't repeat: putting 3 actions in one story

## 2026-10-04 · Week 1 Sun

- Learned: features = what the app does; quality attributes = how well
- Learned: a good scenario has a number or yes/no check
- Learned: JOIN matches rows by ID; LEFT JOIN keeps rows with no match
- Learned: microtasks (promises) run before macrotasks (setTimeout)
- Confused: write quality attributes was hard for me
- Next step: Day 3, the ERD (database diagram)

## 2026-10-05 · Week 1 Mon

- Learned: an ERD shows tables, columns and how they connect (PK, FK)
- Learned: a many-to-many link needs a middle table (coach_session_types)
- Learned: the role lives on memberships, so one person can be a
  client at one gym and a coach at another
- Learned: constraints are rules the database enforces even if the app
  has a bug (UNIQUE, CHECK, FOREIGN KEY)
- Double-booking: a partial UNIQUE index on (coach, starts_at) WHERE
  status = 'booked'. If two clients book the same slot at once, the
  database accepts the first and rejects the second. Weakness: it
  doesn't catch overlapping sessions with different start times.
  That gets fixed in week 9.
- Confused: designing the ERD from scratch felt too hard; I used the
  reference version
- Next step: Day 4, module map + ADRs + event-loop puzzles## 2026-10-06 · Week 1 Wed

## 2026-10-06 (Week 1, Tue)

- Module map: CoachSlot has 7 modules, like gym departments. Each table has
  exactly one owner module, and dependencies only go one way, with no circles.
  Booking depends on availability, catalog, organizations, notifications and audit.
- ADRs: an ADR records one decision with Context, Decision and Consequences,
  so a future developer knows WHY we chose it. One file per decision.
  - ADR-001: modular monolith, because it is one app that is simple to run, with clear module borders.
  - ADR-002: store times in UTC plus each gym's IANA time zone, because of daylight saving time.
  - ADR-003: server sessions instead of JWT, because a removed coach must lose access
    immediately. The cost is one database lookup per request.
- Event loop: Node has one thread. The order is: sync code, then ALL microtasks
  (Promise.then, code after await, queueMicrotask), then ONE setTimeout, then microtasks again.
  setTimeout(fn, 0) does not mean "now".
- Hardest part today: Event loop

## 2026-10-07 / 10-07 (Week 1, Wed)

- Free slots: store times as minutes since midnight, loop in 30-min steps per range,
  and a slot is valid only if slot + 30 <= end (it must END before work ends).
- TypeScript narrowing: after `if (status === 'booked')` TS knows the exact type.
  assertNever(x: never) in a switch's default = compile error if I forget a status.
  Result<T, E> = { ok: true, value } | { ok: false, error }: "too late to cancel" is a
  normal answer, not a crash, and the caller must handle both.
- Stories vs ERD: every story hides facts the app must remember. If a fact has no
  table.column, it's a gap. Fixed 4: invites, password_resets, gym contact, memberships.status.
- Pattern: "a link that works once and expires" = token (unique) + expires_at + used_at.
- Some rules live in the DATABASE (unique token, no double booking), others in APP code
  (24h cancel rule, password length).
- Hardest part: stories vs ERD

## 2026-10-11 / 10-11 (Week 1, Sun)

- SQL Aggregation: `COUNT()` counts rows, while `GROUP BY` divides rows into groups before counting. Pattern: "how many of each?" = `GROUP BY ...` + `COUNT(...)`.
- `LEFT JOIN` + `IS NULL`: useful for finding records that have no related records. Example: clients who have never booked.
- `ORDER BY ... ASC/DESC`: controls result order. `ASC` = earliest/smallest first, `DESC` = latest/largest first. `LIMIT` restricts how many rows are returned.
- `LIKE`: pattern matching. `LIKE 'cancelled%'` means the value starts with `cancelled`; `%` means any number of characters.
- `DATE()`: extracts the date from a timestamp. `date_trunc()` can find the start of a period such as a week.
- SQL query pattern: `SELECT` = what I need, `FROM` = where it starts, `JOIN` = which tables I need, `ON` = how tables connect, `WHERE` = which rows, `GROUP BY` = how to group, `ORDER BY` = how to sort.
- Database constraints: the double-booking rule is enforced by a partial unique index. PostgreSQL correctly rejected a second `booked` booking for the same coach and start time.
- Step 2: completed the seed data, tested the double-booking rule, and wrote 10 business queries for CoachSlot.

Lesson: Don't memorize SQL as isolated commands. Think in patterns: connect tables → filter rows → group rows → aggregate → sort the result.

## Week 1 — Learning Log

- I learned that user stories help me see the big picture of the project and understand its requirements.
- I learned that an ERD helps me see the tables, relationships, and foreign keys before I start writing the database.
- I learned that database constraints can protect important business rules. For example, a unique index can stop a coach from having two active bookings at the same time.
- I learned that `GROUP BY` creates groups and `COUNT(*)` counts the rows in each group.
- One mistake/confusion I had was struggling with writing user stories and SQL queries. All of these topics were new to me, so I am still a little confused.

2026-10-13 (Week 2, Day 1)

- Team setup: templates and CONTRIBUTING live in the repo because the workflow is code too:
  it's versioned, reviewed in a PR, and everyone sees the same rules.
  The first PR has to be filled by hand because GitHub reads the template from main, not my branch.
- Issue first, then branch: the issue says WHY and WHEN IT'S DONE before any code exists,
  so I don't build extra, and `Closes #n` links the code to its reason.
- A good issue title says what I BUILD, not how I TEST it ("one error format", not "I get 404").
  "Depends on" = the minimum it needs, not what came before it.
- Walking skeleton = an empty but real app through every layer (web → API → database → CI → deploy).
  Build it first because the hardest bugs live between layers; fix them while the app is tiny.
- HTTP: 401 = not logged in (missing or invalid credentials); 403 = logged in but not allowed.
  POST is not idempotent, so a double click on "Book" is stopped by the double-booking index → 409.
- Hardest part: team setup

2026-10-14 (Week 2, Day 2)

- Design doc = decide HOW before writing code. It's "correct" when a reader can follow my
  reasoning and disagree with a specific line.
- A decision in 5 moves: situation (forces) → 2 real options → compare with facts →
  "Because [force], [criterion] matters most, so [option]" → what we give up + revisit when.
- One-way door (hard to undo: schema of live data, public API) = think long.
  Two-way door (folder name, a library) = pick the simple option and move on.
- Hosting facts: Render free API sleeps after 15 min (~1 min to wake). Render's free Postgres is
  deleted after 30 + 14 days. Neon's free Postgres doesn't expire (1 GB, pauses after 5 min idle).
  So: API on Render, database on Neon, $0.
- No pre-deploy command on free? Run migrations in the start command. Drizzle skips migrations
  that already ran, so that's safe.
- Errors: a global exception filter, because an unknown route's 404 never reaches my route code.
  A 500 shows only "Something went wrong." + requestId; details go to the logs only.
  /health is a status report with its own body (200 or 503), not an error.
- Request ids: middleware takes a valid incoming x-request-id or creates a UUID; the logger adds
  it to every log line, so I can search one request.
- Headers and cookies
- Hardest part: design doc

2026-10-17 (Week 2, Day 3)

- Monorepo: one root package.json, pnpm-workspace.yaml with `apps/*`, one lockfile.
  `pnpm --filter api ...` runs a command inside one app.
- Drizzle schema = my SQL written in TypeScript. Columns go in the 2nd argument;
  checks, multi-column uniques and indexes go in the 3rd: `(t) => [ ... ]`.
- Special indexes: a partial index is `uniqueIndex(...).on(...).where(sql`...`)`;
  an expression index is `uniqueIndex(...).on(sql`lower(${t.email})`)`.
- `drizzle-kit generate` writes the SQL; `drizzle-kit migrate` runs it. The migration file
  (0000_xxx.sql + meta/) is committed and never edited by hand. To change it, change the schema
  and generate a new one.
- Running migrate twice is safe: Drizzle remembers which migrations ran (AC5).
- The generated SQL can look different from mine (quotes, names, foreign keys at the end) and
  still be the same database. Compare meaning, not formatting.
- .env holds secrets (DATABASE_URL). It's in .gitignore before it exists. .env.example shows
  which variables are needed, without values.
- One `db` object for the whole app, because each connection is expensive; a pool shares them.
- /health: try `select 1`. OK means 200 `{api:"ok",database:"ok"}`; error means 503 `{api:"ok",database:"down"}`.
  I set the status with `res.status()`, not `throw`, so the global error filter won't rewrite the body.
- Test the failure path on purpose (wrong password), not only the happy path.
- Hardest part: Drizzle schema

# Learning Log — 2026-10-19

- Learned how `HttpException` represents HTTP errors and how `@Catch()` allows a filter to catch all exception types.
- Learned how `ExceptionFilter`, `ArgumentsHost`, `switchToHttp()`, `getRequest()`, and `getResponse()` work together to handle HTTP errors.
- Learned how to register a global exception filter using `APP_FILTER` in a module.
- Understood why `APP_FILTER` is preferable to `app.useGlobalFilters()` when tests create the application without running `main.ts`.

### 2. API Error Handling and Security

- Learned to return a consistent error format with an error code and request ID.
- Understood why unexpected `500 Internal Server Error` responses should contain a generic message rather than exposing `exception.message`.
- Learned that actual error details should be logged on the server for debugging.
- Learned how to handle `404 Not Found` errors separately from unexpected server errors.

### 3. Request ID Handling

- Learned how request IDs help correlate API responses with server logs.
- Practiced testing three request ID scenarios:
  - Generate a UUID when the client does not provide an ID.
  - Preserve a valid client-provided request ID.
  - Reject an excessively long ID and generate a replacement.
- Learned how to test response headers and error response bodies.

2026-10-24 (Week 2, Day 5)

- A new machine = clone + install + .env + database + migrate. Code is in git; secrets and data are not.
- Docker Compose Postgres: `docker compose up -d` starts it, `docker compose down -v` deletes the data.
  Postgres reads POSTGRES_PASSWORD only the first time it creates the volume.
- Port binding `127.0.0.1:5432:5432` means only my laptop can reach the database.
- `drizzle-kit migrate` runs the migration files that haven't run yet and records them, so running it
  twice changes nothing. I use it on my laptop, in CI and on Render.
- CI = a fresh computer on every push. It runs lint, typecheck, migrate twice, build and tests against
  a real Postgres service container. The CI database password isn't a secret, because that container
  is thrown away after the run.
- Branch protection with the "ci" check means main only gets green code.
- Environments: local (Docker), CI (service container), production (Neon production branch).
  Same code, different DATABASE_URL.
- Render: build command (install + build), start command (migrate + start), health check path /health.
  Secrets go in the dashboard, never in git.
- Security choice: no GitHub login on Render. The public repo link works, but then there's no auto-deploy,
  so a deploy hook (a secret URL) + a CI `deploy` job (needs: ci, only on push to main) does it.
- Errors have names (EROFS, EBADDEVENGINES). The name is the first clue: search it before guessing.
- Free Render services sleep. The first request after a while is slow (cold start).
- Hardest part: CI

2026-10-26 (Week 2, Day 6)

- A Nest feature = 3 files in one folder: module (wiring), controller (HTTP: paths, params, body,
  status codes), service (logic + database). The controller gets the service through its
  constructor (dependency injection). The module lists both and is imported by AppModule.
- Decorators I used from memory: @Module, @Controller('gyms'), @Get(), @Get(':id'), @Post(),
  @Param('id'), @Body(), @Injectable().
- POST returns 201 by default in Nest; GET returns 200.
- Throwing NotFoundException in the service + my global filter = the right 404 JSON for free.
  That's why Day 4 mattered.
- Pipes (like ParseUUIDPipe) run BEFORE the controller and reject bad input early.
- Drizzle: select().from(t), .where(eq(t.id, id)), insert(t).values(dto).returning().
- Hashing (Set/Map) turns "search again and again" from O(n) into O(1), so many O(n²) problems become O(n).
  - Contains Duplicate: Set of seen numbers. O(n) time, O(n) space.
  - Valid Anagram: count letters in one string, subtract with the other, all counts must be 0. O(n).
  - Two Sum: Map of number -> index. For each x, look for target - x before adding x. O(n).
- curl -v shows the whole request: DNS (resolved, IP), TCP (Trying, Connected to :443),
  TLS (handshake, ALPN h2, certificate subject, issuer, expiry), HTTP request (> lines),
  HTTP response (< lines, including my own x-request-id header).
- curl -w timings: dns, connect, appconnect (TLS), starttransfer (first byte). Each one counts
  from the start. A second run makes DNS faster because of caching.
- Hardest part: curl

### 2026-10-30 (Week 3, Day 1)

- A vague ticket describes a pain, not a solution. My job: separate facts from guesses,
  then turn the pain into stories.
- Product owner questions: ask about people, rules and priorities. Decide the technology myself.
  "I don't know" is also an answer: then I propose a default and write it as an assumption.
- Account enumeration = an attacker learns which emails have an account. It's a trade-off:
  clear messages vs. privacy. I chose clarity + rate limiting, and wrote the risk as ACCEPTED, with a reason.
- Rate limiting: sign-up counts per IP address (many emails, one attacker),
  login counts per email (one account, maybe many computers). Shared gym Wi-Fi = one IP for everyone.
- Good acceptance criteria are testable: "after 15 minutes idle, the next click shows the login page".
- A threat model answers 4 questions: what are we building, what can go wrong, what will we do,
  how do we know it worked. Columns: threat, who/how, impact, defense, proof.
- My stories ARE my defenses (A3/A4/A5 defend against the shared-computer threat).
- Passwords: store only an argon2id hash with a unique salt. Slow on purpose, so guessing takes years.
- Stolen session cookie: HttpOnly (JavaScript can't read it), Secure (https only),
  store a hash of the session ID in the DB, and limit damage with idle timeout + "log out everywhere".
  Server sessions (ADR-003) can be deleted at once.
- Roles answer "what may this user do?" (Week 4). Sessions answer "is this really the user?" (this week).

# 2026-11-7 (Week 3 , day 1)

- Passwords are guessable, so we slow guesses down with argon2. The token has 2^256 possibilities, so guessing is impossible anyway, and fast sha256 is enough.

### 2026-12-14 (Week 4, Day 1: gyms and roles)

- Multi-tenant = one app, many gyms, and no gym ever sees another gym's **data**.
- One account, many gyms: the role lives in **memberships** (user + gym + role), not on the user (Lena is a coach at two gyms).
- Permissions have 3 answers: yes, no, and **own** ("yes, but only my things"). The bugs hide in the **own** cells.
- 403 = I'm in the gym, but my **role** can't do this. 404 = I'm not a member, or the thing belongs to **another gym**. A 403 would tell an attacker the gym **exists**.
- Classic bug: a missing **gym** filter (gym_id), e.g. /gyms/iron-gym/bookings/<Sara's booking id>.
- Invitations: store a **hash** of the token, never the raw one. used_at is a stamp (the link works **once**); expires_at is a moment, not "7 days".
- Audit log: who (actor_id), what (**action**), which thing (**target_id**), which gym, when. Rows are only **added**, never edited.
- GitHub numbers issues and PRs **together** (one count). Build order = what must **exist** first. An issue I can't **test** today goes later (audit log after session types).
- Acceptance criteria: Given / When / Then, with one real role and one action, and "then" = what the function **returns**.
- Strategy: one job, different ways, the same **shape**, and the caller chooses (sort(byPrice); guards with canActivate).
- Decorator: **wrap** something in a layer that adds behavior without changing the original (withAuth(Page); AuthGuard around me()).
- A TypeScript @decorator is only a **sticky note** (a label, metadata). Nest reads it and builds the wrapper. Same name, different thing.
