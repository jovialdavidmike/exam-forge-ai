# ExamForge AI

ExamForge is an AI-powered exam preparation app for Nigerian students preparing for JAMB, WAEC and NECO. It is designed to help students practise in a structured way, revise key material and follow a personalised study plan instead of studying without a clear sequence.

## What ExamForge does

- **Practice tests** for Nigerian examinations, organised so students can work by subject and topic.
- **Flashcards** for revising important concepts and definitions.
- **Personalised study plans** that help students decide what to study next.
- **Progress tracking**, so students can see how their preparation is developing over time.

ExamForge includes pricing and advertising in the app. Access to particular features may therefore depend on the plan or ad-supported experience presented in the product; this README does not describe the whole product as free or free of a paywall.

## Product decisions

- **Nigerian exams first.** The product is built around JAMB, WAEC and NECO rather than treating Nigerian examinations as an afterthought to a generic quiz app.
- **Practise by subject and topic.** Students can focus revision on the subject and topic they need, instead of only taking undifferentiated tests.
- **Make progress visible.** Tracking progress is part of the study loop: practise, review the result, then use the study plan to decide the next step.

## Tech stack

The stack below reflects the dependencies declared in `package.json`:

- React 18 and TypeScript
- Vite for local development and builds
- Tailwind CSS, with Radix UI primitives and shadcn-style components (`components.json`)
- React Router for routing
- TanStack React Query for data fetching and caching
- Supabase (`@supabase/supabase-js`) for backend services, with the Supabase project files in `supabase/`
- Vitest for tests and ESLint for linting

## Local setup

You will need Node.js and npm installed.

1. Clone the repository:

   ```bash
   git clone https://github.com/jovialdavidmike/exam-forge-ai.git
   cd exam-forge-ai
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create your local environment file from the example:

   ```bash
   cp .env.example .env
   ```

   Then fill in the Supabase values in `.env`, including:

   ```text
   VITE_SUPABASE_URL=
   VITE_SUPABASE_PUBLISHABLE_KEY=
   VITE_SUPABASE_PROJECT_ID=
   ```

   `.env.example` lists the other variables the project expects. Do not commit your real `.env` file or any secret keys.

4. Start the development server:

   ```bash
   npm run dev
   ```

   Vite will print the local address to open in your browser.

## Other commands

```bash
npm run build    # production build
npm run preview  # preview the production build locally
npm test         # run the test suite with Vitest
npm run lint     # run ESLint
```

## Repository layout

- `src/` — the React application source code
- `public/` — static assets served as-is
- `supabase/` — Supabase project configuration and related files
- `.env.example` — the environment variables needed for local setup
