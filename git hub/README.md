# BidThali

From client enquiry to catering proposal in minutes.

**Who it is for:** sales and operations leads at industrial catering companies in India who bid to run corporate cafeterias.

## What it does

1. **Brief:** paste the client's email or WhatsApp message.
2. **Check:** AI pulls out the facts, shows the words each one came from, and lists what the client forgot to say.
3. **Proposal:** AI writes the menu plan, service plan, food safety and next steps. You edit it.

Two small features: a **price check** (food cost and margin per plate, seen only by you) and **sharing** (save as PDF, copy a WhatsApp message).

## How to try it

Open the live link, tap **Try a sample brief**, then **Read the brief**.

## Tools used

- Google Gemini (key from Google AI Studio) for the two AI steps
- GitHub to keep the code
- Vercel to publish it

## Files

- `index.html` is the whole app you see on screen
- `api/ai.js` talks to Google Gemini and keeps the key secret
- `vercel.json` gives the AI up to 60 seconds to answer

The key is saved in Vercel as `GEMINI_API_KEY`. It is never in this code. Briefs and proposals are not saved in a database.
