# RailTrack

Indian train search, live running status, direct trains between stations, live station board and PNR status.

Live data: [Loko API](https://loko.devh.in/docs) (`https://lokox.devh.in`, no auth, CORS enabled). Calls are made only on user action, debounced and rate-limited client-side. A small embedded station/train list provides offline search fallback when the API is unreachable. Assam/North East route-stop matches for 76 trains are embedded from DataMeet Indian Railways Data (CC0, old dataset) so between-station search shows saved matches instantly, then live API results merge behind them; saved times/days can be stale and 194 of the 270 listed NE trains have no usable route in that dataset.

Live: https://sauravhhh.com/RailTrack/

Classes are shown per train from Loko data and can be selected to filter results.
