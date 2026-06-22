# Funnels, Digital Products & Scheduling


## /sales-builderall

Builderall platform help — budget all-in-one suite for non-technical solopreneurs and small creators (builderall.com, founded 2011 by Erick Salgado, 100k+ users): website builder + 3 funnel builders (responsive, pixel-perfect, mobile-first), MailingBoss email/autoresponder, SuperCheckout (carts, order bumps, upsells), CRM, courses/membership, live + automated webinars, chatbot, booking, heatmaps, and A/B testing bundled in one subscription. Positioned as a low-cost ClickFunnels/Kartra/Kajabi/Systeme.io alternative. Developer surface: the **only first-party API is MailingBoss** (base `https://member.mailingboss.com/integration/index.php/`, token-in-URL auth as the last path segment with params in the body, verified subscriber endpoints `lists/subscribers/create|search-by-email|update|unsubscribe/<TOKEN>`, list/campaign routes documented but confirm in-account; MailWizz-style codebase with `subscriber_uid`/`list_uid` per-list scoping and uppercase field tags `EMAIL`/`FNAME`; `taginternals` for tags) plus per-list inbound webhook URLs and Zapier/Make/Pabbly/Integrately (MailingBoss is typically an iPaaS action target). No broad REST API across funnels/checkout/courses; no MCP server. Pricing (best-effort): Free plan exists; entry ~$14.90–17/mo; the **funnel builder is historically gated to a higher ~$79.90/mo tier**. Use when building a MailingBoss API or webhook integration to sync contacts/tags into a CRM, a native connector is missing so you need the API or an iPaaS, MailingBoss emails landing in spam, deduping per-list subscribers, deciding whether the funnel builder is on your plan tier, the platform feels overwhelming or hits an outage, migrating in/out of an all-in-one, or choosing Free vs paid tiers. Builderall, builderall.com, all-in-one, solopreneur, MailingBoss, member.mailingboss.com, token-in-URL auth, subscriber_uid, list_uid, taginternals, SuperCheckout, order bump, upsell, MailWizz, inbound webhook, Erick Salgado, ClickFunnels/Kartra/Kajabi/Systeme.io alternative. Do NOT use for funnel strategy across tools or Builderall-vs-alternatives comparison (use /sales-funnel), email-marketing strategy (use /sales-email-marketing), inbox-placement deliverability (use /sales-deliverability), checkout optimization across platforms (use /sales-checkout), or course/membership strategy (use /sales-membership).


## /sales-calcom

Cal.com platform help — open-source scheduling infrastructure with REST API v2, webhooks, embeddable atoms, self-hosting, round-robin routing, and booking page workflows. Use when setting up Cal.com booking pages or event types, Cal.com API not returning expected data, Cal.com webhooks not firing on booking events, Cal.com round-robin not distributing meetings evenly, Cal.com self-hosted instance has calendar sync issues, choosing between Cal.com cloud and self-hosted, or Cal.com routing forms not qualifying leads correctly. Do NOT use for general scheduling strategy across tools (use /sales-meeting-scheduler), or calendar-based CRM automation patterns (use /sales-integration).


## /sales-calendly

Calendly platform help — scheduling links, booking pages, event types, round-robin routing, workflows, routing forms, embeds, and API/webhook integration. Use when setting up Calendly booking pages or event types, Calendly round-robin not distributing meetings evenly, Calendly routing forms not qualifying leads, Calendly webhook not firing on booking events, Calendly API returning unexpected data or hitting rate limits, Calendly timezone showing wrong time to invitees, Calendly embed not loading in your app, or choosing between Calendly Standard vs Teams plan. Do NOT use for general scheduling strategy across tools (use /sales-meeting-scheduler), or calendar-based CRM automation patterns (use /sales-integration).


## /sales-checkout

Optimizes checkout pages, upsells, order bumps, payment processing, and cart abandonment recovery — increase average order value and reduce checkout friction. Use when checkout conversion rate is too low, cart abandonment is high, average order value isn't growing, not sure which checkout platform to pick, payment plans not converting, or buyers dropping off at the payment step. Do NOT use for full funnel strategy (use /sales-funnel), email follow-up after purchase (use /sales-email-marketing), or affiliate tracking on sales (use /sales-affiliate-program). For Groove-specific help, use /sales-groove.


## /sales-clickfunnels

ClickFunnels platform help — the category-defining all-in-one funnel builder, now ClickFunnels 2.0 (clickfunnels.com; Classic/1.0 is legacy with a deprecated V1 API): multi-step funnels + drag-and-drop page builder (PML markup, split tests), e-commerce store, email marketing + automation (Workflows + broadcasts), CRM with sales pipelines/opportunities, courses/membership + community, checkout with one-click upsells/downsells and order bumps, A/B testing, blogs, and the Backpack affiliate-management system. Organized around the "Funnel Mindset" (Attract → Sell → Upsell → Ascend → Repeat). Developer surface: V2 REST API (TWO base URLs — `https://accounts.myclickfunnels.com/api/v2` for team/workspace lookups and `https://{workspace}.myclickfunnels.com/api/v2` for workspace data; auth via `Authorization: Bearer {token}` plus a REQUIRED `User-Agent` header, or OAuth 2.0 for public apps; per-team tokens from Team Settings → Developer Portal; resources for contacts (upsert by email, applied_tags, GDPR redact), products/variants/prices, orders/invoices/transactions/subscriptions, funnels/pages/split_tests, forms, courses, email broadcasts, sales pipelines, fulfillments, and webhooks; payloads use the internal `id` not the URL `public_id`; cursor + offset pagination with `expand[]`; signed webhook endpoints for contact/order/subscription/funnel events) — OpenAPI schema at `developers.myclickfunnels.com/openapi/clickfunnels-api.json`, llms.txt index published. API access is plan-gated to the higher tier. Pricing (best-effort, plan names vary by era): Startup ~$97/mo (20 funnels, 10k contacts), Pro ~$297/mo (unlimited + API access + Backpack); email billed per-send so cost scales with list size. Use when building a ClickFunnels 2.0 API or webhook integration, the API token 401s or you can't find where to generate it, the workspace-subdomain base URL is confusing, a create/update 422s because of public_id-vs-id, syncing contacts/orders into a CRM or warehouse, the platform feels buggy or page previews won't load, per-send email costs climbing as your list grows, migrating from Classic to 2.0, or choosing Startup vs Pro. ClickFunnels, clickfunnels.com, ClickFunnels 2.0, Classic 1.0, funnel builder, Funnel Mindset, myclickfunnels.com/api/v2, Bearer User-Agent header, workspace subdomain, public_id vs id, Backpack affiliate, Workflows, one-click upsell, order bump, per-send email pricing, signed webhook, GoHighLevel/Kartra/Systeme.io/Groove alternative. Do NOT use for funnel strategy across tools (use /sales-funnel), email-marketing or deliverability strategy (use /sales-email-marketing or /sales-deliverability), checkout optimization across platforms (use /sales-checkout), or course/membership strategy (use /sales-membership).


## /sales-craft

Craft platform help — AI growth engine for home services with real-time field sales coaching during in-home appointments, 24/7 AI call center with live CSR coaching, revenue recovery AI agents, Craft Intelligence analytics. Use when reps need live coaching during appointments not after, call center booking rates are too low, missed estimates and unsold jobs pile up without follow-up, comparing Craft vs Rilla vs Siro vs SalesAsk for home services coaching, setting up Craft with ServiceTitan or Salesforce, or wondering if bundled pricing is worth it. Do NOT use for virtual/video meeting note-taking (use /sales-note-taker) or building a coaching program from scratch (use /sales-coaching).


## /sales-digital-products

Sells digital products — ebooks, templates, courses, downloads, software, presets, printables. Covers pricing strategy, product-market fit, delivery, upsells, launch playbooks, and platform selection. Use when you have a digital product idea but don't know how to price or sell it, sales are flat and you need a better launch strategy, you're unsure which platform fits your product type, or delivery and upsell flow isn't converting. Do NOT use for membership/subscription sites (use /sales-membership), checkout page optimization (use /sales-checkout), or platform-specific setup (use /sales-kit, /sales-groove, etc.).


## /sales-funnel

Builds and optimize sales funnels — strategy, structure, conversion optimization, A/B testing, and analytics. Use when your funnel isn't converting, you need to build a funnel from scratch but don't know the right structure, upsell/downsell flow is leaving money on the table, you're not sure which funnel builder to use, or a launch needs a funnel strategy. Do NOT use for email marketing sequences (use /sales-email-marketing), checkout-specific optimization (use /sales-checkout), or webinar funnels (use /sales-webinar). For Groove-specific help, use /sales-groove. For SWAI-specific help, use /sales-swai.


## /sales-groove

Groove.cm platform help — GroovePages, GrooveFunnels, GrooveSell, GrooveMail, GrooveAffiliate, GrooveMember, GrooveVideo, GrooveWebinar, GrooveBlog, GrooveKart, GrooveProof. Use when a Groove module isn't working right, GrooveMail emails aren't sending, GrooveSell checkout is losing buyers, GrooveAffiliate commissions aren't tracking, GrooveMember content isn't accessible, or GrooveWebinar events won't launch. Do NOT use for general funnel strategy (use /sales-funnel), general email marketing strategy (use /sales-email-marketing), general affiliate program design (use /sales-affiliate-program), general webinar strategy (use /sales-webinar), general membership strategy (use /sales-membership), or general checkout optimization (use /sales-checkout).


## /sales-gumroad

Gumroad platform help — digital product sales, subscriptions, memberships, license keys, email broadcasts, affiliate management, Discover marketplace, Ping webhooks, and REST API. Use when setting up a Gumroad store, products not selling on Gumroad, Gumroad fees eating into profits, Gumroad vs Payhip or Lemon Squeezy, license key verification not working, Gumroad webhook or API integration, email broadcasts not reaching buyers, or affiliate program setup on Gumroad. Do NOT use for general digital product strategy (use /sales-digital-products) or checkout optimization across platforms (use /sales-checkout).


## /sales-kartra

Kartra platform help — all-in-one for coaches, consultants, and course creators (kartra.com, by Genesis Digital): pages/funnels with a visual funnel mapper, email + SMS automation, Kartra Checkouts (order bumps, 1-click upsells/downsells, payment plans), memberships/courses, video hosting, live + automated webinars, forms/surveys/quizzes, affiliate management, helpdesk, and calendars. Developer surface: inbound REST API (single endpoint `POST https://app.kartra.com/api` over HTTPS, auth via `app_id` + `api_key` + `api_password`, an `actions[]` array of commands — create/edit leads, custom fields, lists, tags, sequences, pages, transactions/refunds, subscriptions, calendars, points — hardcoded 20-calls/sec-per-App rate limit returning `429`) plus outbound API / IPN webhooks (events on purchase, tag applied/removed, lead added/updated, sequence complete, form fill, membership granted/revoked, list/sequence sub/unsub, page visit). Pricing (best-effort): Essentials ~$59/500 contacts (5 pages, 1 product, 5% transaction fee), Starter ~$99/2,500 (unlimited pages/products, 0% fee), Growth ~$189/12,500 (adds automations, webinars, affiliate management, surveys/quizzes, helpdesk), Professional ~$429/25,000 (adds API access, advanced automations, custom-code pages, real-time funnel analytics). Use when building a Kartra API integration to sync leads or tags into a CRM, the API key only authenticates after upgrading to the Professional plan, hitting the 20-calls-per-second 429 limit, IPN webhooks not firing on purchase or tag events, custom-domain redirects slowing page load, an account throttled for crossing the 0.03% spam-complaint threshold, the calendar dropping appointments, or choosing Essentials vs Starter vs Growth vs Professional. Kartra, Genesis Digital, all-in-one, coaches, course creators, funnel mapper, Kartra Checkouts, order bump, upsell, IPN webhook, app.kartra.com/api, actions array, create_lead, assign_tag, 20 calls per second, 0.03% spam complaint, Professional plan API, Kajabi/GoHighLevel/Systeme.io/ClickFunnels alternative. Do NOT use for funnel strategy across tools (use /sales-funnel), email-marketing or deliverability strategy (use /sales-email-marketing or /sales-deliverability), membership/course strategy (use /sales-membership), webinar strategy (use /sales-webinar), or checkout optimization across platforms (use /sales-checkout).


## /sales-leadpages

Leadpages platform help — landing page builder, pop-ups, alert bars, A/B testing, lead enrichment, Stripe payments, AI content, Leadmeter conversion scoring. Use when building a landing page in Leadpages, Leadpages template isn't converting, A/B test setup in Leadpages, connecting Leadpages to email or CRM, pop-up or alert bar not showing, Leadpages page is slow to load, or choosing between Leadpages Standard vs Pro plan. Do NOT use for general funnel strategy (use /sales-funnel) or email marketing sequences (use /sales-email-marketing).


## /sales-lemonsqueezy

Lemon Squeezy platform help — payments, subscriptions, tax compliance, digital product delivery, license keys, and checkout as a merchant of record. Use when setting up a Lemon Squeezy store, configuring subscriptions or usage-based billing, generating or validating license keys, webhooks aren't firing or Cloudflare is blocking them, payouts are delayed or frozen, or choosing between Lemon Squeezy vs Gumroad vs Paddle. Do NOT use for general email marketing strategy (use /sales-email-marketing) or checkout optimization strategy (use /sales-checkout).


## /sales-meeting-scheduler

Schedules sales meetings efficiently — booking pages, round-robin routing, calendar integration, reminders, no-show recovery, and meeting page conversion. Use when prospects aren't booking meetings, no-show rates are too high, round-robin isn't distributing evenly, booking page conversion is low, unsure which scheduling tool to use, or Mixmax meetings aren't working. For Yesware-specific help, use /sales-yesware. Do NOT use for lead routing rules (use /sales-lead-routing), cadence design (use /sales-cadence), or calendar-based CRM automation (use /sales-integration).


## /sales-membership

Builds and manage membership sites and online courses — course structure, content delivery, pricing models, retention, community, and platform selection. Use when members keep canceling, course completion rates are low, unsure how to price a membership, drip content isn't engaging subscribers, need to pick a course platform, or struggling to structure a membership site. Do NOT use for webinar-based selling (use /sales-webinar), checkout and payment setup (use /sales-checkout), email marketing to members (use /sales-email-marketing), or SendPulse-specific help (use /sales-sendpulse). For Groove-specific help, use /sales-groove.


## /sales-motion

Motion platform help — AI-powered calendar, task auto-scheduling, project management, meeting notes, and docs in one workspace. Use when tasks keep getting shuffled and you can't pin them to a time, AI calendar is double-booking across personal and work calendars, you want to auto-create Motion tasks from email or Slack via API or Zapier, the mobile app feels laggy or missing features compared to desktop, AI credit consumption is increasing your bill unexpectedly, Zapier integration is one-way and you need event triggers, or you're evaluating Motion vs Reclaim vs Sunsama for AI scheduling. Do NOT use for general scheduling strategy across tools (use /sales-meeting-scheduler) or choosing a dedicated AI note-taker (use /sales-note-taker).


## /sales-payhip

Payhip platform help — digital downloads, courses, memberships, coaching, store builder, marketing tools, API. Use when setting up a Payhip store or product, choosing between Payhip Free vs Plus vs Pro plan, configuring Payhip coupons or affiliate program, connecting Payhip to an email service provider, embedding Payhip on an existing website, troubleshooting Payhip checkout or payment issues, or managing Payhip webhooks and license keys. Do NOT use for general digital product strategy without a Payhip context (use /sales-digital-products).


## /sales-podia

Podia platform help — courses, digital downloads, memberships, coaching, webinars, email marketing, communities, affiliate programs, website builder. Use when your Podia checkout isn't converting, course completion rates are low, members keep canceling, email automations aren't triggering, you need to pick between Mover and Shaker plans, the 5% transaction fee is eating your margins, products aren't organized well on your storefront, Zapier integration isn't syncing, or you need help setting up upsells or affiliate tracking. Do NOT use for general email marketing strategy (use /sales-email-marketing) or membership strategy across platforms (use /sales-membership).


## /sales-reclaim

Reclaim.ai platform help — AI calendar automation for task scheduling, focus time protection, habits, smart meetings, scheduling links, buffer time, calendar sync, and workforce analytics. Use when tasks aren't getting scheduled on your calendar, focus time keeps getting overridden by meetings, habits aren't finding open slots, Reclaim scheduling links not showing correct availability, calendar sync between Google and Outlook is delayed, choosing between Reclaim and Motion or Sunsama or Clockwise, buffer time not appearing between meetings, or building automations with the Reclaim API or webhooks. Do NOT use for meeting scheduling strategy across tools (use /sales-meeting-scheduler) or CRM calendar automation (use /sales-integration).


## /sales-savvycal

SavvyCal platform help — personalized scheduling with calendar overlay, booking links, meeting polls, team scheduling (collective/round-robin/group), workflows, webhooks, REST API, and embeddable scheduling. Use when setting up SavvyCal booking links or event types, SavvyCal calendar overlay not showing for recipients, SavvyCal webhooks not firing on booking events, SavvyCal round-robin not distributing meetings evenly, SavvyCal embed not rendering on website, choosing between SavvyCal and Calendly or Cal.com, SavvyCal Zapier triggers not working, SavvyCal API returning errors, or SavvyCal paid bookings via Stripe not collecting payment. Do NOT use for general scheduling strategy across tools (use /sales-meeting-scheduler), calendar-based CRM automation patterns (use /sales-integration), or cadence/sequence design (use /sales-cadence).


## /sales-side-project-valuation

Side project valuation strategy — pricing, revenue multiples, what buyers look for, deal structuring, and marketplace selection for selling or buying a side project. Use when pricing a side project you want to sell, evaluating a project you want to buy, deciding between Acquire.com/Flippa/TrustMRR/SideProjectors/1Kprojects/Microns/Little Exits, structuring earnouts or seller financing, preparing a listing, running due diligence, or comparing revenue multiples for micro-SaaS. Do NOT use for early-stage fundraising (different problem — equity not acquisition), ongoing operations (use /sales-digital-products or /sales-funnel), or platform-specific help on SideProjectors (use /sales-sideprojectors).


## /sales-systemeio

Systeme.io platform help — budget all-in-one for bootstrappers, solopreneurs, and first-time creators (systeme.io, HQ Ireland): sales funnels + website + blog builder, email marketing + automation, CRM pipelines, online courses, community + booking calendar, affiliate management, automated webinars, physical/digital product sales, and a genuinely usable free plan (2,000 contacts, 0% transaction fees, unlimited emails). Developer surface: public REST API (base `https://api.systeme.io`, `X-API-Key` header — up to 3 named/expiring keys generated in profile settings, Bearer also accepted; resources `/api/contacts`, `/api/tags`, `/api/funnels`, `/api/products`, `/api/subscriptions`, `/api/campaigns`, `/api/orders`, `/api/webhooks`; cursor pagination via `startingAfter` + `limit`; rate limits via `X-RateLimit-Limit/Remaining/Refill` headers + `Retry-After` on `429`) plus outbound webhooks (contact created, contact tag added/removed, new sale, sale canceled). API is NOT plan-gated — works on the free plan. Pricing (best-effort): Free $0/2,000 contacts (3 funnels, 1 course, 0% fees), Startup $17/5,000 (unlimited funnels), Webinar $47/10,000 (adds automated webinars), Unlimited $97/unlimited (sub-accounts, free migration). Use when building a Systeme.io API integration to sync contacts or tags into a CRM, working around its small native-integration ecosystem with the API or Zapier/Make/Pabbly/n8n, emails arriving late or going to spam, the drag-and-drop page builder feeling restrictive, registering a webhook for new-sale or tag events, hitting `429` rate limits, paginating contacts with `startingAfter`, migrating in from another tool, or choosing Free vs Startup vs Webinar vs Unlimited. Systeme.io, systeme io, all-in-one, bootstrapper, solopreneur, free plan, funnel builder, api.systeme.io, X-API-Key, startingAfter cursor pagination, new sale webhook, 0% transaction fees, automated webinar, 60% lifetime affiliate, Kartra/GoHighLevel/ClickFunnels/Kajabi alternative. Do NOT use for funnel strategy across tools (use /sales-funnel), email-marketing or deliverability strategy (use /sales-email-marketing or /sales-deliverability), course/membership strategy (use /sales-membership), webinar strategy (use /sales-webinar), or affiliate-program design across tools (use /sales-affiliate-program).


## /sales-unbounce

Unbounce platform help — landing page builder, Smart Traffic AI optimization, Smart Copy AI copywriting, A/B testing, popups, sticky bars, Dynamic Text Replacement, AMP pages, REST API. Use when landing page built in Unbounce isn't converting, Smart Traffic not improving conversions, A/B test setup in Unbounce, popup or sticky bar not triggering, Unbounce page loads too slowly, choosing between Build vs Experiment vs Optimize plan, connecting Unbounce to CRM or email tool, or Dynamic Text Replacement not working. Do NOT use for general funnel strategy (use /sales-funnel) or general CRO methodology (use /sales-vwo).


## /sales-vimcal

Vimcal platform help — keyboard-first AI calendar for busy professionals, availability sharing, booking links, time zone management, Google Calendar and Outlook unification, Focus Mode, Vimcal EA for executive assistants. Use when Vimcal keyboard shortcuts aren't working, natural language event creation is inconsistent, availability sharing isn't generating correctly, booking links need customization, time zone display is wrong, calendar sync between Google and Outlook is broken, or choosing between Vimcal and Calendly/Reclaim/Motion. Do NOT use for meeting scheduling strategy across tools (use /sales-meeting-scheduler) or CRM calendar automation (use /sales-integration).


## /sales-webinar

Uses webinars to sell — live and automated/evergreen webinar strategy, presentation structure, registration funnels, follow-up sequences, and conversion optimization. Use when you're not sure how to structure a selling webinar, your webinar attendance rate is low, attendees aren't converting into buyers, your evergreen webinar performs worse than live, or you can't decide which webinar platform to use. Do NOT use for general funnel strategy (use /sales-funnel), email follow-up sequences (use /sales-email-marketing), or general sales call prep (use /sales-call-review). For Groove-specific help, use /sales-groove.
