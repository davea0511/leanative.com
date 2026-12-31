# Leanative.com Marketing Website — Product Requirements Document (PRD)

**Document Version:** 1.0 (Initial Draft — Incorporates Track A Discovery Stages 01–04)  
**Owner:** David Saul Austin  
**Date:** December 30, 2026  
**Repository:** `davea0511/leanative.com` (currently empty)  
**Brand Assets:** `Leanative-Brand-Kit.zip` (Personal Google Drive → `Leanative Website` folder, File ID: `1WD-6_4aAje4WIwC_QNuA8CMqZJ32l-7G`)  
**Status:** Ready for Owner Review (Open Decisions in Section 9; v1.1 to incorporate Discovery Stages 05–07)

---

## 1. Executive Overview & Purpose

### 1.1 What Leanative.com Is For
**Leanative.com** is the commercial front door for **Leanative** (*"lean native — zero waste"*), an AI workflow engineering partner founded by David Saul Austin. The website has two clear jobs:

1. **Attract and qualify the right buyers:** Convert owners and operations leaders at multi-party U.S. SMBs into paid **Workflow Waste Audit** bookings—while actively filtering out low-budget DIY shoppers and hype-driven "magic AI" inquiries before they consume founder time.
2. **Prove Leanative's approach through execution:** Serve as the first live product shipped by the Leanative software factory, demonstrating disciplined, zero-waste design, clear operational thinking, and transparent commercial terms.

### 1.2 Core Positioning
> **Core Positioning Statement:** *"Zero-waste AI automation for multi-party operations, with humans in the know."*

Leanative's guiding philosophy is **"AI doing everything with human-in-the-know."** In practice, this means software handles the repetitive chasing, document extraction, cross-checking, and routing across external parties—while designated humans review exceptions, approve high-stakes decisions, and keep full visibility through clear audit logs.

### 1.3 How Leanative Stands Apart
The 2026 SMB AI market has a sharp credibility gap: while **58%–77%** of SMBs experiment with AI tools, only **7%–14%** have integrated AI into core operations, and Gartner forecasts **over 40%** of agentic AI projects will be canceled by the end of 2027 due to runaway costs, unclear ROI, and weak controls.

Leanative.com positions Leanative squarely in the whitespace between two broken alternatives:

| Alternative Buyers Try Today | Why It Fails Multi-Party SMB Operations | How Leanative Stands Apart |
| :--- | :--- | :--- |
| **DIY No-Code & Self-Serve Agent Tools** *(Zapier, Make, n8n, Lindy, Gumloop, Copilot Studio)* | Per-seat tools break on shared company pipelines; per-step and credit meters spike unpredictably; 49% of SMBs lack in-house engineers to maintain connectors and handle edge cases. | Production-grade, custom-engineered workflows built for external-party complexity, with predictable cost boundaries and built-in error recovery. |
| **Hype-Heavy AI Agencies & Enterprise Consultancies** | Most SMB agencies hide pricing, resell fragile templates, sell "100% autonomous" hype, or lock clients into opaque retainers. Mid-market/enterprise studios charge $50K–$250K+ with 16–36 week timelines. | Transparent offer ladder starting with a fixed-scope **$5,000 Workflow Waste Audit**, 4–6 week fixed builds, explicit human approval gates, and full client ownership of code and data. |

---

## 2. Target Audience (Ideal Customer Profile) & Anti-Personas

### 2.1 Primary Ideal Customer Profile (ICP)
Leanative's value is highest for U.S. businesses whose profit margin depends on coordinating people, documents, and approvals **outside their own payroll**.

| Attribute | Target Profile | Why This Matters for the Website |
| :--- | :--- | :--- |
| **Annual Revenue** | **$5M–$50M** *(Stage 04 strongest-fit sweet spot: **$10M–$50M**)* | Firms at $10M–$50M lose $6K–$40K+/month to coordination drag and can fund $18K–$45K builds for a 4–7 month payback. Firms between $5M–$10M qualify only when contractor/vendor overhead is acute. |
| **Company Size** | **15–150 W-2 employees** coordinating **10–100+ external contractors, subcontractors, or vendors** | Large enough that inbox/spreadsheet glue breaks down; too lean to hire a $160K+/yr internal AI engineer. |
| **Hiring & Margin Posture** | Growing or margin-squeezed operators under **hiring freezes** (77% of SMBs delayed or paused hiring in 2026) | Buyers want 30%–50% more operational throughput without adding $65K–$100K/yr coordinator headcount. |
| **Primary Economic Buyer** | **Owner, Managing Partner, COO, or VP of Operations** | Owns the P&L; burned by AI hype; demands measurable ROI in 30–90 days and zero reputational risk. |
| **Operational Champion** | **Operations Manager, Project Executive, or Controller** | Loses 10–20 hours/week chasing missing paperwork, COIs, change orders, and invoice mismatches; wants exception queues and quick approvals. |
| **Risk Gatekeeper** | **Controller, CFO, or Outside Counsel** | Demands access controls, data isolation, human sign-off records, and predictable cost ceilings. |

### 2.2 Ranked Initial Verticals
Website messaging and use-case examples should lead with Tier 1A and Tier 1B, while treating Tier 2 as an explicitly unvalidated hypothesis until operator interviews confirm fit.

1. **Tier 1A (Primary): Commercial General Contractors & Specialty Trade Contractors (MEP, Restoration, Roofing)**
   - **Verified Operational Friction:** U.S. commercial construction loses $177B/year to information inefficiency (~35% of a professional's week spent hunting for information and redoing paperwork). Mid-size GCs lose 9%–14% of gross margin to rework, late RFIs, and messy change orders; 57% of contractor invoices are paid late (median 33–44 days); and 80%+ struggle to hire PMs, estimators, and craft labor.
   - **Key Multi-Party Workflows:** Subcontractor RFI chasing, submittal/COI compliance tracking, change-order drafting and sign-off routing, and subcontractor invoice-to-PO reconciliation.
2. **Tier 1B (Primary): Residential & Commercial Property Managers**
   - **Verified Operational Friction:** Operating expenses grew 6% YoY while rent growth slowed under 1%, and 71% face rising insurance costs. Property and facility managers spend **>60%** of their time on work-order administration and **40%** on invoice/payment processing, with 94% of finance teams still glued together by Excel.
   - **Key Multi-Party Workflows:** Tenant work-order triage, owner spending-threshold approvals, third-party vendor dispatch, vendor COI/insurance verification, and invoice reconciliation.
3. **Tier 2 (Hypothesis to Validate — Do Not Build Dedicated Vertical Pages Yet): Multi-Contractor B2B Agencies, Engineering/Inspection Firms & Logistics Brokers**
   - **Status:** *Hypothesis only.* Project-based firms managing 1099 specialists, external inspectors, and client sign-offs appear to share similar handoff waste, but require direct Stage 03/pre-launch interview validation before earning dedicated vertical pages on Leanative.com.

### 2.3 Explicit Anti-Personas ("Who We're Not For")
To protect sales time and unit economics (unqualified free calls burn ~$2,000+ in engineering time per opportunity), Leanative.com must explicitly discourage four buyer types:

1. **Solo Founders & Micro-Businesses (<$1M revenue):** Looking for $20–$50/month templates or $500 quick fixes (better served by Zapier, Make, or Lindy).
2. **Marketing / SEO-Only Bot Shoppers:** Looking for AI blog generators, social media schedulers, or cold-email spam bots.
3. **"100% Autonomous, Zero-Human" Hype Buyers:** Unwilling to define business rules, exception thresholds, or human review checkpoints.
4. **Large Enterprises ($500M+ revenue):** Requiring 9-month procurement RFPs, massive onshore/nearshore staffing pods, or Leanative-hosted enterprise SaaS compliance programs.

---

## 3. Validated Pain Points, Triggers & Buyer Objections

### 3.1 Core Buying Triggers
Prospects arrive at Leanative.com when one or more of these concrete triggers hits:
- **Multi-Party Handoff Waste:** Jobs, work orders, or billing stall waiting on external parties (RFIs, change orders, vendor quotes, COIs, lien waivers, or client sign-offs).
- **Hiring Freeze Wall:** Volume is growing, but leadership refuses to add another $65K–$100K/year ops coordinator—or cannot find qualified PMs/coordinators to hire.
- **The Pilot-to-Production Gap:** The company already pays for ~5 disconnected AI/SaaS tools (median SMB), yet nothing is wired into core ERP, accounting, or project-management operations—and 68% cannot prove ROI.
- **Margin & Cash-Flow Drag:** Late invoicing, missed change orders, or rework are visibly eroding gross margin.

### 3.2 Buyer Objections & How Leanative.com Addresses Them
Every major section of Leanative.com should preemptively neutralize the four primary objections surfaced in Discovery Stages 02–04:

| Buyer Objection | Underlying Fear | How Leanative.com Answers It Directly |
| :--- | :--- | :--- |
| **"Will this break mid-job or embarrass us in front of a client/subcontractor?"** | Hallucinated emails, wrong payouts, silent failures, and reputational damage. | Show the **Human-in-the-Know** workflow: deterministic rules run first; AI extracts and drafts; **explicit human approval gates** (in Slack, Teams, email, or a clean review queue) catch every exception and external commitment before anything goes out. |
| **"How do we know what the AI actually did if something goes wrong?"** | Black-box automation, compliance exposure, and zero accountability. | Highlight **full audit logs**, traceable decision history, instant human override, and alignment with emerging oversight standards (e.g., Colorado ADMT SB 26-189, EU AI Act Art. 14). |
| **"Are you going to trap us in an opaque monthly retainer or runaway token bill?"** | Agency lock-in ($5K–$15K/mo forever) and surprise usage bills (Gartner warns of >50% token-pricing overruns). | Publish a **transparent 3-step offer ladder**, state clearly that **clients own 100% of their code, accounts, and data**, explain token cost caps / bring-your-own-API-key transparency, and make ongoing care optional. |
| **"Where does our sensitive business data go?"** | Data leaks, unauthorized AI model training, and security bottlenecks (cited by 49%–50% of SMBs). | State clearly that Leanative deploys into the **client's own cloud/environment (or isolated boundaries)** by default, with zero training of public models on client data. |

---

## 4. Offer Ladder & Transparent Pricing

Stage 04 proved that hiding pricing behind "Book a Free Call" attracts sub-$5K DIY inquiries and destroys unit economics (driving effective CAC above $10,000). Leanative.com must publish clear price anchors so right-fit buyers self-select in and wrong-fit buyers self-filter out.

### 4.1 Published Three-Step Offer Ladder

| Offer Step | Published Price Anchor | Timeline & Scope | Buyer Outcome |
| :--- | :--- | :--- | :--- |
| **Step 1: Workflow Waste Audit** *(Paid Entry Wedge)* | **$5,000 fixed** *(Optional: 50% credited if Core Build is signed within 30 days — see Open Decision #2)* | **1–2 weeks.** Map one high-friction multi-party workflow end-to-end, capture mandatory pre-build baselines (minutes/instance, error/rework rate, monthly volume), design the Human-in-the-Know architecture, and deliver a fixed-price build spec + ROI payback model. | Eliminates guesswork before committing to a full build. Client keeps the complete audit and architecture blueprint regardless of next steps. |
| **Step 2: Core Workflow Build** | **Starting at $18,000** *(Typical fixed-scope build: **$28,000**)* | **4–6 weeks.** Build and ship one production multi-party workflow connecting 3–5 existing systems (e.g., email, PDFs, ERP/QuickBooks, PM tool), including Human-in-the-Know approval gates, exception queue, audit logging, and team handoff training. | A live, owned production workflow engineered for reliability—targeting 4–7 month payback against $5K–$15K/mo in coordination drag. |
| **Step 3: Optional Care & Monitoring Retainer** | **$3,500 / month** *(Optional ongoing SLA; see Open Decision #2 on publishing floor)* | **Monthly.** Ongoing monitoring, connector/API maintenance, drift checks, evaluation tuning, and transparent inference handling (capped token allowance or direct client API key pass-through). | Keeps production workflows reliable as vendor APIs, document formats, and business rules evolve—without hiring internal engineers. |

### 4.2 On-Page ROI & Comparison Framing
The Pricing section must include two practical buyer-decision aids:
1. **ROI & Payback Framing:** Anchor the investment directly against real operational costs—replacing **$5,000–$15,000/month** in manual coordinator overhead, rework, or delayed billing—rather than comparing against $29/month software subscriptions.
2. **"How We Price vs. DIY & Agencies" Comparison:** A clean, non-hype 3-column table comparing DIY tools (low sticker price, hidden engineering/maintenance/overage traps), traditional AI agencies (hidden prices, template lock-in, forced retainers), and Leanative (transparent fixed audit → fixed build → optional care, full client ownership).

### 4.3 Open Decision for David: "Build & Handoff (No Retainer)" Option
> **Flagged Open Decision:** Stage 03 strongly recommended offering a clean **"Build & Handoff (No Retainer)"** option to reinforce *"lean native — zero waste"* and eliminate retainer lock-in fears. Stage 04 modeled the financial importance of retainer continuity (noting higher churn in project-only shops) and did not directly price a standalone no-retainer handoff package. **Before final pricing copy is locked, David must decide** whether to:
> - Explicitly publish a **"Build & Clean Handoff (No Retainer Required)"** option alongside the optional $3,500/mo Care Retainer (and whether to add a fixed handoff/documentation/training fee or slightly higher build floor to protect margins), **or**
> - Require a short 60–90 day stabilization period before optional handoff.

---

## 5. Site Map, Page-by-Page Requirements & Conversion Funnel

### 5.1 Lean v1 Site Map
Following "zero waste," v1 launches with a tight, high-conviction page structure—no blog, no empty case-study graveyard, and no unnecessary subpages:

1. **Home (`/`)** — Complete commercial narrative, qualifier, visual workflow, top industry use cases, pricing overview, trust/ownership proof, and primary CTA.
2. **How It Works (`/how-it-works`)** — Deeper walkthrough of the Human-in-the-Know model, deterministic + AI architecture (in plain business language), exception queues, and client-environment deployment.
3. **Industries (`/industries`)** — Focused operational breakdowns for **Construction & Specialty Trades** and **Property Management** (with concrete before/after workflow maps; Tier 2 B2B services held back until validated).
4. **Pricing (`/pricing`)** — Full 3-step Offer Ladder, ROI payback framing, "Leanative vs. DIY & Agencies" comparison, ownership terms, and FAQ.
5. **Book a Workflow Waste Audit (`/audit`)** — The Qualifying Intake Form and booking flow (replaces generic "Contact Us").
6. **Legal Pages (`/privacy`, `/terms`)** — Privacy Policy, data-handling notice, and Terms of Use.

*(Note: Navigation bar stays minimal: `How It Works`, `Industries`, `Pricing`, and one high-contrast button: **`Book a Workflow Audit`**.)*

### 5.2 Conversion Funnel: Qualifying Intake → Paid Audit
**Strict Rule:** Replace generic "Contact Us" and open "Book a Free 30-Min Discovery Call" calendars with a structured **Qualifying Intake Funnel**.

1. **Short 4-Field Qualifying Intake Form (`/audit` & embedded CTA modal/section):**
   - **Company Size / Annual Revenue Band** *(dropdown: <$2M, $2M–$5M, $5M–$10M, $10M–$25M, $25M–$50M, $50M+)*
   - **External Parties & Systems Involved** *(e.g., number of subcontractors/vendors/clients + core tools like Procore, AppFolio, QuickBooks, Email/Excel)*
   - **Primary Broken Handoff / Bottleneck** *(short text or checkboxes: RFIs/Submittals, Work Orders, Vendor COIs/Compliance, Subcontractor Billing/Reconciliation, Other)*
   - **Target Project Budget Tier** *(dropdown: Under $5K, $5K Audit / $18K+ Build, $30K+ Multi-Workflow, Exploring)*
   - Plus standard contact fields (Name, Work Email, Company, Role).
2. **Automated Routing Logic:**
   - **Qualified ICP Leads** ($5M–$50M revenue, multi-party bottleneck, aligned budget) → Immediate confirmation + calendar link for a **focused 20-minute Triage Screen** to scope and book the **$5,000 Workflow Waste Audit**.
   - **Sub-Threshold / Anti-Persona Leads** (<$5M DIY budget or marketing-only requests) → Graceful, helpful redirect to a **free Self-Assessment Checklist** (e.g., *"DIY vs. Custom Engineering Readiness Checklist"*) so Leanative stays respected without burning founder calendar hours.

### 5.3 Key Homepage Section-by-Section Requirements

| Section | Goal | Required Content & Elements |
| :--- | :--- | :--- |
| **1. Hero & Value Prop** | Communicate category, target, and differentiation in <5 seconds. | Headline anchored on *"Zero-waste AI automation for multi-party operations—with humans in the know."* Subhead naming external contractors/vendors, fixed-scope delivery, and human oversight. Primary CTA: **Book a Workflow Waste Audit**; Secondary CTA: **See How It Works**. |
| **2. "Who We Help / Who We're Not For" Qualifier** | Self-select $10M–$50M (and high-friction $5M–$10M) ops leaders; repel tire-kickers. | Two side-by-side cards: **Built For** (U.S. SMBs coordinating 10–100+ external contractors/vendors, owners/COOs facing hiring freezes, messy multi-party handoffs) vs. **Not Built For** (solo <$1M shops, marketing/SEO spam bots, "100% autonomous" hype seekers, enterprise RFP cycles). |
| **3. "How Human-in-the-Know Works" Visual Diagram** | Make the philosophy concrete and remove fear of rogue AI. | Clean, scannable 5-step horizontal/vertical visual flow: **(1) Trigger & Intake** (email/PDF/portal from sub, vendor, or tenant) → **(2) Automated Extraction & Rule Check** (deterministic checks first, AI extraction) → **(3) Exception Detection** (flags missing COI, price mismatch, or out-of-policy request) → **(4) 30-Second Human Approval Gate** (Ops lead approves/edits in Slack, Teams, email, or review queue) → **(5) Action & Audit Log** (updates ERP/PM tool + permanent timestamped trail). |
| **4. Industry Use Cases (Tier 1A & 1B First)** | Prove deep understanding of real operational friction. | Two rich, concrete tabs or cards: **Commercial Construction & Trades** (RFI chasing, COI compliance, change orders, sub-invoice matching) and **Property Management** (work-order triage, owner approval thresholds, vendor dispatch, invoice reconciliation). Show clear "Before (Manual Glue) → After (Human-in-the-Know)" flows. |
| **5. Transparent Pricing & Offer Ladder** | Anchor budget expectations upfront and build trust against opaque agencies. | 3-card ladder: **$5,000 Workflow Waste Audit** (1–2 wks) → **Core Workflow Build** (*Starting at $18,000*, typical $28,000, 4–6 wks) → **Optional Care & Monitoring** ($3,500/mo). Include payback framing vs. 1–2 ops coordinators and link to full `/pricing` comparison. |
| **6. Ownership, Security & Auditability Proof** | Satisfy Controllers, CFOs, and cautious Owners without fake claims. | 4 concrete trust pillars: **(1) You Own Everything** (code, workflows, accounts, data—zero lock-in), **(2) Runs in Your Environment** (client-hosted / isolated cloud default; no training public AI on your data), **(3) Built-In Audit Trails** (every AI action and human approval logged), **(4) Baseline-First ROI** (we measure time and error rates before writing production code). |
| **7. Qualifying Audit Booking CTA** | Convert ready buyers into structured intake submissions. | Direct transition to the 4-field **Workflow Waste Audit Intake** with clear expectation setting (*"Takes 2 minutes. If we're a fit, you'll get a 20-minute triage link—no pitch deck, no pressure."*). |

---

## 6. Brand, Design & Technical Guardrails

### 6.1 Brand System & Assets
- **Source of Truth:** All visual design must strictly follow `Leanative-Brand-Kit.zip` (Drive File ID: `1WD-6_4aAje4WIwC_QNuA8CMqZJ32l-7G`), including its brand guidelines, color tokens, typography scale, and light/dark logos and lockups.
- **Visual Tone:** Clean, industrial-precision, executive-ready. No glowing purple robot brains, no stock "AI hand touching hologram" imagery, and no generic SaaS gradients. Use crisp typography, structured diagrams, and high-contrast tables.
- **Favicon Placement Requirement (Mandatory):** When built in `davea0511/leanative.com`, the complete favicon set from the brand kit must be placed **both** in `/favicons/` **and** in the site root (`/`).

### 6.2 Performance, Accessibility & Build Hygiene
- **Fast, Mobile-First Experience:** Target near-instant page loads (Core Web Vitals green; Lighthouse Performance >= 95 on mobile and desktop). Many construction and property-management operators will open `Leanative.com` on a phone from a job site or between meetings.
- **Accessibility:** WCAG 2.1 AA contrast compliance across light/dark lockups, full keyboard navigation on forms and tabs, and clear semantic headings.
- **Repository:** All code and assets version-controlled in `davea0511/leanative.com` (exact web framework and hosting pipeline to be finalized in Stage 05).

### 6.3 Analytics & Conversion Tracking
Implement lightweight, privacy-respecting analytics from Day 1 to measure funnel health without bloating load speed:
- Page views and traffic source/UTM attribution (to separate referral, outbound, and organic visits).
- Scroll depth and section engagement (specifically on "Who We're Not For," the Human-in-the-Know diagram, and Pricing).
- Funnel step events: `intake_started` → `intake_submitted` → `icp_qualified` vs. `sub_threshold_routed` → `triage_booked`.

---

## 7. Compliance & Trust Requirements

Stage 02 and Stage 03 identified concrete 2026–2027 regulatory requirements that directly govern `Leanative.com`:

1. **FTC Truth-in-Advertising & Testimonials (Zero Fake Proof):**
   - Under the FTC's **Consumer Reviews and Testimonials Rule** and its dedicated **AI Enforcement Unit** (penalties up to $53,088 per violation), `Leanative.com` must **never** display fabricated testimonials, placeholder client logos, AI-generated quotes, or unsubstantiated ROI promises.
   - Any cited industry statistics (e.g., construction rework or SMB AI integration rates) must be attributed accurately, and Leanative's capabilities must be described honestly as **human-in-the-know**—never "100% autonomous" or "zero error."
2. **AI Transparency & Chatbot Disclosures (EU AI Act Art. 50 & U.S. State Laws):**
   - **EU AI Act Article 50** (enforceable August 2, 2026) and state laws such as **Colorado's Chatbot Safety Act (HB 26-1263)** require clear disclosure whenever a visitor interacts with an AI chatbot.
   - *v1 Recommendation:* **Do not include an AI chatbot on v1** (the structured 4-field intake form converts and qualifies better with zero hallucination risk). If an interactive AI assistant is ever added later, it must display an upfront, unmistakable AI disclosure.
   - **No Undisclosed Synthetic People:** In alignment with the EU AI Act and the **New York AI Transparency in Advertising Act** (effective June 9, 2026), do not use undisclosed AI-generated human headshots or synthetic video spokespeople.
3. **2026 U.S. State Privacy Laws & Data Handling:**
   - With 22 U.S. states enforcing consumer privacy statutes (including CA, CO, CT, MD, NY) plus GDPR for EU visitors, `Leanative.com` must ship with:
     - A clear, plain-English **Privacy Policy** (`/privacy`) explaining what intake form data is collected, how it is used, retention windows, and how to request deletion.
     - Explicit consent/notice on the intake form and a lightweight cookie/consent banner if any non-essential analytics or ad pixels are enabled.
     - A plain statement confirming Leanative does not sell lead data and does not train public AI models on client workflow data.

---

## 8. Success Metrics & Validation Plan

Following *"zero waste,"* validation runs in two disciplined gates so copy and positioning are tested against real buyer behavior.

### 8.1 Pre-Launch Validation Gate (Operator Interviews — Weeks 1–2)
Before locking final vertical copy for launch:
- **Sample:** Conduct **12–15 structured 30-minute interviews** with Owners, COOs, or Ops Managers at $5M–$50M firms (target split: 5–6 Contractors, 5–6 Property Managers, 2–3 Tier 2 B2B Services).
- **Pass Thresholds to Lock Copy:**
  - **>= 60%** (8+ interviewees) rank a multi-party handoff workflow in their top 2 operational bottlenecks.
  - **>= 50%** quantify **$5,000+/month** (or 15+ staff hours/week) in measurable coordination waste.
  - **>= 40%** express willingness to fund a paid diagnostic/audit with fixed scope and human approval gates.
- **Explicit Falsification Trigger (Pivot Rule):** If **< 30%** of interviewed operators quantify $5,000+/month in multi-party coordination waste—or if **> 70%** cap total automation budgets under $3,000—**do not launch with the current ICP/copy.** Pivot either toward back-office finance/accounting close workflows or upmarket to $25M–$150M mid-market operators.

### 8.2 Post-Launch Website KPIs (First 60 Days / First 300 Targeted ICP Visits)

| Metric | Target Benchmark | Guardrail / Action Trigger |
| :--- | :--- | :--- |
| **Visitor-to-Inquiry Conversion Rate** | **>= 2.5%** *(Stage 03 target; Stage 04 conservative floor with strict price anchoring is **1.5%**)* | If **< 1.0%** after 300 targeted visits, test reframing "human-in-the-know" to outcome-first *"Exception-Free Operations & Built-In Audit Guardrails"* or reposition site primarily as a warm-referral/outbound proof asset. |
| **Lead Qualification Rate (ICP Match)** | **>= 50%** of submissions match $5M–$50M multi-party ops profile | If **> 70%** of submissions are anti-personas (<$1M solo/marketing bots), tighten hero copy and make price floors more prominent above the fold. |
| **Triage-to-Paid-Audit Conversion** | **>= 25%** *(Stage 04 target hypothesis: **40%**)* | If < 20%, review whether $5,000 audit friction needs a milestone structure or clearer deliverable preview on `/pricing`. |
| **Paid-Audit-to-Core-Build Conversion** | **>= 50%** | Tracks whether the audit deliverable builds sufficient trust and ROI clarity to close $18K–$28K+ builds. |
| **Mandatory Audit Baseline Capture** | **100%** of paid audits | Every audit must record (1) minutes/instance, (2) error/rework rate, and (3) monthly volume before production build begins. |

---

## 9. Open Decisions & Discovery Roadmap

### 9.1 Open Decisions for David to Finalize Before Design & Copy Lock
1. **"Build & Handoff (No Retainer)" Offer Structure:** Decide whether to publish a standalone no-retainer handoff option alongside the optional $3,500/month Care Retainer—and if so, how to price the handoff/documentation/training scope so margins stay healthy without alienating lock-in-averse buyers.
2. **Exact Public Pricing Copy Details:**
   - Confirm whether the optional Care Retainer is published as **"$3,500/month"** (Stage 04 modeled standard) or **"Starting at $2,500/month"** (Stage 04 floor).
   - Confirm whether to publicly advertise the **50% ($2,500) Workflow Waste Audit credit** when a client signs a Core Workflow Build within 30 days.
3. **Revenue Band Framing on Public Pages:** Confirm whether public qualifier copy states **"$10M–$50M"** (Stage 04 margin sweet spot) or **"$5M–$50M"** (including high-margin $5M–$10M firms with heavy contractor overhead).
4. **Day-One Verifiable Proof Assets:** Confirm which real, FTC-compliant proof assets will ship on v1 (e.g., an anonymized workflow architecture teardown, a live interactive walkthrough of a Human-in-the-Know approval queue, and/or the "Built by the Leanative Software Factory" build log for `Leanative.com` itself).

### 9.2 Discovery Roadmap (Inputs for PRD v1.1)
This v1.0 PRD captures Discovery Stages 01–04. The remaining Track A Discovery stages will feed directly into **PRD v1.1** prior to engineering build:

- **Stage 05 — `05. Technical Feasibility & Moat Audit`:** Locks the website tech stack, hosting/deployment pipeline for `davea0511/leanative.com`, exact client-VPC deployment narrative (avoiding premature SOC 2 deadlocks), and reusable software-factory modules.
- **Stage 06 — `06. Go-to-Market & Distribution Fit`:** Locks initial traffic channels (warm network, LinkedIn outbound, vertical partnerships), CRM/scheduling tooling behind the 4-field intake form, and the self-assessment lead magnet for sub-threshold inquiries.
- **Stage 07 — `07. Risk, Legal & Compliance Gate`:** Finalizes reviewed legal copy (`/privacy`, `/terms`), FTC claim substantiation sign-off, cyber/E&O liability boundaries, and final compliance sign-off before launch.
