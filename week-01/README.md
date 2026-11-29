# Week 01: Application Intake (Form to Sheet to Confirmation Email)

## 1. Explanation
MRS receives many internship applications, and replying by hand takes time. This workflow sends the first reply automatically. When a new application arrives in a Google Sheet (filled by a Google Form), it cleans the email, validates it, sends a confirmation email and marks the row's Status.

Tools: n8n (Docker), Google Forms, Google Sheets, Gmail.

Flow:
Google Sheets Trigger > Edit Fields > IF
- True: Gmail (Send a message) > Update Row (Status = Confirmed)
- False: Update Row (Status = Invalid)
- Gmail error output: Update Row (Status = Email Failed)

## 2. Implementation (why each step exists)
1. **Google Form + Sheet:** collects Full Name, Email, City and motivation. The Status column tracks progress.
2. **Google Sheets Trigger (Row Added, every minute):** starts the workflow when a new row appears.
3. **Edit Fields:** creates `email` (lowercase and trimmed, so " Ali@Gmail.com " becomes "ali@gmail.com") and `firstName` (first word of the full name, used in the email). Other fields are kept so Timestamp is available later.
4. **IF (matches regex):** checks the email format before sending. Bad emails like `abc@@gmail` never reach Gmail.
5. **Gmail (Send a message):** sends the confirmation to valid emails only.
6. **Update Row (Confirmed):** matches the row by Timestamp and sets Status, so the same row is not handled twice. After Gmail, Timestamp is read with `$('Edit Fields')` because Gmail's output does not contain it.
7. **Update Row (Invalid):** marks rows that failed validation.
8. **Gmail On Error = Continue (using error output):** the IF node only checks the email's format. Gmail can still fail for other reasons (expired token, daily limit). The error output sends that row to Update Row with Status = Email Failed, so one failure does not stop the whole workflow.

## 3. Documentation
**Import:** n8n > Workflows > Import from File > `T01-application-intake.json`, then connect your own Google Sheets and Gmail credentials and select your own sheet. No keys are included in this repo.

**Test data:** `test-data.csv` has 3 fake rows (2 valid emails, 1 bad email `abc@@gmail`).

**Tests:**
| Test | Expected | Result |
|---|---|---|
| Valid email | Confirmation mail received, Status = Confirmed | Passed |
| Bad email (`abc@@gmail`) | No mail, Status = Invalid | Passed |
| Gmail error (To field set to `abc`) | Status = Email Failed, workflow continues | Passed |
| Published workflow, new form answer | Mail and Status within about a minute | Passed |

**Errors I fixed:**
- Google sign-in `invalid_client` and "Client authentication failed": the Client Secret was wrong; created a new secret and pasted it again.
- Edit Fields had `Full Name` and `Email` instead of `firstName` and `email` (I dragged the input fields); renamed them and used expressions.
- IF was reading `$json.Email` instead of the cleaned `$json.email`.
- Status showed "Mark Invalid" because I typed the node name in the Status field; changed it to `Invalid`.
- On Error was plain "Continue"; it must be "Continue (using error output)" to get the Error branch.
