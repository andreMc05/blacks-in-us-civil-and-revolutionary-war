# Black Influence in the U.S. Civil & Revolutionary Wars

An interactive digital humanities map chronicling Black American soldiers, spies, sailors, nurses, and patriots across two defining eras of U.S. history. Explore milestones by date, place, category, and campaign route — with archival narratives and verified links to primary and institutional sources.

**Live site:** [andremc05.github.io/blacks-in-us-civil-and-revolutionary-war](https://andremc05.github.io/blacks-in-us-civil-and-revolutionary-war/)

---

## About the app

This project makes under-told military and intelligence history explorable on a dark-themed war-room map. Each milestone includes a short summary, notable figures, a deeper narrative, strategic significance, and curated source links from institutions such as the National Archives, National Park Service, and American Battlefield Trust.

Switch between eras at any time using the tab bar at the top of the sidebar.

| Page | Era | Milestones |
|------|-----|------------|
| [`index.html`](index.html) — **Black Civil War Legacies** | 1861–1865 | 13 events |
| [`rvolutionarywar.html`](rvolutionarywar.html) — **Forgotten Patriots** | 1770–1783 | 10 events |

---

## Features

### Interactive map
- Pan and zoom across the eastern United States on a dark Carto basemap
- Color-coded markers by category (battles, intelligence, auxiliary/maritime)
- Click a marker or sidebar card to focus the map and open details
- Animated campaign routes where historical movement data exists

### Discovery tools
- **Search** — filter by battle name, person, or location
- **Category filters** — Battles, Black Dispatches / Intelligence, Auxiliary
- **Timeline slider** — scrub by year to reveal milestones chronologically
- **War-room HUD** — at-a-glance stats (e.g. ~180,000 USCT volunteers, 16 Medals of Honor on the Civil War page)

### Archival record panel
- Full narrative, key figures, strategic significance, and verified source links
- Opens from milestone cards (Civil War) or automatically on selection (Revolution)
- Optional **Draw Route** button for events with mapped pathways

### Primary source quotes
- Rotating testimonial excerpts from period documents and official reports

### Mobile-friendly layout
- Bottom drawer on the Civil War page for browsing milestones on small screens
- Split map / sidebar layout on the Revolution page
- Touch scrolling and map interaction tuned for phones

### Accessibility & safety
- Keyboard-navigable cards and controls
- Sanitized, allowlisted external source URLs (`noopener noreferrer`)
- Reduced-motion support

---

## How to use

1. Open the live site or run locally (see below).
2. Pick an era — **Civil War** or **Revolution**.
3. Browse milestone cards in the sidebar, or tap markers on the map.
4. Use **search**, **category buttons**, and the **timeline slider** to narrow results.
5. Open the **Archival Record** for the full story and source links.
6. On mobile (Civil War page), tap **Browse Milestones** to open the drawer, then scroll the event list.

---

## Project structure

```
├── index.html              # Civil War map (1861–1865)
├── rvolutionarywar.html    # American Revolution map (1770–1783)
├── app.css                 # Compiled Tailwind styles
├── shared.css              # Custom styles (map, drawer, panels, icons)
├── icons.svg               # Inline SVG icon sprite
├── vendor/leaflet/         # Leaflet map library (local, no CDN)
├── tailwind.config.js      # Tailwind build config
└── tailwind.input.css      # Tailwind source input
```

All styles and scripts are served from the repo — no runtime CDN dependencies for CSS, icons, or Leaflet. Map tiles are fetched from Carto/OpenStreetMap at view time.

---

## Run locally

No build step is required to view the site. From the project root:

```bash
# Python
python3 -m http.server 8080

# or Node
npx serve .
```

Then open `http://localhost:8080/index.html`.

### Rebuild CSS (optional)

If you change Tailwind classes in the HTML, recompile styles:

```bash
npx tailwindcss@3.4.17 -i ./tailwind.input.css -o ./app.css --minify
```

---

## Deploy to GitHub Pages

1. **Settings → Pages → Build and deployment**
   - Source: **Deploy from branch**
   - Branch: **main**, folder **/ (root)**
2. Push all site files (the `.nojekyll` file prevents Jekyll from interfering with static assets):

```bash
git add index.html rvolutionarywar.html app.css shared.css icons.svg .nojekyll vendor/
git commit -m "Deploy interactive map site"
git push origin main
```

3. Wait 1–2 minutes, then visit the [live URL](https://andremc05.github.io/blacks-in-us-civil-and-revolutionary-war/).

---

## Sources & credits

Historical content is reconstructed from publicly available archival and educational materials. Each milestone links to verified institutional sources where possible.

- [National Archives — African American Research](https://www.archives.gov/research/african-americans)
- [National Archives — Blacks in the Civil War](https://www.archives.gov/education/lessons/blacks-civil-war)
- National Park Service, American Battlefield Trust, and other cited organizations per event

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors · Tiles © [CARTO](https://carto.com/attributions)
