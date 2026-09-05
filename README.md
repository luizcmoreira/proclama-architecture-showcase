# Proclama: architecture notes

Proclama is a SaaS product I built that turns a church's weekly sermon into a week of
social media content: posts, carousel, devotional, video script, while keeping the
output faithful to that specific church's theology and voice. It's live at
[useproclama.com.br](https://www.useproclama.com.br/landing).

This repo isn't the product source (that's closed, it's a paying product). It's the
architecture writeup, the kind of thing I'd walk through in an interview.

## The problem

Church staff who handle social media are usually volunteers with no design or writing
background, working from a sermon transcript or their own notes. Generic AI tools
produce content that's either theologically generic or, worse, occasionally wrong about
specifics (a paraphrased Bible verse, an author quote that doesn't check out). For a
church, that's not a minor bug. It's a trust problem.

So the product constraint that shaped everything else: **the AI never publishes
anything on its own**, and it's built to refuse rather than guess when it's not sure
about a citation. Every generated draft goes through a human review step before
anything goes out.

## Stack

- **Next.js 16 / React 19 / TypeScript**: App Router, PWA (installable on phones)
- **Supabase**: Postgres, Auth, Row Level Security for multi-tenant isolation
- **Anthropic Claude API**: text generation, behind an internal abstraction layer so the
  model/provider can change without touching product code
- **Google Vertex AI (Gemini)**: background image generation
- **Stripe**: subscription billing, multiple tiers, usage-based add-ons
- **Meta Graph API**: OAuth + direct publishing to Instagram
- **pg_cron / pg_net** (Supabase): scheduled jobs run from the database itself, no
  separate queue infra
- **Resend + Web Push**: email and native push notifications

## How content actually gets generated

```mermaid
flowchart LR
    A[Sermon text / theme] --> B[Church profile context]
    B --> C[Content generation layer]
    C --> D{Confident about\nevery factual claim?}
    D -- no --> E[Drop the claim, don't guess]
    D -- yes --> F[Draft: post / carousel / devotional]
    F --> G[Human review]
    G -- approved --> H[Scheduled / auto-published]
    G -- edits needed --> F
```

The "church profile context" is built during onboarding. Each church answers a short
set of questions that becomes a persistent context object (doctrinal leaning, tone,
things to avoid). Every generation call is scoped to that church's context, not a
generic prompt. That's the actual product differentiator, so I'm keeping the prompt
engineering itself out of this repo, but the shape of the pipeline is above.

## Scheduling model

Recurring events (Sunday service, Wednesday prayer meeting, etc.) don't get a draft
generated the moment they're created. A cron job computes the next occurrence for each
event and only generates a draft the day before it's needed. This keeps the review
queue small and relevant instead of dumping a month of drafts on day one.

```mermaid
flowchart TD
    A[pg_cron, hourly] --> B[/api/cron/pregenerate]
    B --> C[Which events happen tomorrow?]
    C --> D[Generate draft per event]
    D --> E[(posts table, status=draft)]
    A --> F[/api/cron/notify]
    F --> G{Plan tier}
    G -- manual plans --> H[Email/push: draft ready to review]
    G -- auto-publish plans --> I[Publish via Meta Graph API]
    I --> J[Email/push: it's live]
```

## Data isolation

Every table that holds church data has Row Level Security enabled: a church's data is
scoped at the database layer, not just filtered in application code. Feature access
(auto-publish, monthly AI image credits, number of connected Instagram accounts) is
resolved through one shared "effective plan" function, used identically by the UI, the
API routes, and the cron jobs, so there's no risk of the app and the background jobs
disagreeing about what a given subscription is allowed to do.

## A production incident worth mentioning

Checkout stopped working with no error visible to the user, just a spinner that never
resolved. The cause: the production environment held Stripe keys and price IDs that
actually belonged to two different Stripe accounts, a leftover sandbox account from
early development still wired into part of the config. Every field "looked" filled in,
so nothing failed loudly at startup. Two smaller gaps compounded it: a webhook endpoint
that had never been registered on the live account, and a public app URL environment
variable that had quietly gone missing during an earlier redeploy.

What made it findable was refusing to trust that "a value is set" means "it's the right
value." I reproduced the failure with a real, small, refundable live checkout session,
then traced every ID involved (price, product, webhook secret) back to which Stripe
account actually owned it. Fixed by pointing every reference at the same live account
and re-registering the webhook, then verified end to end with an actual paid session
before calling it done, not just a green build.

## What I'd highlight to a reviewer

- Provider-agnostic AI layer (swapped/added a second model provider without touching
  business logic)
- Multi-tenant Postgres with RLS as the actual security boundary, not an app-layer
  assumption
- Scheduled work driven from the database (pg_cron) instead of an external queue,
  which was the right tradeoff for this scale
- A product requirement ("never hallucinate a citation") that had to be enforced in the
  generation pipeline, not just described in a spec
- Debugging a "looks configured but isn't" production incident by verifying each piece
  against its actual source of truth instead of trusting that presence means correctness
