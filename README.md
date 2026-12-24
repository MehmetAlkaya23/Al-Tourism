# ILLYRIAN AI

**The honest live guide to Albania.** Social feeds bring people to Albania but show only the best five minutes of a place. ILLYRIAN AI shows what's popular, what it's really like right now, what it should cost, and how to book a verified local operator in one tap, through the WhatsApp they already use.

This repo holds a one-page web prototype of the product. **Everything in it is sample data:** businesses, numbers, hashtags, offers, crowd patterns, prices and booking slots are made up. Nothing is sent, saved to a server or booked.

## Features

**For travellers**

- **Trending now:** a live-style ranking of places with their hashtags, how busy each place is now, the best time to go, a typical price and whether the operator is verified.
- **Map of Albania:** drawn from map data inside the page in the site's own colours, so it works even where online map tiles can't load. Trending places show as numbered pins ringed green, amber or red for how busy they are, and tapping a pin opens a card with the details.
- **Concierge:** a chat that plans a trip across Albania, with voice input, and shows the route on the map.
- **My Journey:** saved places and plans in one panel.
- **Know before you go:** busy hours for hotspots with quieter places nearby, and a fair price check for prices you were quoted.
- **Book a verified local:** pick a slot and see both sides at once, the traveller's request and the operator's WhatsApp.
- **Halal mode** and **English / Albanian** across the whole page.

**For businesses**

- A business dashboard, a score simulator that explains how the ranking works, a hashtag finder and the rules for paid placement.

**Look and feel**

- Illyrian theme: Cormorant Garamond and Plus Jakarta Sans, a pearl, seafoam and Albanian-red palette, and relief motifs.
- Scroll animations and a mobile bottom bar, all of which respect the "reduce motion" setting.

## Tech

- Plain HTML, CSS and JavaScript in a single `index.html`, with no build step
- [Leaflet](https://leafletjs.com/) for the map, with outlines from Natural Earth via the world-atlas package (public domain) and optional CARTO / OpenStreetMap tiles when zoomed in
- Web Speech API for voice input
- `localStorage` to keep saved places in the browser

## Run it

Open `index.html` in a browser, or serve the folder:

```sh
npx serve .
# or
python3 -m http.server
```

The map library and fonts load from the internet (unpkg, Google Fonts, CARTO tiles). Voice input needs a browser with speech recognition (Chrome, Edge or Safari) and microphone permission.

## Project structure

```
index.html             the whole site: markup, styles and scripts
img/riviera-photo.webp landing photo (WebP, used by modern browsers)
img/riviera-photo.jpg  landing photo (JPEG fallback)
```

The landing also looks for three Illyrian images in `img/`: `riviera.png`, `eagle-relief.png` and `motif-relief.png`. Until they are added, it falls back to `img/riviera-photo.jpg` and the relief motifs don't show.

## Version history

- **v5:** the self-drawn map with crowd pins, pin cards, map filters and the concierge route.
- **v4:** animations, the live strip under the landing, the mobile bottom bar and reduce-motion support.
- **v3:** the "honest live guide" idea, with the reality line in the ranking, Know before you go and Book a verified local.
- **Earlier:** the page started by combining two earlier UIs, the Illyrian AI design and a launch page with the live ranking.
