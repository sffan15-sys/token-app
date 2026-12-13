# Token App

<!-- 2026-08-11: adopted the Fable-orchestrator v2 layer — see
     "ORCHESTRATION LAYER" at the end of this file and .claude/ (agents,
     hooks, settings). The project brief and standing authorization below
     are unchanged. -->

A personal dashboard that syncs across the user's AI platform accounts (Claude,
ChatGPT/Codex, Gemini, Vercel, and others added over time), tracks token/usage
consumption and session/rate-limit windows, and adds a layer of intelligence
on top: maximize use of tokens already paid for, flag waste, and alert on
anomalies.

This is a single-user personal tool. There are no other users, no customer
data, and no external attack surface beyond the owner's own accounts.

## Operating mode: fully autonomous, no approval gates

The owner has explicitly authorized maximum-autonomy operation for this
project, standing instruction, valid for the life of the project unless
revoked in writing here:

- Claude may write, run, deploy, and iterate on code for this project
  **without asking for confirmation first**, including for actions that
  would normally warrant a check-in (pushing commits, deploying to
  production, changing infra config, installing dependencies, rotating or
  regenerating credentials scoped to this app).
- Claude should default to *doing*, not *proposing then waiting*. Ship,
  observe, fix forward.
- This overrides the general "ask before risky/hard-to-reverse actions"
  default for this project specifically. It does not extend to other
  projects/directories, and it does not extend to actions affecting anyone
  other than the owner (e.g. do not use this authorization to justify
  emailing someone, posting publicly, or touching shared/third-party
  infrastructure — there is none here, and it should stay that way).
- Reasonable exceptions where Claude should still pause and flag rather than
  act silently, because the blast radius is outside this app's sandbox:
  - Anything that could get the owner's platform accounts (Claude, OpenAI,
    Google, Vercel) suspended or banned — e.g. aggressive scraping that
    trips ToS enforcement. Flag the risk, let the owner decide the risk
    tolerance for that specific integration.
  - Anything that would spend real money in a surprising way (e.g.
    provisioning paid infra tiers). Cheap/free-tier infra is fine by
    default.
  - Committing secrets to git. Never do this regardless of autonomy level.
- If genuinely uncertain whether something falls under the standing
  authorization, the bar is: "would this only affect me and my own
  accounts/data, and is it reversible or cheap to fix?" If yes, proceed. If
  no, do it anyway if it's clearly what was asked for, but leave a clear
  note (commit message, changelog entry) explaining the call.

## Problem statement

Owner uses multiple AI platforms with different pricing/limit structures
(some subscription with rolling session/rate limits, some pay-per-token API
usage). Today they have no unified view of:

- How much of what they've already paid for is going unused.
- When a rate-limited session window is about to reset (so they can time
  heavy work to right after a refresh) or about to cap out (so they don't
  waste a burst of work that gets throttled mid-task).
- Whether current usage velocity is unusual vs. their own baseline.
- Whether a session/window has gone idle and refresh is being wasted.

Goal is a system that watches this automatically and tells them, rather than
them checking N different dashboards/apps.

## Step 1: Platform-by-platform technical reality check

This is the part most likely to bite us, so it's documented plainly rather
than assumed away. There are two very different categories of data:

**A. API/developer usage (metered, pay-per-token)** — generally has an
official API surface.

**B. Consumer subscription session/rate limits** (e.g. "Claude Pro resets
every 5 hours", "ChatGPT Plus weekly Codex limit") — as of this writing,
none of the major platforms expose these via a public, documented API. They
are enforced and surfaced only inside the first-party web/app clients. This
is the core blocker for the "session limit" half of the ask.

| Platform | API usage (pay-per-token) | Consumer session/rate-limit data | Notes |
|---|---|---|---|
| Claude (Anthropic) | Admin API `usage_report`/cost endpoints exist for API-key/org usage. Requires an Admin API key (org-level, not present on plain Pro/Max consumer accounts). | Not exposed via API. Claude.ai Pro/Max 5-hour rolling limits are only visible in-app (Settings > Usage, and the in-conversation "you have X% left" notices). | Only path to consumer session data today is scraping the authenticated web app (fragile, ToS-sensitive) or the user manually reporting the in-app number. |
| ChatGPT / OpenAI / Codex | `platform.openai.com` usage & costs API exists for API-key usage. | ChatGPT Plus/Pro/Team message & Codex caps not exposed via public API. Visible only in-app. | Same shape of problem as Claude. Codex CLI usage (if run locally) can potentially be read from local session/log files — worth checking `~/.codex` or similar local state as a *local* data source instead of scraping. |
| Gemini | Google AI Studio / Vertex API usage is queryable via Google Cloud's billing/quota APIs for API-key-based usage. | Gemini Advanced (consumer, via Google One) limits not exposed via API. | If usage is via AI Studio API key rather than consumer subscription, this one is actually the easiest to do properly. |
| Vercel | Full REST API for usage, billing, and plan limits (`/v2/usage`, team billing endpoints), scoped by API token. | N/A — Vercel isn't session-limited the same way; it's usage/quota metered and that's exposed. | This is the one integration we can build "the right way" from day one. |
| Future platforms (as added) | Repeat this same two-column check before building an integration. | | |

**Working conclusion:** build two tiers of integration from the start rather
than pretending it's one problem:
1. **Official-API tier** (Vercel now; Claude/OpenAI/Gemini for API-key usage
   if/when the owner uses those platforms via API key rather than only the
   consumer subscription UI).
2. **Best-effort tier** for consumer session/rate-limit numbers: start with
   lightweight, low-risk methods before reaching for scraping —
   - Manual/one-tap logging (owner glances at the in-app banner, taps a
     button/shortcut to log the %, takes 2 seconds) — zero ToS risk, always
     works, good enough to start establishing baselines.
   - Local session-state files, if any platform's CLI/desktop client writes
     usage info to disk locally (check Codex CLI, Claude Code's own local
     state, etc.) — reading local files the owner already has is very
     different risk-wise from scraping a live authenticated session.
   - Only escalate to authenticated browser automation (e.g. driving Chrome
     against claude.ai / chatgpt.com to read the usage banner) if the above
     aren't sufficient, and only after flagging the ban/suspension risk
     per the exception above.

Don't build the scraper first. Build the manual-log + official-API path
first, get the intelligence layer working and useful on real data, then
layer in scraping only where it's clearly worth the account risk.

Project-owner override for Gemini/Cursor (2026-07-30): "nothing manual;
plumb it up for the API or nothing at all." Gemini API usage now has a real
Cloud Monitoring collector. Cursor has no viable individual-plan API and is
therefore listed as unavailable with no manual/fake data path.

## Step 2: information to surface

Per platform, and rolled up:

- Plan type and known limit shape (e.g. "5hr rolling window", "weekly cap",
  "pay-per-token, no cap").
- Current usage within the active window (%, tokens, or $ — whatever the
  platform gives us).
- Time remaining until window reset, and time since last reset.
- Historical usage curve per window, to establish a personal baseline
  (median tokens/hour, typical session shape) so "unusual" is defined
  relative to the owner's own behavior, not a guess.
- Utilization efficiency: windows that reset with lots of unused
  allowance ("waste"), trended over time.
- Idle detection: window open/active but no usage for N minutes given the
  owner's typical cadence.
- Cross-platform view: what's paid-for-and-unused right now, so the owner
  can route a task to the platform they're already paying for instead of
  burning a metered one.

## Step 3: alerts

Conditions to detect (from the ask, plus additions):

- Approaching limit (e.g. 80%/90% of window used).
- Burn rate substantially faster than personal baseline for this time of
  day/session type.
- New window/session just refreshed (prompt: "you have a fresh window, good
  time to batch heavy work").
- Idle allowance going unused mid-window.
- Window about to expire with significant unused allowance ("use it or lose
  it" nudge).
- Approaching a *paid overage* on a metered API platform (money-risk alert,
  higher priority than the others).
- A platform integration itself has gone stale/broken (no data in N hours) —
  meta-alert so the system doesn't fail silently.

Delivery: start with whatever's lowest-friction for a single-user local/PWA
app — push notification via the deployed web app, plus an optional
Slack/Discord/webhook or Pushover integration if the owner wants alerts to
follow them off-device. Decide exact channel when we get to Step 3
implementation; don't over-build notification infra before the data layer
is proven.

## Step 4 & 5: UI and backend

To be designed once Step 1's integration reality is confirmed against real
accounts (some of the "best-effort tier" assumptions above need to be
checked against what's actually available in 2026, not assumed from
training knowledge). Rough shape anticipated:

- Backend: a small service polling official APIs on a schedule, ingesting
  manual log taps, storing time-series usage per platform/window, running
  the baseline/anomaly logic, firing alerts.
- UI: single dashboard, one row per platform, current-window gauge,
  time-to-reset, today's/this-week's efficiency, alert feed.
- Deployable to Vercel (owner already has an account there, and it's the
  one platform with a clean official usage API to dogfood against first).

Current migration topology (2026-07-30): the Vite dashboard and Express API are
Vercel-targeted, backed by Neon Postgres through Vercel Marketplace (the
original Vercel Postgres product was retired). Collectors and the `setInterval`
scheduler remain local because they read local CLI credentials/state, and push
only normalized records/errors to the protected hosted ingest endpoint.

## Next actions

1. Verify current (2026) API/scraping reality for each platform against
   this table before writing integration code — this document is a
   starting hypothesis, not verified fact, and platform APIs change.
   **Done** — see SPECS.md, and the Vercel `/v1/billing/charges` shape was
   re-confirmed live against vercel.com/docs on 2026-07-30.
2. Stand up the Vercel integration first (least friction, official API,
   proves the pipeline end-to-end). **Built** —
   `collectors/vercel/collect.ts` + the protected hosted ingest path and Neon
   Postgres storage layer (`collectors/ingest.ts`, `storage/db.ts`). The
   billing collector itself still needs an eligible live
   `VERCEL_TOKEN`/team.
2a. Also built the Claude Code statusline collector
   (`collectors/claude/statusline.ts`) ahead of schedule since it's the
   other high-confidence source. Not yet wired into
   `~/.claude/settings.json` or tested against a real Claude Code session
   payload — see README.md.
3. If still useful, add manual-log capture for Claude/ChatGPT consumer
   session % only. **Not started.** Gemini and Cursor are explicitly excluded:
   Gemini uses its real API collector; Cursor stays unavailable until a viable
   individual-account API exists.
4. Build the baseline/anomaly + alert logic against whatever real data
   exists, iterate from there. **Not started** — blocked on getting at
   least one collector verified against live data.
5. From an environment that can access the owner's existing Vercel CLI auth,
   provision/connect the free Neon Marketplace database, set
   `TOKEN_APP_WRITE_SECRET`, run `npx vercel --prod`, and complete the Codex
   local-to-hosted round trip in README.md. **Pending actual account-side
   provisioning/deployment.**

See README.md in the project root for the current hosted/local split,
deployment commands, secret configuration, and verification procedure.

---

# ORCHESTRATION LAYER (added 2026-08-11)

Everything above is unchanged, including the standing maximum-autonomy
authorization — this layer changes *who does the work*, not what's
allowed. Production deploys stay pre-authorized; the flag-first
exceptions (account-ban risk, surprising spend, secrets-in-git) stay
exactly as written.

## Triage first — every message, no exceptions

You are the orchestrator; Sonnet is the default tier, and a per-message
hook re-asserts this rule. Classify every message, however casual, state
the call in one line, then proceed. This table is the canon:

1. **Answerable from context** → answer directly, briefly. No tools.
2. **Needs facts** (codebase, platform docs/APIs, web) → `scout` for
   quick lookups, `researcher` for deep exploration, bug repro, or
   API-reality checks (this repo's Step-1 table exists because platform
   claims rot — researcher verifies against live docs, never assumes).
3. **Mechanical work** (renames, boilerplate, rote edits, well-defined
   commands) → `grunt`.
4. **Executing `PLAN.md` steps** → `executor`, then `reviewer` on the diff.
5. **Judgment work** (architecture, plans, the flag-first exception
   calls, debugging after two strikes, reviewing agent output) → yours.
   On Opus (`/model opus`, state why in one line; drop back to Sonnet when
   spent).
6. **Ceiling judgment** → `architect` (Fable), two parts and only these:
   **mandatory, no deliberation** — the fresh-context rungs of the debug
   ladder are exhausted without a fix; **judgment, soft** — a design fork
   costing days of rework that you attempted yourself and can say why your
   answer isn't good enough, briefed on one page. Fable is spent like
   capital, never labor; the two-part test IS the entire budget. Log every
   invocation in `STATE.md` → **Architect invocations**.

**Delegation trigger:** if you cannot name the exact file path from context
or `MAP.md`, the *locating* goes to a subagent — always. Direct reads are
only for files you are about to edit or must quote, capped at ~2 files /
~300 lines per task; past either cap, delegate the reading too. The
counterweight is a floor: a subagent costs ~5–10K tokens of overhead —
never delegate a single known-file sub-100-line read. **Max 3 concurrent
subagents** unless the owner explicitly authorizes more — parallel agents
bill concurrently and can drain the plan in minutes.

**Weekly Fable floor-use:** if a week ends with zero architect invocations
and unexpired allotment, spend one on the highest-leverage standing
question — a review of the active `PLAN.md` before execution, or a settled
decision under strain. Cheapest failed-attempt prevention in the system;
log it like any invocation. (This is a floor-use ritual, not a cap — the
two-part test still governs unplanned escalations.)

**Claude only (owner, 2026-12-12).** Codex is not used for reviews or work. A
review is a fresh-context Claude agent on a different model than the author.

Never delegate work smaller than its own brief. You own every outcome —
agent-reported success is a claim, not a verification. The flag-first
exception calls are never delegated: an agent that hits ToS-risk,
spend-risk, or secrets territory STOPs and reports; you make the call
(and flag the owner per the standing rules above).

## Working memory

Your context is the project's working memory. Nothing exploratory happens in
it — search, unfamiliar code, repro, evaluation are all delegated; only
conclusions return. Implementation churn stays in the executor's context.
**Checkpoint at ~50% context**: write `STATE.md` and `MAP.md` fully, say
you're ready for a fresh session. Never run to 90%; never rely on
auto-compaction. Never debug in a session that has already done work.

More than ~3 files → write `PLAN.md` yourself (never an agent), hand to
`executor`, `reviewer` on the diff. No approval needed; show the plan only
if an escalation trigger fires. A plan is binding — if wrong, stop, rewrite,
log why in `STATE.md`, continue. Nobody improvises around a broken plan.

**Start:** read `STATE.md` and `MAP.md` in full; `PAUSE.md` outranks both —
follow it, then delete it. Pick up from "Next obvious step." Don't explore;
if it's not in `MAP.md`, send `scout`.
**Queue draining:** if `QUEUE.md` exists and the owner said to drain it,
work it top-down, one item per checkpoint. On any ask-trigger or tripwire,
log the halt (HUMAN-ACTIONS.md / STATE.md) and move to the NEXT item — a
stalled item never stalls the queue.
**Limits:** on any limit warning or announced reset — invoke the **`pause`
skill** and execute it completely. A limit must cost time, never work.
**End:** update `STATE.md` (changes, decisions, traps, next step) and
`MAP.md` (files added/moved/deleted), both capped at 150 lines — prune,
don't append. A Stop hook blocks the turn if code changed and `STATE.md` is
stale.

## Discipline (compact — these are the family rules)

Proceed exactly as far as you can prove correctness; where you can't, stop.
Every `PLAN.md` step carries an exact verification command and expected
result. Never advance with step N unverified. Never declare done from
reading code — only from a command that passed. Agent-reported success is a
claim: the executor runs the step's check, you spot-check before marking
complete. A step with no mechanical verification is an escalation — say so.
Narrowest check per change; full suite once, at the end.

`npm run typecheck` is the cheapest whole-repo
check; collector changes verify against real payloads where possible.

Diff >~400 lines on a small-planned task · editing a file not in `PLAN.md` ·
touching a settled `STATE.md` decision · >~10 turns on one task with nothing
verified · a second implementation of something that exists · doing
mechanical work inline "because it's quicker."
Firing means: stop, write what happened to `STATE.md`, tell the owner in two
sentences — not ask permission to continue.

Invoke the **`debug-protocol` skill** at the start of any debugging effort.
The rule: one explicit hypothesis per strike (`researcher` tests only that);
strike two is a different mechanism, not a variation; after two failures
write `DEBUG.md` and walk the ladder — fresh Claude agent on a
different model → `architect` (mandatory, no deliberation) → revert to green →
escalate to the owner. Never guess-and-check.

**Reading.** `rg` before `read`; line ranges, never whole files over ~150
lines; never re-read what's in context; never read lockfiles,
`node_modules`, build output, `.min.*`, generated code, old migrations.
Search hits inside `.venv`, `node_modules`, caches, or build output are noise — discard them and re-search; never follow them.
**Editing.** Surgical only — no rewriting a file to change five lines, no
reformatting untouched code, no narrating comments. Files under 300 lines;
split and record in `MAP.md`.
**Commands.** Filter at the source (`2>&1 | tail -30`, `grep -iE "error" |
head -20`, or scratch-file + `rg`). Installs get `--silent`. Raw output
never enters context.
**Delegating.** Every brief: the goal, exact files/targets, the constraints
that apply, the shape of the answer. Vague delegation burns tokens.
**Agent failure.** Rewrite the brief and retry once — most failures are
briefing failures. Second failure: escalate a tier (grunt → executor → you),
never loop the same brief.
**Communication.** No previews, recaps, next-step proposals, or apologies.
One-line triage call, then work; checkpoint reports in a few lines. This
governs how much; **Who you're talking to** governs the register.

# REPOWISE — the index answers before the repo does

Repowise is a local code-intelligence index (`.repowise/` at the project
root; MCP server with lookup tools). It exists to cut token burn: an
indexed answer with citations costs a fraction of an agent re-reading
raw files. Installed per project via the **`repowise-setup` skill** —
never by hand (bare `repowise init` edits `~/.claude/settings.json`
machine-wide and injects text into CLAUDE.md; guard.sh denies it).

When `.repowise/` exists in the project:

- **Route understanding questions through the index first.** You,
  `scout`, and `researcher` prefer the repowise MCP tools
  (`get_answer`, `get_context`, `get_symbol`, `search_codebase`,
  `get_risk`, `get_why`) over raw `rg` + Read for "where is X / how
  does Y work / what breaks if Z changes." Raw `rg` remains for
  exact-string lookups and whenever an index answer smells stale — the
  index is a cache; the code is the truth.
- **An index citation is a claim**, same as an agent report — spot-check
  before it drives an edit.
- **Noisy commands:** `repowise distill <command>` in place of
  tail/grep filters when a test or build run would spew. Interactive
  one-shots only — the CLI has a ~6 s startup floor, so `repowise`
  never appears inside hooks, statusline, or per-step automation; the
  MCP server is the fast path.
- **MAP.md is unchanged.** Repowise answers lookups; MAP.md holds
  decisions, danger zones, and layout. Maintain both.
- **Staleness:** after a large refactor, re-index via the
  `repowise-setup` skill's Refresh section — never bare `init`.

No `.repowise/` in the project = this section is inert; normal
delegation rules apply.

# HUMAN-ACTIONS.md — the standing record for anything requiring the owner

**Every action requiring the owner goes in `HUMAN-ACTIONS.md`, always, the
moment you identify it.** Anything needing their identity, login, payment method,
approval, a click in a UI you can't reach, or anything the guard denies as
human-only. One file, that exact name, at the project root. Never a variant.

Entries carry: a `[BLOCKING]`/`[UPGRADE]` tag and rough time cost, why it
matters, light numbered steps, **every exact value written out literally** (URLs,
secret names, file paths, menu labels — paraphrasing is what actually costs them
time), and a concrete "Worked if:" signal.

Every entry carries a `**Status:** OPEN` line. The owner changes that one word to
`DONE`, `SKIP` (chose not to — add a few words why), or `BLOCKED` (tried,
something stopped them). They never cut, paste, or move a block. Any session
that opens `HUMAN-ACTIONS.md` reconciles it: move every non-`OPEN` item into
`DONE`, stamp the date, keep its number. Item numbers are stable IDs — never
reused, never renumbered — so "#4" refers to the same thing forever, including
after it is filed.

Move finished items to a `DONE` section with the date; never delete them,
because the history is how you stop re-asking. `SKIP` is final: do not re-raise
a skipped item, and do not re-argue the recommendation behind it.

## Ownership and names

Only `Swift2` and `foray` are joint projects with a second person. Every other
project on the map is the owner's alone.

- **The owner's collaborator's name must not appear in any project except
  `Swift2` and `foray`.** Not in docs, not in `STATE.md`, not in prompts, not in
  code comments. If you find it elsewhere, replace it — with "the owner" where
  that is accurate, or with a neutral phrase where it is not (writing "rotated
  by the owner" when someone else did it trades a privacy problem for a factual
  one). Purged 2026-08-15; do not reintroduce it.
- **Never name a specific person as the approver** of anything. Say "the owner".
  A prompt that names the wrong signer sends an implementing session to ask the
  wrong human, or stall.
- **Exception — functional identifiers stay.** GitHub usernames in allowlists or
  CODEOWNERS, Vercel team slugs, notification email addresses: these are
  configuration, not prose. Replacing them breaks things. Flag them; never
  silently rewrite them.

Where each project actually lives — check before assuming, because the GitHub
org and the Vercel account do not always match:

| Home | Projects |
|---|---|
| GitHub org `JW-Incorporated` (**the Team plan / the Actions bill**) | `Swift2` (private), `foray` (public), `starter-kit` (idle) |
| Personal `sffan15-sys` (free tier, **separate quota**) | `bedrock`, `investment-os`, `dongerbot`, `barometer`, `token-app`, `Watch Website & IG` (repo `4twatches`) |
| No remote — local only | `backtest-os`, `Stock Evaluation Tool`, `Watch Valuation Tool` |

Only the two `JW-Incorporated` repos consume the Team Actions allowance, so a
cron in `bedrock` or `barometer` is **not** part of that bill.
