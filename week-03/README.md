# Task 03: WhatsApp Auto-Reply Assistant (n8n + Green API + Gemini)

MRS AI & Workflow Automation Internship, Week 3

A WhatsApp assistant built in n8n. It reads new messages through Green API, answers common questions from an FAQ Google Sheet using Gemini, and escalates questions it cannot answer to staff.

---

## 1. Explanation

**Problem:** Applicants ask the same questions on WhatsApp again and again (fee, laptop, dates). Staff lose time answering them.

**Solution:** An n8n workflow checks WhatsApp every 30 seconds.

- If the question is in the FAQ, Gemini answers it right away.
- If it is not in the FAQ, the applicant gets a polite holding reply, the question is saved in an `Unanswered` sheet, and staff receive an alert.
- Messages that are not text (for example images) are ignored, but their notification is still deleted so the queue does not get stuck.

**Tools:** n8n (Docker), Green API, Google Gemini, Google Sheets

**Flow:**

```
Schedule Trigger (30s)
  -> Config
  -> Receive Notification
  -> If (receiptId exists?)
  -> Is Text Message?
       true  -> Get FAQ rows -> Build FAQ (Code) -> Basic LLM Chain (Gemini) -> Not Found?
                   true  -> Send Fallback -> Log Unanswered -> Staff Alert -> Delete Notification
                   false -> Send Answer -> Delete Notification
       false -> Delete Notification
```

---

## 2. Implementation (why each step exists)

| Node | Why it exists |
|---|---|
| **Schedule Trigger** | Green API free plan is polled, so the workflow checks for new messages every 30 seconds. |
| **Config** (Edit Fields) | Keeps `apiUrl`, `idInstance` and `apiTokenInstance` in one place so every node reads them from here. No keys are stored in other nodes. |
| **Receive Notification** (HTTP GET) | Calls Green API `receiveNotification` and returns the oldest pending notification, or `null` if the queue is empty. |
| **If** | Continues only when a `receiptId` exists. An empty queue stops here. |
| **Is Text Message** (If) | Continues only when `typeWebhook = incomingMessageReceived` and `typeMessage = textMessage`. Images and other types are skipped. |
| **Get row(s) in sheet** | Reads all FAQ rows from the `FAQ` tab (columns `Questions`, `Answers`). |
| **Code in JavaScript** | Joins all Q and A rows into one text block (`faq`) for the prompt. |
| **Basic LLM Chain + Gemini** | Answers using only the FAQ text. The system prompt says: answer only from the FAQ, reply to greetings politely, otherwise output exactly `NOT_FOUND`. |
| **Not Found?** (If) | Checks whether the output contains `NOT_FOUND` to decide between answer and escalation. |
| **Send Answer** (HTTP POST) | Sends Gemini's answer to the applicant using `sendMessage`. |
| **Send Fallback** (HTTP POST) | Sends "Thanks, our team will reply soon." |
| **Log Unanswered** (Google Sheets, append) | Saves date, sender and question in the `Unanswered` tab for staff follow-up. |
| **Staff Alert** (HTTP POST) | Sends a WhatsApp alert with the unanswered question. For testing, it goes to my own test number. |
| **Delete Notification** (HTTP DELETE) | Deletes the processed notification using `receiptId`. Every path ends here, including ignored messages. Without it, the same message would be returned again and again. |

---

## 3. Documentation

### Import

1. Import `workflow.json` into n8n (Workflows > Import from file).
2. Create credentials for **Google Sheets** and **Google Gemini (PaLM) API**.
3. Create a Google Sheet named **WA Bot** with two tabs:
   - `FAQ` with columns `Questions`, `Answers` (10 fake rows, see `test-data/faq.csv`)
   - `Unanswered` with columns `Date`, `Sender`, `Question`
4. In the **Config** node, enter your own `apiUrl`, `idInstance` and `apiTokenInstance` from the Green API console.
5. In Green API instance settings, turn **Receive webhooks on incoming messages and files** to **Yes**. Leave the Webhook URL empty because the workflow polls.
6. Change the Staff Alert `chatId` to your staff number.

No keys or tokens are included in this repository.

### Tests

All tests used fake data and my own test numbers.

| Test message | Expected | Result |
|---|---|---|
| `hello` | Polite greeting | Passed |
| `What is the fee?` | `The internship is free.` | Passed, reply received on WhatsApp |
| `Is there a hostel?` (not in FAQ) | Holding reply, row in `Unanswered`, staff alert | Passed, reply received, row added, alert sent |
| Image message | Ignored, notification deleted | _Add your result here_ |

### Errors found and fixed

| Error | Cause | Fix |
|---|---|---|
| `chatId must be one of the next formats` | Number was missing `@c.us` | Used `number@c.us` format |
| `Monthly quota has been exceeded` (466) | Green API Developer plan allows only 3 chats per month, and the quota was used up on the first instance | Created a new instance and tested with few chats |
| `receiveNotification` always returned empty | **Receive webhooks on incoming messages and files** was set to No | Set it to Yes in the instance settings |
| Queue stayed at 1 | Each call returns only one notification and it was not deleted | Added the `deleteNotification` step with `receiptId` |
| If node warning on `receiptId` | `receiptId` is a number but the condition was String | Enabled "Convert types where required" |
| FAQ showed `undefined` | Code used `Question`/`Answer` but sheet headers are `Questions`/`Answers` | Corrected the field names |
| Gemini returned `NOT_FOUND` for "hello" | Greetings were not in the FAQ | Added a greeting rule to the system prompt |
| Google Sheets node wrote to the wrong tab | Sheet was left on `Sheet1` | Selected the `Unanswered` tab |
| `Send Answer` returned 404 | HTTP method was GET | Changed to POST |
| `Send Answer` returned bad `chatId` | JSON body was in Fixed mode, so the expression was sent as text | Switched the body to Expression mode |

### Free plan limits

Green API's free Developer plan allows only a few chats per month, so I kept the number of test chats low.

### Security

No API keys, tokens or passwords are stored in this repository. The `Config` node values were cleared before export.
