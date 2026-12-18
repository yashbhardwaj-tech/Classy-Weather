# Classy Weather

A React weather app that shows a daily forecast for any location you search for, using the free [Open-Meteo](https://open-meteo.com/) APIs.

## Features

- Search for a city or place by name
- Daily forecast with maximum and minimum temperatures
- Weather icons mapped from WMO weather codes (sunny, cloudy, rain, snow, thunderstorms and more)
- Country flag shown next to the location name
- Remembers your last searched location with `localStorage`
- Loading state while the forecast is fetched

## How it works

1. The app sends your search text to the Open-Meteo **geocoding API** to find the location's latitude, longitude and timezone.
2. It then calls the Open-Meteo **forecast API** for daily weather codes and temperatures.
3. Results are rendered as a clean daily forecast list.

## Tech stack

- React 18 (class components, state and lifecycle methods)
- JavaScript
- Create React App
- Open-Meteo geocoding and forecast APIs

## Run locally

```bash
npm install
npm start
```

Then open http://localhost:3000 in your browser. No API key is needed.

## What I learned

- Fetching and chaining two APIs (geocoding first, then forecast)
- Managing loading and error states in React
- Working with dates, timezones and `Intl.DateTimeFormat`
- Persisting user input with `localStorage`

## Author

**Yash Bhardwaj** — Frontend Developer (React · TypeScript)
[LinkedIn](https://www.linkedin.com/in/yash-bhardwaj-123646259) · [GitHub](https://github.com/yashbhardwaj-tech)
