# Kasha

A social finance app that helps college students budget and split expenses. **Won Best Use of Visa at Cal Hacks 12.0** (October 2025), built by a team of three.

**The code is in [kasha-crew-ai](https://github.com/saipisupati/kasha-crew-ai).** This repo is only an overview.

## What it does

- **Budget dashboard:** tracks spending by category and warns you when you get close to a limit
- **Bill splitting:** splits a purchase with friends, keeps track of who owes what, and posts reminders in the chat
- **AI chat:** talk to Kasha about your spending and pick from eight personalities, from strict parent to hype person
- **Campus map:** shows merchants and ATMs near campus
- **Visa screens:** Visa Direct transfers, merchant search and offers, written against Visa's sandbox APIs

## Tech

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui (started in Lovable)
- **AI chat:** JanitorAI, called from a Supabase Edge Function so the key stays off the client
- **APIs:** Visa Developer sandbox

## Run it

```sh
git clone https://github.com/saipisupati/kasha-crew-ai
cd kasha-crew-ai
npm install
npm run dev
```

Then open http://localhost:8080.

This is a hackathon build, so the dashboard and map use sample data. The Visa screens need your own sandbox credentials. If the AI service isn't available, the chat uses prewritten replies.

## Team

- Sai Pisupati: frontend and AI chat
- Deepak Karani
- Sahasra Akula
