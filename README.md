# Datum explorer: geocentric vs local

Interactive 3D teaching tool for GIS fundamentals. It shows the real EGM96 geoid (vertically exaggerated) inside a transparent reference ellipsoid whose center you can drag.

- **Geocentric · modern:** WGS 1984, NAD 1983 (2011), MAGNA-SIRGAS 2018, ETRS 1989, JGD 2011, GDA 2020
- **Local · historic:** NAD 1927, Bogotá 1975, ED 1950, Tokyo, AGD 1966
- Fit (green → red) and height (above/below the ellipsoid) palettes, contact line, opacity and exaggeration sliders
- Live geoid–ellipsoid separation (RMS, meters) per region

Open `index.html` through any web server (GitHub Pages works). It loads three.js from jsDelivr, so it needs internet.

Data: EGM96 geoid heights on a 1° grid (`geoid.json`, decimeters). Datum parameters from EPSG. Visual shifts are a least-squares fit of each ellipsoid to EGM96 over its region and are exaggerated for teaching.
