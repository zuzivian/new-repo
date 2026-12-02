# HQ backlog

Running list from the fresh-eyes critic passes (persona: Nat checks HQ on his phone between classes and wants the next action plus one-tap answers). Newest round first within each status. No personal data here; this repo is public.

| # | Finding | Status | Round |
|---|---------|--------|-------|
| 83 | Nat: "overhaul HQ: boring, cluttered, key info hidden" | slice 1 shipped R86 at hq/v2.html: a Now card chosen by time and context (meeting brief, morning, decision, evening, week plan, all clear), one Needs queue with one-tap answers and a check animation, inbox zero, a capacity gauge, a coffee-chat ring, warm companies, an applications funnel; fleet stays on the classic page. IA in V2.md | R86 |
| 82 | Live HQ "Couldn't load status data": branch page fetched data.json, Vercel serves /api/data (Sinny) | done R85: load() tries /api/data first (needs ok + JSON content-type), falls back to data.json and remembers which worked; no sync rewrite needed | R85 |
| 81 | Live page drifted: ops-bus hq/index.html was last synced 18 Nov; PR #71 added /api/file links (opsLink/hqLinks) straight into ops-bus | done R84: took ops-bus main hq/index.html as the base, re-applied R83/R83b on top; this branch is now the live page plus R83 | R84 |
| 80 | Burn panel: show spend basis and grey out paused projects (Sinny) | done R83: muted basis line under the title (spend[].basis, or spend_basis); rows with paused:true, status paused, or a paused board tile are greyed with "· paused" | R83 |
| 79 | Nat: "Burn by project · sessions started this week" was blank, and the Pro graph showed tokens, not % of the weekly limit | done R82: panel renamed "Burn by project · this week", with an empty state that names the week start. Pro chart is now "Weekly fuel · Pro account", drawn like Stanford: % used, target now, reset, pace pill, dashed pacing target, fast phase, now line and an as-of stamp with STALE. Its 7-day window ends at agents[pinny].util_reset. Tokens moved to one muted line | R82 |
| 78 | Long Needs details ran on; clamp to 3 lines with a More/Less toggle (Chinny PR #15) | done R81: PR #15 diff applied as-is on the current page. The More/Less button sets aria-expanded and also works inside "N more for now" | R81 |
| 77 | Project popup Repo row linked github.com/zuzivian/<name> for every project; career, drones and digitizing-government were 404s (Nat) | done R80: Repo row only when board.repo is set, or when the data already links that repo (HQ maps to new-repo); never a guessed URL. Fleet Ops: add board[].repo in build.py to cover the rest | R80 |
| 76 | nat_actions with disposition.status rolled-back / executed / skipped / closed still rendered as cards; Nat pressed Done on a rolled-back one (Sinny, #63) | done R79: only empty or "proposed" rows become needs; matching needs[] rows are dropped too, and so are their counts and badge | R79 |
| 75 | Live capacity/outreach feed: popup read "66 / 70" not "66%"; "nothing to trim" shown when the feed sent no trim list; outreach showed a "not tracked yet" line beside its status_label | done R78 | R78 |
| 74 | Sinny: goals for capacity (≤70% booked) and outreach; "Text today" first in Now | done R77: capacity tile is inverted (good ≤ target, warn to 85, bad above), bar with a tick at the target, 7 day bars with a 70% line; popup lists over days with their trim options and trim_h_to_target (R77b: weekly test also matches *_week for outbound_texts_week); outreach shows "N of 7 this week" plus a family/friends line; "Text today…" sorts first in Now | R77 |
| 58 | Keep-in-touch chip not openable; coffee-chat tile didn't say which count (Pinny #6, #2) | done: list from keep_in_touch, sorted by due, flags touched-since; "Other counts: Notion typed · all touchpoints" | R58 |
| 73 | "This week" grew to 10–11 flat rows (Sinny: group by due day) | done R76: day sub-headers (Sun 11/15 …, "No date" last); rows keep minutes, overdue/today still flagged | R76 |
| 71 | Light-mode status words ("idle", "low") at 3:1 contrast | done R75: idle/offline/low text uses --ink-2 | R75 |
| 72 | Needs heading had no time cost (week-47 plan caps action work at 60 min/day) | done R75: "Needs you now · 2 · 6 min" from est_min (≥ when some are missing) | R75 |
| 70 | Triage data live: Later should read "N in Notion" once notion_ready; defaults auto-apply after 48h | done R73: Later is one line when triage.notion_ready (links triage.notion_url if set); "Default: X · auto-applies <time>" on cards and week rows | R73 |
| 69 | 16 "needs you" items is too many (Nat) | done R72 (PR): Now (max 4 cards) · This week (folded, due + minutes) · Later (one line, "moving to Notion"); tier from data, else due ≤48h now, ≤7d week, else later; badge counts Now | R72 |
| 66 | Merge panel said "Ready to merge · 0 / Nothing ready yet" for 3 waiting PRs; merge_queue `waiting` reason ignored | done R70: one folded "Merge queue · N waiting" line when none ready; `waiting` shown and blocks Merge | R70 |
| 67 | Dark/light contrast: "off" status text in --line (1.3:1); red "1 high" on the dark active tab (2.4:1) | done R70: off uses --ink-2; "N high" is a filled badge | R70 |
| 68 | Overnight card: highlight said "94 research files" while the list said "6 research files" | done R71: data reworded; list reads "6 must-reads of 94 new files" | R70 |
| 65 | Phone: Overnight buried under 11 Needs; prep briefs not linked; since-line research-only; Career tile led with warm; warm paths dead end (Binny phone critique 1-5) | done R67: top 3 Needs + Show all; Prep ↗ from prep_link; since-line adds decisions (→ Overnight) and new needs (needs `since`); "Apply this week: N · M eligible live" first; "next: ask via …" from the bridge note | R67 |
| 62 | Fleet: pace gap hid capacity about to expire; no done counts; no blocked list (Pinny Fleet #1-3) | done R61: "N pts unused · resets in X" within 24 h of reset + summary; done_24h/last_done line and Blocked strip render when the data has them | R61 |
| 63 | Fleet: allocation vs STRATEGY split, watchdog fixes list (Pinny Fleet #4, #6) | done R63: plan by pillar (percent), tier spend rolled up to pillars; fixes list was already wired | R61 |
| 64 | Fleet: in-flight source, per-feed freshness, stale prose; spend tagged digigov/relationships (Pinny Fleet #5, #7, #8) | needs data | R63 |
| 61 | Digigov tile; Focus = ranked blocker; Apply = on-target PM/TPM roles only (Pinny #1, #4, #3) | done R60: digigov tile with "none booked yet", pillar deadline read; nudge live; Apply uses on_target, other postings fold into "Posted, no PM/TPM role" | R58 |
| 60 | Needs in file order, no time cost (Pinny #5) | done R59: sorted by due when any need has one; "(5 min, today)" after the title; waits on due/est_min data | R58 |
| 57 | Eligible PM/TPM roles live (Fleet Ops data) shown on Career tile and sheet; tile merges it with "N to apply" so 6 vs 7 postings don't conflict | done | R56 |
| 28 | Career metric is warm target companies (Nat): tile headline, contacts line; warm paths in the sheet once career_warm lands | done | R29 |
| 49 | "What a tap does" hint sat below the last Needs card | done: hint above card 1 | R53 |
| 50 | Overdue popup and timeline listed different tasks | done: timeline uses overdue_items when present | R53 |
| 51 | Agent strip "4 idle" while cards say between runs | done: "N between runs" counted separately | R53 |
| 52 | Warm progress worded three ways ("4 of 20") | done: "4 warm of 28 targets · goal 20" on tile and Focus | R53 |
| 53 | "Got it" then "No new decisions since your last visit" | done: "Marked as seen" | R53 |
| 54 | Items Nat already did still counted in "N need you" | done: verifying items move to "Waiting on agents" | R53 |
| 55 | Growth tile empty metric label | done: hidden while the status word shows | R53 |
| 56 | Self-healing 0 vs fixes in decisions; Binny 8 vs 6 in flight; career tier "maintenance"; jargon in decisions | needs data (Fleet Ops) | R53 |
| 43 | Focus said "All goals on track" while Career needs 1.1 warm companies/wk | done: Focus names the goal with a weekly need | R46 |
| 44 | Career sheet: rejections inside "In progress"; footer "43 target companies" vs tile 28 | done: "Closed" group; footer "N companies researched" | R46 |
| 45 | Growth sheet headline "—"; no link to practice material | done: status word; "Research for this goal" list on each sheet | R46 |
| 46 | Method note shown twice; stray "Career build done" footer | done | R46 |
| 47 | Needs have no one-tap answers (link-only) | needs data: options on nat_actions (e.g. Done / Snooze) | R46 |
| 48 | Relationships "4 this wk" vs chart 2; "8 overdue keep-in-touch" not listable | needs data | R46 |
| 36 | Pace line kept "behind by N" after the weekly reset passed | done: "reset since last read", no tick | R43 |
| 37 | Stalled agents hidden off-screen in the phone strip | done: stalled first + "2 stalled · 1 working · 2 idle" line | R43 |
| 38 | Agent showed IDLE and STALLED together; "waiting" vs "in flight" | done: one status word; "in flight" everywhere | R43 |
| 39 | "behind by N pts" (amber) vs "N PTS AHEAD OF PACE" (green) | done: "N pts under / over pace" everywhere | R43 |
| 40 | Projects grid ~2,000 px with empty dormant tiles | done: dormant repos fold into one row | R43 |
| 41 | Zero-count severity chips drawn in alarm colours; fuel card stretched on desktop | done | R43 |
| 42 | Crew list duplicates Projects; burn names vs project names | done R44: Crew folded into project cards (only unmatched work listed); HQ = new-repo everywhere | R43 |
| 29 | Morning view put Next 1100 px down under Overnight + Decided | done: Today → Needs → Overnight (decisions folded in) → goals | R41 |
| 30 | "Tap an answer / ★" footer shown when no card had answers | done: only when a card has answer buttons | R41 |
| 31 | Needs count shown 3 times (pill, Today row, header) | done: Today's Needs row only for "None waiting ✓" | R41 |
| 32 | Decision headlines 2-4 lines; 15 px Details/Reverse targets | done: 2-line clamp, 36 px targets | R41 |
| 33 | Research library ~650 px in the morning read | done: 3 newest + "new" pills, Show all | R41 |
| 34 | Phone header time looked like "now" | done: "Updated 12:39 AM" | R41 |
| 35 | Next 7 days repeats Today rows; date stamps long | done R42: day headers, time-only rows, overdue/today/tomorrow by default | R41 |
| 27 | Career sheet: Apply this week / In progress / Watch from career_targets; tile count line | done | R28 |
| 20 | Phone back gesture left HQ while a sheet was open | done: Back closes the sheet | R27 |
| 21 | "Year: 39/100", "7 more booked", "8 overdue keep-in-touch" looked like buttons | done: plain facts list | R27 |
| 22 | Career tile's 2-line clamp cut the "≈N not in tracker" flag | done: flag leads the line | R27 |
| 23 | Sheet headline "3 / 4" wrapped | done: nowrap | R27 |
| 24 | Relationships: tile "4 this wk" (calendar) vs chart's 2 this week (all sources) | needs data: one weekly count, or Pinny's coffee series | R27 |
| 25 | "8 overdue keep-in-touch" can't be opened | needs data: list (names stay out of this repo) | R27 |
| 26 | Life Focus "All goals on track" while the fleet-effort issue is open | won't do: Life stays about Nat's goals; the gap lives on Fleet (Sinny) | R27 |
| 12 | Phone: the needs card started ~800 px down, under the tiles | done: Needs right under the Today brief | R24 |
| 13 | Phone hid the "what a tap does" hint, so GitHub opening was a surprise | done: short hint "Opens GitHub → tap Submit" | R24 |
| 14 | "25 Notion tasks due" but ~5 listed | done: "top 5 of 25 …" | R24 |
| 15 | Back from a prep page lost the scroll position | done: restored | R24 |
| 16 | Prep page said "Five questions" over 3 | done: count from the list | R24 |
| 17 | "Add them" need doesn't show which applications it will add | needs data: list candidates (detail or url) | R24 |
| 18 | Timeline links are 19 px tall on phones | done R25: whole row (≥44 px) is the link | R24 |
| 19 | Agent card vs sheet disagree for Pinny's Pro usage; raw ISO times in usage notes | needs data: one wording, PT times in usage_note | R24 |
| 1 | No viewport meta in source; local and agent tests at 390 px render at 980 px and shrink | done (live sync already added one) | R20 |
| 2 | With no pending decisions, the "Needs you" row disappears, so "nothing to answer" looks like "broken" | done: "None waiting ✓" | R20 |
| 10 | Prep link was a 33×19 px inline word | done: 44 px "Prep →" button | R20 |
| 4a | "25 tasks due" didn't match the list (meetings and dates mixed in) | done: "25 Notion tasks due this week" | R20 |
| 9 | "44% fuel" read as fuel left; "ON PACE" while above target looked contradictory | done: "44% used", "N pts ahead of pace" | R20 |
| 11 | A dataset missing Fleet fields (e.g. week.timeline) threw a display error on Life too | done: Fleet built only when shown, its errors stay in Fleet | R20 |
| 4b | Timeline date column stacks 2–3 lines on phones and only the first row says "Today" | queued for Chinny: day headers, time-only rows | R20 |
| 3 | "2 overdue" shows twice but the overdue tasks aren't listed or tappable | done R23: "N overdue" opens a list when tasks.overdue_items arrives (Pinny) | R20 |
| 5 | Career: 8 applied (tile), 12 (chart, applications sent), 17 (Gmail); "≈4 not in tracker" ≠ 17 − 8; no target number | done R23: headline applied_total; "No target set" until Nat picks one | R20 |
| 7 | Growth tile "2/2 reached" but the popup note says slice 2 is in progress | fixed in data (R23) | R20 |
| 8 | Relationships mixes 39/40, 39 of 100 for the year and 4 this wk; the popup charts classmates logged, not chats | partly done R21: "Year: 39/100", "1 to go by 12/12"; popup charts coffee chats per week (all sources until Pinny's series lands) R23 | R20 |
| 6 | Life Focus says "All goals on track" while Fleet effort is far off plan | won't do (Sinny, R77: Focus stays about Nat; the fleet gap lives in Effort by pillar) | R20 |
| — | Week plan need on Sun/Mon gets its own card | done | R18 |
| — | Gmail scan counts beside the Notion funnel | done | R18 |
| — | Desktop keyboard shortcuts; one-line phone header; 2-line tile labels | done | R19 |
| — | v2 morning card: first thing skips later-tier items (was "Start with this" with 0 needs); shows first calendar block when clear | done | R63 |
| — | v2 pixel-RPG restyle (Nat: "think pixel art, not the card look"): dialog windows with nameplates, menu-cursor answers, HP bars, sprite party; inline OFL pixel fonts | done | R64 |
| — | Root swap: v2 (pixel) is now hq/index.html; classic moved to classic.html (/classic); v2.html redirects to / | done | R64 |
| — | Stalled banner states real cause (in flight / queued / hours since last run) instead of "tasks waiting" (Binny had 0 queued) | done | R64 |
| — | Fleet usage gauge: 1 decimal under 10%, min visible sliver, "WEEKLY" label, 5h note shown as context (Nat: "pinny stuck at 0%") | done | R66b |
| — | pace_alerts banner (home + Fleet, amber FYI, not a need/streak) and auto_heal list in Fleet Details (Nat 26 Nov pace rule) | done | R66c |
| — | Overworld strip per day (7a-11p hour tiles: grass/house/school/tree, walker at now) + level-up box at inbox zero (LV = streak) | done | R66d |
| — | Light mode only (Nat): dark palettes, prefers-color-scheme rules and dark theme-color removed from root + classic; color-scheme: light | done | R66e |
| — | Career KRs · UAS block in On track (from pillars[career].krs + progress.career.uas_krs; loop KR falls back to funnel.interviewing) | done | R66f |
| — | Fleet gauges in fixed order Sinny/Pinny/Minny/Chinny/Binny; maxed state (100% -> "Maxed · resets …", yellow not red); honest empty frame ("waiting for first Mac run") that fills when used/target arrive | done | R66g |
| — | Compact usage row on home (top of side column: beside On track on desktop, under Needs on phone): Sinny/Pinny/Minny/Chinny/Binny, thin bar + pace tick, maxed/waiting/no-limit states, amber when >5 pts behind; tap -> #fleet | done | R66h |
| — | Pace banner gap uses the same reading+target as the usage rows (was Fleet Ops gap_pts 23 vs row 14); falls back to gap_pts when no reading; drops alerts ≤5 pts | done | R67b |
| — | A11y pass (pace heal): contrast audit of all text nodes + keyboard focus walk; fixed "% booked" text (HP green 2.68:1 -> --good token, AA); focus states all visible | done | R68b |
| — | Projects (Fleet): board[] as one quest-log window — status pill, last push, counts, next step (2-line clamp), repo link; dormant folded (Nat-approved backlog, slice 1 of 2) | done | R68c |
| — | Tappable timeline rows (Today & tomorrow): meeting rows expand to a 3-line brief preview + Full brief; rows with an https url link out; whole row is the tap target (Nat-approved backlog, slice 2 of 2) | done | R68d |
| — | Weekly visual QA (28 Nov): 5 moments x 390/1280 with live data - no overflow/clip/NaN, AA clean; fixed desktop "On track?" heading flush against the Usage window (stale #goals margin rule) | done | R68e |
| — | needs with stale:true sink to the bottom, never count as needing Nat, never drive the Now/week card (Fleet Ops retitled W48 plan) | done | R68f |
| — | Week-in-review card: nameplate shortened (was truncated at 390); neutral "Sunday review · <date>" subline instead of "from <week_of>" | done | R71 |
| — | Week card: when a week-plan need exists, the decision + one-tap answers come first; last-week review becomes a compact line + top 3 wins (W49 was buried under 5 wins) | done | R73 |
| — | Fleet: "Effort by pillar" — per-pillar share of this week's spend vs data.allocation target (tick), human labels, reserve shown as unassigned, "—" when allocation/spend missing | done | R76 |
