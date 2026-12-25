---
"@computesdk/floo": patch
---

fix(floo): move to floo-sandbox 0.8, which ends a persistent sandbox at the `timeout` it is given, and send one only when the caller or the config gives it. With none, a persistent sandbox still lives 24 hours.
