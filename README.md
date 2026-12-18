# RailTrack

Indian train search, live running status, direct trains between stations, live station board and PNR status.

Live data: [Loko API](https://loko.devh.in/docs) (`https://lokox.devh.in`, no auth, CORS enabled). Calls are made only on user action, debounced and rate-limited client-side. A small embedded station/train list provides offline search fallback when the API is unreachable.

Live: https://sauravhhh.com/RailTrack/

Fares: calculated in-app from Railway Board fare tables (Mail/Express basic fare table w.e.f. 01.07.2025, Trains at a Glance, + 2 paise/km increase under Commercial Circular 24 of 2025 w.e.f. 26.12.2025), plus reservation fee, superfast charge and 5% GST on AC/First classes, rounded up to next ₹5. No public fare API exists in Loko; IRCTC/NTES fare enquiry has no free public API (key-gated third parties only), so fares are labelled approx — catering, flexi/dynamic, Tatkal and IRCTC convenience fee excluded. Verified Jagi Road–Guwahati: SL ₹150, 3AC ₹520, 2AC ₹725, 1AC ₹1,190.

RailCore (optional): paste your own RailCore API key in the app drawer to replace approx fares with real RailCore fares (`/v1/fares/search` on route results, `/v1/fares/estimate` on train detail). The key is stored only in that device's localStorage and is never in this repo or the published code. Without a key, RailTrack uses Loko plus the fare-table calculation. Free RailCore plan: 500 requests/month, 100/day. Seat availability and PNR need a paid RailCore plan.
