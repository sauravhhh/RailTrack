# RailTrack

Indian train search, live running status, direct trains between stations, live station board and PNR status.

Live data: [Loko API](https://loko.devh.in/docs) (`https://lokox.devh.in`, no auth, CORS enabled). Calls are made only on user action, debounced and rate-limited client-side. A small embedded station/train list provides offline search fallback when the API is unreachable.

Live: https://sauravhhh.com/RailTrack/

Classes are shown per train from Loko data and can be selected to filter results.

Station Helper button (directly visible near Share on train detail and on the station board) opens a sheet showing tap-to-call 139/112 and manually checked station helplines for selected Assam/North East stations (checked 21 Dec 2026); unknown stations show 139/112 only.

Train detail uses a blue hero with live departed/next glass status, 3-point timeline and approaching-next-station card from real schedule/live data; Station Helper remains a button near Share.

Home page uses the same blue hero style with glass search cards for between-stations, train search and station board, plus Explore Assam, search history and PNR/TICKETS bottom bar.
