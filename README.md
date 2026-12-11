# dont-miss-it

Turns a messy brain dump into **one small next step at a time**. Type "reply to email, pay bill, study for exam" and get a single tile: what to do now, how long it takes, and how hard it is.

## How it works

1. **Capture.** Write or dictate what is on your mind (up to 2,000 characters).
2. **Tile.** A rule-based [context engine](lib/contextEngine) classifies each item, detects deadlines, and turns it into a concrete first step sized to your time and energy.
3. **Do, shrink or snooze.** Mark the tile done, shrink it, or snooze it. After repeated snoozes the step is rewritten into a smaller, setup-only action ([`antiAvoidance.ts`](lib/contextEngine/antiAvoidance.ts)).

An optional "Smart Assist" can use a local Ollama model instead of the rules. It is off unless you enable it.

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Supabase (auth and Postgres), Stripe (billing), Zod, Jest. Installable as a PWA.

## Run it locally

```bash
git clone https://github.com/itskunal23/dont-miss-it.git
cd dont-miss-it
npm install
npm run dev        # http://localhost:3000
```

You need a Supabase project and keys; [`ENV_SETUP.md`](ENV_SETUP.md) lists every variable and [`supabase/migrations`](supabase/migrations) holds the schema. Stripe keys are only needed for the paid plan.

```bash
npm test           # Jest tests for the context engine
npm run lint
npm run build
```

## Status

Early and unfinished. The free plan allows 25 captures a month; the paid plan is wired to Stripe but not launched. Test coverage is limited to the context engine.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Good first areas: more cases for the step generator in `lib/contextEngine/steps.ts` and tests for the API routes.

## License

MIT, see [LICENSE](LICENSE).
