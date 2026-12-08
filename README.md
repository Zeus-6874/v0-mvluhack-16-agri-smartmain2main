# AgriSmart · KrishiSarthi

![Next.js](https://img.shields.io/badge/Next.js-495469?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-305B86?style=flat-square)

A crop and soil management project for exploring what to plant, what might be affecting a crop, and what conditions a farmer should watch.

> **🏆 Second place · MVLU Hackathon 2025**  
> Developed by Team AKATSUKI. This project continued across several implementation snapshots.

| In the field | At the market | During cultivation |
| --- | --- | --- |
| Soil-based crop recommendations and plant disease assessment | Commodity prices and crop information | Local weather and, in later versions, field and crop-cycle records |

## Set up your version

The database integration changed between versions. Identify yours by its source directory.

| Directory present | Configuration |
| --- | --- |
| `lib/supabase/` | Set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` in `.env.local`. Review this checkout's schema and seed scripts. |
| `lib/mongodb/` | Set `MONGODB_URI` and, if needed, `MONGODB_DB` in `.env.local`. See `scripts/agrismart-init.mongodb.js`. |

With pnpm and a Node.js version compatible with the Next.js version in `package.json`, run from the project root:

```sh
pnpm install
pnpm dev
```

Open `http://localhost:3000`. Use `pnpm build` to check the production build. Browse `app/` for the workflows in this version, `lib/` for integrations, and `scripts/` for database utilities. Market, weather, and model outputs depend on the configured data sources.
