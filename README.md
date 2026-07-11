# Weather Dashboard

A React app that fetches and displays live weather data for any city using the OpenWeather API.

## Features
- Search weather by city name
- Displays temperature, feels-like, humidity, wind speed, and conditions
- Handles loading states and errors (e.g., city not found)

## Tech Stack
- React, Vite
- OpenWeather API

## Running Locally
\`\`\`bash
npm install
npm run dev
\`\`\`

Create a \`.env\` file in the root with:
\`\`\`
VITE_WEATHER_API_KEY=your_openweather_api_key
\`\`\`

## What I Learned
This project focused on consuming a third-party REST API cleanly — handling async requests, distinguishing between different failure states (network error vs. invalid input), and giving the user clear feedback in each case.
