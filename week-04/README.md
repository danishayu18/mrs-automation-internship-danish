# Week 4: Social Content Pipeline (AI Draft, Human Approval, LinkedIn Post)

## 1. Explanation (what and why)
- **Problem:** MRS posts often, and writing and posting by hand is slow.
- **Solution:** Ideas go into a Google Sheet. Gemini writes a LinkedIn post and a short Facebook/Instagram caption. A human reviews and approves. n8n posts to LinkedIn and logs the result.
- **Why human approval:** AI text can contain mistakes, so nothing is posted without a person setting Status to `Approved`.
- **Diagram:**

![flow](screenshots/flow.png)

## 2. Implementation (how I built it)
**Platform and accounts:** n8n (Docker), Google Sheets, Google Gemini, LinkedIn Developer app.

**Sheet `Content`:** Topic, LinkedInPost, FBCaption, Status, PostedAt, Note

### Workflow A: T04 Drafts
1. **Manual Trigger / Daily Schedule:** starts the run by hand or daily at 9.
2. **Get Ideas:** reads rows with Status `Idea`, so finished rows are skipped.
3. **Basic LLM Chain + Gemini Model:** writes the post and caption.
4. **Parse JSON:** reads Gemini's JSON with try/catch. Bad output gets Status `ParseError`.
5. **Save Draft:** updates the same row (matched on `row_number`) with Status `Draft`.

### Human step
I read and improve the text, then set Status to `Approved`.

### Workflow B: T04 Publish
1. **Every 30 Minutes / Manual Trigger:** checks for approved posts.
2. **Get Approved:** reads rows with Status `Approved`.
3. **Limit 1:** posts only one per run, to avoid flooding the profile.
4. **LinkedIn Post:** publishes the text. On Error = Continue, so failures can be logged.
5. **Post Failed?:** separates success from failure.
6. **Mark Posted:** sets Status `Posted` and PostedAt.
7. **Mark Error:** sets Status `PostError` and saves the error in Note.

### AI prompt used
```
You write social media content for Muslim Revive Skills (MRS).
Topic: {{ $json.Topic }}
Return ONLY valid JSON, no markdown, with exactly these keys:
{"linkedin_post": "80-150 words, professional, ends with 3 hashtags", "fb_caption": "under 40 words, friendly"}
Do not invent facts, numbers or names.
```

## 3. Documentation (how to run and test)
1. In n8n, use **Import from File** for both JSON files in `workflow/`.
2. Import `test-data/test_data.csv` into a Google Sheet and name the tab `Content`.
3. Select your own Google Sheets, Gemini and LinkedIn credentials, sheet URL and LinkedIn person.
4. Run **T04 Drafts**, approve one row, then run **T04 Publish**.

### Test results
| Test | Expected | Actual | Pass |
|---|---|---|---|
| Run Drafts with 4 ideas | 4 rows become `Draft` | 4 rows became `Draft` | Yes |
| Publish an approved row | Post appears on LinkedIn | Post appeared on my profile | Yes |
| Sheet update after posting | `Posted` + PostedAt | [fill after test] | [ ] |
| Empty post text | `PostError` + Note | [fill after test] | [ ] |

### Errors I faced and how I fixed them
| Message | Cause | Fix |
|---|---|---|
| redirect_uri does not match | Redirect URL not registered correctly in the LinkedIn app | Added the n8n callback URL in the Auth tab |
| Client authentication failed | Client ID/Secret not accepted | Entered the credentials again |
| Error fetching options from Google Sheets | Placeholder Sheet ID was still in the node | Used the real sheet URL |
| `columns.matchingColumns` is required | No match column selected | Set it to `row_number` |
| Node does not have any credentials set | Mark Posted had no credential | Selected the Google Sheets credential |

### Limits and next improvements
- LinkedIn access token lasts 2 months, then the account must be reconnected.
- The Facebook/Instagram caption is saved but not posted automatically.
- Next: add a notification when a new draft is ready.

- Demo video: [link]
- Submitted on the portal: [yes/no]
