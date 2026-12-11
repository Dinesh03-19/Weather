# SkyCast Ultra — Advanced Weather Intelligence Dashboard

## Run
1. Extract the ZIP and open the folder in VS Code.
2. Run with VS Code Live Server, or `python -m http.server 5500`.
3. Visit `http://localhost:5500`.

Internet is required. No API key or backend is required.

## Advanced features
- Live current weather and 5-day forecast.
- 24-hour interactive temperature and precipitation chart (Chart.js).
- European AQI and pollutant readings: PM2.5, PM10, NO₂ and O₃.
- Smart weather briefing with condition-based practical tips.
- Search autocomplete using geocoding.
- Celsius/Fahrenheit conversion.
- Browser geolocation, refresh and light/dark theme.
- Save favourite cities and compare up to three cities.
- LocalStorage persistence, responsive UI, validation and API error states.

## APIs
- Open-Meteo Geocoding: city search and coordinates.
- Open-Meteo Forecast: current, hourly and daily weather.
- Open-Meteo Air Quality: European AQI and pollutant concentrations.
- Chart.js is loaded from jsDelivr CDN for the hourly chart.

## Structure
- `index.html` — semantic dashboard layout
- `styles.css` — responsive glassmorphism design and light theme
- `app.js` — API calls, async flows, rendering, chart, local storage
- `README.md` — setup and documentation

## Important
Geolocation requires permission and works on localhost or HTTPS. Weather and air-quality coverage depends on Open-Meteo model availability. Air-quality data is modelled, not a substitute for official local monitoring or health advice. City comparison stores a temperature snapshot when you add a city; remove and re-add to refresh that comparison.
