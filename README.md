### Hi, I'm Jan 👋

Finishing my degree in Financial Mathematics at the Faculty of Mathematics and Physics, University of Ljubljana. For the last year I have been building AI automations and products for real clients, end to end: from the first conversation with the client to production.

I work with Claude Code every day. I give it real systems to work on, guarded by hooks and permissions that keep it away from production. I treat prompts as versioned code with golden sets and holdouts. Changes reach production through shadow runs before they go live.

## Projects

**[Skupni lov](https://github.com/jan-maradin/lovska-aplikacija)**: offline-first app for organised hunts

A hunting club plans a driven hunt on a LiDAR terrain map: stands, invitations, a draw for stand assignments, the route of every beater. On the day, each hunter has their stand, their neighbours and the way there on the phone, with no signal in the forest. I hunt, so this is my own problem.

`React` `TypeScript` `Supabase (PostGIS, RLS)` `PWA / IndexedDB` `three.js` `Python LiDAR pipeline` `Cloudflare`

**[leadgen](https://github.com/jan-maradin/leadgen-case-study)**: evidence-first B2B lead discovery 

Finds companies with a fresh reason to buy, backs every claim with a source and a verbatim quote, and drafts a first email that a human approves. Built for PrTronic (industrial displays, LED).

Pilot results:
- 224/225 profile claims correct in a manual review;
- trigger radar 95 % precise at $0.075 per trigger;
- 300+ tests, and evals with a frozen holdout.

`Python` `Next.js` `Supabase` `xAI Grok` `evals`

**[Car Alliance case study](https://github.com/jan-maradin/caralliance-case-study)**: AI email operations and price monitoring

LLM-driven handling of a car rental company's inbox, with human approval and a read-only production booking system. The first version has been in production since April 2026. The rebuilt v2 ran in shadow on the real inbox: it made 85 decisions, and 99 % of the human-reviewed ones were correct, with 0 wrong. It also includes hourly competitor price monitoring across 42 locations with a Looker Studio dashboard. Built in a team of two.

`n8n` `LLM classification` `Postgres` `Looker Studio`
