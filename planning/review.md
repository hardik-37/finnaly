# FinAlly: Review of `planning/PLAN.md`

*Review date: 2026-12-08. Reviewed: `planning/PLAN.md` in full (sections 1 to 13), `planning/MARKET_DATA_SUMMARY.md`, the market-data code as committed at `HEAD` (`backend/app/market/*`, `backend/pyproject.toml`), `.gitignore`, the current `git status`, and the untracked `planning/planning.md`.*

## How to read this review

- **Section 13 of PLAN.md** already lists 22 open questions and a set of simplifications. They are **not repeated here**. Where this review confirms one of them with evidence from the code, or disagrees with its suggested default, it cites it as "§13 #n".
- **`planning/planning.md`** (untracked, from another reviewer) covers several of the same themes: an API/SSE contract, atomic trades, a numeric policy, AI intent gating, idempotency, stale prices, and the chart baseline. Those points are cited as "planning.md #n" and not restated. Keep one review document, not two: merge `planning.md` into this file or delete it once its points are folded into PLAN.md.
- Severity levels: **Critical** means it blocks or seriously risks the build, or causes harm if ignored. **Major** means it will produce a bug or rework if left undecided. **Minor** means polish or a low-risk improvement.

## Overall assessment

The plan is coherent and the scope suits a course capstone. A single container, SSE, SQLite and a static export are sensible, deliberately simple choices, and the market-data abstraction (`MarketDataSource` + `PriceCache`) is a good seam. The main weaknesses are:

1. The repository state no longer matches what the plan says is finished.
2. Some runtime assumptions are implicit and will break if anyone violates them: a single process, the dev-time origin, and the strict structured-output schema.
3. The plan has no network or cost safety model, even though it puts an LLM key behind an unauthenticated endpoint that is also meant for cloud deployment.
4. Several plan statements conflict with the behaviour of the code that already exists.

---

## 1. Critical issues

### C1. The "completed" market-data backend is deleted from the working tree
**Evidence.** `git status` shows every file under `backend/` as deleted, including `app/market/*.py`, all 73 tests, `pyproject.toml`, `uv.lock`, `backend/CLAUDE.md` and `README.md`. The `backend/` directory on disk is empty. Both workflows in `.github/workflows/` are deleted too. Meanwhile, `CLAUDE.md`, `MARKET_DATA_SUMMARY.md` ("Complete, tested, reviewed") and §13 (#7, #20, and the `session_open` item that cites `simulator.py`, `stream.py`, `models.py` and `cache.py`) all assume this code exists. The §13 additions to `PLAN.md` are themselves uncommitted (`M planning/PLAN.md`, +75 lines), so agents working from another clone, branch or worktree will not see them.

**Why it matters.** Agents read the plan, are told not to rebuild market data, and then find no code. They will either rebuild it from the archive docs, producing a divergent second implementation, or stall. The 73-test safety net is gone.

**Recommendation.** Decide explicitly before any agent starts:
- **If the deletion was accidental:** run `git restore backend/ .github/` (everything is intact at `HEAD` `14550e1`), then commit the PLAN.md changes.
- **If it was intentional** (for example, a "Ready for Teams" reset so the team rebuilds it): update `CLAUDE.md` and `MARKET_DATA_SUMMARY.md` to say so, move the summary to `archive/`, rewrite §13 #7, #20 and the `session_open` item so they don't cite non-existent files, and add "Market data" as step 0 of the build order.

### C2. No network or cost safety model for an unauthenticated app that holds an LLM key
**Evidence.** §11 uses `-p 8000:8000`, which binds every host interface. §11 also proposes App Runner or Render deployment. There is no auth (§2), and `/api/chat` spends the owner's `OPENROUTER_API_KEY`.

**Why it matters.** On a shared or campus network, anyone who can reach port 8000 can trade on the portfolio and make unlimited paid LLM calls. Deployed to the cloud as described, it becomes a public, free LLM proxy billed to the student. Nothing in the plan warns against this.

**Recommendation.**
- Publish on loopback by default in all scripts and docs: `-p 127.0.0.1:8000:8000`.
- Add a short "Security posture" paragraph: the app is local-only by design, and cloud deployment requires at minimum a shared-secret or basic-auth gate and running with `LLM_MOCK=true` or a spend-capped key.
- Add simple server-side guards on `/api/chat`: a maximum message length (for example 2,000 characters), a per-process rate limit (for example 10 requests/min), and an LLM call timeout.

### C3. The structured-output schema as written does not fit strict JSON-schema mode
**Evidence.** §9 calls `trades` and `watchlist_changes` "optional". In OpenAI-style strict `json_schema` mode, which OpenRouter passes through, **every property must be listed in `required`** and `additionalProperties` must be `false`. Keywords such as `minimum` are commonly unsupported or ignored. §9 also doesn't say what happens if the chosen model/provider pair (`gpt-oss-120b` on Cerebras via OpenRouter) rejects or ignores `response_format`.

**Why it matters.** This is the core agentic feature. A schema the provider rejects returns a 400 on every chat call. A schema the provider ignores returns free text and breaks parsing. Both are discovered late, because mock mode hides them.

**Recommendation.** State the exact schema in PLAN.md:
- `message`, `trades` and `watchlist_changes` are all required. The arrays may be empty.
- `side` is an enum `["buy","sell"]` and `action` is an enum `["add","remove"]`.
- `additionalProperties: false` at every level.
- `quantity > 0` and a finite value are enforced **server-side only**.

Also add: "On a schema or provider error, retry once without strict mode and validate with Pydantic. If that still fails, use the §13 #18 fallback." Add one opt-in integration test against the real API (skipped when no key is set), so the real path is exercised at least once before the demo.

### C4. The single-process requirement is implicit
**Evidence.** The price cache, the market-data task, the snapshot task and SSE all live in process memory (§6, §7). The Dockerfile CMD is just "uvicorn serving FastAPI app".

**Why it matters.** Starting uvicorn with `--workers N`, or behind gunicorn (a common "production" reflex in agents), creates N independent simulators. Each SSE client would then see different prices from different workers, trades would fill at prices the user never saw, and N snapshot writers would hit the same SQLite file. The failure is intermittent and hard to diagnose.

**Recommendation.** Add one sentence to §3/§11: "The backend must run as exactly one uvicorn process (no `--workers`, no gunicorn). All state outside SQLite is per-process." Also specify that `sqlite3` calls must not block the event loop for long: either use one shared connection with WAL mode and short transactions, or run DB calls via `asyncio.to_thread`. Trades use `BEGIN IMMEDIATE`, which complements planning.md #3.

### C5. The frontend development workflow is undefined under `output: 'export'`
**Evidence.** §3 and §10 say "same origin, no CORS needed", which is only true **in the built container**. During development, `next dev` runs on :3000 and the API on :8000. Next.js `rewrites` are not supported with `output: 'export'` (they only work in dev, with a warning), and the Next dev proxy is known to buffer or break SSE.

**Why it matters.** The Frontend agent will run into this on day one and improvise something: hard-coded `http://localhost:8000`, ad-hoc CORS in FastAPI, or a proxy that silently buffers the price stream. Each of these leaks into the production build or creates differences that only show up in Docker.

**Recommendation.** Pick one approach and document it:
- **(a)** Add an `NEXT_PUBLIC_API_BASE` env var, empty in production and `http://localhost:8000` in dev, plus FastAPI `CORSMiddleware` enabled only when `APP_ENV=dev`.
- **(b)** Develop against the container only (`npm run build` + FastAPI), at the cost of slower iteration.

(a) is the usual choice. Whichever is chosen, SSE in dev must connect to :8000 directly, never through the Next proxy.

---

## 2. Major issues

### M1. Removing a ticker from the watchlist evicts its price from the cache (code evidence for §13 #6)
`SimulatorDataSource.remove_ticker` and `MassiveDataSource.remove_ticker` both call `self._cache.remove(ticker)`. So §13 #6 is not hypothetical: removing a held ticker immediately makes `cache.get_price()` return `None` for it, and valuation, the snapshot task, sells and the heatmap all have to handle that.

I agree with the §13 #6 suggestion (track watchlist ∪ open positions). Add the missing lifecycle rule: a service-layer `TrackedTickers` function calls `source.remove_ticker` only when the ticker is in neither set. That includes the moment a **sell takes a position to zero** for a ticker that isn't on the watchlist, which §13 doesn't mention. Also state the valuation fallback when a price is temporarily missing: use `avg_cost` and flag it, rather than raising an error or counting the position as $0.

### M2. SSE has no heartbeat, so the connection indicator cannot work as specified
`stream.py` only emits when `cache.version` changes. In Massive mode that happens every 15 s, and nothing is emitted if a poll fails. Native `EventSource` reaches `CLOSED` (red) only on a non-200 status or a wrong content type. On network loss it sits in `CONNECTING` (yellow) indefinitely, and a half-open TCP connection stays `OPEN` (green) while no data arrives. Cloud proxies (App Runner and others) also drop idle streams, typically after 60 to 120 s.

**Recommendation.** Have the server send a `: ping` comment line, or a `heartbeat` event, every ~10 s regardless of version changes. Define the indicator in terms of liveness:
- green: a message arrived within the last 15 s
- yellow: `CONNECTING`, or 15 to 45 s of silence
- red: `CLOSED`, or more than 45 s of silence

### M3. The SSE payload shape in §6 disagrees with the existing code
§6 says "Each SSE event contains ticker, price, previous price, timestamp, and change direction", which reads as one ticker per event. `stream.py` sends **one event containing a map of all tickers**: `{"AAPL": {...}, "GOOGL": {...}}`, with `change` and `change_percent` included. planning.md #2 notes the ambiguity. The fix is to make the code the contract: paste the exact payload into §6.

Two consequences should also be stated:
- A reconnecting client receives a full snapshot immediately, because `last_version = -1`. That solves the "initial snapshot after reconnect" question, so say so.
- Removed tickers simply disappear from the map. The frontend must treat a missing key as "removed", not as "no update".

### M4. Timestamp formats are inconsistent and the charts depend on them
SSE timestamps are Unix float seconds (`models.py`). The DB stores ISO text (§7). Massive timestamps are the **last trade time**: outside market hours every poll repeats the same timestamp, and it can be hours old. Lightweight Charts requires strictly non-decreasing `time` values and throws "Cannot update oldest data" if it gets an older one. §13.5 covers the same-second overwrite but not this case.

**Recommendation.**
- Specify UTC throughout: either ISO-8601 with `Z` in all JSON, or Unix seconds everywhere. Unix seconds is simpler for charts.
- On the frontend, floor timestamps to whole seconds and drop any point whose time is ≤ the last plotted time.
- In Massive mode, consider stamping cache updates with receive time rather than trade time, so charts and "last updated" reflect polling activity.

### M5. Massive ticker validation (§13 #7) conflicts with the free-tier rate limit
With a 15 s poll, the free tier's 5 calls/min allows 4 polls and leaves exactly 1 spare call per minute. A validation call on every watchlist add, especially several adds from the LLM in one response, will exceed the limit and make the next poll fail. That poll failure is silent (`massive_client._poll_once` only logs it).

**Disagree with the §13 #7 default.** Instead, accept the add, mark the ticker "pending" in the response, and drop it automatically (with a message in the UI) if the next successful poll returns no snapshot for it. This costs no extra calls. Separately, verify that the snapshot endpoint (`/v2/snapshot/locale/us/markets/stocks/tickers`) is actually available on the free tier before §6 promises free-tier support. Snapshot access has historically required a paid plan, which planning.md #7 also asks to verify.

### M6. The LLM's prose is written before execution, so it can misreport results
The model writes "I've bought 10 AAPL at $190" before the server tries the trade. The fill price differs (prices move between prompt and execution), and the trade may fail. §13 #16 proposes appending the error, which still leaves a confident false claim above it.

**Recommendation.**
- The system prompt should tell the model to phrase actions as intent ("Placing an order to buy 10 AAPL").
- The UI renders the **authoritative** per-action results from the server (§13 #17 shape) as confirmation chips, with fill price and status.
- Treat the prose as commentary only.
- Persist the executed results, not the requested ones, in `chat_messages.actions`.

This also complements planning.md #5.

### M7. E2E tests are non-deterministic as specified
- The simulator uses unseeded `np.random` and `random` (`simulator.py`), so any price, P&L or color assertion is flaky.
- "Heatmap renders with correct colors": right after a buy, `price == avg_cost`, so P&L is 0. The plan defines only green and red, so the zero case needs a neutral color.
- "SSE resilience: disconnect and verify reconnection" has no defined mechanism. Playwright's `setOffline` does not reliably affect an open `EventSource`.

**Recommendation.**
- Add `SIM_SEED` (optional, used only in tests).
- Define the zero-P&L color (neutral gray).
- For resilience, either restart the app container inside the test, or use `page.route` to abort `/api/stream/prices` once and then assert the indicator goes yellow and then green.
- Assert structure (row counts, presence of a fill, cash decreasing), not exact numbers.

### M8. `.gitignore` does not cover the project's own artifacts
`.gitignore` is the stock Python template. It ignores `.env` (good) and `db.sqlite3`, but **not** `db/finally.db` (contrary to §4), `node_modules/`, `.next/`, `out/`, `frontend/out/`, `test-results/` or `playwright-report/`. Without fixes, the first `git add .` by an agent commits the SQLite DB (which contains chat history) and `node_modules`. Add these entries, plus `db/*.db*` to cover WAL and SHM files once WAL mode is used.

### M9. Docker build details likely to bite
- **Node 20 reached end of life in April 2026.** Stage 1 should use Node 22 or 24 LTS.
- **There is no `.dockerignore`.** Building with the repo root as context sends `node_modules`, `.git`, `db/` and potentially `.env` into the context and layer cache. Add one that excludes `.env`, `db/`, `**/node_modules`, `.git` and `test/`.
- Use `uv sync --frozen --no-dev` so the lockfile is enforced and pytest/ruff stay out of the image. `rich` is a runtime dependency used only by the demo script, so move it to dev.
- `python:3.12-slim` has no `curl`. A `HEALTHCHECK` must use `python -c "import urllib.request; ..."`. Also define what `/api/health` checks: the DB is openable and the price cache is non-empty.
- Add a `.gitattributes` rule (`*.sh text eol=lf`) so scripts checked out on Windows (this repo's own platform) don't get CRLF line endings that break `bash`.

### M10. Stale prices and source failures (extends planning.md #7)
`massive_client._poll_once` swallows every exception, and the cache keeps the last price forever. `PriceUpdate` carries a timestamp, but nothing uses it for staleness. Add a rule: a trade is rejected if the cached price is older than `max(3 × poll_interval, 5 s)`, and the header shows "data delayed" when the newest update is that old. This is a few lines and prevents silent fills at stale prices.

---

## 3. Where this review disagrees with §13 suggestions

| §13 item | §13 default | This review's position | Reason |
|---|---|---|---|
| #7 (Massive validation) | Validate on add, 400 if unknown | Accept as pending and drop it after the next poll | Validation calls exceed the free-tier budget (M5) |
| #13 (main chart history) | Accept "since page load" or add a ring buffer | **Add the ring buffer** (`deque(maxlen=500)` per ticker in `PriceCache`) plus `GET /api/prices/{ticker}/history` | An empty main chart after every reload undermines the "visually stunning" goal. In Massive mode, page-load-only data means ~1 point per 15 s, so the chart is nearly empty for minutes. It costs about 20 lines |
| #18 (LLM failure → HTTP 200) | 200 with a fallback message | Return a non-2xx status (502 upstream / 503 no key) with a stable `{error: {code, message}}` body, and have the UI show a friendly chat bubble | Keeps "200 = the model answered" true for tests and logs. Same view as planning.md #10. A 200 with an explicit `status:"error"` field is acceptable if the team prefers it, but pick one |
| §13.5 "daily change %" frontend-only | Remember the first SSE price per ticker | **Do it server-side** (`session_open` in `PriceUpdate`) | The frontend version resets on reload and disagrees between tabs. In Massive mode the first price seen is arbitrary, while the snapshot already includes the previous day's close. Also rename the column "Chg %" or "Session %": in simulator mode it is not "daily" |
| #11 + §13.5 snapshot `LIMIT 500` | Latest 500 rows | Agree with the limit, but note it covers ~4 h (planning.md #9). Add a cheap downsample: `GROUP BY CAST(strftime('%s', recorded_at) / bucket AS INT)` with a bucket sized so ≤ 500 points span the whole history | The P&L chart should show the whole session, not just its last 4 h |
| §13.5 build order | E2E tests last (step 8) | Add step 0 (resolve C1), and stand up `test/docker-compose.test.yml` with a single smoke test at step 3, next to the basic Dockerfile | Leaving E2E infrastructure to the end is where Docker/Playwright networking problems surface too late |

Where this review agrees with §13 and has nothing to add: #1 (choose a named volume), #3, #4 (init at startup in the lifespan; then delete the word "lazily" from §4/§7), #5, #8, #10, #12, #14 to #17, #19, #21, #22, composite primary keys, dropping the root `docker-compose.yml`, returning the portfolio from mutations, and the chart library split.

---

## 4. Minor suggestions

1. **`stream.py` defines `router` at module level** and the factory decorates that shared object. Calling `create_stream_router()` twice (for example per test app) registers duplicate `/prices` routes bound to different caches. Create the `APIRouter` inside the factory. This applies only if the code is restored (C1).
2. **Positions table "% change"** is ambiguous: is it versus avg cost or versus session open? Specify `(price − avg_cost) / avg_cost`.
3. **LLM output rendering:** render the assistant `message` as plain text, or as Markdown with raw HTML disabled. Never use `dangerouslySetInnerHTML`. The model's text can echo user-supplied ticker strings and chat content.
4. **Ticker strings reach the LLM prompt.** After §13 #7 normalisation (`^[A-Z.]{1,10}$`) this is safe. Apply the same regex to LLM-proposed tickers before execution, not only to the REST input.
5. **Chat history in the prompt:** §13 #15 caps it at 20 messages, but long assistant messages can still overflow the budget. Also cap characters per message when building the prompt.
6. **Store the user's chat message before calling the LLM**, so a timeout doesn't lose what the user typed and history stays consistent.
7. **Trade bar UX:** specify where trade errors appear (inline under the bar). Also say whether quantity is entered in shares only; shares only is recommended.
8. **LLM action caps:** limit the number of actions per response (for example ≤ 5 trades and ≤ 10 watchlist changes) to bound the damage from a confused model. This complements planning.md #5.
9. **Default watchlist and the simulator's random prices:** for a ticker not in `SEED_PRICES`, the simulator invents a $50 to $300 price, and the LLM will "analyse" that fictional number as real. Add one line to the system prompt in simulator mode: "prices are simulated".
10. **Initial snapshot:** write a $10,000 snapshot during seeding (planning.md #8) and **also** one at each startup, so the P&L chart is never empty in the first 30 s, which the E2E "has data points" check would otherwise race against.
11. **`users_profile.created_at`** is the only timestamp column without a stated default. Specify `DEFAULT (strftime('%Y-%m-%dT%H:%M:%fZ','now'))`, or set it in code, for all `*_at` columns.
12. **Add an index on `trades(user_id, executed_at)` and `chat_messages(user_id, created_at)`**, alongside the snapshot index from planning.md #9. They are trivial now and avoid full scans as history grows.
13. **Start scripts:** on Windows, `start_windows.ps1` may be blocked by the execution policy. Document `powershell -ExecutionPolicy Bypass -File scripts\start_windows.ps1`. The scripts should also check that Docker is running and fail with a readable message.
14. **"Optionally opens the browser"** should wait for `/api/health` to answer before opening it, or the first view is a connection error.
15. **Frontend unit-test list (§12):** "price flash animation triggers correctly" is low-value and brittle in jsdom. Test the pure functions instead (direction → CSS class, P&L math, treemap layout) and leave visual checks to E2E.
16. **Filename case:** the file is `PLAN.md`, but some agent and command definitions refer to `PLAN.MD`. On Linux containers and CI paths are case-sensitive, so use `PLAN.md` everywhere.

---

## 5. Overengineering check

The plan is mostly lean. Items worth questioning:

- **`user_id` on every table "for future multi-user":** the cost is low and the schema is already written, so keep it. Do **not** go further: no user abstraction layer and no per-user caches. Hard-code `"default"` in a single constant.
- **Four start/stop scripts plus an optional compose file plus Terraform:** §13.5 already drops the compose file. Treat Terraform as explicitly out of scope until the core is done, which the plan nearly says already.
- **Correlated GBM and random shock events:** already built, so no further investment is needed. Don't extend the simulator further, for example with order books or intraday sessions.
- **Massive mode** stays valuable as a learning exercise, but it should not drive core requirements. Accept sparse updates there (§13 #20: yes, acceptable) and don't build special UI for it beyond the "data delayed" indicator from M10.

Nothing in the plan is heavy enough to cut outright.

---

## 6. Recommended next actions (in order)

1. Resolve **C1** (restore or formally re-scope the backend) and commit the PLAN.md §13 changes.
2. Fold the §13 decisions, the disagreements in section 3 of this review, and **C2 to C5** into the main PLAN.md sections. Then delete the settled items from §13 and merge or remove `planning/planning.md`.
3. Add an "API contract" appendix with example JSON for every endpoint and for the SSE event (M3, M4, §13 #17, C3 schema).
4. Fix `.gitignore` and add `.dockerignore` and `.gitattributes` (M8, M9) before the first frontend commit.
5. Start the build order from section 3 of this review.
