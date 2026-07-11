# Peyson Smith — Personal Website

A 5-page personal site: Home, Hikes, Music, Movies & TV, Projects.

## Files

```
index.html        Home / hero page
hikes.html        Trail log (timeline + map views)
music.html        Top songs & artists
movies-tv.html    Movies & TV rankings
projects.html     Project portfolio
support.js        Small client-side template runtime the pages depend on — required, do not remove
image-slot.js     Powers the drag-and-drop photo placeholders
SideRays.jsx       Light-ray effect used on the Movies & TV page
.image-slots.state.json   Saved state for any photos already dropped into a slot
assets/           Images + resume PDF
```

## Run locally

No build step — these are plain static HTML files. Just serve the folder over HTTP (opening `index.html` directly via `file://` will break the map on the Hikes page and some fetches, so use a local server):

```
cd deploy
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

(Any static server works — `npx serve`, VS Code's "Live Server" extension, etc.)

## Deploy

This is a static site — drag-and-drop the whole `deploy` folder onto any static host:

- **Netlify**: drag the folder onto app.netlify.com/drop
- **Vercel**: `vercel deploy` from inside the folder (no config needed)
- **GitHub Pages**: push the folder's contents to a repo and enable Pages on the branch

No environment variables or server-side code — it all runs client-side.

## Dependencies loaded from CDN (needs internet access)

- Google Fonts (Instrument Serif, Plus Jakarta Sans, JetBrains Mono, IM Fell English)
- Leaflet.js + OpenTopoMap tiles (used only on the Hikes map view)
- React/Babel (loaded by `support.js`) and a small WebGL helper library (`ogl`, loaded only by the Movies & TV page for the light-ray effect)

## About the photo drop-in slots

The rounded image boxes (album covers, movie posters, hike photos) are drag-and-drop slots. On this platform they auto-save what you drop. Once deployed to your own host, dropping a **new** photo won't persist across reloads (there's no backend to write it) — but any photos already saved in `.image-slots.state.json` will keep showing correctly.

If you want new photos to persist on your own site going forward, the simplest fix is to replace the `<image-slot>` elements with plain `<img src="assets/your-photo.jpg">` tags pointing at images you've added to the `assets/` folder.

## Editing content

Everything is inline in the HTML/JS — hike data lives in the `buildHikes()` method inside `hikes.html`, songs/artists in `music.html`, movies/shows in `movies-tv.html`, and projects in `projects.html`. Search for the relevant array and edit directly; no templating system beyond what's already in the file.
