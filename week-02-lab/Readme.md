# Lab 02: Webhooks, APIs and JSON (Lab02 Webhook Weather)

MRS AI & Workflow Automation Internship, Week 2

## What I built

An n8n workflow (running in Docker) that works as a small weather API. A client sends a city name to a webhook as JSON, and the workflow replies with the current temperature for that city, taken from the free Open-Meteo API. If the city is not supported, it replies with a clear error message and a 404 status code.

**Request**

```json
{ "city": "Lahore" }
```

**Success response**

```json
{ "city": "Lahore", "temperature": 11.5, "time": "2026-12-13T00:30" }
```

**Error response (HTTP 404)**

```json
{ "error": "City not found", "supported_cities": ["Lahore", "Karachi", "Okara"] }
```

No API keys or credentials are used anywhere in this workflow. Open-Meteo does not require a key.

## Workflow overview

```
Webhook (POST) -> Code in JavaScript -> If -+-> (true)  HTTP Request -> Respond to Webhook
                                            |
                                            +-> (false) Respond to Webhook1 (404 error)
```

## Files in this folder

| File | Purpose |
|---|---|
| `lab02-webhook-weather.json` | Exported n8n workflow (no keys) |
| `README.md` | This document |
| `screenshots/` | Workflow canvas and test results |

## Why each step exists

### 1. Webhook node (POST, path `weather`)
This is the entry point. It gives the workflow a URL that other apps can call, and it receives the city name as JSON in `body.city`. I used POST because the client sends data to the workflow. The **Respond** option is set to *Using 'Respond to Webhook' Node*, so the reply is sent at the end of the workflow instead of immediately.

### 2. Code in JavaScript node (city mapping)
The weather API needs latitude and longitude, not a city name. This node holds a small lookup table for Lahore, Karachi and Okara. It converts the incoming name to lowercase and trims spaces, so `lahore`, `Lahore` and ` LAHORE ` all work. It outputs `found: true` with the coordinates, or `found: false` if the city is not in the table.

### 3. If node (validate the city)
This node checks `found`. A valid city goes to the true branch and continues to the weather call. An unknown city goes to the false branch. This stops the workflow from calling the API with missing coordinates and lets me return a proper error.

### 4. HTTP Request node (Open-Meteo)
A GET request to:

```
https://api.open-meteo.com/v1/forecast?latitude={{ $json.latitude }}&longitude={{ $json.longitude }}&current=temperature_2m&timezone=auto
```

- `current=temperature_2m` asks for the current temperature.
- `timezone=auto` returns the time in the city's local timezone.
- The latitude and longitude come from the Code node through n8n expressions.

### 5. Respond to Webhook node (success)
It builds a clean JSON answer with only the three fields requested: `city`, `temperature` and `time`. The Open-Meteo response has many extra fields, so this node hides them from the caller.

### 6. Respond to Webhook1 node (error)
It returns the error JSON with HTTP status code `404`, so the caller can tell the difference between a successful answer and a failed lookup.

## Tests I ran

I tested using the n8n test URL (`/webhook-test/weather`) from Windows PowerShell. In test mode the webhook accepts one request after clicking **Listen for test event**, so I did that before each test.

| # | Input | Result |
|---|---|---|
| 1 | `{"city":"Lahore"}` | `city: Lahore`, `temperature: 11.5`, `time: 2026-12-13T00:30` |
| 2 | `{"city":"Karachi"}` | `city: Karachi`, `temperature: 19.9`, `time: 2026-12-13T00:45` |
| 3 | `{"city":"Paris"}` (wrong city) | HTTP `404 Not Found` with `{"error":"City not found","supported_cities":["Lahore","Karachi","Okara"]}` |

Commands used:

```powershell
# Tests 1 and 2
Invoke-RestMethod -Method Post -Uri http://localhost:5678/webhook-test/weather -ContentType "application/json" -Body '{"city":"Lahore"}'

# Test 3 (body saved to a file to avoid PowerShell quote problems)
'{"city":"Paris"}' | Out-File -Encoding ascii body.json
curl.exe -i -X POST http://localhost:5678/webhook-test/weather -H "Content-Type: application/json" --data-binary "@body.json"
```

Screenshots are in the `screenshots/` folder.

## Errors I faced and how I fixed them

1. **404 "The requested webhook 'weather' is not registered".**
   I sent the request before n8n was listening. In test mode the webhook only works after clicking **Listen for test event**, and only for one call. Fix: click the button before every test request.

2. **"Invalid JSON in 'Response Body' field" in Respond to Webhook.**
   There were two causes: I referred to a node called `Code`, but my node is named `Code in JavaScript`, and the temperature value was written in a way n8n did not accept as valid JSON. Fix: I used a single expression with the correct node name:
   ```
   {{ { city: $('Code in JavaScript').item.json.city, temperature: $json.current.temperature_2m, time: $json.current.time } }}
   ```

3. **422 "Failed to parse request body" on the wrong-city test.**
   PowerShell removed the double quotes inside the JSON when passing it to `curl.exe`, so n8n received invalid JSON. The request never reached the If node. Fix: save the JSON body to a file (`body.json`) and send it with `--data-binary "@body.json"`.

## What I learned

- A **webhook** receives data from outside, while an **HTTP Request** node goes out and asks another service for data.
- **JSON** is the shared format between the two, and I can read it and build it in n8n expressions.
- Always handle the bad-input case with an IF node and a proper error status code.
- Quoting JSON on the command line differs between shells, so it is worth testing with a file.
