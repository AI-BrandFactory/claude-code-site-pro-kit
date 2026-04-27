# Build a Site With Claude Code (Pro Kit)

**The Next.js + WordPress + Railway starter with 12 Claude Code agents pre-wired. Clone, run /discovery, ship by Sunday.**

---

## Who this is for

Solo founders building their own site without a dev team. Agency operators who ship 4 to 12 client sites a year on roughly the same stack. Claude Code users who want to stop re-wiring the same 9 services every time they start a new project.

Every Next.js + WordPress + Railway integration I have shipped took 80 to 150 hours of fiddly wiring. R2 CORS rules. WordPress application passwords. Railway service templates. The revalidation webhook from WP to Next. The Postgres migrations. The admin auth system. The email verification flow on Resend. The OG image generator. The brand color tokens flowing through both CSS and Gemini prompts. None of it is hard. All of it is slow. And every project repeats the same wiring with slightly different placeholder names.

Origin is the bet that Claude Code can drive the build if the stack is pre-wired and the agents already know the project. The kit ships with that stack pre-wired, with 12 Claude Code agents installed, and with a `/discovery` slash command that fills in the brand-specific parts (your colors, your voice, your audience, your services) so the agents know how to act on day one.

This playbook is the operator's guide to that kit. Eight parts, builder-to-builder. You bring the project. The kit does the wiring. The agents do the building. You drive.

> **Brought to you by AI BrandFactory.** AI BrandFactory is a free lead magnet library for founders, marketers, and operators. Playbooks, prompts, frameworks, and full open-source kits at [files.aibrandfactory.com](https://files.aibrandfactory.com). Browse the full set at [aibrandfactory.com](https://www.aibrandfactory.com).

---

## What is in this playbook

- **Part 1**, What Origin Is and Why It Exists
- **Part 2**, The Full Stack, Wired
- **Part 3**, The 12 Claude Code Agents
- **Part 4**, The Models Used and Why
- **Part 5**, The /discovery Slash Command
- **Part 6**, The Atelier Image Subsystem
- **Part 7**, The 5-Step Launch (Friday to Sunday)
- **Part 8**, Common Pitfalls and What Origin Does Not Solve

The repo lives at [github.com/AI-BrandFactory/claude-code-site-pro-kit](https://github.com/AI-BrandFactory/claude-code-site-pro-kit). Clone it. Open `KIT-README.md`. Then come back here when you want to know why each piece is shaped the way it is.

---

## Part 1, What Origin Is and Why It Exists

### The 80-to-150-hour problem

I keep a Google Sheet where I track wall-clock hours for every site I ship. The first column is the project name. The second column is "stack-wiring hours" (the hours spent on infrastructure that has nothing to do with the actual product). The number on every row is somewhere between 80 and 150.

That number does not change much across projects. A different brand, a different client, a different vertical, and the number stays in the same band because the wiring is the same wiring every time. R2 bucket. R2 API token. R2 CORS policy. Public-bucket subdomain. Next.js Image config. WordPress on Railway. Plugin: Advanced Media Offloader. Plugin: Code Snippets. The revalidation webhook. The Resend domain. The DKIM record. The DMARC record. The SPF record. The Postgres provisioning. The migrations. The admin auth. The session cookie config. The CSRF token. The audit log. The first admin user.

None of these are hard problems. They are simply 80 hours of small problems strung together. And every one of them is a place where the build can stop while you read documentation, dig through Stack Overflow, or wait on a DNS propagation.

### The bet behind the kit

The bet is this: if you wire the stack once, harden it, and put the wiring into a repo that ships with 12 Claude Code agents who already know how the wiring works, you can drive the build end-to-end with Claude Code in a weekend.

You do not need to wire R2 again. You do not need to remember the application-password flow on WordPress. You do not need to re-derive the revalidation webhook secret. You also do not need to brief the agents on the stack, because the stack is already documented inside their files.

What you do need to do is:

1. Clone the repo.
2. Run `/discovery` to fill in the brand-specific parts.
3. Provision the Railway services using the commands in `KIT-README.md`.
4. Let the agents drive the build, page by page, for as long as it takes.
5. Deploy.

That is the bet. So far it has held on every site I have shipped with the kit.

### What Origin solves and what it doesn't

Origin solves the wiring problem, the agent-onboarding problem, the project-setup problem, and the consistency problem. Every site you build with it has the same admin dashboard, the same audit log, the same lead-capture API, the same SEO architecture, the same accessibility widget, the same light/dark mode, the same OG image format. You stop reinventing those decisions for every project.

What Origin does not solve: content strategy, your offer, your audience, payments (Stripe is on you), full user auth (basic admin only, wire NextAuth for visitors), GA4, or your relationship with the client. It is a starter kit, not a finished product.

### Who it is for

Three audiences. Solo founders building their own production site without a dev team. Agency operators who ship 4 to 12 client sites a year and want every project to start from the same hardened base. Claude Code users who want an opinionated repo showing what a fully agent-driven build looks like. If you are none of those, Origin is not for you.

---

## Part 2, The Full Stack, Wired

![The full stack wired: 9 pre-connected services across frontend, CMS, and infra tiers](embedded-visuals/embedded-1.jpg)

Origin pre-wires nine services. For each one: what it does in the kit, why it is the chosen pick, and the wall-clock cost of wiring it yourself.

**Next.js 16 (frontend).** Every public page, the admin dashboard, the API routes, the OG image route, the lead capture endpoint, the on-demand revalidation webhook. App Router with TypeScript. Standalone Docker output for Railway. Picked because the Claude Code agent ecosystem reasons better about Next.js routing, server actions, and revalidation than any other framework. **Wire-it-yourself: ~16-20 hrs.**

**Headless WordPress (CMS).** The entire blog. Connected to Next.js via the WP REST API. Runs on Railway as its own service. Fully deindexed so only the Next.js front-end at `/blog/<slug>` is visible to Google. Picked because a non-developer client can edit blog posts in the WordPress admin without touching the codebase, and WP is the cheapest CMS with a real post-editor, image uploader, and revisions out of the box. **Wire-it-yourself: ~24 hrs.**

**Railway (hosting).** Hosts four services in one project: the main Next.js app, the redirect-service (old-domain proxy), the webhook worker (HMAC-signed outgoing webhooks), and the WordPress + MySQL pair. All deploy via `railway up`. Picked because Railway is the only PaaS where the full Origin topology ships in a few clicks and CLI commands. **Wire-it-yourself: ~16 hrs.**

**Postgres (app database).** Admin auth, leads, audit log, announcements, site-settings CRUD, CMS content overrides, rate-limit counters, session storage. 26 tables. Migrations live in `src/lib/migrations.ts`. Auto-injected into the Next.js service via `DATABASE_URL`. The kit uses the `pg` driver directly (no ORM) so the agents reason about real SQL. **Wire-it-yourself: ~24 hrs.**

**MySQL (WP database).** Stores the WordPress install. Pre-attached via Railway's official WP template. WP only runs cleanly on MySQL. **Wire-it-yourself: ~4 hrs.**

**Cloudflare R2 (object storage).** Every uploaded image, every WP-uploaded media file, every Atelier asset, every WebP variant, every OG image. Public-bucket setup so files serve from a `pub-<hash>.r2.dev` subdomain. Picked because R2 has zero egress fees (S3 is $0.09/GB outbound; on a busy image-heavy site, the saving compounds across projects). S3-compatible API so the SDK is the same. **Wire-it-yourself: ~16 hrs.**

**Resend (transactional email).** Every transactional email: lead-magnet delivery, contact form notifications, admin password reset, webhook receipts. Picked because it has the cleanest DX of any transactional email service, free tier covers 3,000 emails/month, and the dashboard is built for humans. Postmark is good but ~2x the price; SES is cheaper at scale but the deliverability tuning will eat 8 hours of your life. **Wire-it-yourself: ~11 hrs.**

**Gemini Nano Banana Pro (image generation).** Covers, OG images, hero images, blog featured images, section backgrounds, every Atelier composition. Picked because prompt fidelity for typography is significantly better than GPT-Image-1 for the kind of cover work Origin needs. 4K renders at $0.03 to $0.12 per image. **Wire-it-yourself: ~13 hrs.**

**Brave Search + AI Grounding (research and fact-check).** Powers `scripts/fact-check.js`, the SEO Expert's keyword research, the Copywriter's competitor scans. Picked because Brave has a real API with a real free tier. Google does not. The AI Grounding endpoint returns a synthesis with citations. **Wire-it-yourself: ~6 hrs.**

**Total wiring tax**: 16 + 24 + 16 + 24 + 4 + 16 + 11 + 13 + 6 = **130 hours**. That is the lower-middle of the 80-to-150 band on my Google Sheet. Origin starts you at hour zero of the build proper, with all 130 paid down.

---

## Part 3, The 12 Claude Code Agents

![The 12 agents map: 8 structural agents on top, 4 content agents rewritten by /discovery on bottom](embedded-visuals/embedded-2.jpg)

The kit ships 12 agents in `.claude/agents/`. They live in two layers.

The first layer is **structural**: 8 agents whose responsibilities do not change between projects. They handle the same kinds of tasks (database migrations, performance audits, page coordination) regardless of whether you are building a bakery website or a SaaS landing. Their `## Permanent Foundation` sections define how they work; their `## PROJECT CONTEXT` sections get filled in by `/discovery` with project-specific notes (your domain, your team roster, your compliance requirements) but the core methodology is constant.

The second layer is **content**: 4 agents whose entire personality changes per project. The Designer who works on a bakery site and the Designer who works on a B2B SaaS site are different people, with different tastes, different references, different visual vocabularies. `/discovery` rewrites these 4 agent files end-to-end for your project.

### The 8 structural agents

**1. Productizer (Mags Holloway).** Mags runs `/discovery`. She reads everything you drop in `brand-intake/`, asks one gap question at a time, and writes the full project configuration: `brand.template.json`, all 12 agent `## PROJECT CONTEXT` sections, `BRAND-GUIDELINES.md`, `PROJECT-PLAN.md`, and the first entry in `PROJECT-LOG.md`. She also maintains the kit itself when you want to add a new agent or restructure a phase. Call her with `/discovery` or "act as Mags."

**2. Creative Director.** The orchestrator. Every multi-agent task routes through her. She writes the page brief before any other agent touches a page, sequences specialist contributions, and is the final quality gate. Nothing ships without her sign-off. Call her when a task touches more than one domain or when you need a phase-gate review.

**3. Developer.** Every line of `.tsx`, every `.css` file, every API route, every admin page, every Railway deploy command. She implements what the Designer specifies, the copy the Copywriter writes, and the images the Gemini Artist generates. She does not write copy or design layouts. Call her when there is something to build.

**4. Backend Architect.** The admin dashboard. Auth, role structure, settings CRUD, content tables, lead management, media library, analytics. Also any external platform integration: payment processor, booking system, CRM. Call her when you need a new admin page, a new auth flow, or a new third-party integration.

**5. Database Architect.** The 26 migrations in `src/lib/migrations.ts`. Schema design, table relationships, indexes, seed data, lead-capture API. Also adds project-specific tables (migration 027+) when you need them. Call her when a new lead magnet needs schema, when you need a query optimized, or when migrations need to run on a new environment.

**6. Performance Engineer.** Core Web Vitals. Image optimization (WebP conversion, responsive sizes, srcset), CDN config, bundle analysis, lazy-loading audits, Lighthouse passes. The kit ships with an `optimization` pipeline that processes every image in `media/` and writes WebP variants to `media-optimized/` on R2. Call her after every image batch and before launch.

**7. Page Coordinator.** Page-level QA. After a page is built, she runs a 7-step audit: critical issues, design alignment, copy compliance, SEO completeness, internal linking, accessibility, and polish. She proposes fixes; you approve them. Nothing changes without your sign-off. Call her after every page is built and again during the pre-launch QA pass.

**8. SEO Expert.** Schema markup, meta tags, internal linking, sitemap, AEO and GEO patterns, FAQ structured data, LocalBusiness markup if applicable. Owns `keyword-map.md` (one primary keyword per page, zero cannibalization). Audits H-tags only. Display headlines and body copy belong to the Copywriter. Call her for the keyword map, the page-level SEO audits, and the full-site pre-launch audit.

### The 4 content agents

**9. Designer.** The visual direction. Color palette, typography, photography style, section rhythm, layout. Writes the master `Design-Standards.md` document that the Developer implements from. After `/discovery`, this agent is rewritten with a persona, taste, and references that match your project. A bakery Designer has a different visual vocabulary than a SaaS Designer.

**10. Copywriter.** All page copy. Voice calibration, headlines, body copy, FAQ answers, email sequences, CTAs. After `/discovery`, this agent is rewritten with your audience, your voice profile, your brand-specific banned words, and your domain expertise. The voice-calibration exercise (4 rounds of 50 options) runs once per project before any copy is written.

**11. Gemini Artist.** All image prompts. Brand-specific palette, lighting, style, photography vs illustration rules, Atelier intake. After `/discovery`, this agent is rewritten with your 5-token color palette, your visual style, and your domain-specific image guardrails (e.g. "no identifiable faces," "no clinical settings").

**12. Lead Magnet Strategist.** The strategy spec for every approved lead magnet on the site. Tool type, interaction flow, email-gate placement, data capture schema, Day-0-through-Day-10 email sequence. After `/discovery`, this agent is rewritten with the approved magnets for your project, the audience pain points in detail, and the conversion flow.

### How the layers cooperate

When you start a build session, Claude Code reads `CLAUDE.md` and routes the incoming question to the right agent. If the question touches a single domain, that agent answers in their voice. If the question touches more than one, the Creative Director takes over, breaks the question into its parts, names the specialists, sequences them, and approves the combined output.

Example: "build the homepage hero section."

- Creative Director receives the request, names the agents needed.
- SEO Expert provides the primary keyword for the hero.
- Copywriter writes the H1 (SEO heading), the display headline, the body, and the CTA.
- Designer specs the layout (background variant, image placement, button style).
- Gemini Artist generates the hero image.
- Performance Engineer optimizes the image and uploads to R2.
- Developer implements the page.
- Page Coordinator audits the result.
- Creative Director signs off.

That sequence runs in one Claude Code session, with the agents passing context through the conversation. You drive the conversation. They do the work.

---

## Part 4, The Models Used and Why

![Model routing: which agents call Sonnet, Haiku, Gemini, and Brave Search](embedded-visuals/embedded-3.jpg)

Origin uses four models or services in the agent runtime, and three more in the broader stack. Here is the full picture.

### Claude (Sonnet 4.6 + Haiku 4.5 routing)

This is the agent runtime. Every agent in `.claude/agents/` runs on Claude. The kit assumes Claude Sonnet 4.6 (or better) for the main agent work and Claude Haiku 4.5 for high-volume routing decisions.

Why Sonnet for planning and judgement: every agent task that requires the model to read a 4,000-token brief, hold the context of 3 to 5 other files in working memory, and produce a structured output (a page brief, a copy spec, a Design-Standards document) needs the reasoning depth of Sonnet. Haiku is faster but the multi-file synthesis quality is materially weaker.

Why Haiku for routing: when Claude Code is deciding which agent to invoke for an incoming question, that decision is a small classification task on a short input. Haiku at ~5x the speed and ~10x the cost reduction is the right pick. The kit's `.claude/settings.json` allowlist is structured so Haiku handles the routing layer and Sonnet handles the agent layer.

Approximate cost per project: zero to about $50 for the first build. A medium build (8 to 10 pages, 2 lead magnets, full admin dashboard) lands around $25 to $40 in Claude costs. The cost is dominated by the page-build sessions and the voice-calibration exercise; everything else is rounding error.

### Gemini Nano Banana Pro (image generation)

The image model. Used by `scripts/generate-images.js`, `scripts/generate-og-images.js`, the Atelier subsystem, and the Gemini Artist agent's prompt-render workflow.

What it generates: covers, OG images, hero images, section backgrounds, blog featured images, Atelier compositions (cinematic 21:9 backdrops with chroma-key transparency), sprite cutouts, and breakout-card compositions.

Why it beats GPT-Image-1 for the kit's needs:

- **Prompt fidelity for typography.** The kit needs covers with the FREE PLAYBOOK pill, the headline, the subtitle, and the wordmark all rendered exactly. Gemini hits this on the first or second generation; GPT-Image-1 needs 3 to 5 attempts and often misspells short words.
- **Consistent styling across a batch.** When you ship a 6-image embedded set with the same brand palette, Gemini holds the palette across all 6. GPT-Image-1 drifts.
- **Per-image cost.** $0.03 to $0.12 at the kit's typical resolutions, cheaper than GPT-Image-1 at the same render quality.

Imagen 3 has comparable quality but worse prompt-following for typographic compositions. Midjourney is best-in-class aesthetic but has no production API for programmatic batch.

### Brave Search + AI Grounding

Brave shows up in three places in the agent flow: SEO research (the SEO Expert pulls the SERP shape for a target keyword), content fact-check (the Copywriter calls `scripts/fact-check.js` before any statistic ships), and competitor scans (the Creative Director inventories competitor architecture). Picked because Google has no real public search API and Bing's DX is rougher. Brave's AI Grounding endpoint returns a synthesis with citations.

### Cost stack (first month, medium-sized project)

| Service | Pricing model | First-month estimate |
|---|---|---|
| Claude (Sonnet + Haiku, agent runtime) | Per token | $25 to $40 |
| Gemini Nano Banana Pro (images, ~120 images) | $0.03 to $0.12 per image | $5 to $15 |
| Brave Search + AI Grounding | Free tier covers most | $0 to $5 |
| Railway (4 services, low traffic) | Per-second compute | $20 to $40 |
| Cloudflare R2 (storage + zero egress) | Storage + ops | $1 to $5 |
| Resend (free tier + paid if over 3K) | First 3K free | $0 to $20 |
| WordPress license | n/a, open source | $0 |
| **Total month 1** | | **$51 to $125** |

The number is small because the kit is structured to use generous free tiers wherever they exist. As traffic grows, Railway and Resend climb first; R2 climbs slowest.

![Cost stack month 1: per-service pricing model and dollar range for a medium project](embedded-visuals/embedded-5.jpg)

---

## Part 5, The /discovery Slash Command

`/discovery` is the most important command in the kit. It is the bridge between the empty template repo and a fully configured project where every agent knows what they are building.

### What it actually does

`/discovery` runs a 5-phase brand intake driven by Mags Holloway, the Productizer agent. The output is a fully configured project: `brand.template.json` filled in, all 12 agents rewritten with project-specific personas in their `## PROJECT CONTEXT` sections, `BRAND-GUIDELINES.md` written from scratch, `PROJECT-PLAN.md` with every build task assigned to an agent, and the first entry in `PROJECT-LOG.md` recording that discovery is done.

The 5 phases:

**Phase 0, asset check.** Mags asks if you have any existing brand materials (logo, style guide, website URL, competitor URLs, pricing sheet). If you do, she asks you to drop them in `brand-intake/` before starting. If you do not, she builds from scratch.

**Phase 1, asset processing.** Mags reads everything in `brand-intake/`. She extracts what is known: business name, services, pricing, brand colors, voice signals, audience signals. She produces a "What We Know" summary so you can confirm she read the assets correctly.

**Phase 2, targeted gap interview.** Mags asks one question at a time, only the questions that could not be answered from the assets. She is calm and methodical. She does not stack five questions into one message. If you do not know the answer, you say "TBD" and she marks the field `<<TBD>>` and comes back to it later.

**Phase 3, full output.** Mags writes everything: `brand.template.json`, the 12 agent `## PROJECT CONTEXT` sections, `BRAND-GUIDELINES.md`, the `atelier/docs/01-BRAND-INTAKE.md`, `src/lib/config.ts`, `content.ts`, `locations.ts`. She updates `CLAUDE.md`'s Project State section.

**Phase 4, architecture handoff.** Mags writes `PROJECT-PLAN.md` (every build task, every quality bar, every agent assignment) and the first entry in `PROJECT-LOG.md`. She creates Claude Code tasks via TaskCreate. She hands off to the Creative Director for the architecture phase.

### The 17-section knowledge base

`brand.template.json` is the most-read file in the project. It captures 17 sections of project truth:

1. Brand identity (name, industry, website, tagline, phone, email)
2. Description (one paragraph of what the business is)
3. Custom instructions (the long-form brand rules block)
4. Voice profile (personality traits, dos and don'ts, tone sliders, forbidden words)
5. Products (each one with name, category, tagline, features, benefits, pricing)
6. Audience (segments, demographics, psychographics, pain points, objections)
7. Visual identity (5-token color palette, typography, image direction)
8. Location (address, hours, service area; deleted for online-only businesses)
9. Social (handles for each platform)
10. Competitors (each with name, URL, positioning, differentiators)
11. CTAs (primary, secondary, philosophy)
12. Business model (archetype, revenue model, transaction type, conversion goal)
13. SEO targets (primary keyword themes, schema types appropriate for the domain)
14. Lead magnets (approved magnets for the project)
15. Email sequence themes (Day 0 through Day 14 themes per magnet)
16. Compliance notes (regulated industries, brand compliance rules)
17. Founder/team context (E-E-A-T credentials, named experts)

Every content agent reads this file before producing anything. Every structural agent reads it for project-specific overrides on top of their permanent foundation.

### The agent rewrite step

The 4 content agents (Designer, Copywriter, Gemini Artist, Lead Magnet Strategist) start as templates. Their `## PROJECT CONTEXT` sections are blank in the kit. After `/discovery`, those sections are full agent personas: a name, a credential block, an experience paragraph, a personality paragraph, and the project-specific knowledge that agent needs to do their job (the brand palette, the audience, the forbidden words, the lead magnets).

This rewrite is what makes the kit feel different from generic Claude Code on the same stack. When you call the Copywriter for a hero headline on a bakery site, you get bakery copy from a person who knows the audience, the voice, the offer. You do not get a generic "Welcome to our amazing new bakery" headline.

### A walked-through example

You run `/discovery` for a hypothetical agency, North Beam Studio. You drop their website URL, logo, and service-pricing PDF into `brand-intake/`. Mags reads the assets, extracts the knowns (name, domain, industry, services, pricing, team), and produces a "What We Know" summary. You confirm.

She asks gap questions, one at a time: who is the ideal client, what is the current conversion goal, do you have an existing voice document, what 3 brands' visual work do you admire, are there project-specific banned words. After 12 to 18 questions, she has enough.

She writes `brand.template.json` with all 17 sections filled in. She rewrites the Designer as Hadley Park, a brand-design veteran with a moody-editorial aesthetic. She rewrites the Copywriter as Sam Vance, a journalism-school-trained writer with a clean declarative voice. She fills the Gemini Artist with Hadley's palette and the Lead Magnet Strategist with North Beam's two approved magnets. She writes `BRAND-GUIDELINES.md` and `PROJECT-PLAN.md`, then hands off to the Creative Director.

You are ready to build. The agents know who they are, who they are building for, what voice to write in, and what the offer is.

---

## Part 6, The Atelier Image Subsystem

![The Atelier pipeline: 6 stages from BrandConfig to R2 upload](embedded-visuals/embedded-4.jpg)

Atelier is the kit's expert system for production-grade image work. Most prompt-to-image scripts handle the simple cases (a hero photo, a blog header, an OG card). Atelier handles the cases the simple path cannot.

### Why Atelier is a moat

Four properties make Atelier different from a wrapper around the Gemini API:

**1. Chroma key for organic transparent edges.** When you generate an image on a green-screen background, the post-processing pipeline removes the green and produces a PNG with a transparent background. The clever part: you can have scene elements (rope, roots, cobblestones, broken glass) extending into the image with the green showing through them, which gives you organic transparent edges instead of a rectangular cutout. This is what makes a 21:9 cinematic backdrop look like it belongs on the page instead of looking like a photo someone slapped on top.

**2. Breakout-card compositions.** Atelier ships a React card pattern where a sprite (a brand-specific object cut out on transparent background) extends past the card boundary on one corner. This is the visual move that makes a card look hand-designed instead of templated. The kit codifies the geometry so you do not have to re-derive it on every project.

**3. Multi-variant outputs.** Every Atelier asset produces a full set of derived files: WebP at 4 responsive sizes (640w, 1024w, 1536w, 2048w) for the `srcset`, an OG crop (1200x630), an optional vignette version, an optional bottom-gradient version. All written in one pipeline, all uploaded to R2 in one call.

**4. R2 upload pipeline.** The asset hits R2 with the right path, the right cache headers, the right content-type, and the right public URL written into a manifest file you can import into your code.

The combined value of these four is enough that you could lift the `atelier/` folder out of the kit and ship it as a standalone $500 product. It is bundled in Origin because every site you build benefits from it.

### When to use Atelier vs the simple path

**Use the simple path (`scripts/generate-images.js`) when:**
- You need a single hero photo with no transparency requirements.
- You need a blog header that works as a rectangular image.
- You need an OG card for a specific page.
- The image is decorative, not load-bearing.

**Use Atelier when:**
- You need a cinematic 21:9 backdrop for a hero or section background.
- You need a sprite that extends past a card boundary.
- You need transparent-edge backdrops where scene elements (rope, roots, etc.) leave organic gaps.
- You are building a featured product or service card with a visual identity that needs to stand out from the rest of the site.
- You are working on a brand where the imagery itself is the differentiator.

The simple path takes 30 seconds per image. Atelier takes 10 to 20 minutes per asset (most of that is post-processing wait time). Use the simple path by default; switch to Atelier when the visual stakes warrant it.

### The norse-escape-room worked example

`atelier/examples/norse-escape-room/` is a fully filled-in BrandConfig and runner script for a hypothetical Norse-mythology escape room. It is the reference for what "discovery has run, brand intake is filled in, ready to generate" looks like.

Open the folder and you see:
- `brand-config.ts`: every field populated with the escape-room brand (color palette, lighting style, sprite subjects, edge elements).
- `run-norse-assets.ts`: the runner that calls Atelier with the config.
- `chroma-key-norse.ts`: the chroma-key wrapper that processes the green-screen output.
- `composite-card-norse.tsx`: the React card component that uses the resulting sprite as a breakout element.
- `prompts.md`: the actual Gemini prompts that produced the assets, kept for reproducibility.

The folder is the answer to "what does a real Atelier project look like." Copy the structure, swap the brand inputs, and you have a working pipeline for any vertical.

### How Atelier composes with the rest of the kit

Atelier is fully self-contained. It has its own `package.json`, its own docs in `atelier/docs/`, its own `src/`, its own examples. You can lift the `atelier/` folder out of Origin and drop it into a different project without untangling it from anything in the parent repo.

Inside Origin, Atelier is invoked by the Gemini Artist agent for any image task that needs the Atelier capabilities. The agent reads the Atelier README first (this is in the agent's instructions), then writes the BrandConfig and prompt, then runs the pipeline. The Performance Engineer takes the output and runs it through the optimization pass before final R2 upload.

---

## Part 7, The 5-Step Launch (Friday to Sunday)

![Friday to Sunday launch calendar: 3 days x 4 time slots showing what happens when](embedded-visuals/embedded-6.jpg)

The kit is built around a weekend launch. Two and a half days from clone to live site. Time blocks below are the actual plan, not aspirational fluff.

### Friday evening (2 hours): clone and install

**6:00 PM, clone the repo.**
```
gh repo clone AI-BrandFactory/claude-code-site-pro-kit my-project
cd my-project
git remote remove origin
git init
gh repo create my-project --private
```

Then `npm install`, `cp .env.example .env.local`, and skim the variables (do not fill yet). Install the Railway CLI (`npm i -g @railway/cli`, then `railway login`), `railway init`. Sign up for Cloudflare R2, Resend, Google AI Studio, and Brave Search; note each API key. Drop your brand assets (logo, website URL in a `.txt`, style guide PDF, pricing sheet, competitor URLs) into `brand-intake/`. Bed.

You have not run `/discovery` yet. That is on purpose. Do it tomorrow morning, fresh.

### Saturday morning (3 hours): /discovery and brand intake

Open Claude Code, type `/discovery`. Mags greets you, lists what she found in `brand-intake/`, produces the "What We Know" summary. You confirm. Then 12 to 24 gap questions, one at a time. Answer honestly. If you do not know, say "TBD" and she marks it for later.

When the interview is done, Mags writes everything: `brand.template.json`, all 12 agent files, `BRAND-GUIDELINES.md`, `PROJECT-PLAN.md`, the first `PROJECT-LOG.md` entry, and creates the Claude Code tasks.

End the morning with voice calibration:
```
Act as [Copywriter name from PROJECT CONTEXT]. Run the voice calibration exercise.
```
4 rounds of 50 options. Output goes to `docs/brand/VOICE-CALIBRATION.md`. Do not skip this. Skipped voice calibration produces generic copy.

### Saturday afternoon (3 hours): Railway provision

Provision Postgres (`railway add --plugin postgresql`); the `DATABASE_URL` auto-injects. Add the WordPress + MySQL service from Railway's official WP template (one move adds both). Add the redirect-service and the webhook worker as separate services with `railway add` and `railway up`.

Then fill every `<<TOKEN>>` in `.env.local` with the real values: R2 credentials, Resend API key, Gemini API key, Brave API key. Generate `REVALIDATION_SECRET`, `AUTH_SECRET`, and `WEBHOOK_SIGNING_SECRET` with `openssl rand -base64 48`. Set `ADMIN_INITIAL_EMAIL` and `ADMIN_INITIAL_PASSWORD`. Push every variable to Railway via `railway variables set` or the dashboard.

### Saturday evening (2 hours): WordPress setup

Open the `*.up.railway.app/wp-admin` URL, run the WP install wizard. Install two plugins: Advanced Media Offloader (pushes uploads to R2) and Code Snippets (hosts the revalidation hook). Configure Advanced Media Offloader with your R2 endpoint, keys, and bucket; test the connection by uploading an image.

Copy the PHP snippet from `wordpress/revalidation-hook.php`, paste it into Code Snippets, replace the URL and secret tokens with your real values, activate the snippet. Then deindex the WP backend: Settings -> Reading -> "Discourage search engines from indexing this site."

### Sunday morning (2 hours): deploy

Run `railway run npm run db:migrate` to create all 26 tables and seed the admin user. Run `npm run build` locally one more time. If the build passes, `railway up`. Watch the logs.

Smoke test the deploy: log into `/admin/login`, hit `/blog` (publish a test post on WP first if needed), submit the contact form, POST a test lead via the API. If all four work, the deploy is good.

### Sunday afternoon (3 to 5 hours): images, content, ship

Generate the homepage hero (`node scripts/generate-homepage-hero.js` for a simple version, or call the Gemini Artist agent for an elaborate composition). Generate OG images (`node scripts/generate-og-images.js`). Run image optimization and upload to R2.

Call the Copywriter for the homepage copy, hand it to the Developer to implement. Then soft launch: post the URL to your project group, your newsletter, your founders' Slack. See what breaks. Fix it. Ship the next page tomorrow.

By Sunday evening you have a live production site with working admin, blog, forms, email, and a finished homepage. The remaining pages get built on weekday evenings, one at a time, with the agents driving each one.

---

## Part 8, Common Pitfalls and What Origin Does Not Solve

Every kit has sharp edges. Here is the honest list.

### Pitfalls

**1. The WordPress revalidation hook misconfig.** Most common failure. The PHP snippet in `wordpress/revalidation-hook.php` POSTs to your Next.js webhook on every post save. If the URL is wrong, the secret does not match, or the WP server cannot reach the Next.js domain, posts publish on WP but never appear on the Next.js site. Fix: verify the URL and secret in Code Snippets, publish a test post, watch the Next.js logs for the incoming POST.

**2. R2 CORS issues.** When the front-end tries to load an image from R2 and the browser blocks it, the bucket's CORS policy does not allow your domain. Fix: in Cloudflare -> R2 -> bucket -> CORS, add your front-end domain to `AllowedOrigins`. For dev, also add `localhost:3000`.

**3. Railway env-var typos.** The kit has about 25 env vars. One typo and a piece of the stack stops working. Fix: open the Railway dashboard side by side with `.env.local` and visually diff every name and value.

**4. brand.template.json placeholders left as `<<TOKEN>>`.** During discovery, Mags marks unknown answers as `<<TBD>>` and intends to come back. If you do not, the agents read `<<TBD>>` as the actual brand name. Fix: `grep -r "<<" --include="*.ts" --include="*.tsx" --include="*.json" .` before launch and replace every match.

**5. Agent context drift after 50+ messages.** Long Claude Code sessions drift from the original intent. After about 50 messages, the agent mixes up which file it was editing or which task it was on. Fix: end the session, start a new one, remind the agent of the current task at the top. This is why `PROJECT-LOG.md` exists.

**6. Discovery skipped or rushed.** The single biggest failure mode. If you skip `/discovery`, the agents have no project context and every page comes out generic. Fix: run `/discovery` properly. The 3 hours saves 30 hours of revisions later.

**7. Voice calibration skipped.** The Copywriter has a 4-round, 200-option voice calibration exercise that runs once per project before any copy is written. Skip it and the Copywriter writes generic. Fix: run it before the first page copy.

**8. Building pages before running migrations.** The kit's pages read from the database via `cms.ts`. If migrations have not run, pages 500 on first render. Fix: `railway run npm run db:migrate` before any deploy.

### What Origin does not solve

- **Payments.** No Stripe integration. Most projects launch without payments and add them later.
- **Full user auth.** Basic admin only. For end-user accounts (signup, login, password reset for visitors), wire NextAuth on top of the Postgres schema.
- **Analytics.** No GA4, Plausible, or PostHog baked in. Pick what fits your stack and wire it. Plausible takes about 4 lines of code in the layout.
- **Content strategy.** The agents execute on a strategy; they do not write one. You bring the offer, the audience, the differentiation, the magnet ideas.
- **SEO content writing.** The SEO Expert audits and the Copywriter drafts, but neither writes 60 blog posts on autopilot. The kit assumes one thoughtful post a week and that the front-end SEO architecture does the heavy lifting early.
- **Custom designs that depart from the system.** The design system is opinionated. Better to fork the kit and customize the system once than to override it on every page.
- **Multi-language sites, booking embeds, paywalls.** None ship. Plan extra time for each if your business model needs them.

### Where to extend

The kit is designed to be extended, not protected. Three common patterns: drop a new agent file in `.claude/agents/` and add it to the routing table in `CLAUDE.md`; add a new lead magnet type via the Lead Magnet Strategist + Database Architect + Developer trio; or lift the self-contained `atelier/` folder into a different project entirely.

That is the kit. The repo is at [github.com/AI-BrandFactory/claude-code-site-pro-kit](https://github.com/AI-BrandFactory/claude-code-site-pro-kit). Clone it. Open `KIT-README.md`. Run `/discovery`. Ship by Sunday.

---

## A note from the builder

I built Origin because I was tired of starting every project from a blank `npx create-next-app`. I had the same wiring decisions in 6 different repos, the same R2 CORS rules in 4 of them, the same WordPress revalidation hook in 3 of them, and the same admin dashboard rebuilt from scratch in every one. The kit is what I wish I had on the first project.

The agents are the second half of the bet. Claude Code is good enough now that a 12-agent team really can drive a build end-to-end if you give them a real stack and real briefs. The first time I shipped a site this way (start to live in a weekend, no manual coding beyond pasting commands) was the moment I knew the kit was worth open-sourcing.

If you ship something with it, send me the URL. I want to see what gets built.

> **More like this at AI BrandFactory.** If this playbook helped, the rest of the library at [aibrandfactory.com](https://www.aibrandfactory.com) is built the same way: opinionated, tactical, and built by someone who actually shipped the thing first.

---

## Built by AI BrandFactory

This playbook is part of AI BrandFactory's open toolkit. Production-grade systems, frameworks, and templates for founders, agency operators, marketers, and developers shipping AI-powered businesses in 2026.

### What else is in the library

50+ playbooks across content, copy, ads, SaaS, agency operations, AI systems, and more. All free, all production-grade, all packaged for solo operators.

Browse the full set: [**files.aibrandfactory.com/playbooks**](https://files.aibrandfactory.com/playbooks)

### What we built it for

We ship lead magnets that beginners can use and pros can adapt. Every playbook in the library follows the same standards: no AI fluff, no consultancy speak, real source attribution, working code or templates where applicable, and beginner-friendly explanations layered with operator-grade depth.

### How to use this

- Read it through once
- Pick the 1 to 2 things that apply to your project right now
- Ship them this week
- Come back for the next layer when you are ready

### License

Free to use with attribution. Adapt freely. Cite back to AI BrandFactory when you publish, train, or remix.

### Stay in touch

[**aibrandfactory.com**](https://www.aibrandfactory.com) for new playbooks every week.

[**github.com/AI-BrandFactory**](https://github.com/AI-BrandFactory) for the open-source repos.

Questions, feedback, or you have shipped something cool with this? [**piyush@winmassiveimpact.com**](mailto:piyush@winmassiveimpact.com).

---

*Built with care by the AI BrandFactory team.*
