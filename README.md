# Sprite & Jet Atlas

An interactive map and field guide for **transient luminous events (TLEs)**: the brief electrical discharges that flash above thunderstorms instead of between cloud and ground.

It tracks 15 publicly documented sprites, gigantic jets, blue jets and ELVEs reported worldwide from 2020 to 2026. Each event links to its original source.

## Features

- **World map** on a dot-grid basemap, with one marker per event, colored by TLE type.
- **Filters** by TLE type, storm type (tropical cyclone, monsoon, severe MCS, supercell, marine convection) and a year range.
- **Event log and detail card** with date, approximate coordinates, location precision, estimated altitude, triggering lightning polarity and source links.
- **Field guide** comparing sprites, blue jets, gigantic jets and ELVEs: altitude, duration, appearance, trigger, physics, frequency and first documentation, with an altitude diagram for each.
- Light and dark themes that follow the system setting.

## Running it

It is a single self-contained `index.html` with no build step and no dependencies apart from Google Fonts. Open it in a browser, or serve the folder with any static host (for example GitHub Pages).

## Data notes

This is a curated sample of individually documented sightings, not an exhaustive catalog. Coordinates mark the nearest publicly reported location and are approximate. Altitude and polarity use event-specific figures where a source reported them, and otherwise the typical range for that TLE type; each detail card says which applies.

To add an event, append an object to the `EVENTS` array in `index.html`.
