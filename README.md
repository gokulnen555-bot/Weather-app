# Premium Weather App

A beautiful, responsive weather application built with React, TypeScript, and Tailwind CSS.

## Features

- 🌤️ Real-time current weather data
- 📅 5-day weather forecast
- 🔍 City search with favorites
- 📍 Automatic geolocation detection
- 📊 Interactive temperature and precipitation charts
- ⚠️ Severe weather alerts
- 🌙 Dark mode toggle
- 📱 Fully responsive design
- 💾 Offline PWA capabilities

## Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Get your OpenWeatherMap API key:**
   - Visit [OpenWeatherMap](https://openweathermap.org/api)
   - Sign up for a free account
   - Get your API key

3. **Add your API key:**
   - Copy `.env.example` to `.env`
   - Replace `your_api_key_here` with your actual API key

4. **Start the development server:**
   ```bash
   npm run dev
   ```

## Tech Stack

- **Frontend:** React 18 + TypeScript
- **Styling:** Tailwind CSS
- **Animations:** Framer Motion
- **Charts:** Recharts
- **Icons:** Lucide React
- **API:** OpenWeatherMap
- **Build Tool:** Vite

## Project Structure

```
src/
├── components/     # Reusable UI components
├── hooks/         # Custom React hooks
├── types/         # TypeScript type definitions
├── utils/         # Utility functions
├── context/       # React context providers
└── App.tsx        # Main application component
```