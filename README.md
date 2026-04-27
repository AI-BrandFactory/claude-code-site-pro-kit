# Build a Site With Claude Code (Pro Kit)

The Next.js + WordPress + Railway starter with 12 Claude Code agents pre-wired. Clone, run /discovery, ship by Sunday.

---

> **Part of the AI BrandFactory open toolkit.**
> Free to use and adapt with attribution.
> More tools, templates, and AI systems at [aibrandfactory.com](https://www.aibrandfactory.com)

---

## What's Inside

- The full pre-wired stack. Next.js 16 frontend, headless WordPress for the blog, Railway for hosting and deploy, Postgres for app data, MySQL for WP, Cloudflare R2 for media, Resend for email, Gemini for images, Brave Search for fact-check. Every API key, env var, and webhook in one repo.
- 12 Claude Code agents, ready out of the box. 8 structural agents (Productizer, Creative Director, Developer, Backend Architect, Database Architect, Performance Engineer, Page Coordinator, SEO Expert) and 4 content agents (Designer, Copywriter, Gemini Artist, Lead Magnet Strategist).
- The /discovery slash command. Mags the productizer agent walks you through brand intake, fills brand.template.json, rewrites the 4 content agents in your project's voice, writes BRAND-GUIDELINES.md, and creates the full PROJECT-PLAN.md. One command sets up the project.
- The Atelier image subsystem. The kit's expert system for production-grade visuals: cinematic 21:9 backdrops with chroma-key transparent edges, breakout-card sprites, multi-variant WebP and OG outputs, R2 upload pipeline. The norse-escape-room worked example included.
- Model breakdown and routing. Why Sonnet handles planning and Haiku handles routing. Why Gemini Nano Banana Pro for images. The 3 places agents call Brave Search. Why Resend over SendGrid. Why R2 over S3 for image-heavy sites. Cost stack with first-month estimates.
- The 5-step launch (Friday to Sunday). Friday evening clone and install. Saturday morning /discovery. Saturday afternoon Railway provision. Saturday evening WordPress setup. Sunday morning deploy. Sunday afternoon image generation, content seeding, ship. Time blocks specified.
- Pitfalls and what Origin doesn't solve. The honest list: WordPress revalidation hook misconfig, R2 CORS, Railway env-var typos, agent context drift after 50+ messages. What you still wire yourself: payments, NextAuth user system, GA4, content strategy. Where to extend the kit.

## Files

- `playbook.md` — full playbook source in Markdown
- `playbook.pdf` — rendered PDF for download / sharing
- `copy.json` — title, hook, benefits, schema for re-publishing
- `image-prompts.json` — Gemini prompts for the brand 4 images (cover, hero, og, notion-cover)
- `embedded-prompts.json` — Gemini prompts for the embedded tactical visuals


## Read or Download

- Live page: [files.aibrandfactory.com/playbooks/claude-code-site-pro-kit](https://files.aibrandfactory.com/playbooks/claude-code-site-pro-kit)
- Notion duplicatable template: [https://massiveimpact.notion.site/Build-a-Site-With-Claude-Code-Pro-Kit-34ffb27e6634819eb750d9ce58011c7e](https://massiveimpact.notion.site/Build-a-Site-With-Claude-Code-Pro-Kit-34ffb27e6634819eb750d9ce58011c7e)

## Use

Fork this repo, edit `playbook.md` for your own audience or customize the prompts in `image-prompts.json` to re-skin for your brand. Attribution required per LICENSE.

## License

Free to use with attribution. See [LICENSE](LICENSE) for details.

Built by [AI BrandFactory](https://www.aibrandfactory.com), tools and systems for AI-powered content businesses.
