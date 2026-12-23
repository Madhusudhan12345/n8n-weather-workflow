# Weather automation with n8n and AI summaries

An n8n workflow that collects current weather every 30 minutes, writes a short AI summary, and stores each record in Google Sheets.

**Google Sheet with stored records:** https://docs.google.com/spreadsheets/d/1t2p6xY5HSjITnC10rkgdqq3T-JyK5Wn7Pxi2wBA0wqw/edit?usp=sharing

## Architecture overview
```
Schedule Trigger (every 30 min)
   -> HTTP Request: OpenWeatherMap current weather (Bengaluru, metric)
   -> Edit Fields: timestamp, city, temperature, humidity, condition, wind speed
   -> HTTP Request: Groq chat completions (openai/gpt-oss-20b) -> 2-sentence summary
   -> Edit Fields: build one row (weather fields + summary)
   -> Google Sheets: append row to the "Weather" tab
```
A manual "Test run" trigger feeds the same chain for testing.

| Step | Node | Notes |
|---|---|---|
| Trigger | Schedule Trigger | Every 30 minutes |
| Fetch | HTTP Request | `api.openweathermap.org/data/2.5/weather`, `q=Bengaluru,IN`, `units=metric`; key sent as the `appid` query parameter via a Query Auth credential |
| Extract | Edit Fields | `main.temp`, `main.humidity`, `weather[0].description`, `wind.speed`, `name`, plus an IST timestamp |
| Summarise | HTTP Request | Groq OpenAI-compatible endpoint, Header Auth credential, low reasoning effort, instructed to use only the given data |
| Store | Google Sheets | Append row, automatic column mapping |

API keys live in n8n credentials, so the exported JSON contains no secrets.

## Setup
1. Get an OpenWeatherMap API key (new keys can take up to 2 hours to activate) and a Groq API key.
2. Create a Google Sheet with a tab named `Weather` and these headers in row 1:
   `timestamp, city, temperature_c, humidity_pct, condition, wind_speed_ms, summary`
3. In n8n, create a workflow and import `weather-workflow.json` (menu > Import JSON).
4. Create credentials:
   - Get weather: Query Auth, name `appid`, value = OpenWeatherMap key
   - AI summary: Header Auth, name `Authorization`, value = `Bearer <Groq key>`
   - Save to Google Sheets: sign in with Google, set Document to your sheet URL, Sheet to `Weather`
5. Run the workflow once to test, then Publish it to start the 30-minute schedule.

## Customising
Change `q` in the Get weather node to use another city. Change the model in the AI summary body if Groq retires it.

## Screenshots
See the `screenshots/` folder: workflow canvas, successful executions, and the populated sheet.
