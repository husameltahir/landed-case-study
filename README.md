# Landed: case study

A live site for households deciding whether a move to the UAE pays, from the UK, the United States or elsewhere. Built solo and in open beta at **[landed.guide](https://www.landed.guide)**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/landed-dark.png">
  <img src="docs/landed-light.png" width="100%" alt="Landed's home page, showing what a UAE offer leaves a household each month after rent, the housing fee and school fees.">
</picture>

This repo is a case study, not the product's source. The code is private; [`samples/`](samples/) holds four short excerpts.

## The problem

A professional weighing a UAE offer wants to know whether the household will be better off. The answer sits across many sources. Take-home pay at home depends on tax bands, and for a US citizen some US tax is still due on a UAE salary. The UAE charges no income tax on salary, but rent is paid upfront, school fees are high, allowances may or may not be in the offer, and the move itself costs money.

Landed covers a move from the UK in full, the UAE side of a move from any country, and US federal tax for households moving from the United States.

## What it does

- **The Landed Check.** From salary, household, origin and target emirate, a report with a verdict, the money left each month after rent and school fees, and the months needed to repay the upfront cost of the move. It runs for UK and US households.
- **Salary and cost-of-living comparator.** UK take-home against a UAE package, and what is left each month on each side. Every input sits in the URL, so a shared link reproduces the result.
- **Move planner.** Around 20 to 28 dated tasks (documents, visas, housing, schools, banking) generated from the user's answers.
- **CV and LinkedIn tools.** A CV checker scored against UAE recruiter criteria, a CV rewriter and a LinkedIn profile optimiser.
- **Document analysis.** An employment contract, passport page or degree certificate (PDF or image) goes in; key fields and issues rated by severity come out.
- **More than 20 tools and 32 guides**, from an end-of-service gratuity calculator to a calculator for US tax on a UAE salary.
- **Voice assistant (in testing).** Answers relocation questions in English and Arabic from the site's guides and runs the salary comparison live. Configuration and test results: [bilingual-voice-agent](https://github.com/husameltahir/bilingual-voice-agent).

## Architecture

```mermaid
flowchart LR
  B["Browser"] --> N
  subgraph V["Vercel"]
    N["Next.js 16 App Router<br/>pages, route handlers,<br/>cron jobs"]
  end
  N --> S[("Supabase<br/>Postgres, auth,<br/>row-level security")]
  N --> C["Anthropic Claude API<br/>Zod-validated structured outputs,<br/>prompt caching, streaming"]
  N --> P["Stripe<br/>checkout, portal, webhooks"]
  N --> R["Resend<br/>transactional email"]
  N --> H["PostHog<br/>product analytics"]
  N --> E["Sentry<br/>errors and guard events"]
  N -.-> F["Firecrawl<br/>job and free-zone scraping"]
  F -.-> S
```

- The text generators call the SDK's `messages.parse()` or `messages.stream()` with a Zod schema as the output format, so responses arrive typed and validated. Long system prompts carry `cache_control` for prompt caching.
- All 23 Supabase tables have row-level security enabled.
- The Firecrawl routes (dashed) exist in the code but are not on a schedule today.

## Engineering practice

Counted on 1 December 2026:

- **564 pull requests** merged into `main`.
- **288 test files** (`find src -name "*.test.*" | wc -l`), run with Vitest.
- **CI on every code pull request:** type check, ESLint, the copy checks below and the tests; `npm audit`; a lint for SQL migrations and a block on editing migrations already applied.
- **Lint rules for style and sources.** One checker reads every string literal and JSX text through the TypeScript parser and fails on em dashes, en dashes and spaced hyphens. Another fails on credential claims the product cannot back. A test fails if a page writes source text inline instead of using the shared numbered footnotes.
- **Rate limiting.** A rolling one-hour window per user, or per salted hash of the IP address (raw IPs are never stored), with a separate limit for each costly route: 6 an hour for the report and 3 for a move plan. A site-wide ceiling stops AI runs at 200 in any 24 hours.
- **A number guard.** Every money figure, percentage and duration in a report's prose is checked against the figures the code calculated. A sentence quoting any other figure is removed before anyone sees it.
- **Feature flags for paid products.** Each paid product sells only when its own flag is exactly `"true"`, so a missing setting means off.

## Decisions I made and why

**How the verdict is set.** Early test runs found prose that disagreed with the calculator: a net gain of AED 174,600 where the sum was AED 137,600, and a "45%" rise that was 57%. Now the model writes sentences and code sets the rating from two money figures: what the household keeps each month compared with today, and whether that repays the upfront cost of the move within 60 months. If the model's rating differs, code templates replace its headline and summary, and the override is logged. An earlier rule also used a model-written score; it was removed in November 2026.

**Sources and dates for every figure.** Each dataset has a row with source, link, checked date and caveat, shown as numbered footnotes. When the salary benchmarks could not be sourced, they were removed, and the comparator asks for the user's own UAE salary instead of guessing.

**Skip builds that cannot change the app.** Each kept deployment stores about 47 MB against a 10 GB limit, and on one day 46 of 185 kept deployments had changed only docs or tooling. A build step now skips the build when every changed file is docs, tooling, a test or root-level Markdown. Any doubt (a first deployment, a git error) builds.

## Since November 2026

- **A second origin.** The Landed Check, the report, its emails and the number guard now work by origin. The United States went live on 19 November behind a flag, after a golden test fixed the UK output so it could not change.
- **US tax on a UAE salary.** A calculator for the federal tax still due after the foreign earned income and housing exclusions, with the IRS's 2026 figures.
- **A redesign of every page**, built behind a flag in about 30 pull requests and switched on 23 November. Colours and type are bound to roles in one place, in light and dark.

## Screenshots

Desktop captures from November 2026. Every screen uses fictional sample data.

| | |
| --- | --- |
| ![Salary comparator: a UK salary of £85,000 in London beside a UAE offer, with what each leaves a month](docs/screenshots/salary-comparator.png) | **Salary comparator.** UK take-home after tax and National Insurance against a UAE package, after rent and school fees, with a break-even UAE salary. |
| ![Two sample report summaries: a UK household that would keep AED 900 a month less in Dubai and a US household that would keep AED 26,400 a month more](docs/screenshots/decision-report.png) | **Report.** Two sample households, one from Leeds and one from the United States, with each month's figures at home and in Dubai. |
| ![The Move Plan page and the first step of its form](docs/screenshots/move-plan.png) | **Move plan.** The first step of the form. The plan is generated from the household's answers: visa route, UK tax exit, schools and what to do in what order. |

## Code samples

Trimmed excerpts; trims are marked `// ...`.

| File | Shows |
| --- | --- |
| [`01-structured-output.ts`](samples/01-structured-output.ts) | Claude output validated with Zod, prompt caching, fields owned by code |
| [`02-number-guard.ts`](samples/02-number-guard.ts) | The check on figures in generated text |
| [`03-salary-comparison.ts`](samples/03-salary-comparison.ts) | UK tax and National Insurance, and the monthly comparison |
| [`04-number-guard.test.ts`](samples/04-number-guard.test.ts) | The testing style, built from real failures |

## Status

Open beta with small traffic. The free tools are open to everyone; paid products sit behind the flags above.

---

© 2026 Husam El Tahir. All rights reserved. Shown for portfolio review only.
