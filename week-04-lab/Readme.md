# Skill Lab 04: Error Handling, Retries and Alerts

**Platform:** n8n (localhost) · Gmail · Google Sheets · Gemini API

## Goal
Make workflows fail safely. When an MRS workflow fails at night, the team should know quickly and no data should be lost.

## What I built

### 1. Lab04 Error Alert (`lab04-error-alert.json`)
`Error Trigger → Format Error → Gmail Alert + Log to Sheet`

| Step | Why it exists |
|---|---|
| Error Trigger | Starts when a linked workflow fails |
| Format Error | Picks time, workflow, node, error and execution link |
| Gmail Alert | Tells the team quickly |
| Log to Sheet | Keeps a history in the `Errors` tab |

### 2. Lab04 Test Workflow (`lab04-test-workflow.json`)
`Webhook → Save Input → HTTP Check → Gemini → AI Reply / Fallback Reply`

| Step | Why it exists |
|---|---|
| Webhook | Receives the message |
| Save Input | Stores it first in the `Inbox` tab, so it is not lost |
| HTTP Check | A network call used to test retries and alerts |
| Gemini | Writes a polite reply |
| AI Reply | Returns the Gemini answer |
| Fallback Reply | Returns a default answer if Gemini fails (Pro Challenge) |

## Error handling settings
- **Retry On Fail:** 3 tries, 5 s apart, on network nodes.
- **On Error:** Gemini uses its error output for the fallback. Gmail and Sheet log nodes continue, so one failure does not block the other.
- **Error Workflow:** set in Workflow Settings to `Lab04 Error Alert`.

## Setup
1. Create a Google Sheet with tabs `Errors` (time, workflow, node, error, url) and `Inbox` (Time, Message).
2. Import both JSON files and select your Google Sheets and Gmail credentials.
3. Set your Sheet link and alert email.
4. Create a Header Auth credential: name `x-goog-api-key`, value = your Gemini key.
5. Publish, then send a request:

```powershell
Invoke-RestMethod -Method Post -Uri "http://localhost:5678/webhook/lab04-test" -ContentType "application/json" -Body '{"message":"Hello"}'
```

## Tests done
| Test | Result |
|---|---|
| Sheet log node, run with sample data | Passed |
| Gmail alert node, run with sample data | Passed |
| Webhook request saved in `Inbox` | Passed |
| Gemini failure gives fallback reply | Passed |

## Failure cases
| # | Case | What happened / expected | Fix | Status |
|---|---|---|---|---|
| 1 | Wrong header name in Gemini credential | `ERR_INVALID_HTTP_TOKEN`, fallback reply sent | Set name to `x-goog-api-key` | Error seen, fix to be verified |
| 2 | Wrong URL in HTTP Check | 3 tries, then Gmail alert and Sheet log | Restore URL | To be tested |
| 3 | Wrong tab name in Save Input | Gmail alert and Sheet log | Restore `Inbox` | To be tested |

## Security
No API keys or passwords are stored in this folder.
