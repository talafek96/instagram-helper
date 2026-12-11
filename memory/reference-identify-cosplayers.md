---
name: reference-identify-cosplayers
type: reference
description: How to match a shot cosplay to an Instagram handle (DM dump, followers list, profile checks)
---
Learned 2026-12-10 (matching Nomzy Wed cosplays to handles).

1. **Dump DM text first.** `get_conversations` only carries 1 message per chat, so keyword greps on
   it miss everything. Page each chat's `/messages` (see [[reference-dm-reading]]) into the session
   scratchpad (never the repo), then grep Hebrew + English character names. Cosplayers usually DM
   "I was <character>" the same evening.
2. **Followers list (web, read-only, as @talafek96):** viewing @through_tals_lens's followers from
   another account is NOT in follow order (mutuals first, order shifts between loads) and only
   ~130 of 150 load. Use it as a candidate pool, not a "newest followers" list. The private
   `/api/v1/...` endpoints 404 from page JS; scroll the dialog and read `innerText` instead.
3. **Dialog search box** (followers/following of any public profile) filters by handle + display
   name: best way to find a named partner ("Lital") among a cosplayer's follows.
4. **Profile checks without clicking around:** `fetch('/<handle>/')` from an instagram.com tab
   returns HTML whose `og:description` gives display name + counts. Post grid `img.alt` gives dates,
   tags and often captions (good for "who cosplayed X with whom").
5. Private profiles: only bio + avatar + who they follow (via other people's lists) are visible.
6. **Check if a handle spelling exists:** `fetch('/<handle>/')` returns 200 either way; a real
   account has `og:description` with "N Followers ... (@handle)", a non-existent one only has the
   bare title "Instagram". Batch several spellings in one JS call (2026-12-11).
7. **Check the tracker/contract first** when the caller has photoslots data: pre-booked people
   wrote their handles there (often with typos), so it beats guessing from DMs.
8. `get_mentions` fails under Unified login (Graph error 100/33 on the IG user id): don't rely on it.
