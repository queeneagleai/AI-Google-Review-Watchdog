# AI-Google-Review-Watchdog
*An n8n workflow that watches your Google reviews so you don't have to.*

> What if you never had to manually check your Google reviews again — and still caught every unhappy customer before it became a public problem?

---

## The Story

Every business owner I talk to says some version of the same thing: *"I know reviews matter, but I don't have time to sit there refreshing Google every day to see what people are saying."*

And that's exactly the problem. Reviews shape whether a new customer trusts you enough to walk in the door or click "buy" — but most small business owners find out about a bad review days (or weeks) after it's posted, usually when a customer mentions it in person or a friend forwards a screenshot.

So I built a workflow that does the watching for you. It quietly checks for new reviews, reads them the moment they land, and tells you what's going on — good or bad — without you lifting a finger.

This is that build.

---

## The Problem

- Business owners have no easy way to monitor reviews in real time without manually checking Google every day.
- Negative reviews left unanswered for days can quietly damage trust and hurt conversion — the cost isn't just reputation, it's lost customers who never told you why they left.
- Most review-monitoring tools are either expensive enterprise software or require the business owner to babysit a dashboard.

---

## The Solution

Here's what this automation does, step by step:

1. **Trigger** — The workflow runs on a schedule and checks the business's Google listing for new reviews using **Apify** (a tool that scrapes structured data from websites, like Google Maps review pages).
2. **Process** — Each new review is sent to an AI model (originally Gemini, swapped to **Groq** after hitting Gemini's usage limits, and later swapped to GPT 4o mini because, Groq was hanging for hours) which reads the review and determines sentiment — is this a happy customer, a frustrated one, or somewhere in between?
3. **Log** — Every review, along with its sentiment analysis, gets saved into a **Airtable** — so there's always a running record you can search, filter, or report on later.
4. **Alert** — If a review comes in negative, the workflow immediately sends a message via **Telegram** to notify the business owner — so they can respond fast, while it still matters.

> 💡 Beginner note: "Sentiment analysis" just means having the AI read the text and decide whether the tone is positive, negative, or neutral — like a mood detector for written words.

---

## Tools Used

| Tool | Role in this workflow |
|------|------------------------|
| n8n | Orchestration / workflow engine — connects every step below |
| Apify (Google Maps Reviews Scraper)| Scrapes new Google reviews from the business listing |
| GPT 4o mini via OpenRouter (swapped in from Gemini and Groq) | Reads each review and analyzes sentiment |
| Javascript |  Validates the AI output to ensure it's properly structured.
| Airtable | Stores every review + sentiment score as a running log |
| Telegram | Sends real-time alerts for negative reviews |

---

## 🖼️ Demo

<img width="635" height="256" alt="image" src="https://github.com/user-attachments/assets/dd12045f-b69b-4230-825a-7346203c0e57" />
---

## 🛠️ How to Set It Up

1. Import the workflow JSON (`google-review-watchdog.json`) into your n8n instance.
2. Connect your accounts:
   - **Apify** — add your API token and configure the Google Maps review scraper for your business listing URL.
   - **OpenRouter (or Gemini)** — add your API key for the AI sentiment step.
   - **Airtable** — add your API token, connect the account, create the base and point it to the table where reviews should be logged.
   - **Telegram** — create a bot via BotFather, add the bot token, and set your chat ID so alerts land in the right chat.
3. Set the schedule trigger to however often you want it to check for new reviews (e.g. every hour, once a day).
4. Run a test to confirm: new review → logged in Sheets → sentiment tagged → Telegram alert fires only on negative sentiment.

> ⚠️ Common mistake: Don't assume your AI provider's free tier will hold up under real usage — this workflow originally ran on Gemini, but hit usage limits fast, which is exactly why Groq was swapped in as a backup model. And then, Groq was hanging for hours, and had to finally, swap to GPT 4o mini Groq is extremely fast when healthy (often under a second), but during busy periods requests can remain pending for a long time. Build with a fallback in mind from day one.

---

## 📈 What I Learned / Why It Matters

- **AI provider limits are a real constraint, not a hypothetical** — designing workflows to swap models (Gemini → Groq -OpenRouter) without breaking the whole system is a core automation engineering skill, not just a nice-to-have.
- **Real-time alerting beats dashboards** for small business owners — they don't want another tab to check, they want a message that tells them something needs attention *now*.
- This project is a small example of a bigger idea: most "watch and respond" business tasks — reviews, inquiries, support tickets — can be automated the same way: **trigger → analyze → log → alert**. Once you see that pattern, you start spotting it everywhere.

---

## 🙋🏽‍♀️ About This Project

Built by **Queen Ikwuji**, founder of **QueenEagleAI** — I help business owners and beginners automate repetitive work using AI agents, n8n, and no-code tools, and I teach what I build in public.

- 📌 Follow the build-in-public journey on [LinkedIn](www.linkedin.com/in/queen-ikwuji-8b925524a)
- 🎥 More automation breakdowns: [Tiktok link](https://www.tiktok.com/@queen.eagleai?_r=1&_t=ZS-97rM9NbIGJD)
- 💬 Want a custom workflow like this for your business? [Get in touch](queenikwuji@gmail.com)

---

*Got questions, ideas, or want to fork this for your own use case? Open an issue or reach out — I'd love to see what you build with it.*
