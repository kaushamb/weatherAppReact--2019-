# Weather Information App — React

A responsive React app that shows the current weather for any city, using the OpenWeatherMap API.

**Live demo:** https://weatherappreact.netlify.app

![React](https://img.shields.io/badge/React-16-61DAFB?logo=react&logoColor=white) ![Axios](https://img.shields.io/badge/Axios-5A29E4?logo=axios&logoColor=white) ![OpenWeatherMap](https://img.shields.io/badge/API-OpenWeatherMap-EB6E4B)

## Features

- Search by **city and country** to get the current weather.
- Shows **temperature (°C), humidity and conditions**.
- **Input validation** and clear error messages for missing or invalid input.
- **Error handling** for failed or unknown-city API responses.
- Fully responsive layout.

## Tech stack

React 16 · Axios · OpenWeatherMap API · country-data · Bootstrap 3 · Create React App

## Getting started

```bash
npm install
npm start
```

Open http://localhost:3000. You'll need a free API key from [OpenWeatherMap](https://openweathermap.org/api), set as `API_KEY` in `src/App.js`.

## Project structure

```
src/
├── App.js                # API call and state
└── components/
    ├── Titles.js         # Header
    ├── Form.js           # City and country inputs
    └── Weather.js        # Weather results and errors
```

---

Built by [Kaushamb Tiwari](https://github.com/kaushamb) · [LinkedIn](https://www.linkedin.com/in/kaushamb-tiwari-167004129/)
