# Location Finder

A small collection of three standalone, browser-based location tools. Each version uses [Leaflet](https://leafletjs.com/) to display an OpenStreetMap map.

## Versions

| Folder | What it does |
| --- | --- |
| `V1/` | Enter latitude and longitude to center the map and place a marker. |
| `V2/` | Request the browser's current location, show its coordinates and reported accuracy, and display it on a map. It also keeps a session-only location history, offers Google Maps, WhatsApp, and email links, and has a dark mode toggle. |
| `V3/` | Enter latitude and longitude to center the map and place a marker. The map starts centered on India; the interface has responsive styling. |

V1 and V3 are coordinate lookup pages. V2 uses the browser Geolocation API and requires the user's permission. Its location history is held in the page only and is not saved between visits.

## Run locally

Open the `index.html` file in the version folder you want to use. For V2, browser location access generally requires a secure context, such as `localhost` or HTTPS. If direct file access does not allow geolocation, serve the folder locally and open it at a localhost URL.

The pages load Leaflet and map tiles from external services, so an internet connection is needed. No package manager, build step, or backend is included.

## Project structure

```text
Location-finder/
|-- V1/
|   |-- index.html
|   |-- index.js
|   `-- style.css
|-- V2/
|   |-- index.html
|   |-- index.js
|   `-- style.css
|-- V3/
|   |-- index.html
|   |-- index.js
|   `-- style.css
`-- README.md
```

## Technology

- HTML and CSS
- Vanilla JavaScript
- Leaflet for interactive maps
- OpenStreetMap tiles
- Browser Geolocation API in V2
