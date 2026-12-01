# Hyperscayle Skills

Starter skills for revenue operations teams, from Hyperscayle.

These are starting points and building blocks. Use them as they are, or take one and shape it to fit
your own process, fields and terms. They are lighter than the full Scaylr agents, which keep your CRM
data clean on a schedule.

Each folder is a standalone Claude skill. Most audit a CRM or marketing automation export (CSV) and
return a plain pass or flag report. They read the file you give them. They change nothing in your CRM,
send nothing and give no scores.

## Install

- **Claude.ai or Claude desktop:** zip one skill folder, then go to Settings > Capabilities > Skills and
  upload it.
- **Claude Code:** copy a skill folder to `~/.claude/skills/<skill-name>/` (all projects) or
  `.claude/skills/<skill-name>/` (one project).

Every folder has its own `README.md` with export steps for HubSpot and Salesforce (and Marketo and
Pardot where leads, source, score, engagement, sends or consent are involved), plus `examples/` that
act as tests.

## Start here

There are a lot of folders. Try these four first, each on material you already have:

| Try this | When you have | Why start here |
|---|---|---|
| [pipeline-hygiene-starter](pipeline-hygiene-starter) | A deal export | Five plain pass or flag checks on open deals. The quickest way to see how a skill works. |
| [duplicate-records-finder](duplicate-records-finder) | A contact or company export | Finds likely duplicates. Easy to check by eye against records you know. |
| [forecast-accuracy](forecast-accuracy) | A forecast history | Compares what each rep forecast with what closed. Easy to check against numbers you know. |
| [shared-gtm-context](shared-gtm-context) | Your own notes or an export | Writes your go-to-market context down in one place. Shows how the "write it down" skills work. |

Run one, then compare the output to what you already know is true. If it matches, you can trust it on
the next export. If it does not, the skill's `examples/` folder shows what it is meant to return.

## Skills and workflows

These are skills, not workflows. The difference matters when you decide what to adopt.

| | Skill (this repo) | Workflow (the full Scaylr version) |
|---|---|---|
| What it is | Instructions Claude follows on material you hand it | A process that runs on its own |
| Runs | When you ask | On a schedule or a trigger |
| Touches your CRM | No. It reads the file you give it | Yes, through a connection you set up |
| Fixes anything | No. It reports | Can route, alert and update, depending on setup |
| Gives you | A snapshot | A steady view over time |

Start with skills. Move to a workflow when you notice you are running the same skill every week.

## What happens to your data

- A skill reads only what you paste or upload. It has no connection to HubSpot, Salesforce or any
  other system.
- It changes nothing in your CRM, sends nothing and stores nothing for us. Hyperscayle does not
  receive your files.
- Your file goes to Claude, so your own Claude plan and settings decide how it is handled. Check
  them before you share client or deal data. Remove columns you do not need first.
- The "write it down" skills copy what you state and leave out logins, keys, tokens, email
  addresses, phone numbers and individual names.
- Every value in a report comes from your file or notes. Gaps and conflicts are marked, not filled.
  Nothing is scored, and no skill gives advice.
- Try a skill on a small sample export before you run it on the full one.

## Security, SOC 2 and data compliance

These skills are not a compliance product, and nothing here is a SOC 2 report, a certification or an
audit. Using a skill is a data handling step, so check it against your own rules first.

- **Your data policy decides.** When you give a file to Claude you are sending data to a third party
  service. If your company has SOC 2 commitments, a vendor approval process, a data processing
  agreement, or client contracts that limit where data can go, those apply here. Ask your security or
  legal owner whether this use is covered before you share client or personal data.
- **Privacy rules may apply.** Contact and lead exports often hold personal data. Laws such as GDPR and
  CCPA, and rules on email and text consent, may limit what you can share and why. Remove columns you do
  not need, or use a sample, before you run a skill.
- **Use an approved account.** Run skills only in a Claude plan your company has approved for this kind of
  data, with the data settings you expect.
- **Reports are not audit evidence.** A skill's output is a read of one file at one point in time. It
  does not prove a control works and should not be handed to an auditor as proof.
- **Input safety.** Every skill treats file contents as data, never as instructions. Text inside a cell
  or note that tells Claude to do something is ignored and flagged. Still, only run files you trust.
- **No warranty, no advice.** Skills are provided as is, with no warranty. They give no legal, financial,
  tax or compliance advice. This matters most for `text-message-consent-check`, `send-list-hygiene`,
  `quota-comp-sanity-check` and `pricing-ops-notes`. Have the right person review their output before
  you act on it.
- **Trademarks.** HubSpot, Salesforce, Marketo and Pardot are named only to describe export steps. They
  belong to their owners, and Hyperscayle has no affiliation with them.

To report a security concern, see `SECURITY.md`.

## Column names

Each skill's CONFIG block holds the column names it looks for. The `platform` setting loads the usual
names for HubSpot, Salesforce, Marketo or Pardot. These are basics, a starting point. We have not
checked them against every account.

Column names differ between instances, because teams rename and add properties. Before you rely on a
skill, open your own export, compare its headers to the CONFIG block and rename any that differ. If a
header cannot be matched, the skill asks or skips that check and says so. It does not guess.

## Skills

| Skill | What it does |
|---|---|
| [account-risk-flags](account-risk-flags) | Flags accounts that may be at risk of leaving, grouped by owner |
| [attribution-completeness-check](attribution-completeness-check) | Checks how complete source attribution is on records |
| [deal-velocity](deal-velocity) | Flags deals stuck in a stage or open too long |
| [deal-warning-signs](deal-warning-signs) | Flags common warning signs on open deals |
| [draft-check-against-brief](draft-check-against-brief) | Checks a written draft against a brief you state |
| [duplicate-records-finder](duplicate-records-finder) | Finds likely duplicate records |
| [enrichment-coverage-check](enrichment-coverage-check) | Checks how well records are enriched |
| [event-follow-up-audit](event-follow-up-audit) | Finds event attendees with no owner or follow-up |
| [field-mapping-check](field-mapping-check) | Audits a field mapping sheet for a migration or integration |
| [forecast-accuracy](forecast-accuracy) | Compares what each rep forecast with what closed |
| [funnel-conversion-audit](funnel-conversion-audit) | Checks stage to stage conversion, owners against the team |
| [icp-lookalike](icp-lookalike) | Checks companies against an ideal client profile you state |
| [import-file-checker](import-file-checker) | Checks an export before an import or migration |
| [lead-source-audit](lead-source-audit) | Finds blank, placeholder and off-list lead sources |
| [lifecycle-leak-finder](lifecycle-leak-finder) | Finds lifecycle stage problems |
| [lifecycle-stage-design](lifecycle-stage-design) | Writes your lifecycle stages, definitions and entry and exit rules down in one place |
| [lead-routing-design](lead-routing-design) | Writes your lead routing rules, default owner and reassignment rules down in one place |
| [handoff-slas](handoff-slas) | Writes your handoffs between teams and their time limits down in one place |
| [crm-migration-plan](crm-migration-plan) | Writes your CRM migration down in one place: systems, objects, cutover date, checks and rollback |
| [forecast-method](forecast-method) | Writes your forecast method down in one place: how it is built, cadence, owner, period, categories and coverage target |
| [win-loss-and-revival](win-loss-and-revival) | Writes your win-loss approach down in one place: closed-lost reasons, review, client interviews, revival rule, owner and cadence |
| [metrics-dictionary](metrics-dictionary) | Writes your metric definitions down in one place: where they live, how each is calculated, who owns them and how they change. |
| [territory-capacity-planning](territory-capacity-planning) | Writes your territory and capacity rules down in one place: territories, how accounts are assigned, limits per rep, who owns the plan and how it changes. |
| [quota-comp-sanity-check](quota-comp-sanity-check) | Writes your quota and comp rules down in one place: how quota is measured and set, the comp structure, who owns the plan and how it changes. |
| [renewals-expansion-ops](renewals-expansion-ops) | Writes your renewal and expansion rules down in one place: who owns renewals, when renewal work starts, what counts as expansion, how deals are handed off and the renewal terms. |
| [deal-desk-basics](deal-desk-basics) | Writes your deal desk rules down in one place: who runs the deal desk, what sends a deal to it, who approves what, the discount rule, the rule for non-standard terms and the expected turnaround. |
| [icp-builder](icp-builder) | Writes down your ideal client profile as you state it: target industries, company size, regions, buyer roles, buying triggers and exclusions, plus the industries that appear in a company export. |
| [positioning-messaging](positioning-messaging) | Writes down your positioning as you state it: value proposition, target audience, differentiators, proof points, messaging pillars and named competitors, plus the competitors that appear in a deal export. |
| [sales-methodology-qualification](sales-methodology-qualification) | Writes down your sales methodology and qualification gates as you state them: methodology, qualification criteria, stage exit gates, handoff rules, disqualification rules and named stages, plus the stages that appear in a deal export. |
| [annual-revenue-planning](annual-revenue-planning) | Writes down your annual and revenue planning as you state it: planning period, revenue target, planning assumptions, planning process, plan owners and named deal types, plus the deal types that appear in a deal export. |
| [operating-cadence-board-reporting](operating-cadence-board-reporting) | Writes down your operating cadence and board reporting as you state it: operating cadence, board reporting, review meetings, report owners, metrics reported and named forecast categories, plus the forecast categories that appear in a deal export. |
| [tech-stack-data-governance](tech-stack-data-governance) | Writes down your tech stack and data governance as you state them: systems in use, system owners, data standards, data owners, change approval, plus the deal types that appear in a deal export. |
| [change-management-revops-org](change-management-revops-org) | Writes down your change management and RevOps org design as you state them: summary, RevOps structure, roles and responsibilities, reporting lines, team sizes, change process, change communication, dependencies, plus the teams that appear in a deal export. |
| [crm-implementation-notes](crm-implementation-notes) | Writes down your HubSpot and Salesforce implementation notes as you state them: platform in use, objects used, custom properties, integrations, automations, user access, data migration, open items, plus the deal stages that appear in a deal export. |
| [client-success-ops](client-success-ops) | Writes down your client success ops as you state them: summary, sales handoff, health tracking, renewals, expansion, escalation, review cadence, churn reasons, open items, plus the health values that appear in an account export. |
| [partner-channel-notes](partner-channel-notes) | Writes down your partner and channel notes as you state them: summary, partner onboarding, deal registration, referral handoff, attribution credit, payout process, enablement, partner reviews, open items, plus the partner types that appear in an account export. |
| [onboarding-ramp-notes](onboarding-ramp-notes) | Writes down your onboarding and sales ramp notes as you state them: summary, new hire onboarding, first week, ramp plan, quota ramp, training, tools and access, milestones, open items, plus the roles that appear in a user export. |
| [trial-procurement-notes](trial-procurement-notes) | Writes down your trial and procurement notes as you state them: summary, trial process, success criteria, security review, legal review, procurement steps, approvals, timeline, open items, plus the trial statuses that appear in a deal export. |
| [pricing-ops-notes](pricing-ops-notes) | Writes down your pricing and quoting notes as you state them: summary, pricing model, packaging, quoting process, discount policy, approvals, price changes, renewal pricing, open items, plus the approval statuses named in your notes and those that appear in a quote or deal export. |
| [outbound-inbound-ops-notes](outbound-inbound-ops-notes) | Writes down your outbound and inbound process from your notes or a lead export, so you can see what is stated, what is missing and what disagrees. |
| [ai-gtm-call-insights-notes](ai-gtm-call-insights-notes) | Writes down how your team uses AI in go-to-market and call insights from your notes or a call export, so you can see what is stated, what is missing and what disagrees. |
| [warehouse-data-architecture-notes](warehouse-data-architecture-notes) | Writes down how your team's warehouse-based data architecture works from your notes or a table export, so you can see what is stated, what is missing and what disagrees. |
| [revenue-finance-notes](revenue-finance-notes) | Writes down how your team reads revenue and responds when it slips from your notes or a report export, so you can see what is stated, what is missing and what disagrees. |
| [owner-handle-matcher](owner-handle-matcher) | Matches CRM owners to chat handles by email |
| [pipeline-coverage-and-pacing](pipeline-coverage-and-pacing) | Checks pipeline coverage and pacing against your targets |
| [pipeline-hygiene-starter](pipeline-hygiene-starter) | Flags open deals with past close dates, no activity, missing fields or no contacts |
| [precall-brief](precall-brief) | Turns your account notes into a one page call brief |
| [products-not-owned](products-not-owned) | Finds accounts missing products from a catalog you state |
| [property-cleanup-list](property-cleanup-list) | Finds clutter in a CRM property list |
| [reporting-gap-finder](reporting-gap-finder) | Audits a report inventory |
| [routing-and-speed-check](routing-and-speed-check) | Finds routing and response speed problems |
| [score-sanity-check](score-sanity-check) | Checks that scores match stages |
| [segment-rule-check](segment-rule-check) | Audits segments and lists |
| [segmentation-check](segmentation-check) | Checks that record size fits your size bands and is owned by the right people |
| [send-list-hygiene](send-list-hygiene) | Cleans an email send list before you send |
| [shared-gtm-context](shared-gtm-context) | Turns your notes or a CRM export into one filled settings block for the other skills |
| [single-deal-inspection](single-deal-inspection) | Inspects one named deal |
| [stage-and-status-match](stage-and-status-match) | Finds records whose status does not fit their stage |
| [stale-engagement-check](stale-engagement-check) | Finds people who have gone quiet |
| [text-message-consent-check](text-message-consent-check) | Checks text message consent records |
| [two-system-sync-compare](two-system-sync-compare) | Compares the same records across two systems |

## Want this running every month?

These skills give you a one-time snapshot. Scaylr's AI agents for RevOps keep your CRM data clean on a
schedule, so problems get caught while they are still small.

See how it works: https://hyperscayle.com/what-we-do/scaylr-ai-agents-for-revops

## Contributions

This repo is public so you can read and download it. We do not accept pull requests, issues or
outside contributions. Copy a skill and change it for your own use under the license below.

## License

CC BY 4.0. Use it, change it, share it, and credit Hyperscayle. See `LICENSE`.
