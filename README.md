# Weather Forecast App

> 📦 **Migrated from [@Tirthchoksi22](https://github.com/Tirthchoksi22/weather_forecast)**: this is my own project, moved here from my original GitHub account. I lost access to that account after losing its security credentials (2FA/recovery), so I've moved all my repositories to this new account, [@tirthchoksi72](https://github.com/tirthchoksi72). The full commit history is preserved, and you can compare it with the original repo.


A Python desktop app that shows the **5-day weather forecast** for any city. You enter a city name, and it lists the temperature and humidity at 3-hour intervals, with times converted to **Indian Standard Time (IST)**.

## Features

- Gets forecast data from the [OpenWeatherMap 5-day / 3-hour forecast API](https://openweathermap.org/forecast5).
- Shows the time, temperature (°C) and humidity (%) for each interval.
- Converts UTC timestamps to IST with `pytz`.
- A simple Tkinter GUI styled with the `ttkthemes` "elegance" theme.
- Shows a pop-up error if the API request fails, for example when a city isn't found.

## Requirements

- Python 3.x
- `requests`, `ttkthemes` and `pytz`
- `tkinter`, which usually comes with Python

## Setup

```bash
git clone https://github.com/tirthchoksi72/weather_forecast.git
cd weather_forecast
pip install requests ttkthemes pytz
```

Get a free API key from [OpenWeatherMap](https://home.openweathermap.org/api_keys). Then set the `api_key` variable at the top of `weather_forecast/weather_forecast.py` to your key.

## Run

```bash
python weather_forecast/weather_forecast.py
```

1. Enter a city name, for example `Mumbai`.
2. Click **Fetch Weather**.
3. Scroll through the forecast.

## Tech stack

- Python
- Tkinter and ttkthemes
- requests
- pytz

## License

MIT
