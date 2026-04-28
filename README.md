# LinkedIn Optimiser for Civil Engineers

This is a SaaS template built to help civil engineering students optimize their LinkedIn profiles using AI via n8n workflows.

## Tech Stack
- Next.js (App Router)
- Tailwind CSS & Shadcn UI
- Prisma ORM & PostgreSQL
- NextAuth.js
- Razorpay
- n8n (External Automation Layer)

## Getting Started

1. **Install Dependencies:**
   ```bash
   npm install
   ```
2. **Environment Variables:**
   Copy `.env.example` to `.env` and fill in your connection strings and Webhook URLs.
   ```bash
   cp .env.example .env
   ```
3. **Database Setup:**
   Make sure you have PostgreSQL running. Then apply Prisma migrations:
   ```bash
   npx prisma db push
   npx prisma generate
   ```
4. **Start Development Server:**
   ```bash
   npm run dev
   ```

## n8n Integration
We've decoupled OpenAI integrations so you can manage prompts visually in n8n.
See the `n8n_workflows/` directory for example workflows you can import into your n8n instance.

## Deployment to Vercel
1. Push this repository to GitHub.
2. In Vercel, import your GitHub repository.
3. Add the environment variables from `.env` into Vercel's environment variables settings.
4. Vercel will automatically run the build command (`npm run build`) and deploy your application.
5. Setup your Neon/Supabase PostgreSQL and update `DATABASE_URL` in Vercel.
