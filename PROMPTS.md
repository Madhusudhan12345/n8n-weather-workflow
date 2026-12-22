# Prompt history and debugging log (Task 2)

## Major prompts
1. **Build request:** asked for an n8n workflow that fetches OpenWeatherMap data, extracts temperature, humidity, condition, wind speed and city, creates an AI summary, stores records in Google Sheets, and runs every 30 minutes.
   - Outcome: an importable workflow JSON. The AI model was chosen after checking which Groq models are currently free (older Llama models were retired in August 2026, so `openai/gpt-oss-20b` was used).
2. **Walkthrough requests:** asked for step-by-step guidance to import the JSON and connect each credential.

## Design decisions
- API keys are stored as n8n credentials, not inside the workflow, so the JSON is safe to share.
- The AI prompt tells the model to use only the supplied data, to limit made-up details.
- The summary node runs with low reasoning effort and a token cap to keep responses short and quick.

## Debugging steps
| Problem | Cause | Fix |
|---|---|---|
| Import did nothing | Chose the wrong menu item at first | Used menu > Import JSON and skipped the "importing from an AI tool" prompt |
| "Parameter Sheet is required" | The Sheet field held only a grey placeholder | Typed `Weather` into the Sheet field |
| "At least one value has to be added under Values to Send" | Mapping mode was "Map Each Column Manually" with no values | Switched to "Map Automatically" so fields map to matching column headers |
| Result check | Each node was run on its own first | Weather returned live data, Groq returned a summary, and the row appeared in the sheet |

## Notes
Automatic mapping requires the field names in the workflow to match the sheet headers exactly.
