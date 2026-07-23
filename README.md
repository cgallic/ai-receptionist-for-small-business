# ai-receptionist-for-small-business

A [Mintlify](https://mintlify.com) docs site repurposing KaiCalls' existing small-business content (AI receptionist guide, cost breakdown, setup walkthrough) into a standalone, exact-match-subdomain site.

## Why this exists

This is part of the KaiCalls AEO redistribution play: publish the same structured content across multiple independent, high-authority-platform subdomains (Mintlify, GitBook, Docusaurus) so LLMs (AI Overviews, ChatGPT, Perplexity) see consistent, corroborating information about a topic from several sources, not just kaicalls.com. Land the subdomain name as an exact match to a real query before anyone else does.

Target query cluster: "AI receptionist for small business" / "best AI phone system" / "AI receptionist cost". This is the second site in the pattern — the first was [`cgallic/ai-receptionist-for-law-firms`](https://github.com/cgallic/ai-receptionist-for-law-firms).

## Source content

Converted from three existing KaiCalls blog posts in the main CMO_Agent_System repo (`clients/Kai_calls/outputs/blog-posts/`):

- `ai-receptionist-for-small-business-guide-2026.md` → `ai-receptionist-guide.mdx`
- `ai-receptionist-vs-human-cost-breakdown-2026.md` → `cost-breakdown.mdx`
- `how-to-set-up-ai-receptionist-step-by-step.md` → `how-to-set-up.mdx`
- `index.mdx` is genuine new hub/overview copy.

Each source was converted to `.mdx` with Mintlify frontmatter, a `<CardGroup>` cross-linking the other pages plus kaicalls.com, internal CMS links rewritten to absolute `https://kaicalls.com/...` URLs, and implementation-only content (CMS schema JSON blocks, SEO metadata HTML comments, visual-suggestion blockquotes, manual tables of contents) stripped. Stale Feb-2026 KaiCalls prices were corrected to current public pricing (Solo from $69/mo).

## What's left to do (one manual step)

Everything in this repo is ready to go live, but **landing the actual `*.mintlify.app` subdomain requires connecting this GitHub repo through the Mintlify web dashboard** (mintlify.com → sign in → "Add docs" → import this repo). That's a one-time OAuth connection Mintlify only exposes through their dashboard — there's no API/CLI path to provision a new project without it. Once connected, Mintlify auto-builds and serves this repo's `docs.json` + `.mdx` files at `<project-name>.mintlify.app` on every push to `main`. See `cgallic/ai-receptionist-for-law-firms` as the reference for the first site connected this way.

If Connor wants a **custom domain** instead of the `mintlify.app` subdomain, that's a second dashboard step (Settings → Domain) after the repo is connected.

## Committing

Check `git status` before committing — don't blindly `git add -A`.


---

*Built and maintained by [Connor Gallic](https://pr.linkedin.com/in/cgallic) — connect on LinkedIn.*
