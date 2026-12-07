# AI Daily News Digest (n8n + Gemini)

A daily automation workflow that collects AI-related news from free
sources, removes duplicate stories, selects the five most important
items with Google Gemini, and delivers the digest to Telegram and Gmail.

## Features

-   Runs automatically every day at **07:00 (Europe/Istanbul)**.
-   Collects news from three RSS feeds:
    -   Hugging Face Blog --- https://huggingface.co/blog/feed.xml
    -   MIT Technology Review --- https://www.technologyreview.com/feed/
    -   Hacker News RSS --- https://hnrss.org/frontpage
-   Retrieves additional AI stories from the Hacker News Algolia API.
-   Combines the source data into one stream.
-   Normalizes Hacker News API fields to match the RSS fields.
-   Removes duplicate stories using their links.
-   Converts publication dates to a consistent sortable date field.
-   Sorts stories from newest to oldest and keeps the latest 25.
-   Uses Google Gemini through an n8n Basic LLM Chain to select the top
    five stories and write a one-line summary for each.
-   Sends the digest to a Telegram bot and a Gmail inbox.

## Workflow overview

1.  **Schedule Trigger** --- starts the workflow daily at 07:00.
2.  **RSS Feed Read nodes** --- read the Hugging Face, MIT Technology
    Review, and Hacker News RSS feeds.
3.  **HTTP Request** --- calls the Hacker News Algolia search API with
    `query=AI` and `tags=story`.
4.  **Split Out** --- splits the API response's `hits` array into
    individual story items.
5.  **HN Format (Edit Fields)** --- maps the API fields to the common
    names `title`, `link`, and `pubDate`.
6.  **Merge (Append)** --- combines all four news branches.
7.  **Remove Duplicates** --- removes repeated stories by `link`.
8.  **Fix Date / Sort** --- creates a consistent date value from
    `pubDate`, then sorts newest first.
9.  **Limit** --- keeps the latest 25 stories.
10. **Aggregate** --- combines the stories into one list for the AI
    step.
11. **Basic LLM Chain + Google Gemini** --- chooses five important AI
    stories and creates one-line summaries with links.
12. **Telegram and Gmail** --- sends the final digest to both
    destinations.

## Error handling and testing

The RSS and HTTP Request branches are configured to continue on error so
that one unavailable source does not automatically stop the other
branches.

**Recommended failure test:**

1.  Temporarily replace the URL of one RSS Feed Read node with an
    invalid URL.
2.  Execute the workflow.
3.  Check that the failed feed reports an error while the other source
    branches still run and contribute their items to the merge.
4.  Restore the original RSS URL and execute the workflow again.

Record the actual result of this test in your demo or below. Do not
describe the test as passed unless you observed the other branches
continue successfully.

**Test result:** *Add the result you observed during your test.*

## Output

The workflow sends a message titled **AI News Digest** containing five
numbered AI news stories. Each entry includes a title, a short summary,
and a link.

## Requirements

-   n8n
-   A Telegram bot and its bot token
-   Telegram chat ID
-   Google Gemini API key
-   Gmail account connected in n8n

## Setup

1.  Import the exported workflow JSON into n8n.
2.  Create or select the required Telegram, Google Gemini, and Gmail
    credentials.
3.  Assign those credentials to the corresponding nodes.
4.  Confirm the Telegram chat ID and Gmail recipient.
5.  Check the Schedule Trigger timezone and daily run time.
6.  Save and publish/activate the workflow.

> **Security:** Never upload API keys, bot tokens, passwords, or private
> credentials to GitHub. Keep credentials in n8n's credential manager.
> Before committing the workflow JSON, inspect it and remove any exposed
> secrets or personal information.

## Repository contents

Suggested project structure:

``` text
week-02/
├── README.md
├── workflow/
│   └── ai-daily-news-digest.json
└── screenshots/
    └── (optional workflow and delivery screenshots)
```

Screenshots are optional if the demo video clearly shows the workflow
and successful Telegram/Gmail delivery, unless your instructor's
submission instructions explicitly require them.

## Demo video checklist

-   Briefly explain the purpose of the workflow.
-   Show the Schedule Trigger and news sources.
-   Explain merging, duplicate removal, date sorting, and the 25-item
    limit.
-   Show Gemini selecting and summarizing five stories.
-   Show the successful Telegram and Gmail deliveries.
-   Demonstrate or explain the error-handling test and its observed
    result.
-   Do not show API keys, bot tokens, passwords, or other credentials.

## Project status

-   [x] Workflow built
-   [x] Telegram delivery checked
-   [x] Gmail delivery checked
-   [x] Workflow published/activated
-   [x] Workflow JSON exported
-   [x] Confirm and document the exact error-handling test result
-   [x] Upload README and sanitized workflow JSON to GitHub
-   [x] Record demo video
-   [x] Publish LinkedIn post
-   [x] Submit the assignment
