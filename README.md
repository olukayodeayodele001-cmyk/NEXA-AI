# NEXA AI — launch starter

A dark, chat-first AI website built with Next.js. It includes a responsive chat UI, local chat history, starter prompts, and a server-side API route that connects to OpenAI.

## What is functional now
- Chat interface and responsive layout
- Starter prompt cards
- Local chat history in the visitor's browser
- Server-side AI request using `OPENAI_API_KEY`
- Friendly error handling when the key is missing or the AI provider is unavailable

## Run locally
1. Install Node.js (LTS) from https://nodejs.org/
2. Extract this project and open its folder in a terminal.
3. Run `npm install`.
4. Copy `.env.example` to `.env.local`.
5. Add your API key to `.env.local`:
   `OPENAI_API_KEY=your_real_key`
6. Run `npm run dev`.
7. Open http://localhost:3000

Never put the API key in frontend code or in a variable beginning with `NEXT_PUBLIC_`. Never share it in screenshots or public repositories.

## Publish with Vercel
1. Create a GitHub repository and upload this project (do not upload `.env.local`).
2. Sign in to https://vercel.com/ and import the GitHub repository.
3. In Vercel project Settings → Environment Variables, add `OPENAI_API_KEY` with your secret key.
4. Deploy. Vercel will detect Next.js automatically.
5. Open the deployment URL and test a few messages.
6. Add a custom domain later through Vercel's Domains settings.

## Before inviting the public
This is a launch starter, not yet a production-hardened paid service. Add server-side rate limiting, abuse prevention, usage quotas, privacy/terms pages, monitoring, and a database-backed user account system before broad public release. Chat history currently stays in each visitor's browser and is not synced across devices. There is no billing system yet.

If you are under 18, ask a parent or guardian to help with accounts, API billing, domain purchases, and any required legal or payment agreements.
