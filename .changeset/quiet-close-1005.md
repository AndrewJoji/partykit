---
"partyserver": patch
---

Answer a client Close frame that has no status code (1005), so the client no longer hangs in CLOSING. `closeQuietly` now replies to 1005 with a code-less Close frame and only skips the reply for 1006 and 1015, where no Close frame arrived.
