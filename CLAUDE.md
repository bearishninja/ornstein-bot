# CLAUDE.md — Project Context for Claude Code

This file is loaded automatically by Claude Code at the start of every session.
It is the single source of truth for what this project is, why it's built the
way it is, and what still needs doing. Keep it updated as the project evolves.

---

## What this project is

A Telegram bot that forwards new tweets from the journalist **David Ornstein**
([@David_Ornstein](https://x.com/David_Ornstein)) into a Telegram group called
**"BMS FC"** (a group of friends following football/transfer news).

Ornstein is the leading Premier League transfer journalist, so the group wants
his posts to appear **quickly** and, critically, with a **fully-rendered preview
card** (author, tweet text, images/video) so members can read, reply, react, and
quote-reply *without leaving Telegram or clicking through to X*.

## The core design goals (in priority order)

1. **Rich preview card must render.** This is the whole point. A bare `x.com`
   link renders a broken/blank card in Telegram because X stripped its Open
   Graph tags. We solve this with `fixupx.com` (see below). Do not regress this.
2. **Low maintenance.** The owner is not a developer. Prefer solutions that run
   themselves and rarely need touching.
3. **Free.** The owner has chosen to keep costs at zero and accept the
   reliability tradeoffs that come with free feed sources (see "Known issues").
4. **Fast.** Ideally tweets arrive within a couple of minutes. See "Latency
   reality" for why true 1-minute delivery is not achievable on this stack.

## How it works (architecture)

```
systemd timer on the droplet (every 2 min, +0-25s jitter)
        │
        ▼
   bot.py runs once, exits
        │
        ├─ 1. Load state.json (seen tweet IDs, instance pool, proven sources)
        ├─ 2. Refresh the nitter instance pool from the health tracker (hourly)
        ├─ 3. Probe sources — normally just the PROVEN ones (~2-4 requests);
        │      full sweep of all ~20 every 30 min, or at once if a cycle
        │      yields nothing (see "Two-tier probing" below)
        ├─ 4. Merge every source's valid tweets, dedup by numeric status ID
        ├─ 5. Drop replies and anything older than MAX_TWEET_AGE_HOURS
        ├─ 6. Post the rest oldest-first as fixupx.com links
        ├─ 7. Save state, ping healthchecks.io
        └─ done (process exits)
```

- **Primary source is X itself**, read with a burner account's session (see
  "First-party X source"). The dead nitter mirrors remain as fallback only.
- **Runs on the owner's DigitalOcean droplet** via a systemd timer, not on
  GitHub Actions (that was the original design; the workflow is now a disabled
  fallback — see Deployment). State is a local `state.json`, gitignored.
- **~1-2.5 min latency**, now essentially just the polling interval — the
  mirror scrape-lag is gone (see "Latency reality").

### Two-tier probing (added Aug 20 2026 — keep this)

Measured over 60 consecutive cycles: 20 source probes per cycle, of which
exactly **2** ever returned tweets (`[rss] nitter.net`, `[html] xcancel.com`).
The other 18 failed identically every minute — six nitter instances return
**403 to this droplet's datacenter IP** even though the tracker reports them
healthy (they are, from a browser). That was ~26,000 useless requests/day
aimed at volunteer-run instances, and ~43,000 journal lines/day, which capped
log history at ~6 days.

So: normal cycles probe only `state["proven"]`; the full list is swept every
`SWEEP_MINUTES` (30) to rediscover, immediately if the pool changed, and
**immediately if a proven-only cycle yields nothing** — that last path is what
stops a dying workhorse from blinding the bot. Do not "simplify" this back to
probing everything every minute, and do not delete discovery either: on Jul 16
a tracker-discovered instance was the only source with a fresh tweet.

## The fixupx.com trick (do not remove)

`send_telegram()` in `bot.py` rewrites the tweet URL host from `x.com` /
`twitter.com` to `fixupx.com` before posting. `fixupx.com` (part of the
FixTweet project) serves proper Open Graph tags, so Telegram renders a full
card. The message body is *just the fixupx URL* — no HTML, no header text —
because that produces the cleanest native card and lets people reply/react/quote
it like any normal message. Tapping the card redirects to the real tweet on x.com.

If you ever need a fallback, `fxtwitter.com` behaves the same way.

## File structure

```
.
├── bot.py                          # The whole bot (~525 lines).
├── check_feeds.py                  # Diagnostic: probes every source (imports bot.py — one source list)
├── .claude/settings.json           # Registers the droplet guardrail hook
├── .claude/hooks/guard-droplet.sh  # HARD-BLOCKS access-path/power commands (see Hard rules)
├── .claude/hooks/test-guard.sh     # Tests for the guard — re-run after editing it
├── requirements.txt                # feedparser, requests
├── .github/workflows/tweet-check.yml  # Cron schedule + run + state cache
├── .gitignore                      # Ignores state.json, .env, __pycache__
├── README.md                       # User-facing setup guide
└── CLAUDE.md                       # This file
```

## Deployment

**Production: the owner's DigitalOcean droplet** (full detail, runbook and
box-wide conventions in the "Production deployment" section below and in the
`bearishninja/vps` repo).

- **Repo:** `bearishninja/ornstein-bot` (GitHub, public — note it documents the
  droplet's IP and layout; no secrets, but see "Note" at the end).
- **Trigger:** `ornstein-bot.timer` fires `ornstein-bot.service` every 2 min.
- **Secrets:** `/opt/ornstein-bot/.env` on the droplet (chmod 600).
- **Fallback:** the GitHub Actions workflow is kept but **disabled** so the two
  can't double-post. Re-enable from the Actions tab if the droplet dies.

### The Telegram side (already set up, for reference)
- Bot created via @BotFather; username `ornstein_alerts_bot`.
- Target group chat ID: `-1001510845978` (group "BMS FC").
- Owner's private chat with the bot receives outage DMs
  (`TELEGRAM_ALERT_CHAT_ID`).
- Bot must be a member of the group with permission to post. Removed
  Sep 2 2026 while paused, **re-added Jan 1 2027** and verified posting. If it
  is ever removed again, the symptom is a 400 "chat not found", NOT a wrong
  chat id — see the resume section.

## Latency reality (don't re-litigate)

Delivery is ~1-3 min after Ornstein tweets. Since the switch to the
first-party X source there is no mirror scrape-lag left, so latency is now
essentially just the polling interval: 2 min cadence + up to 25s jitter, i.e.
worst case ~2.5 min, average ~1.2 min. Measured on the 1-minute cadence
immediately after the switch: **62 seconds** end to end.

The 2-minute cadence is a deliberate trade for a lower ban risk on the burner
account, not a technical limit. Reverting to 1 min (delete
`ornstein-bot.timer.d/interval.conf`) roughly halves the latency and doubles
the request footprint.

Historical note: on GitHub Actions this was far worse (cron floor of 5 min, and
observed gaps of 3-5 HOURS), which is why the bot moved to the droplet. If
someone asks for faster delivery, the honest answer is that it needs a better
data source (a logged-in X session or the paid API), not a faster loop.

## ▶ RUNNING again (resumed Jan 1 2027)

Paused Sep 2 2026 (transfer window closed), **resumed Jan 1 2027** for the
January window. The runbook below is kept verbatim because it will be needed
again at the next pause — but note what the Jan 2027 resume actually taught us,
recorded here because it contradicts what this file previously predicted:

- **The X session survived intact.** Fresh `auth_token` + `ct0` from a burner
  worked on the first try, and — the genuine surprise — **`X_QUERY_ID`
  (`jcbfqPu_2XMNOwVyGypRhw`) was still valid after four months.** Step 2 below
  predicted this was "the likeliest thing to have rotted". It had not. Do step 2
  as a *diagnostic when something fails*, not as routine work before starting.
- **The Telegram symptom was 400, not 403** — see step 0, corrected below.
- **The mirror ecosystem has PARTIALLY REVIVED** — the opposite of the Aug 2026
  trajectory. The old names are still dead (`nitter.net` 410, `xcancel.com`
  **451, a legal takedown new since Aug 2026**, `nitter.kareem.one` 404), but
  the tracker now returns a fresh pool, and as of Jan 1 2027 **two instances
  serve this droplet's datacenter IP and are exactly level with X** (same
  newest tweet, zero lag):
  - `nitter.netbub.com` — 142 entries via RSS (HTML 403s)
  - `nitter.mizuki.st` — 142 entries via RSS
  The rest 403/429. So the bot genuinely runs 3 merged sources again, and the
  X session is no longer a single point of failure.

  **Read this before trusting a "mirrors are dead" report — including one of
  mine.** On Jan 1 2027 `check_feeds.py` reported every source dead, because
  the tracker was transiently down and it fell back to the **cached pool of
  five stale instances**. One minute later the scheduled run refreshed the pool
  and found eight, two of them working. This is the Jul 16 2026 stale-snapshot
  failure repeating in a new costume. A source verdict is only valid if the
  tracker responded in that same run — check for the line
  `Instance pool refreshed from tracker:` before believing any sweep, and
  re-run rather than concluding from a single probe.
- **A resume posts at most a little stale news, not a flood.** On Jan 1 the
  fetch returned 23 tweets: 19 older than 24h and 3 replies were marked seen
  silently, and exactly **1** posted (22h old). The age cutoff does its job.

### 🔜 DECIDED Jan 1 2027, NOT YET DONE: move to the official X API

The owner chose to move off the burner-cookie source onto the **official X API**
(pay-per-use), to end the suspension/cookie/query-id treadmill for good. He was
busy when the decision was made, so the work is pending his signup.

**Waiting on the owner:** a **Bearer Token** from developer.x.com (free
developer account → Project + App → "Keys and tokens" → App-only Bearer), plus
prepaid credit (a $20 signup credit should cover many months at this volume).
Do not try to create the account or add payment — that is the owner's to do.

**Then implement (design already settled, do not redesign it):**
- Add `X_API_BEARER` to `/opt/ornstein-bot/.env` (chmod 600).
- New fetcher `fetch_x_api_v2()` calling
  `GET https://api.x.com/2/users/46875124/tweets` with
  `exclude=replies,retweets`, `max_results=10`, `tweet.fields=created_at`.
  Shape its entries exactly like `fetch_x_timeline()` does
  (`id`, `link`, `published_parsed`, `is_reply`) so merge, dedup, the 24h
  cutoff and fixupx canonicalisation all work untouched.
- In `build_sources()`, when `X_API_BEARER` is set use `("xapi", …)` as the
  primary and **skip the cookie source entirely** — that removes the ToS
  exposure and the suspension risk rather than merely demoting it. Unsetting
  the env var reverts to the cookie path.
- Keep the systemd oneshot-every-2-minutes shape. **Do not** adopt the Activity
  API push route: it needs a long-running daemon, which contradicts this
  project's "no discretionary infrastructure changes" rule. Polling with this
  endpoint costs well under $1/month because billing deduplicates the same post
  once per 24h, so cost tracks how often Ornstein posts, not how often we ask.
- Note for expectations: the Activity API's `post.repost.create` is a *private*
  event needing user-context auth, so the missing-retweets gap stays permanent
  on either route.

Until this lands the bot runs on the burner session, which works but is living
on borrowed time — see the suspension warning in the resume steps.

### Resume, in order (for the next pause)

**0. Re-add the bot to the Telegram group — do this FIRST.** The owner removed
`@ornstein_alerts_bot` from "BMS FC" on Sep 2 2026 when parking it. Add it back
as a member (needs someone with admin rights on the group) before starting the
timer.

Why this is step 0: if it is missing, Telegram answers **HTTP 400
"Bad Request: chat not found"** — verified Jan 1 2027. (This file previously
predicted 403 "bot was kicked"; that is what you get for a bot *removed while
the chat is still visible to it*, but a bot removed from a supergroup cannot
see the chat at all, so it gets "not found".)

**"chat not found" is the more dangerous symptom**, because it reads as a
WRONG CHAT ID and will send you editing a `TELEGRAM_CHAT_ID` that is perfectly
correct. It is a membership problem. Telling the three apart:

| Where the error comes from | Meaning | Fix |
|---|---|---|
| `api.telegram.org` 400 "chat not found" | bot is not in the group | step 0 |
| `api.telegram.org` 401 | bot token itself is dead | re-issue via @BotFather |
| `x.com` 401/403 | X session dead | step 1 |

Check membership without sending anything to the group — `getChat` is
read-only, so it cannot embarrass you in front of the group if it fails:

```bash
set -a; . /opt/ornstein-bot/.env; set +a
curl -s "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getChat?chat_id=$TELEGRAM_CHAT_ID"
```
`"ok":true` with the group title means membership is good.

The group's chat id (`-1001510845978`) is unchanged by removal and re-adding,
so `TELEGRAM_CHAT_ID` needs no edit. Verify with a harmless direct call before
starting the timer:

```bash
set -a; . /opt/ornstein-bot/.env; set +a
curl -s -X POST "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/sendMessage" \
  -H 'Content-Type: application/json' \
  -d "{\"chat_id\":\"$TELEGRAM_CHAT_ID\",\"text\":\"test\"}"
```
`{"ok":true}` means membership and permissions are good.

**1. Refresh the X session. Assume the old one is dead.** After four
months the cookies have certainly expired and the burner may be suspended.
- Log a burner account into a browser — a **normal window, not private**
  (private windows do not persist cookies).
- DevTools (`Cmd+Option+I`) → **Storage** (Firefox) or **Application**
  (Chrome) → **Cookies** → `https://x.com`. There is a filter box — **leave it
  empty, or you will miss one of the two cookies.** (Filtering on `auth` shows
  `auth_token` but hides `ct0`, which is not optional. This wasted a round trip
  on Jan 1 2027.)
- Copy `auth_token` **and** `ct0` — they must come from the **same session**,
  because `ct0` is bound to that `auth_token`.
- Put both in `/opt/ornstein-bot/.env` (`chmod 600`). No restart needed.
- **Do not log out afterwards** — that invalidates the token. Just close the
  window.
- If the account is suspended: make a new one (spare email, follow
  @David_Ornstein plus a few other football accounts, scroll for a moment so
  it is not a zero-activity account), then repeat.

**2. Re-verify `X_QUERY_ID` — the likeliest thing to have rotted.** X rotates
its GraphQL query ids and renames operations without notice.
- With the burner logged in, open DevTools → **Network**, load
  `x.com/David_Ornstein`, and find the profile-timeline GraphQL request.
- The id is the path segment in
  `/i/api/graphql/<QUERY_ID>/<OperationName>`. Note the **operation name may
  have changed** too (it was `UserOriginalsTimeline` in Aug 2026) — if so,
  update the URL in `fetch_x_timeline()`, not just the id.
- **Never guess a query id.** Read it off a live session.

**3. Know which failure you are looking at** — the log line tells you:
| Symptom | Cause | Fix |
|---|---|---|
| `HTTP 401` / `403` | session dead | step 1 |
| `HTTP 404` **empty body** | **account suspended OR query id rotated — ambiguous, see below** | check the browser first |
| `HTTP 404` with `{"message":"Query not found"}` | query id or operation renamed | step 2 |
| `200` with 0 tweets | query id or operation renamed | step 2 |

**The empty-body 404 is a trap.** Since Nov 2026 a *suspended account* returns
exactly the same empty 404 as a *rotated query id*. Do not start hunting for a
query id. Open x.com in a browser logged in as the burner: if it says
suspended, the account is gone and no code change will help — make a new burner
(step 1). Also **do not** probe `UserByScreenName` to test whether the session
is alive: it returns 200 for accounts that are already suspended, so it will
tell you everything is fine while nothing works.

> ⚠️ **Expect suspensions. This is the main operational risk now.** From
> 21 Nov 2026 X began suspending cookie-based automation accounts at scale,
> including accounts doing nothing but reading public profiles — community
> reports describe roughly 1 in 10 accounts lost per day, one killed after
> 84 minutes of polling, and appeals going nowhere. Our burner survived four
> months of being logged out and worked first try on Jan 1 2027, but treat its
> remaining life as days-to-weeks, not months. **Keeping a spare burner ready
> (made in advance, warmed up, cookies saved) turns a dead window into a
> five-minute fix.**

**4. Start it:** `systemctl enable --now ornstein-bot.timer`, then check a
cycle logs `[x] x.com/i/api/graphql → N tweets (first-party)`.

**5. The first run is safe.** `state.json` still holds the old `seen` ids, and
`MAX_TWEET_AGE_HOURS = 24` marks anything older as seen *without posting* — so
four months of backlog cannot flood the group.

**6. healthchecks.io** was paused in its web UI at shutdown; it **resumes
automatically** on the first ping. If it was never paused, expect months of
daily "down" emails — check and clear them.

**7. Re-check the source layer before trusting it.** Verified Jan 1 2027 —
see the RUNNING section above for the full picture. Summary of the escape
hatches, **all re-checked on that date, because the previous version of this
step pointed at a service that no longer exists**:

| Escape hatch | Status as of Jan 1 2027 |
|---|---|
| ~~twitterapi.io~~ | **DEAD — permanently discontinued 19 Dec 2026.** Do not go looking for it. |
| Anonymous X guest token | **Does not work from this droplet** — `api.x.com/1.1/guest/activate.json` returns 404 to our datacenter IP. Tested, not assumed. |
| Official X API | **Now genuinely affordable.** The old $100+/mo Basic tier is gone; self-serve is prepaid pay-per-use at $0.005 per post returned, **deduplicated once per 24h**, so cost tracks how often Ornstein posts, not how often we poll. At this account's real volume (~4 posts/day, from our own `state.json` history) that is **well under $1/month**. This is the only option that removes the burner account, the cookie refresh and the query id *permanently*. |
| Mastodon bridge `David_Ornstein@sportsbots.xyz` | **Works from the droplet** (tested Jan 1 2027 via `mastodon.social/api/v1/accounts/109893795893758879/statuses`). Free, unauthenticated, and its `url` field is the literal `twitter.com/.../status/<id>` — so fingerprinting, dedup and fixupx canonicalisation all work unchanged. ~99% coverage of our known tweet ids; median ingest lag ~1.4 min during the Aug-Sep 2026 window. Caveat: it is an anonymous one-operator scraper read through a third party's cache, so it can die exactly like nitter did, and ~6% of its posts are retweets whose top-level `url` is `null` (the link is under `reblog.url`) — a naive read crashes on those. |

### Known gaps to consider on resume (not bugs)

- **Retweets are not forwarded.** `UserOriginalsTimeline` returns only his own
  posts; verified 0 retweets in 23 entries. The mirror era did carry them. If
  the group wants them back, the option is reading the burner's **home**
  timeline (it follows only Ornstein plus a few accounts) and filtering by
  author — more moving parts, deliberately not built.
- **Only one session, no rotation.** Two or more burner sessions rotated per
  cycle would halve per-account load and survive a single suspension. Also not
  built: today there is one session, and the (dead) mirrors behind it.

## First-party X source (primary since Aug 31 2026)

**The free mirror ecosystem is gone.** `nitter.net` answers **410 Gone**, the
community tracker (`status.d420.de`) lists **zero** instances, and every other
instance 403s/404s this droplet. The bot was blind for ~6 days (Aug 25 20:50 →
Aug 31 15:41) and roughly a dozen tweets went undelivered — including
deadline-week scoops. No amount of merging, discovery or probing helps when
there are no mirrors left, so the source layer changed.

The bot now reads the timeline **directly from X** using a dedicated (burner)
account's session cookie:

- Env: `X_AUTH_TOKEN` + `X_CT0` in `/opt/ornstein-bot/.env` (chmod 600).
  Both MUST come from the same browser session — `ct0` is bound to that
  `auth_token`.
- Endpoint: `UserOriginalsTimeline` GraphQL, query id in `X_QUERY_ID`. The
  bearer in `X_BEARER` is the constant X ships in its own web frontend, not a
  secret.
- It is the **first** source in `build_sources()` when configured; the dead
  mirrors stay in the list, so this is additive — a dead session degrades to
  the old (currently useless) behaviour rather than breaking, and the
  dead-feed alert still fires.
- Entries are shaped like every other fetcher, so merge, dedup by status ID,
  reply filtering, the 24h age cutoff and fixupx canonicalisation all apply
  unchanged. X's own `in_reply_to_status_id_str` gives an authoritative reply
  flag — better than the heuristics the mirrors needed.

**Refreshing the session** (it will expire, and the account may eventually be
suspended — automated access is against X's ToS, a tradeoff the owner accepted
knowingly):
1. Log the burner account into a browser (a normal window, not private —
   private windows do not persist cookies).
2. DevTools → Application/Storage → Cookies → `https://x.com`.
3. Copy `auth_token` and `ct0`, replace both in `.env`, done. No restart
   needed; the next cycle picks them up.

Symptom of a dead session: the `[x]` source logs
`HTTP 401 (session may need refreshing)`. **Do not** guess at a new query id
if it logs 0 tweets — read the current one off a live web session.

## Safeguards (keep these — each one exists because of a real incident)

Feed fragility is the #1 ongoing risk. Everything below is load-bearing; the
*reason* is recorded with each rule because that reason is what should stop a
future session "simplifying" it away.

- **`is_tweet_entry()`** — only entries whose link contains `/status/<id>` are
  eligible, for posting *and* for source selection. Without it a scraper's
  login-page furniture (help/signup/t.co links) reaches the group.
- **Fingerprint = numeric status ID**, extracted from any source's link format,
  so the same tweet dedupes identically no matter which mirror served it.
  Switching sources must never re-post.
- **`send_telegram()` canonicalises every link** to
  `fixupx.com/<user>/status/<id>`. Never post a raw mirror URL — only the
  fixupx form renders the card, which is the entire point of the bot (goal #1).
- **`MAX_TWEET_AGE_HOURS = 24`** — older entries are marked seen but never
  posted, so a feed returning after an outage can't flood the group with stale
  news. Deliberate tradeoff: if every source is dead >24h, that window is lost.
- **Dual-mode fetching** — every instance is tried as RSS *and* as an HTML
  timeline, because an instance can serve one and not the other, and RSS can go
  rich-but-STALE while HTML is fresh. HTML parsing uses `tweet-link` anchors
  only; `quote-link` anchors are embedded quoted tweets and must stay excluded.
- **Merge, never winner-takes-all** — all responding sources are merged by
  status ID, so one stale source cannot hide a tweet another source has.
- **Dynamic instance discovery** — the pool refreshes hourly from
  `status.d420.de/api/v1/instances` (all healthy, not-bad-host instances; the
  `rss` flag is deliberately *not* required, since we also scrape HTML). Static
  entries are always appended so a dead or poisoned tracker can't blind the bot.
- **Two-tier probing** — see the architecture section. Normal cycles probe only
  proven sources; sweeps rediscover. Both halves matter.
- **Reply filtering** — the group wants scoops and retweets, not reply-thread
  chatter. Three layers, because no single source sees every reply: nitter RSS
  titles replies `"R to @user:"` (catches replies to others *and* self-replies);
  nitter HTML marks replies to others with `replying-to` (but not self-replies);
  and `is_reply_via_api()` confirms against `api.fxtwitter.com` immediately
  before posting. That last check **fails OPEN** — if the API is down we post
  anyway, because a missed scoop is worse than a stray reply. Reply flags
  survive the merge, so an unflagged duplicate can't launder a flagged one.
  Deliberate tradeoff: substantive self-thread continuations are skipped too.
- **Dead-feed alert** — if no source returns a rich feed (≥`RICH_FEED_MIN_TWEETS`)
  for `ALERT_AFTER_HOURS`, the bot DMs the owner (`TELEGRAM_ALERT_CHAT_ID`),
  re-alerting at most once per `REALERT_HOURS`, with a recovery DM when sources
  return. Never posts alerts to the group.
- **External heartbeat** — every completed run pings `HEALTHCHECK_URL`
  (healthchecks.io), which alerts by email on *silence*. This is the only
  monitoring that survives the box dying, since every other alarm runs on it.
  Deliberately independent of feed health: tying them together would email
  "box down" during an ordinary feed outage.

**Removed on purpose — do not rebuild:** a stale-feed watchdog that compared a
third-party Telegram mirror channel (`t.me/David_Ornstein`) against our newest
tweet. Its two real catches are now handled automatically by dual-mode
fetching, hourly pool refresh, and the sweep self-heal. After that it only
produced false alarms, because that channel posts **paid ads** — and an ad is
permanently "newer" than our latest tweet, so it defeated both a 45-minute
persistence check and a daily rate limit, ultimately paging the owner about a
music promo while feeds were perfectly healthy. **Lesson: an alert that cannot
be acted on is worse than no alert, because it trains the owner to ignore the
ones that matter.**

## Incident log (condensed — the safeguards above are the durable output)

| Date | What happened | Outcome |
|---|---|---|
| Jul 9 | Tweet missed ~6.5h: GitHub cron ran twice in 12h **and** every feed was dead | Feed list rebuilt around nitter.net; decision to move to a VPS |
| Jul 13 | Nitter blipped, a scraper "won" with X login-page links → 3 junk messages in the group | `is_tweet_entry()` |
| Jul 15 | nitter.net RSS went rich-but-STALE for 27h+ while an rss-less instance had the tweet fresh in HTML | Dual-mode fetching + merge |
| Jul 16 | A 6h-old top-6 pool snapshot excluded the only fresh instance | Hourly refresh, no top-N cutoff, sweep self-heal |
| Jul 15 | A manual salvage post raced an in-flight run → same tweet twice, seconds apart | Runbook: drain the service before manual posting |
| Jul 22 | Two of Ornstein's credit-replies posted to the group | Reply filtering (3 layers) |
| Aug 3 | DigitalOcean suspended the droplet for non-payment; ~73 min silent outage | healthchecks.io heartbeat; billing alerts |
| Aug 19 | **Self-inflicted:** a discretionary SSH port change (sole benefit: quieter logs) broke socket-activated SSH; ~50 min of no access, bot unaffected | "Rules for touching the droplet" + `guard-droplet.sh` hook |
| Aug 20 | Watchdog paged the owner about an advert in the mirror channel | Watchdog retired |
| Aug 20 | Measured 18 of 20 source probes failing identically every minute (~26k wasted requests/day) | Two-tier probing; dead sources pruned |
| Aug 25-31 | **Mirror ecosystem collapsed** (nitter.net → 410 Gone, tracker empty); bot blind ~6 days, ~12 tweets missed | First-party X source via a burner account session |

Live source status any time: `python check_feeds.py`.

## Production deployment: the droplet (detail)

- **Droplet:** `bearishninja-services` — DigitalOcean Basic $6/mo (1GB RAM,
  1 vCPU, 25GB SSD), Ubuntu 24.04 LTS, Bangalore region.
- **Access:** `ssh root@168.144.155.254` (key on the owner's Mac at
  `~/.ssh/id_ed25519`, no passphrase).
- **Bot location:** `/opt/ornstein-bot` (git clone of this repo + venv).
- **Secrets:** `/opt/ornstein-bot/.env` (chmod 600) — TELEGRAM_BOT_TOKEN,
  TELEGRAM_CHAT_ID, TWITTER_USERNAME, and optionally TELEGRAM_ALERT_CHAT_ID
  (the owner's private chat with the bot, for outage DMs — the owner must
  /start a private chat with @ornstein_alerts_bot once; find the chat id via
  the Telegram getUpdates API), HEALTHCHECK_URL (see below), and
  X_AUTH_TOKEN / X_CT0 (the burner X account session — see "First-party X
  source"). Never in the repo.
- **External heartbeat** (added Aug 3 2026): `ping_heartbeat()` hits the
  healthchecks.io URL in `HEALTHCHECK_URL` after every run that completes
  without raising. healthchecks.io alerts by email on SILENCE (period 5
  min + grace 15 min), so it catches box death, network death, a disabled
  timer, or the script crashing every cycle — the failure class the bot's
  own Telegram alerts CANNOT report, since those need the bot alive. Added
  after the Aug 3 2026 billing suspension went unnoticed for ~73 min.
  Deliberately independent of feed health (feeds have their own alerting);
  tying them together would email "box down" during a mere feed outage.
  Fail-soft and env-gated: unset (e.g. on GitHub Actions) = no-op.
- **Scheduling:** systemd timer `ornstein-bot.timer` fires
  `ornstein-bot.service` (oneshot, runs `bot.py` once) **every 2 minutes**,
  with up to 25s of random jitter. Unit files:
  `/etc/systemd/system/ornstein-bot.{service,timer}`, plus two drop-ins in
  `ornstein-bot.timer.d/`:
  - `interval.conf` — 2-minute cadence (was 1 min until Aug 31 2026). Halves
    the request footprint against X (~1440 → ~720/day) to lower the burner
    account's ban risk. Delete the file + daemon-reload to revert to 1 min.
  - `jitter.conf` — `RandomizedDelaySec=25`, so requests are not perfectly
    periodic on the minute (a machine fingerprint). Costs ~12s average latency.

  Both are drop-ins deliberately: the shipped unit stays untouched and either
  change is reverted by deleting one file.
- **State:** `/opt/ornstein-bot/state.json` on local disk. Fingerprints are
  numeric tweet status IDs.
- **Box hardening (done):** ufw (OpenSSH+80+443 only), fail2ban,
  unattended-upgrades, 1GB swapfile. The droplet also hosts (or will host)
  the owner's other personal microservices — don't assume this bot is the
  only thing on it.
- **Box-wide conventions & services inventory:** the `bearishninja/vps`
  repo (private; `/opt/vps/VPS.md` on the droplet, symlinked at
  `/opt/VPS.md`). New services follow those conventions; this bot is one
  inventory row there.

### Droplet runbook

```bash
ssh root@168.144.155.254

journalctl -u ornstein-bot.service -n 50        # recent bot logs
systemctl list-timers ornstein-bot.timer        # is the schedule alive?
systemctl start ornstein-bot.service            # force a run now
cd /opt/ornstein-bot && git pull                # deploy latest code
cat /opt/ornstein-bot/state.json                # what's been seen
systemctl stop ornstein-bot.timer               # pause posting (start to resume)
```

**Before ANY manual intervention that posts or edits state.json** (e.g.
manually pushing a missed tweet), pause the schedule AND wait out any
in-flight run — stopping the timer does NOT stop a run already started:

```bash
systemctl stop ornstein-bot.timer
while systemctl is-active -q ornstein-bot.service; do sleep 1; done
# ...now safe to post manually / edit state.json...
systemctl start ornstein-bot.timer
```

(Learned Jul 15 2026: a manual salvage post raced an in-flight run that had
loaded pre-edit state — the group got the same tweet twice, seconds apart.)

### GitHub Actions fallback (disabled, do not delete)

The old workflow `.github/workflows/tweet-check.yml` is kept but **disabled**
so the droplet and Actions don't double-post (their states are separate). If
the droplet dies, re-enable it from the Actions tab (or
`gh workflow enable tweet-check.yml`) for instant fallback coverage at
GitHub-cron latency. Its state cache starts empty → first run safely marks
everything seen, no spam.
- **Do not reintroduce the old cache bug.** An earlier workflow used a fixed
  cache key `tweet-state` plus a `gh cache delete` step. That delete failed with
  HTTP 403 (default `GITHUB_TOKEN` lacks `actions: write`), so state never
  updated and tweets got re-posted every run. The current workflow avoids this by
  using a unique key per run (`tweet-state-${{ github.run_id }}`) with a
  `restore-keys: tweet-state-` prefix fallback. Keep that pattern.

## Coding conventions / preferences

- Keep `bot.py` a single self-contained script. Simplicity beats cleverness here.
- **Log by exception, not by default.** A healthy cycle is 3 lines. Per-source
  detail appears on full sweeps and whenever a *proven* source stops yielding —
  the actionable cases. Logging all ~20 sources every minute produced ~43k
  lines/day and left only ~6 days of journal history under the 200 MB cap.
  Use `python check_feeds.py` when you want a full picture on demand.
- Fail soft: one dead feed host must never crash the run or block the others.
- Never post without deduping against `state.json`.
- Prove a source works before adding it, and remove sources that have stopped
  earning their request (measure over dozens of cycles, not one).

## Hard rules (do not violate)

- **Never commit secrets.** `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` live only
  in GitHub Actions secrets, never in the repo. `.env` and `state.json` are
  gitignored.
- **Never break the fixupx card rendering** (goal #1).
- If asked to make it faster than every 5 minutes, explain the latency reality
  above rather than silently setting an impossible cron like `* * * * *` (which
  GitHub will just run every 5 min anyway).

### Rules for touching the droplet

Added Aug 19 2026 after a self-inflicted SSH lockout. Read before running
anything against the box.

- **The access path and power state are FROZEN.** SSH config, the ssh socket/
  service units, firewall rules, accounts/passwords, authorized_keys, and
  restarting the machine are all off limits. `.claude/hooks/guard-droplet.sh`
  blocks them mechanically (registered in `.claude/settings.json`; tests in
  `.claude/hooks/test-guard.sh`). **If you hit that block, STOP.** Do not look
  for a workaround, another tool, or a cleverer phrasing. Say what you wanted
  to run and why, and let the owner decide. Circumventing the guard is a worse
  failure than the one it exists to prevent.
- **No discretionary infrastructure changes.** If a change does not fix an
  observed, reported problem, do not propose it at all. "Cleaner logs",
  "tidier", "best practice", "while we're in here" are NOT reasons to touch a
  working box. The Aug 19 lockout came from a change whose entire benefit was
  quieter log lines.
- **Casual assent is not authorization.** "sure", "ok", "if it helps", "go
  ahead" said in passing does not authorize risky infrastructure work —
  especially from an owner who has said plainly that he is not a developer and
  does not want to babysit this box. Require an explicit, unprompted request,
  and state the rollback plan before starting.
- **Verify the invariant that matters, not the one that is easy.** Before
  replacing any path the system depends on, prove the EXISTING path still works
  from a FRESH connection. On Aug 19 the new port was verified while the old
  listener had already been destroyed — the check passed on an already-broken
  system.
- **Prefer doing nothing.** This box runs one thing that matters, it has run it
  reliably for weeks, and success is measured by the group getting tweets — not
  by how tidy the server is.

## Handy commands

```bash
# Run the bot locally (needs the two env vars set)
TELEGRAM_BOT_TOKEN=... TELEGRAM_CHAT_ID=... python bot.py

# Check which RSS feed mirrors are currently alive (no secrets needed)
python check_feeds.py

# Quick syntax check
python -c "import ast; ast.parse(open('bot.py').read()); print('OK')"

# Watch the latest Actions run from the terminal (requires gh CLI)
gh run watch
```
