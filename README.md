# Scholarship Spy

**Find scholarships that fit you.** Scholarship Spy collects scholarships from official sources every night and ranks them against your own personal statement or CV.

### 👉 [Try it live: scholarshipspy.com](https://scholarshipspy.com)

![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.13-3776AB)
![Django](https://img.shields.io/badge/Django-5.2-0C4B33)
![scikit-learn](https://img.shields.io/badge/scikit--learn-TF--IDF-F7931E)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1)
![Tests](https://img.shields.io/badge/tests-268%20passing-brightgreen)

<p align="center"><img src="screenshots/home.jpg" alt="Scholarship Spy home page" width="90%"></p>

> 🔒 **The source code is private** because this is a live product I keep developing.
> This repo shows what it does and how it's built. If you're hiring and want to see the code,
> message me on [LinkedIn](https://www.linkedin.com/in/sheryar-adil-001a92181) and I'll give you read access.

## What it does

- **Personalised matches.** Write a personal statement or upload a PDF or Word CV. Results are ranked by relevance, and each one shows the words that explain why it matched.
- **Eligibility checks.** Each match is checked against your nationality, degree level and grades, so you don't waste time on scholarships you can't apply for.
- **Live data.** Scrapers collect official programmes every night, including all ~190 Erasmus Mundus Joint Masters, each with its real partner universities and countries from the EU's project records.
- **Erasmus Mundus guide.** One page explaining the scholarship (€1,400 a month for up to 24 months), who can apply, how to apply, and every programme grouped by subject.
- **Deadlines and tracker.** Save scholarships to a board (Interested → Applied → Result) and get email reminders 14 and 3 days before they close.

## Screenshots

| Recommendations, with the reason for each match | Application tracker |
|---|---|
| ![Recommendations](screenshots/recommendations.jpg) | ![Tracker](screenshots/tracker.jpg) |
| **Browse and filter** | **Destinations from live data** |
| ![Browse](screenshots/browse.jpg) | ![Destinations](screenshots/destinations.jpg) |
| **Erasmus Mundus guide, all 189 programmes by subject** | **Programme page with its real partner universities** |
| ![Erasmus Mundus guide](screenshots/erasmus-guide.jpg) | ![Programme page](screenshots/programme.jpg) |

<p align="center"><img src="screenshots/mobile.jpg" alt="Mobile view" width="260"></p>

## How it works

```mermaid
flowchart LR
    A[Official sources<br/>Erasmus Mundus, Chevening,<br/>Commonwealth, DAAD] -->|nightly polite scrapers<br/>robots.txt, rate limits| B[(PostgreSQL<br/>Neon)]
    P[EU project records<br/>partner universities] -->|per-programme JSON| B
    B --> C[TF-IDF index<br/>words + character n-grams]
    U[Your statement<br/>or CV] -->|contact details stripped,<br/>file never stored| C
    C --> D[Eligibility rules<br/>nationality, degree, grades]
    D --> E[Ranked matches<br/>with reasons]
    B --> F[Deadline parser] --> G[Email reminders<br/>via HTTPS API]
    B --> S[SEO pages<br/>sitemap, schema.org, llms.txt]
```

## The recommender, measured

I tuned every setting on 28 labelled queries, then tested it on **16 held-out queries it had never seen**:

| Version | Held-out MRR | Right answer in top 3 |
|---|---|---|
| Plain TF-IDF | 0.802 | 87.5% |
| + abbreviations ("AI", "CS") and stemming | 0.938 | 100% |
| **+ typo tolerance (character n-grams, final)** | **0.938** | **100%** |

On unseen queries the right scholarship is always in the top 3. A higher typo weight scored perfectly on the tuning queries but no better on held-out ones, so I rejected it as overfitting. A test fails the build if quality drops.

**Honest limits:** the curated test set is small, and word matching can't link ideas that share no words ("climate" and "solar"). The next step is a sentence-embedding model blended with TF-IDF, kept only if it beats the held-out score.

## Built to run in production

| Area | What I did |
|---|---|
| **Security** | Strict Content-Security-Policy with no inline JavaScript, login lockout after 5 failed attempts, one-time password reset links, rate limits using the real visitor IP behind the proxy |
| **Privacy** | CVs read in memory and never stored, photos re-encoded to strip GPS data, users can delete all their data |
| **Checks** | `manage.py check --deploy`, `pip-audit` and `bandit` all clean |
| **Testing** | 268 automated tests on GitHub Actions, plus a daily scraper health check |
| **Scheduling** | Daily jobs run at most once a day, even with several servers, and catch up if the site was asleep |
| **Data quality** | Subject labels from every source mapped to one clean list. If an upstream site is down, the last good data is kept instead of being wiped |
| **Email** | Sent over Resend's HTTPS API from my own domain, because Render's free plan blocks SMTP ports |
| **Hosting** | Render + Neon Postgres + Cloudinary on free tiers, and a custom domain through Cloudflare (about $11 a year in total) |

## Search and AI visibility

Built so Google and AI assistants can read the site and quote it accurately:

- `sitemap.xml`, `robots.txt` and an `llms.txt` that describes the site in plain language
- schema.org data on every page: programmes, breadcrumbs, FAQs and site search
- readable URLs with 301 redirects from old ones, a canonical domain, and social share cards
- subject pages whose intros and FAQs are written from the live data, so they stay accurate as listings change. Pages with too few programmes are kept out of Google's index

## Tech stack

Python · Django 5.2 · scikit-learn · PostgreSQL · Gunicorn · WhiteNoise · Bootstrap · GitHub Actions · Render · Cloudflare · Resend

## Where it started

This began as an older project of mine that loaded a huge GloVe file on every request, then ignored it and showed the first 20 scholarships. In 2026 I rebuilt it end to end: new scrapers, a recommender I can measure, eligibility rules, a tracker, a security review, a live deployment on its own domain, and search optimisation.

---

Built by [Sheryar Adil](https://github.com/Sherryyy00) · MSc Data Science, Teesside University
