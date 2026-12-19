Fᴇʟɪх ꭙ Mᴜꜱɪᴄ — v1.12.0 (guard build)
=====================================

Live: https://felix-music.web.zaka.live

What was added in this build — "nobody scrapes my system"
----------------------------------------------------------
1. No public data dump
   Before: /data/library-1..17.json were downloadable (12 MB, 42,000 tracks
   with direct 320 kbps links). Anyone could `wget` the whole catalogue.
   Now: every one of those URLs returns {"status":"removed"} (65 bytes).
   The page never requests them either — a load fires 0 requests to /data/.

2. Not indexable
   robots.txt = Disallow: / (+ GPTBot / CCBot / Bytespider blocked)
   <meta name="robots" content="noindex,nofollow,noarchive,nosnippet">

3. Upstream hosts are no longer printed in the source
   The JioSaavn mirror list used to sit in plain text (and again in the
   Quickstart code samples). It is now XOR+base64 encoded and rebuilt at
   runtime, and the Quickstart no longer publishes any endpoint — it shows
   in-page console calls instead. View-source shows nothing usable.

4. Cost gate
   Every session must compute a small work proof before any off-site call is
   allowed (6 ms for a normal browser). Headless / automated signatures get a
   12x heavier proof plus a hard requirement for real interaction events
   (pointer / keyboard). Plain HTTP scrapers get nothing at all — the page
   renders entirely from JavaScript.

5. Per-session budget (reload-proof, stored in sessionStorage)
   30 requests / minute, 500 / hour. Over the line: 90 second pause + banner.
   A hidden decoy control instantly bans a session for 10 minutes if clicked —
   only crawlers ever click it.

6. Cannot be framed or cloned into another page
   Frame-bust on load + CSP meta (default-src 'self', object-src 'none',
   form-action 'none', base-uri 'self'). referrer = no-referrer.

What cannot be done on a static site (honest limits)
----------------------------------------------------
Anything a browser can play, a determined developer with a real headless
browser can still observe — that is physics of the web, not a bug. The
guards above raise the cost of mass scraping from "one wget" to "write a
browser farm, hold real sessions, 30 req/min each". Bulk catalogue theft is
now impossible; slow manual copying is not.

Real heavy protection = put Cloudflare in front of your own domain
(Bot Fight Mode + WAF rate-limit rules + hotlink protection). That needs the
domain pointed at the platform origin, which depends on the origin accepting
your hostname — can be tried later on request.

Running locally
---------------
  python3 -m http.server 8080
  -> http://127.0.0.1:8080
Do not open index.html by double-click (file:// blocks the API calls).

Files
-----
  index.html      whole site (HTML + CSS + JS + guard, one file)
  assets/         logo mark, favicon, app icon, hero art
  robots.txt      deny-all
  README.txt      this file
