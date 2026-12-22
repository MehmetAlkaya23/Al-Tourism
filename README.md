# ILLYRIAN AI · v5

One page built from two of the three earlier UIs:

- **Illyrian AI** (`illyrian-index.html`) gives the landing and the whole look: header, destination list, the voice orb, the concierge chat, My Journey, the map, halal mode, English/Albanian, the fonts (Cormorant Garamond and Plus Jakarta Sans) and the pearl, seafoam and Albanian-red palette.
- **The launch page** (`Startup_Website_Demo.html`) gives the phone with the live "Trending now" ranking and hashtags, now inside the landing, and every section below it: offers and events, how the ranking works with the score simulator, the business dashboard, the hashtag finder, the paid-placement rules, the solution demos and the "Do you have a problem?" form. They are restyled in the Illyrian colours and fonts.

**Everything is sample data.** Businesses, numbers, hashtags, offers, crowd patterns, price ranges and slots are made up or rough samples. Nothing is sent, saved or booked.

## What's new in v5 (the map)

- **The map draws itself.** Albania, its neighbours, the coast, the big lakes, the seas, the Albanian Alps and the Riviera are drawn from map data inside the page, in the Illyrian pearl and seafoam colours. It looks right even where online map tiles can't load, like the phone preview. Street tiles from CARTO/OpenStreetMap only fade in when you zoom in close (zoom 10 and up), and only where they can load.
- **The live ranking is on the map.** The phone's "Trending now" places show as numbered pins (1 to 5), ringed in green, amber or red for how busy each place is now, with a soft crowd circle around it. Pins that would sit on top of each other are spread apart.
- **Tap a pin for a card:** rank, crowd now, best time to go, typical price, verified, hashtag, paid placement and score, with "Open in the ranking", which takes you back to that place in the phone.
- **Map controls** (top right): show or hide Places, Trending and Crowds, and switch Stays, Food, Tours or Events, with a Calm, Busy, Packed legend.
- **Concierge route:** when the concierge plans a trip, its route leads and the ranking pins fade back.
- **Phones:** the map fits the screen height, Albania is framed above the guide panel, the bottom bar steps aside and the zoom buttons are hidden (pinch to zoom). Zoom is smoother on every screen.
- Map outlines: Natural Earth via the world-atlas package (public domain). Lakes are approximate.

## What's new in v4 (look and feel)

- The landing fades in step by step, the phone floats gently and tilts toward the mouse on a computer.
- A live strip under the landing scrolls through what's happening now (busy spots, free seats, fair prices). It pauses when you hover.
- The header gets a soft shadow and a thin red progress line as you scroll, and underlines the section you're in.
- Every section opens with a small Illyrian diamond motif and a short label, and sections and cards ease in as they scroll into view.
- Cards lift slightly on hover, buttons press in, the crowd chart grows in and chat bubbles slide in.
- On phones, a floating bar at the bottom gives one-tap access to the concierge, Before you go, Book and My Journey. It hides while you scroll down and comes back when you scroll up.
- A back-to-top button appears once you're a screen down.
- Fixed: the launch page's animations had the same names as three Illyrian ones (including the orb's float), so one was overriding the other.
- Everything respects "reduce motion" in the phone or computer settings.

## What's new in v3

The idea, sharpened: **the honest live guide to Albania.** Social feeds bring people to Albania but show only the best five minutes of a place. ILLYRIAN AI shows what's popular, what it's really like right now, what it should cost, and lets you book a verified local operator in one tap, through the WhatsApp they already use.

- **Reality line in the phone ranking:** every ranked place now shows how busy it is now, the best time to go, a typical price and whether the operator is verified, under the social scores.
- **Know before you go** (new section): "Skip the crowd" shows busy hours for five hotspots with a quieter alternative nearby, and "Fair price check" lists usual prices and tells you if a price you were quoted is fair.
- **Book a verified local** (new section): pick a slot and see both sides at once, the traveller's request and the operator's WhatsApp, with one-tap confirm. This is the operator booking product from the brief, which v2 didn't show.
- **Navigation:** Destinations, Book a local, Know before you go, For businesses, Contact.

## Run it

Open `index.html` in a browser, or serve the folder (`npx serve .` or `python3 -m http.server`). No build step.

## Images

The landing looks for the Illyrian images in `img/`: `riviera.png`, `eagle-relief.png` and `motif-relief.png`. Those files weren't in what was shared, so copy your own `img` folder next to `index.html`. Until then the landing falls back to `img/riviera-photo.jpg` (the coast photo from the Field Guide prototype) and the plaster reliefs don't show.

## Notes

- The concierge panel starts closed so the phone has room; it opens from the CONCIERGE tab, the orb or a destination.
- The map, fonts and Leaflet load from the internet (unpkg, Google Fonts, CARTO tiles).
- Voice input needs a browser with speech recognition (Chrome, Edge, Safari) and microphone permission.
