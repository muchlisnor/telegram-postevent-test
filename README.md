# telegram-postevent-test

Test harness for security research on the Telegram Android Mini App
`postEvent` JS bridge.

Two pages on different origins, used to test whether the bridge is reachable
from a foreign origin (top-frame navigation / cross-origin iframe):

- `miniapp-a.html` — Mini App entry page (origin 1). Buttons run the baseline,
  P2 (cross-origin iframe), and P1 (top-frame navigation) checks.
- `attacker-b.html` — "attacker" origin page (origin 2). Checks for the bridge
  and calls only the benign `web_app_expand` event.

Benign events only — no location, clipboard, payment, or other sensitive
events are invoked. Part of a bug-bounty research workflow; findings are
reported responsibly to the vendor.
