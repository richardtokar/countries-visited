# Where I've Been

An interactive world map of the 40 countries and territories I've visited. Each place gets its own color, and you can zoom, pan, and hover (or tap) for names.

**[▶ See the map live](https://richardtokar.github.io/countries-visited/)**

![Screenshot of the Where I've Been world map](.github/screenshot.png)

## What it is

A single-page travel map. Visited places are filled in color; everywhere else stays gray. A legend at the top shows the count.

- **Zoom and pan** with the mouse wheel, a trackpad, a pinch, or by dragging, up to 8×.
- **+, −, and reset buttons** in the corner of the map.
- **Tooltips** show each country's name and mark the ones I've visited. They work on hover, on tap (they fade after two seconds), and on keyboard focus, so you can Tab through the map.
- **Small islands and microstates** that are too tiny to see at world scale (Antigua and Barbuda, Bahamas, Barbados, Bermuda, Martinique, Monaco, Puerto Rico, Saint Martin, and the U.S. Virgin Islands) also get a colored dot so they're easy to find.
- The map **resizes to fit the window**.

## How it works

Everything lives in `index.html`:

- The visited places are a plain list in the script (`visitedList`). Each one gets a distinct color by stepping around the color wheel by the golden angle (about 137.5°), so neighboring countries rarely look alike.
- Country shapes come from the [world-atlas](https://github.com/topojson/world-atlas) 1:50m TopoJSON file. `topojson-client` turns it into GeoJSON, and D3 draws it with a Natural Earth projection fitted to the window.
- A small `normalizeCountryName` function lines up the dataset's country names with the names in the list (for example, "United States of America" becomes "United States").
- The dots for small places are drawn from a hard-coded list of coordinates (`territoryCoordinates`).

To add a country, add its name to `visitedList`. If it's too small to see, add it to `territoryCoordinates` as well. The "40 Visited Places" count in the legend is typed into the HTML, so update that number by hand.

### Third-party resources

The page loads these at runtime, so it needs an internet connection:

| Resource | Loaded from |
|---|---|
| D3 v7 | `https://d3js.org/d3.v7.min.js` |
| topojson-client 3 | `https://unpkg.com/topojson-client@3` |
| world-atlas 2.0.2 country shapes (`countries-50m.json`) | `https://cdn.jsdelivr.net/npm/world-atlas@2.0.2/countries-50m.json` |

If the map data can't be loaded, the page shows a short message asking you to check your connection.

## Run locally

Download `index.html` and open it in any modern browser while online. There's no build step and nothing to install.

## License

Released under the [MIT License](LICENSE). © 2026 Richard Tokar.

## About

Built by [Richard Tokar](https://richardtokar.us), Computer Technology teacher at OCM BOCES.
