import { useState } from "react";
import "./index.css";

export default function App() {
  const [city, setCity] = useState("");
  const [weather, setWeather] = useState(null);
  const [error, setError] = useState("");

  async function getWeather() {
    setError("");
    setWeather(null);

    if (!city.trim()) {
      setError("Please enter a city name 🌆");
      return;
    }

    try {
      const geoResponse = await fetch(
        `https://geocoding-api.open-meteo.com/v1/search?name=${city}&count=1`
      );
      const geoData = await geoResponse.json();

      if (!geoData.results || geoData.results.length === 0) {
        setError("City not found ❌");
        return;
      }

      const { latitude, longitude, name, country } = geoData.results[0];

      const weatherResponse = await fetch(
        `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current_weather=true`
      );
      const weatherData = await weatherResponse.json();

      setWeather({
        name,
        country,
        temperature: weatherData.current_weather.temperature,
        windspeed: weatherData.current_weather.windspeed,
      });
    } catch (err) {
      setError("Something went wrong. Please try again 😕");
    }
  }

  return (
    <div className="app">
      <div className="card">
        <h1 className="title">🌤️ Weather Now</h1>
        <p className="subtitle">Check the weather in your city instantly!</p>

        <div className="search-box">
          <input
            type="text"
            placeholder="Enter city name..."
            value={city}
            onChange={(e) => setCity(e.target.value)}
          />
          <button onClick={getWeather}>Get Weather</button>
        </div>

        {error && <p className="error">{error}</p>}

        {weather && (
          <div className="result">
            <h2>
              {weather.name}, {weather.country}
            </h2>
            <p>🌡️ Temperature: {weather.temperature} °C</p>
            <p>💨 Wind Speed: {weather.windspeed} km/h</p>
          </div>
        )}

        <footer>
          <p>
            Made for Jamie 💙 <br />
            Data: Open-Meteo API
          </p>
        </footer>
      </div>
    </div>
  );
}
