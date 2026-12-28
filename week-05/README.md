# Week 5 · Task 05: Client Lead Pipeline (Make + Gemini)
 
> **Status: in progress.** The scenario structure is imported into Make and the Gemini module is configured. Email, Telegram and end-to-end tests are not finished yet.
 
## 1. Explanation
MRS receives enquiries from partners and universities, and each needs a fast, correct reply. This Make scenario is designed to receive a lead by webhook, validate it, let Gemini score it as **hot, warm or cold**, save it in a Google Sheets CRM, send the right follow-up and alert sales about hot leads.
 
```
Webhook -> Router
  |- Invalid -> Response 400
  '- Valid -> Gemini -> Parse JSON -> Google Sheets -> Router
       |- hot  -> Telegram alert -> Email -> Response 201
       |- warm -> Email -> Response 201
       '- cold -> Response 201
```
 
## 2. Implementation
| Step | Why it exists |
|---|---|
| Custom webhook | Receives the lead as soon as it is sent |
| Validation router | Rejects an empty name or a badly formed email before AI is used |
| Gemini | Classifies the lead from company and message, with a reason |
| Parse JSON | Turns the AI text into `category` and `reason` fields |
| Resume error handlers | Default to `warm` so a lead is not lost when AI fails |
| Google Sheets | Keeps a CRM record: Time, Name, Email, Company, Message, Category, Reason |
| Category router | Gives each category its own follow-up |
| Telegram | Alerts sales about hot leads |
| Email | Sends the reply to the lead |
| Webhook response | Tells the sender the result (201 or 400) |
 
## 3. Documentation
 
### Import
1. In Make, create a scenario and choose **Import blueprint**.
2. Select or create the custom webhook.
3. Add connections for Gemini, Google Sheets, email and Telegram.
4. Select the CRM sheet and set the Telegram chat ID.
5. Click **Run once**, then send a test lead by POST (`application/json`).
 
### Test data (fake)
| Case | Body | Expected | Result |
|---|---|---|---|
| Hot | `{"name":"Ali","email":"ali@example.com","company":"ABC University","message":"We want to partner with MRS next month. Please share details."}` | hot, 201 | Not tested |
| Warm | `{"name":"Sara","email":"sara@example.com","company":"XYZ College","message":"Your programs look interesting. We may work together later."}` | warm, 201 | Not tested |
| Cold | `{"name":"Bob","email":"bob@example.com","company":"None","message":"Cheap followers for sale."}` | cold, 201 | Not tested |
| Invalid | `{"name":"","email":"wrong-email","company":"Test","message":"Hello"}` | 400 | Not tested |
 
### Errors met so far
| Problem | Cause | Fix |
|---|---|---|
| Webhook showed an email address | Custom **mailhook** was chosen | Replaced with Custom **webhook** |
| `410 There is no scenario listening` | Request sent while Make was not listening | Click **Run once** first, then send |
| Gmail "restricted scopes" error | Personal @gmail.com limit in Make | Planned: Email module with SMTP and an app password (pending) |
 
### Security
No API keys, passwords or webhook URLs are stored in this repository.
 
