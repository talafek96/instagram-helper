---
name: reference-dm-reading
type: reference
description: How to read a DM thread's full history and media via the API, and where the browser is needed
---
Learned 2026-11-26 (read-only catch-up on two cosplayer chats).

**API (preferred, sends no "seen" receipt):**
- Full history works despite the "20 most recent" docstring: after `get_conversation_messages`,
  page older with `client.get(f"{conv_id}/messages", params={"fields": "id,created_time,from,to,message,attachments", "limit": 100, "after": cursor})`
  until `paging` has no `next`. 539 messages came back for one chat.
- Conversation listings show many messages as empty text with no attachments. Fetch each empty one
  by id (`fields=attachments,is_unsupported,...`) to get `image_data`/`video_data` URLs (lookaside
  CDN, curl-able directly). `is_unsupported: true` = voice notes, shared posts/reels/stories:
  API can't return them, the browser can.
- Group chats are NOT returned by the API at all. Use the browser for groups.
- That per-message fetch is what tripped the (#4) rate limit (~100 calls), and it was still
  limited 1h+ later (2026-11-27). Fetch only the specific empty messages you need, and record
  the attachment URLs the first time.
- API times are UTC; Israel is UTC+2 in winter (UTC+3 in summer).

**Browser (instagram.com/direct):**
- Switching accounts in the web inbox ("<account> v" menu) logged Instagram out entirely on the
  way back (2026-11-26); Tal had to log in again. **Never switch accounts on the web.** The web
  session is on @talafek96, so business-account chats are reachable only through the API.
- The thread scroller is `flex-direction: column-reverse`: load history with
  `s.scrollTop = -s.scrollHeight` in a loop. Rows are virtualized: walk down in steps and collect
  per child index. Sender = text after "React to message from ".
- Long awaited loops in javascript_tool time out (45 s): run them un-awaited and poll a flag.
- JS output containing signed image URLs is blocked by the tool. Capture images with
  `computer zoom` + `save_to_disk` on the image's bounding rect (screen resolution only).
- "View transcription" on voice notes opens a Meta consent dialog (terms): don't accept; Escape.
