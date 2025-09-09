
AI Resume Generator — MVP (Postgres edition)

Stack: Next.js 14 + Stripe Checkout + OpenAI + Prisma (PostgreSQL).

Free users: 3 generations/month by email. Pro (Stripe) = unlimited.

Setup (local optional):
1) Copy .env.example to .env and fill values.
2) npm install
3) Set DATABASE_URL & DIRECT_URL to a Postgres database.
4) npx prisma migrate dev --name init
5) npm run dev -> http://localhost:3000

Vercel deploy:
- Add all env vars (use Vercel Postgres or Neon).
- Build runs `prisma migrate deploy` automatically.
- Webhook path: /api/webhook

Environment:
- NEXT_PUBLIC_APP_URL=http://localhost:3000
- FREE_LIMIT=3
- DATABASE_URL=
- DIRECT_URL=
- OPENAI_API_KEY=
- OPENAI_MODEL="gpt-4o-mini"
- STRIPE_SECRET_KEY=
- STRIPE_PRICE_ID=
- STRIPE_WEBHOOK_SECRET=

Stripe webhook: set to https://YOUR_DOMAIN/api/webhook
