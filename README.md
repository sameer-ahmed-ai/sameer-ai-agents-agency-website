# Sameer AI Agents Agency — Website

Live website for **Sameer AI Agents Agency**, my AI agents and automation agency.

🌐 **Live:** https://sameer-ai-agency.vercel.app

![Sameer AI Agents Agency website](screenshots/agency-website.png)

## About

The site presents our AI services (custom AI agents, AI chatbots, workflow automation,
lead generation & booking, CRM/API integration and AI consulting), a 6-step process,
pricing plans and FAQs — with a working lead system behind the contact form.

## Features

- Dark, modern single-page design (plain HTML/CSS/JavaScript, no build step)
- Services, process, pricing and FAQ sections
- Contact form with plan/service pre-selection
- Form leads are sent to an **n8n Lead Agent** that scores them HOT/WARM/COLD,
  saves them to Google Sheets, emails the client an auto-reply and alerts me instantly
  (see [n8n-website-lead-agent](https://github.com/sameer-ahmed-ai/n8n-website-lead-agent))
- AI support chatbot (Botpress) that answers visitor questions and can save interested
  visitors as leads through the same Lead Agent
- WhatsApp contact route as a fallback so no lead is lost
- SEO basics: meta tags, Open Graph, `robots.txt` and `sitemap.xml`

## Tech

- HTML, CSS, JavaScript (single `index.html`)
- Deployed on **Vercel**
- **n8n** webhook for lead handling
- **Botpress** webchat for the support chatbot

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Author

**Sameer Ahmed** — [LinkedIn](https://www.linkedin.com/in/sameer-ahmed-75111a359/) ·
[GitHub](https://github.com/sameer-ahmed-ai)
