# Satellite ops planner

A month calendar that rates each day green, orange or red for amateur radio satellite operating from your location.

- Predicts passes of active ham satellites, the ISS and Meteor-M weather satellites (SGP4 via [satellite.js](https://github.com/shashwatak/satellite-js)).
- Scores each day by pass height, your operating hours and starred satellites.
- Folds in the local 16-day forecast from [Open-Meteo](https://open-meteo.com) (wind gusts, rain, thunder) and marks meteor shower peaks.
- Orbit data comes live from [CelesTrak](https://celestrak.org), cached for 12 hours.

Everything runs in the browser. Your location and settings are stored only in your browser's local storage.

Open it at the GitHub Pages address for this repository, tap **Use my location** (or type a grid square) and it does the rest.
