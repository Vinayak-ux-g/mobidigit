# GitIQ — Free GitHub Profile Analyzer & Developer Analytics

**Live site: https://gitiq.gitiq.workers.dev**

GitIQ turns any public GitHub account into a readable, quantified report: developer
score, language DNA, contribution patterns, repository hygiene and AI-powered
insights — free, no signup required.

## What GitIQ does

- **Developer score (0–100)** for any GitHub profile, with the factors behind it
- **Profile & repo analysis** — activity, language DNA, contribution patterns, repo hygiene
- **AI tools**: profile roast, README generator/editor, badge generator, repo security audit, career roadmap and more (26 tools)
- **Compare** any two developers head-to-head (`/compare/<a>/vs/<b>`)
- **Leaderboard** — top GitHub profiles ranked by GitIQ score
- **Blog** — GitHub profile optimization, badges, README guides
- **Glossary** — engineering-metrics terms explained

## Try it

| Page | URL |
| --- | --- |
| Home / analyzer | https://gitiq.gitiq.workers.dev/ |
| Leaderboard | https://gitiq.gitiq.workers.dev/leaderboard |
| Blog | https://gitiq.gitiq.workers.dev/blog |
| All tools | https://gitiq.gitiq.workers.dev/features |

## Technology Stack

- React + Vite
- Styled Components / Tailwind
- Framer Motion
- Three.js (interactive 3D background)
- Cloudflare Workers (edge deployment) + Cloudflare KV
- GitHub REST/GraphQL API

## Setup

```bash
npm install
npm run dev      # local development
npm run build    # production build
npx wrangler deploy   # deploy to Cloudflare Workers
```

## Project Structure

```
src/                # React SPA (pages, components, hooks)
api/                # Serverless API functions (Vercel-style, adapted to Workers)
worker/             # Cloudflare Worker entry, bot prerender, security headers
public/             # Static assets, sitemaps, IndexNow keys
shared/             # Shared lib (rate limiter, KV, token pool)
```

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

---

GitIQ is not affiliated with GitHub. "GitIQ" is the GitHub profile analyzer at
gitiq.gitiq.workers.dev — unrelated to other projects named similarly.
