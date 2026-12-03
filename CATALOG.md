# Victor Shulga GTM skill stack — catalog

Every public skill of the GTM-system methodology by [Victor Shulga](https://victorshulga.com) (Fractional CRO): **116 skills in 8 packs + Max**, 16 standalone skills. Generated 2026-12-03 from the repos themselves, so this page is always the current version — bookmark this link, not a copy.

## Start here: Max, the orchestrator

`max` — Max — the GTM-system copilot: the advisor that sits ABOVE Victor Shulga's skill stack and guides a person who downloaded the skill bundles.

```bash
npx skills add victor-shulga/max
```

Then in Claude: `/max`. Max asks where you are, routes you to the right pack and skill for your stage, and carries the install command of every pack below.

## Install everything: Max + all 8 packs

One command (macOS, Linux, WSL). Run it inside your working project, then restart Claude. Run it again to update.

```bash
for p in max gtm-strategy-skills marketing-engine-skills outbound-engine-skills sales-engine-skills content-engine-skills gtm-skills account-management-skills mcp-skills; do npx skills add victor-shulga/$p -y; done
```

Standalone skills are not included: install them from their section below.

## How to install (and update)

| You have | Do this | Updating later |
|---|---|---|
| a terminal | `npx skills add victor-shulga/<pack>` installs a whole pack; `npx skills add victor-shulga/<pack>/<path>` installs one skill (both commands are in the tables) | run the same command again |
| no terminal, Claude.ai or Claude Desktop | download the ZIP from the skill page (ZIP column) → Settings → Capabilities → Skills → Upload a skill | download and upload the ZIP again |
| no terminal, Claude Code | download the ZIP, unpack the folder into `~/.claude/skills/`, restart Claude | replace the folder |
| want everything at once | one ZIP with every pack: [victorshulga.com/stack](https://victorshulga.com/stack/) | download it again |

Skills that are not listed here are private to Viktor's own workspace and are run by him for you, not installed on your side.

## gtm-strategy-skills — strategy (28 skills)

Install the whole pack: `npx skills add victor-shulga/gtm-strategy-skills` · repo: https://github.com/victor-shulga/gtm-strategy-skills

Lost inside the pack? Run its orchestrator `gtm-run` first — it drives the other skills in order.

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `gtm-run` — orchestrator, start here | Orchestrate the full GTM strategy flow for an IT agency from a website URL (cold audit). | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-run` | — |
| `agency-materials-audit` | Двофазний аудит маркетингових матеріалів IT-агенції за стадіями зростання ($0 → $5M+ ARR). | `npx skills add victor-shulga/gtm-strategy-skills/skills/agency-materials-audit` | — |
| `capacity-plan` | Plan resource capacity — workload analysis and utilization forecasting. | `npx skills add victor-shulga/gtm-strategy-skills/skills/capacity-plan` | — |
| `competitor-finder` | Builds an evidence-backed competitor map for a B2B service company (agency, dev or IT outsourcing, AEC/BIM outsourcing, consultancy). | `npx skills add victor-shulga/gtm-strategy-skills/skills/competitor-finder` | — |
| `express-gtm-audit` | Express audit of a B2B service company's GTM system from public data only (site, cases, review platforms, LinkedIn, search, AI answers, DNS). | `npx skills add victor-shulga/gtm-strategy-skills/skills/express-gtm-audit` | — |
| `growth-planner` | Guided growth planning for a service business (agency, consultancy, fractional exec). | `npx skills add victor-shulga/gtm-strategy-skills/skills/growth-planner` | — |
| `gtm-action-plan` | Final step of the GTM flow and CHECKPOINT 3. Synthesize all prior artifacts into a 30-90-180 day action plan for an IT agency, derived from the diagnosed stage plus the… | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-action-plan` | — |
| `gtm-action-thinker` | Stress-tests any GTM idea for a B2B service company (agency, dev or IT outsourcing, AEC/BIM outsourcing, consultancy) before money goes into it. | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-action-thinker` | — |
| `gtm-audit` | Standalone GTM audit of a B2B service company on 23 weighted criteria in 4 blocks (Team 20% · Processes 30% · Data 25% · Interfaces 25%), maturity scale 0-4, band… | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-audit` | — |
| `gtm-buyer-journey` | Step 9 of the GTM flow. Map the buyer's journey for the chosen persona — stages from unaware to advocacy (unaware -> problem-aware -> solution-aware -> vendor… | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-buyer-journey` | — |
| `gtm-channels-plan` | Step 11 of the GTM flow. Recommend which lead-gen channels to go into, driven by the stage, the SMF gap (usually L), where the ICP/persona actually hangs out (from 03),… | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-channels-plan` | — |
| `gtm-competitor-gap` | Step 5 of the GTM flow (right after market sizing, BEFORE positioning and offers). | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-competitor-gap` | — |
| `gtm-docs-plan` | Step 12 of the GTM flow. Recommend which INTERNAL documents/playbooks to formalize, from the 47-docs-by-5-stages matrix (Doc 2), as a scored inventory (status, quality… | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-docs-plan` | — |
| `gtm-intake` | Step 1 of the GTM flow. Scrape an IT agency website (cold audit) and produce a structured Company Snapshot — services, claims, positioning, proof and case studies,… | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-intake` | — |
| `gtm-market-icp-persona` | Step 3 of the GTM flow and CHECKPOINT 2 (Market -> ICP -> Persona). Build the ICP top-down in three levels for an IT agency cold-audit — first propose the 3 best target… | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-market-icp-persona` | — |
| `gtm-market-sizing` | Step 4 of the GTM flow. Size the market the client chose in step 3 using Viktor's TAM-SAM-SOM framework — computed BOTH top-down (public market data, cut to the relevant… | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-market-sizing` | — |
| `gtm-materials-plan` | Step 10 of the GTM flow. Plan the marketing materials/content as a SCORED inventory mapped to the buyer journey — each asset gets a status (To-Do/In progress/Done), a… | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-materials-plan` | — |
| `gtm-offers` | Step 8 of the GTM flow. Turn the chosen market, ICP, tiers and VP into concrete offers — an offer ladder (hook/free -> entry/paid pilot -> core -> continuity) plus… | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-offers` | — |
| `gtm-positioning` | Step 6 of the GTM flow (after competitor+GAP, before value prop). Builds the agency's positioning from the whitespace found in step 05, gated by the agency's stage (0-4). | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-positioning` | — |
| `gtm-stage-diagnostic` | Step 2 of the GTM flow and CHECKPOINT 1. Diagnose an IT agency growth stage 0-5 from the Company Snapshot using the agency-path model, plus the Sales-Market-Fit lens (L,… | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-stage-diagnostic` | — |
| `gtm-value-prop` | Step 7 of the GTM flow (right after the positioning step 06, which it CONSUMES — anchor/enemy/category/statement come from 06, not reinvented here). | `npx skills add victor-shulga/gtm-strategy-skills/skills/gtm-value-prop` | — |
| `market-research-edp` | Researches a vertical or segment for a B2B service company (agency, dev or IT outsourcing, AEC/BIM outsourcing, consultancy) and finds its existential data points: facts… | `npx skills add victor-shulga/gtm-strategy-skills/skills/market-research-edp` | — |
| `persona-insights-analysis` | Turns discovery and sales call transcripts of a B2B service company (agency, dev or IT outsourcing, AEC/BIM outsourcing, consultancy) into a persona report built only on… | `npx skills add victor-shulga/gtm-strategy-skills/skills/persona-insights-analysis` | — |
| `revenue-forecast-writer` | Builds and writes the revenue forecast for a B2B service company. Counts it twice (top-down from the target, bottom-up from real capacity), names the gap between the two… | `npx skills add victor-shulga/gtm-strategy-skills/skills/revenue-forecast-writer` | — |
| `risk-assessment` | Identify, assess, and mitigate operational risks. Trigger with «what are the risks», «risk assessment», «risk register», «what could go wrong», or when the user is… | `npx skills add victor-shulga/gtm-strategy-skills/skills/risk-assessment` | — |
| `sales-hiring-brief` | Turns a role gap into a hiring package for a B2B service company: a role brief (why the role exists, what it owns, what it does NOT own), a weighted scorecard that… | `npx skills add victor-shulga/gtm-strategy-skills/skills/sales-hiring-brief` | — |
| `status-report` | Generate a status report with KPIs, risks, and action items. Use when writing a weekly or monthly update for leadership, summarizing project health with green/yellow/red… | `npx skills add victor-shulga/gtm-strategy-skills/skills/status-report` | — |
| `website-scraper` | Scrapes structured data from any website and exports it to a clean CSV file. | `npx skills add victor-shulga/gtm-strategy-skills/skills/website-scraper` | — |

## marketing-engine-skills — marketing (18 skills)

Install the whole pack: `npx skills add victor-shulga/marketing-engine-skills` · repo: https://github.com/victor-shulga/marketing-engine-skills

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `ai-seo` | When the user wants to optimize content for AI search engines, get cited by LLMs, or appear in AI-generated answers. | `npx skills add victor-shulga/marketing-engine-skills/skills/ai-seo` | — |
| `analytics` | When the user wants to set up, improve, or audit analytics tracking and measurement. | `npx skills add victor-shulga/marketing-engine-skills/skills/analytics` | — |
| `competitor-profiling` | When the user wants to research, profile, or analyze competitors from their URLs. | `npx skills add victor-shulga/marketing-engine-skills/skills/competitor-profiling` | — |
| `content-strategy` | When the user wants to plan a content strategy, decide what content to create, or figure out what topics to cover. | `npx skills add victor-shulga/marketing-engine-skills/skills/content-strategy` | — |
| `copywriting` | When the user wants to write, rewrite, or improve marketing copy for any page — including homepage, landing pages, pricing pages, feature pages, about pages, or product… | `npx skills add victor-shulga/marketing-engine-skills/skills/copywriting` | — |
| `cro` | When the user wants to optimize, improve, or increase conversions on any marketing page or form — including homepage, landing pages, pricing pages, feature pages, lead… | `npx skills add victor-shulga/marketing-engine-skills/skills/cro` | — |
| `customer-research` | When the user wants to conduct, analyze, or synthesize customer research. | `npx skills add victor-shulga/marketing-engine-skills/skills/customer-research` | — |
| `free-tools` | When the user wants to plan, evaluate, or build a free tool for marketing purposes — lead generation, SEO value, or brand awareness. | `npx skills add victor-shulga/marketing-engine-skills/skills/free-tools` | — |
| `lead-magnets` | When the user wants to create, plan, or optimize a lead magnet for email capture or lead generation. | `npx skills add victor-shulga/marketing-engine-skills/skills/lead-magnets` | — |
| `marketing-plan` | When the user needs a comprehensive marketing plan for a client, a company they advise, or their own product. | `npx skills add victor-shulga/marketing-engine-skills/skills/marketing-plan` | — |
| `nurture-architect` | Designs a complete lead-nurture (lead-warming, "догрів") program for a B2B service company and ships it as one readable document: two-axis lead scoring (fit +… | `npx skills add victor-shulga/marketing-engine-skills/skills/nurture-architect` | — |
| `nurture-value-factory` | Decides WHAT value to give a lead at a nurture touch or in one value-first message: whether a produced asset is needed at all, which type fits the buyer stage and the… | `npx skills add victor-shulga/marketing-engine-skills/skills/nurture-value-factory` | — |
| `pricing` | When the user wants help with pricing decisions, packaging, or monetization strategy. | `npx skills add victor-shulga/marketing-engine-skills/skills/pricing` | — |
| `referrals` | When the user wants to create, optimize, or analyze a referral program, affiliate program, or word-of-mouth strategy, or to get warm introductions through a client's or… | `npx skills add victor-shulga/marketing-engine-skills/skills/referrals` | — |
| `revops` | When the user wants help with revenue operations, lead lifecycle management, or marketing-to-sales handoff processes. | `npx skills add victor-shulga/marketing-engine-skills/skills/revops` | — |
| `seo-audit` | When the user wants to audit, review, or diagnose SEO issues on their site. | `npx skills add victor-shulga/marketing-engine-skills/skills/seo-audit` | — |
| `website` | Master skill for the website of a B2B service company. Runs the flow: website-audit for a baseline → homepage-rewrite (positioning and proof on the home page) →… | `npx skills add victor-shulga/marketing-engine-skills/skills/website` | — |
| `website-copy-reframe` | Messaging engine for a B2B service company's website. Three modes. audit: score a homepage against five homepage fundamentals plus the company's voice rules, returning a… | `npx skills add victor-shulga/marketing-engine-skills/skills/website-copy-reframe` | — |

## outbound-engine-skills — outbound (36 skills)

Install the whole pack: `npx skills add victor-shulga/outbound-engine-skills` · repo: https://github.com/victor-shulga/outbound-engine-skills

Lost inside the pack? Run its orchestrator `signal-outbound` first — it drives the other skills in order.

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `signal-outbound` — orchestrator, start here | Master router for signal-based outbound — runs the full path from a service page to an email addressed to a named person with a verified address, routing to the right… | `npx skills add victor-shulga/outbound-engine-skills/skills/signal-outbound` | — |
| `ab-test-analyzer` | Use when asked to compare two campaign variants, determine a winner, or analyze the results of a split test | `npx skills add victor-shulga/outbound-engine-skills/skills/ab-test-analyzer` | — |
| `account-sourcing` | Builds a filtered, scored account list from job-posting signals — pulls postings from ATS career sites via Apify, strips the two thirds of results that are agencies,… | `npx skills add victor-shulga/outbound-engine-skills/skills/account-sourcing` | — |
| `angle-finder` | Finds the angle of an outbound message before any copy is written. PERSONA mode: a persona plus context returns exactly 3 distinct campaign angles (tension, pain, hook,… | `npx skills add victor-shulga/outbound-engine-skills/skills/angle-finder` | — |
| `campaign-naming` | Use when asked to name campaigns, generate a naming convention, or organize a hypothesis matrix into readable campaign names | `npx skills add victor-shulga/outbound-engine-skills/skills/campaign-naming` | — |
| `campaign-report` | Use when asked to generate a weekly or monthly campaign performance report, summarize outbound results, or brief a client or stakeholder on campaign status | `npx skills add victor-shulga/outbound-engine-skills/skills/campaign-report` | — |
| `campaign-tiering` | Use when asked to review running campaigns, decide what to scale vs. kill, or sort active hypotheses by performance | `npx skills add victor-shulga/outbound-engine-skills/skills/campaign-tiering` | — |
| `cold-email-formats` | Library of 24 named cold-email formats (first touch), like the infographic catalogue but for email. | `npx skills add victor-shulga/outbound-engine-skills/skills/cold-email-formats` | — |
| `cold-email-playbook` | Cold-email reference playbook for the parts the rest of the outbound toolkit does not cover. | `npx skills add victor-shulga/outbound-engine-skills/skills/cold-email-playbook` | — |
| `cta-interest-based` | The call-to-action rule for ANY outbound copy: cold sequences use an INTEREST-BASED (soft) CTA only and never ask for a call, a meeting or a time slot. | `npx skills add victor-shulga/outbound-engine-skills/skills/cta-interest-based` | — |
| `data-research` | Use when asked to turn a raw company list into a scored, evidenced prospect list — grade a base the client already has, enrich it from public sources, attach dated… | `npx skills add victor-shulga/outbound-engine-skills/skills/data-research` | — |
| `deliverability-audit` | Use when asked to check email deliverability, audit sending infrastructure, investigate spam issues, or set up domains and mailboxes correctly | `npx skills add victor-shulga/outbound-engine-skills/skills/deliverability-audit` | — |
| `followup-sequence` | Use when asked to write follow-ups, nurture warm non-responders, or build a re-engagement sequence for leads who went quiet | `npx skills add victor-shulga/outbound-engine-skills/skills/followup-sequence` | — |
| `hypothesis-builder` | Use when asked to generate campaign hypotheses, build a testing matrix, or create a list of ideas to run from an ICP and signal set | `npx skills add victor-shulga/outbound-engine-skills/skills/hypothesis-builder` | — |
| `icp-builder` | Use when asked to build an ICP from scratch, define the ideal customer profile, or structure ICP documentation for use across skills | `npx skills add victor-shulga/outbound-engine-skills/skills/icp-builder` | — |
| `icp-validation` | Use when asked to validate a company against ICP criteria, score fit, or check if a company is worth targeting | `npx skills add victor-shulga/outbound-engine-skills/skills/icp-validation` | — |
| `lead-scoring` | Score a lead AFTER contact — start from the pre-contact profile score and add what only a conversation reveals: engagement, confirmed deal size, the real decision path,… | `npx skills add victor-shulga/outbound-engine-skills/skills/lead-scoring` | — |
| `linkedin-sequence` | Use when asked to write a LinkedIn outreach sequence, connection request messages, or LinkedIn follow-ups for a specific hypothesis | `npx skills add victor-shulga/outbound-engine-skills/skills/linkedin-sequence` | — |
| `multi-channel-orchestrator` | Use when asked to build a multi-channel sequence, coordinate email and LinkedIn touchpoints, or plan a combined outreach flow for a hypothesis | `npx skills add victor-shulga/outbound-engine-skills/skills/multi-channel-orchestrator` | — |
| `niche-data-finder` | Finds 3-5 complementary, non-generic public data sources where the target ACCOUNTS of one niche can be listed together with a buying signal: association and member… | `npx skills add victor-shulga/outbound-engine-skills/skills/niche-data-finder` | — |
| `outbound-analyst` | Gives a straight verdict on outbound numbers per channel (email, LinkedIn, multichannel): accept rate, reply rate, positive reply rate, meeting rate, bounce, spam… | `npx skills add victor-shulga/outbound-engine-skills/skills/outbound-analyst` | — |
| `outreach-text-gate` | Checks the three personalised fields of a prospect list (observation, guess, question) against the nine stop-filter conditions before a cold campaign launches, and marks… | `npx skills add victor-shulga/outbound-engine-skills/skills/outreach-text-gate` | — |
| `persona-builder` | Use when asked to build a buyer persona, profile a specific role, or understand how to message a particular decision-maker type | `npx skills add victor-shulga/outbound-engine-skills/skills/persona-builder` | — |
| `personalization-pipeline` | Designs the pipeline that computes per-lead personalization before the sequencer — two generated fields, a confidence gate, and a push into the sending tool. | `npx skills add victor-shulga/outbound-engine-skills/skills/personalization-pipeline` | — |
| `pre-launch-data-check` | The last stop-filter before a list goes into the sender. Checks the final file (after enrichment and personalization) across seven layers (source and suppression,… | `npx skills add victor-shulga/outbound-engine-skills/skills/pre-launch-data-check` | — |
| `prospect-list-run` | End-to-end pipeline that turns a client's raw prospect list (CSV or Google Sheet) into a ready-to-send prospect list plus four working documents. | `npx skills add victor-shulga/outbound-engine-skills/skills/prospect-list-run` | — |
| `prospect-scoring` | Score an account BEFORE any contact — profile fit only, from data you can read without talking to anyone. | `npx skills add victor-shulga/outbound-engine-skills/skills/prospect-scoring` | [ZIP](https://victorshulga.com/skills/outbound-agents/lead-scoring/) |
| `ps-line-generator` | Use when asked to write a PS line, add a pattern interrupt to an email, or improve the bottom of a cold email sequence | `npx skills add victor-shulga/outbound-engine-skills/skills/ps-line-generator` | — |
| `reply-audit` | Runs a full forensic audit of outbound REPLIES (positive responses, objections, ghosts) for an agency client and writes the result as a structured page in an established… | `npx skills add victor-shulga/outbound-engine-skills/skills/reply-audit` | [ZIP](https://victorshulga.com/skills/outbound-agents/reply-audit/) |
| `reply-objection-handler` | Per-reply engine for outbound. Takes ONE inbound reply, objection, ghost, lost proposal or trigger (a LinkedIn post, a work anniversary, company news) plus context,… | `npx skills add victor-shulga/outbound-engine-skills/skills/reply-objection-handler` | [ZIP](https://victorshulga.com/skills/outbound-agents/reply-objection-handler/) |
| `sequence-writer` | Writes a multichannel cold outreach sequence (email + LinkedIn) for ONE hypothesis: ICP x anchor (signal / data-point / segment insight) x offer, for a B2B service… | `npx skills add victor-shulga/outbound-engine-skills/skills/sequence-writer` | [ZIP](https://victorshulga.com/skills/outbound-agents/multichannel-sequence/) |
| `signal-catalog` | Builds a 50-trigger signal catalog for one niche, scores every signal on a 5-factor weighted model, and bundles the signals that cannot reach test volume alone. | `npx skills add victor-shulga/outbound-engine-skills/skills/signal-catalog` | — |
| `signal-research` | Runs a signal-research pass over an EXISTING firmographic account base (CSV, Google Sheet, Notion DB, CRM export) for a B2B service agency: decides which signals to hunt… | `npx skills add victor-shulga/outbound-engine-skills/skills/signal-research` | — |
| `subject-line-generator` | Use when asked to write subject lines, improve open rates, or generate subject line options for an email sequence | `npx skills add victor-shulga/outbound-engine-skills/skills/subject-line-generator` | — |
| `waterfall-enrichment` | Turns company domains into named decision-makers with verified work emails, or finds emails for contacts you already have — a people-search node keyed on domain, then a… | `npx skills add victor-shulga/outbound-engine-skills/skills/waterfall-enrichment` | — |
| `weekly-outreach-report` | Builds a canonical WEEKLY outreach report for a client as a standalone narrative page — the exact 7(+2)-section format instead of a dashboard dump. | `npx skills add victor-shulga/outbound-engine-skills/skills/weekly-outreach-report` | [ZIP](https://victorshulga.com/skills/outbound-agents/weekly-outreach-report/) |

## sales-engine-skills — sales (9 skills)

Install the whole pack: `npx skills add victor-shulga/sales-engine-skills` · repo: https://github.com/victor-shulga/sales-engine-skills

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `cold-call-script` | Writes a phone script for a cold or lukewarm call from a B2B service company (dev or IT outsourcing, agency, AEC/BIM outsourcing, consultancy) to one buyer role. | `npx skills add victor-shulga/sales-engine-skills/skills/cold-call-script` | — |
| `delivery-process-builder` | Builds a service company's buyer-facing delivery process (what clients call "methodology") for an IT agency, AEC outsourcing firm or consultancy. | `npx skills add victor-shulga/sales-engine-skills/skills/delivery-process-builder` | — |
| `meeting-prep` | Generates a pre-call brief for a BOOKED meeting (discovery or demo): the handoff dossier that lets whoever takes the call walk in prepared, 500 words max. | `npx skills add victor-shulga/sales-engine-skills/skills/meeting-prep` | [ZIP](https://victorshulga.com/skills/outbound-agents/meeting-prep/) |
| `offer-ladder` | Use when the user wants to build a vertical OFFER LADDER (value/ascension ladder) for an IT-agency client from their website — free → low → mid → high tiers around ONE… | `npx skills add victor-shulga/sales-engine-skills/skills/offer-ladder` | [ZIP](https://victorshulga.com/skills/outbound-agents/offer-ladder/) |
| `pipeline-analysis` | Reviews the deal pipeline of a B2B service company (dev or IT outsourcing, agency, AEC/BIM outsourcing, consultancy) and builds a single-file HTML dashboard from the… | `npx skills add victor-shulga/sales-engine-skills/skills/pipeline-analysis` | — |
| `proposal-generator` | Generates two client-ready sales proposals as single-file HTML on the client's own brand and hosts them in its own proposal tracker (Cloudflare Worker + D1 + dashboard):… | `npx skills add victor-shulga/sales-engine-skills/skills/proposal-generator` | [ZIP](https://victorshulga.com/skills/outbound-agents/proposal-generator/) |
| `scope-qualifier` | Qualifies a deal with SCOPE, a qualification framework built for B2B service companies: Signal (why now), Capability gap (why not in-house), Outcome at stake (in the… | `npx skills add victor-shulga/sales-engine-skills/skills/scope-qualifier` | [ZIP](https://victorshulga.com/skills/outbound-agents/scope-qualifier/) |
| `slide-deck-builder` | Turns a source document, call notes or a finished narrative into an editable .pptx deck for a B2B service company: sales/pitch, QBR/board, case study, or… | `npx skills add victor-shulga/sales-engine-skills/skills/slide-deck-builder` | — |
| `value-prop-lister` | Builds an evidence-graded inventory of what a B2B service company (dev or IT outsourcing, agency, AEC/BIM outsourcing, consultancy) actually delivers to its buyers. | `npx skills add victor-shulga/sales-engine-skills/skills/value-prop-lister` | — |

## content-engine-skills — content (10 skills)

Install the whole pack: `npx skills add victor-shulga/content-engine-skills` · repo: https://github.com/victor-shulga/content-engine-skills

Lost inside the pack? Run its orchestrator `content-run` first — it drives the other skills in order.

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `content-run` — orchestrator, start here | Orchestrator of the Content Engine flow. Routes to the right step — strategy, profile audit, research, weekly plan, production, creatives, tracking — keeps per-client… | `npx skills add victor-shulga/content-engine-skills/skills/content-run` | — |
| `content-creative` | Step 5 of the Content Engine flow (creative-first). Takes an approved Idea Pool card and produces the visual creative — carousel, infographic, single image, or… | `npx skills add victor-shulga/content-engine-skills/skills/content-creative` | — |
| `content-engage` | Step 8 of the Content Engine flow. The comment radar in three modes — targets builds a live list of profiles worth commenting on by extracting the four audiences (ICP,… | `npx skills add victor-shulga/content-engine-skills/skills/content-engage` | — |
| `content-linkedin-strategy` | Step 1 of the Content Engine flow. Build a machine-readable LinkedIn social selling strategy in Notion from a person LinkedIn profile + company site/LinkedIn —… | `npx skills add victor-shulga/content-engine-skills/skills/content-linkedin-strategy` | — |
| `content-profile-audit` | Step 2 of the Content Engine flow. Audit a person LinkedIn profile against the 2026 optimization framework AND the client strategy, then propose concrete rewrites per… | `npx skills add victor-shulga/content-engine-skills/skills/content-profile-audit` | — |
| `content-repurpose` | Step 7 of the Content Engine flow. Mines the author's best-performing posts (backfill of the year's top 30-50, or recent winners from the Posts DB) and proposes how to… | `npx skills add victor-shulga/content-engine-skills/skills/content-repurpose` | — |
| `content-research` | Step 3 of the Content Engine flow. Weekly research layer that refills the Idea Pool from six sources — call transcripts (Fathom), the author own work-stream, LinkedIn… | `npx skills add victor-shulga/content-engine-skills/skills/content-research` | — |
| `content-track` | Step 9 of the Content Engine flow. The tracking loop that closes the compound cycle — ingests LinkedIn analytics exports into the post archive and the Posts DB, scores… | `npx skills add victor-shulga/content-engine-skills/skills/content-track` | — |
| `content-weekly-plan` | Step 4 of the Content Engine flow. The weekly recommender — the heart of the system. | `npx skills add victor-shulga/content-engine-skills/skills/content-weekly-plan` | — |
| `content-write` | Step 6 of the Content Engine flow. Writes the publish-ready LinkedIn post text UNDER the creative from 05, in the author's voice — runs the writing process, picks the… | `npx skills add victor-shulga/content-engine-skills/skills/content-write` | — |

## gtm-skills — single agents (6 skills)

Install the whole pack: `npx skills add victor-shulga/gtm-skills` · repo: https://github.com/victor-shulga/gtm-skills

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `agency-signal-sourcer` | Operational buying-signal engine for B2B service agencies (BIM/MEP, custom dev, GIS, AI/SaaS engineering outsourcing). | `npx skills add victor-shulga/gtm-skills/agency-signal-sourcer` | [ZIP](https://victorshulga.com/skills/outbound-agents/agency-signal-sourcer/) |
| `anticopywriting-ai` | Знаходить і прибирає ознаки ШІ-генерації з тексту українською або англійською мовою. | `npx skills add victor-shulga/gtm-skills/anticopywriting-ai` | [ZIP](https://victorshulga.com/skills/outbound-agents/anticopywriting-ai/) |
| `hypo-generator` | Use when Viktor wants to generate outreach hypotheses for an IT agency client from a website URL or text brief. | `npx skills add victor-shulga/gtm-skills/hypo-generator` | [ZIP](https://victorshulga.com/skills/outbound-agents/hypo-generator/) |
| `hypothesis-scoring` | Scores and ranks outbound hypotheses BEFORE launch and turns them into a launch queue — the pre-launch evaluation method from Victor Shulga's guide on testing… | `npx skills add victor-shulga/gtm-skills/hypothesis-scoring` | — |
| `offer-factory` | Use when Viktor wants to invent offers FAST for an IT-agency client and test them with outbound. | `npx skills add victor-shulga/gtm-skills/offer-factory` | [ZIP](https://victorshulga.com/skills/outbound-agents/offer-factory/) |
| `prospect-profiler` | Turns a SCORED account list into one tactical pre-touch dossier per account: a compact "60-second card" an SDR reads right before writing the first touch. | `npx skills add victor-shulga/gtm-skills/prospect-profiler` | [ZIP](https://victorshulga.com/skills/outbound-agents/prospect-profiler/) |

## account-management-skills — retention (8 skills)

Install the whole pack: `npx skills add victor-shulga/account-management-skills` · repo: https://github.com/victor-shulga/account-management-skills

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `account-dossier` | Research ONE target company as an outbound prospect and produce a decision-ready account dossier: signal stack, fit against YOUR ICP, decision-makers, lead score, risks,… | `npx skills add victor-shulga/account-management-skills/skills/account-dossier` | — |
| `case-study-writer` | Turns a finished client project into a publishable case study in the canonical 12-section Case Study Kit structure: SME interview questionnaire → data collection →… | `npx skills add victor-shulga/account-management-skills/skills/case-study-writer` | [ZIP](https://victorshulga.com/skills/outbound-agents/case-study-writer/) |
| `client-health-check` | Scores every active client account green / yellow / red on 6 health criteria and outputs a health table + action plan for the reds. | `npx skills add victor-shulga/account-management-skills/skills/client-health-check` | — |
| `cs-plan-builder` | Builds the customer success plan for a B2B service account: the written agreement on what "working" means. | `npx skills add victor-shulga/account-management-skills/skills/cs-plan-builder` | — |
| `customer-intelligence` | Find out why clients actually hire a B2B service company, using evidence the company already owns: won-deal call notes, client interviews, case studies, named… | `npx skills add victor-shulga/account-management-skills/skills/customer-intelligence` | — |
| `qbr-builder` | Builds the quarterly review artifact for a client account or for a board: a result-first narrative page (or deck) with plan and fact inside the funnel table, value shown… | `npx skills add victor-shulga/account-management-skills/skills/qbr-builder` | — |
| `renewal-playbook` | Builds the renewal motion for a B2B service company: a renewal calendar with a 60-day trigger, a renewal-risk read per account, the play to run at T-60, T-30 and T-7,… | `npx skills add victor-shulga/account-management-skills/skills/renewal-playbook` | — |
| `upsell-mapper` | Builds a client × services cross-sell map for a B2B service company: which active client uses which services, where the gaps are, and which gaps are realistic expansion… | `npx skills add victor-shulga/account-management-skills/skills/upsell-mapper` | — |

## mcp-skills — infrastructure (1 skills)

Install the whole pack: `npx skills add victor-shulga/mcp-skills` · repo: https://github.com/victor-shulga/mcp-skills

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `api-to-mcp` | Turn any REST/HTTP API into a working local MCP server that Claude Code can call: recon of the API surface, job-shaped tool design, a single-file Python server (uv + PEP… | `npx skills add victor-shulga/mcp-skills/api-to-mcp` | — |

## Standalone skills (not in a pack)

### design-system-generator

repo: https://github.com/victor-shulga/design-system-generator

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `design-system-generator` | Generates a complete, client-ready brand/design system as a single-file HTML page from a website URL — Viktor's repeatable client flow. | `npx skills add victor-shulga/design-system-generator/skills/design-system-generator` | — |

### page-builder

repo: https://github.com/victor-shulga/page-builder

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `page-builder` | Production line for website pages of a B2B service business (agency, outsourcing, consulting). | `npx skills add victor-shulga/page-builder/skills/page-builder` | [ZIP](https://victorshulga.com/skills/outbound-agents/page-builder/) |

### linkedin-post-writing

repo: https://github.com/victor-shulga/linkedin-post-writing

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `linkedin-post-writing` | A proven 10-step process for writing lead-generating LinkedIn posts in the WRITER'S OWN voice — not a generic "copywriter" voice. | `npx skills add victor-shulga/linkedin-post-writing/skills/linkedin-post-writing` | — |

### linkedin-strategy-kit

repo: https://github.com/victor-shulga/linkedin-strategy-kit

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `profile-audit` | Audit a person LinkedIn profile against the 2026 optimization framework AND their content strategy, then propose concrete rewrites per section plus a banner design brief… | `npx skills add victor-shulga/linkedin-strategy-kit/skills/profile-audit` | — |
| `strategy` | Build a machine-readable LinkedIn social selling strategy in Notion from a person LinkedIn profile + company site/LinkedIn — goals/KPI, ICP+persona, enemy+signature,… | `npx skills add victor-shulga/linkedin-strategy-kit/skills/strategy` | — |

### watch

repo: https://github.com/victor-shulga/watch

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `watch` | Lets Claude "watch" a video or a call recording. Works with TikTok, Instagram Reels, YouTube and Shorts, LinkedIn, X, any local video file, and calls (Zoom, Meet, Loom,… | `npx skills add victor-shulga/watch/skills/watch` | [ZIP](https://victorshulga.com/skills/outbound-agents/watch/) |

### judge

repo: https://github.com/victor-shulga/judge

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `judge` | Blind quality gate for every artifact you put in front of a reader, a buyer or a search engine: LinkedIn posts, articles and longreads, decks, proposals and offers,… | `npx skills add victor-shulga/judge/skills/judge` | [ZIP](https://victorshulga.com/skills/outbound-agents/judge/) |

### seo-llm-dashboard

repo: https://github.com/victor-shulga/seo-llm-dashboard

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `seo-llm-dashboard` | One skill, one page: how a site is found in Google and named by ChatGPT, Gemini, Claude and Perplexity. | `npx skills add victor-shulga/seo-llm-dashboard/skills/seo-llm-dashboard` | [ZIP](https://victorshulga.com/skills/outbound-agents/seo-llm-dashboard/) |

### ai-visibility-report

repo: https://github.com/victor-shulga/ai-visibility-report

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `ai-visibility-report` | Generates a client-ready AI Visibility & GEO report (PDF, 12-14 pages) showing how often a brand is named and cited inside ChatGPT, Gemini, Claude and Perplexity… | `npx skills add victor-shulga/ai-visibility-report/skills/ai-visibility-report` | [ZIP](https://victorshulga.com/skills/outbound-agents/ai-visibility-report/) |

### website-audit

repo: https://github.com/victor-shulga/website-audit

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `website-audit` | Read-only technical and conversion audit of a live website, made as the before-rebuild snapshot of a B2B site. | `npx skills add victor-shulga/website-audit/skills/website-audit` | [ZIP](https://victorshulga.com/skills/outbound-agents/website-audit/) |

### homepage-rewrite

repo: https://github.com/victor-shulga/homepage-rewrite

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `homepage-rewrite` | Rewrites the homepage of a B2B service company (agency, outsourcing, consulting) on two tracks. | `npx skills add victor-shulga/homepage-rewrite/skills/homepage-rewrite` | [ZIP](https://victorshulga.com/skills/outbound-agents/homepage-rewrite/) |

### linkedin-carousel

repo: https://github.com/victor-shulga/linkedin-carousel

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `linkedin-carousel` | Generates a LinkedIn carousel design (1080×1350, 4:5) for the Victor Shulga personal brand (victorshulga.com) in Figma from raw text. | `npx skills add victor-shulga/linkedin-carousel/skills/linkedin-carousel` | — |

### infographic

repo: https://github.com/victor-shulga/infographic

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `infographic` | Generates LinkedIn infographics (1080×1350) for the Victor Shulga personal brand (victorshulga.com) from raw text. | `npx skills add victor-shulga/infographic/skills/infographic` | — |

### linkedin-creative

repo: https://github.com/victor-shulga/linkedin-creative

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `linkedin-creative` | One entry point for every LinkedIn creative - single-image infographic, carousel (PNG slides + PDF for upload), and lead-magnet cover plus the magnet itself (A4 PDF). | `npx skills add victor-shulga/linkedin-creative/skills/linkedin-creative` | [ZIP](https://victorshulga.com/skills/outbound-agents/linkedin-creative/) |

### competitor-post-scout

repo: https://github.com/victor-shulga/competitor-post-scout

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `competitor-post-scout` | Finds which LinkedIn, Instagram and YouTube posts of your competitors worked in the last 80 days and turns them into topics, hooks and formats for your own content and… | `npx skills add victor-shulga/competitor-post-scout/skills/competitor-post-scout` | [ZIP](https://victorshulga.com/skills/outbound-agents/competitor-post-scout/) |

### visitor-id

repo: https://github.com/victor-shulga/visitor-id

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `visitor-id` | Shows which companies visit your website and what they read, for a B2B service company. | `npx skills add victor-shulga/visitor-id/skills/visitor-id` | [ZIP](https://victorshulga.com/skills/outbound-agents/visitor-id/) |

### proposal-generator

repo: https://github.com/victor-shulga/proposal-generator

| Skill | What it does | Install just this one | ZIP |
|---|---|---|---|
| `proposal-generator` | Generates two client-ready sales proposals as single-file HTML on the client's own brand and hosts them in its own proposal tracker (Cloudflare Worker + D1 + dashboard):… | `npx skills add victor-shulga/proposal-generator/skills/proposal-generator` | [ZIP](https://victorshulga.com/skills/outbound-agents/proposal-tracker/) |

---
Regenerated by `gen_catalog.py` from the live repos on 2026-12-03. If a skill is missing here it is not public yet; if a command fails, the pack is being updated — try again in an hour.
