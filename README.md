# LeadLens 

**AI-powered lead qualifier** — instantly categorizes contact form submissions as Hot, Warm, Cold, or Spam, with scoring and a ready-to-send reply.

🔗 **Live demo:** [ns-cehelsky.github.io/leadlens](https://ns-cehelsky.github.io/leadlens/)

---

## What it does

Paste in a contact form submission (name, email, message) and LeadLens uses AI to instantly:

- **Categorize** the lead — `Hot` / `Warm` / `Cold` / `Spam`
- **Score** it from 1–10 based on intent, urgency, and specificity
- **Explain** the reasoning in plain English
- **Draft a reply** — a professional, ready-to-send email response

No manual triage. No guessing which leads to prioritize.

## Why it matters

Businesses lose time and money sorting through contact form spam and low-intent inquiries manually. LeadLens automates that first triage step, so teams can focus on leads that are actually worth pursuing — and respond faster with a polished reply already drafted.

## Tech stack

- Single-file HTML/CSS/JavaScript — no backend, no build step
- Calls the **Anthropic API** (Claude) or **Groq API** (Llama 3.3 70B) directly from the browser
- API key entered by the user, stored only in memory for the session — never sent anywhere except the chosen provider

## Try it yourself

1. Open the [live demo](https://ns-cehelsky.github.io/leadlens/)
2. Click **Set API Key** and enter your own Anthropic or Groq API key
3. Submit a sample lead and see the AI qualification in seconds

## Run locally

```bash
git clone https://github.com/NS-Cehelsky/leadlens.git
cd leadlens
```

Then just open `index.html` in your browser — no install required.

---

*Built by [Nino Cehelský](https://ns-cehelsky.github.io/portfolio) — part of the "Lens" series of AI-powered tools ([TextLens](https://ns-cehelsky.github.io/textlens/), LeadLens).*
