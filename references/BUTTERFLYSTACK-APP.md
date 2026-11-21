# Butterflystack back office: the whole app

Butterflystack runs on one back office. Leads come in, get sold to and paid, the work gets delivered, students take courses, staff are run and paid, and the books get kept. All of it sits on one contact record and one payment record.

This file maps every module: what it does, its main screens, and how the modules connect. It is the index for the module packages (Contacts, Courses, Payments, Loyalty & referrals, Promotion library, Notifications, Reviews, Course checkout flows, and the update sets).

---

## 1. Where the designs live

| Canvas | Holds | Size |
|---|---|---|
| **Part 1 · Butterflystack Prototype Demos** (public) | The original modules: Bookings, Email, Payments, Courses, Loyalty, HR, Bank & books, Audit log, Client portal, Affiliates, Sales reps, Pages, Quizzes, Resources and Tasks | about 480 screens, full (no new files) |
| **Part 2** (private) | Newer work: Reporting, Targets & alerts, Letters & corps, Staff app, Course store, Invoices, Form builder, Funnels & page builder, Course checkout & upsells, Update sets, **Contacts** | about 300 screens |

**Contacts moved to Part 2.** Part 1 keeps its contact files so old links still open.

---

## 2. Shared layout and house rules

### Side menu (collapsible)
- **216px open**, with a **56px icon rail** when collapsed.
- **Jump to…** search.
- Pins (hover any page and pin it).
- Folding groups; the menu's state is remembered on the device.
- The menu groups are the module map below.

### Brand and UI rules
- Colours: green #274B3C, ink #1C2A26, lemon #58B936 / #74CC52, cream #FBFCF8, light green #E6F5DE, border #DDE4DB.
- Manrope for headings, DM Sans for text.
- **No red.** Warnings and problems use amber: #FFF4DB, #6B4100, #E0A100.
- Compact, space-efficient screens. Every table has **Created** and **Updated** columns.
- Editing happens in **half panels with numbered sections**, with a ◨ wide view where it helps.
- Lists have saved views (chips with counts), filters, search, resizable columns, select-all-matching, bulk actions and CSV export.
- Archive is used instead of delete wherever records are referenced elsewhere.

### Money
- Naira (₦) through **Paystack**: card, bank transfer and USSD.
- US dollars ($) through **Stripe**.
- Where allowed, the client picks the currency.
- Points: **100 points = ₦1,000**, and they can pay part of an order or invoice.

---

## 3. Module map (in menu order)

### Pinned

**Dashboard** (Part 2 · Reporting)
- Key numbers, sales, growth & spend and money cards. Click any card to open its report.
- Tabs: Delivery (projects on time, tickets against SLA, bookings and no-shows), Marketing (leads by source, form and quiz conversion, ads, email and SMS) and People (performance, attendance, reports, learning).
- **Customise** which cards show.
- A sales rep sees only Sales and Growth, and only their own numbers.

**Reports** (Part 2 · Reporting)
- Every report, with its area, headline, change, dashboard and schedule.
- Examples: average order value, what sells most, ad campaigns (spend, cost per lead, return), attendance and lateness, blocked actions.
- **Who sees what:** areas per role, and reps see their own numbers only.

**Targets & alerts** (Part 2)
- One number to aim for on each KPI, with progress and status. Example: first reply to new leads within 15 minutes.
- **Alert rules:** when, who and how (WhatsApp, email, push, in-app). Examples: money leaking above ₦5m, slow first reply.
- Alerts sent: opened, seen, fixed with a note.
- Quiet hours and a daily summary.

**Contacts** (Part 2 · full package: `CONTACTS-MODULE.md`)
- People, Businesses and **Settings** (custom fields, tags, segments, field categories).
- Lead scoring: 7 engagement sources plus fit, banded Hot / Warm / Cold.
- The contact record: Activity, Inbox, Notes, Resources, Portal & courses, Invoices and Bookings.
- The business record, with buying group and the client's collaborators.

### Sell

**Pipelines** (Part 1)
- Pipelines list and board: drag cards between stages.
- New pipeline flow (details, stages, review), and stage colours.
- **Project pipelines** (Website + AI Agent): stages with ◆ milestones that sync to Projects.

**Sales team** (Part 1 · Sales reps)
- Leads, each with an owner and why it was assigned.
- Abandoned leads go back to the pool and are auto-assigned.
- A won lead is credited to the rep with the most touches.
- **60 call ideas** in 5 stages, and objection handling (acknowledge, ask, answer, next step).
- Value-content library with one-tap WhatsApp share and tracked links.
- Clients each rep sold to: gone quiet, falling behind, call tasks.
- **Rep app** (phone and desktop): today (weekly touches, due today, new leads), my clients with their health and course progress, and a client coaching view.

**Payments** (Part 1 and Part 2 · package plus update set)
- **Products:** service, course, plan and bundle. A course product gives course access when paid.
- **Plans & prices** (provider mappings, import a provider price) and **Pricing pages** (FAQ groups, exchange rates).
- **Checkouts**, edited in a split panel.
- **Orders:** skipped brief, quote needed. Mark as paid sets up the project from the service template.
- Quotes, Requests and Intake forms.
- **Transactions:** payments and events, the invoice each is linked to, method, and GHL delivery.
- **Invoices** (Part 2):
  - Created by a sale, plan or renewal (numbered and locked), or written by hand.
  - Templates Classic, Bold and Minimal.
  - The client picks NGN or USD; points can be used.
  - Paid in the client's portal.
- **Coupons and bundles:** codes on chosen products only, and bundle products.
- API keys and webhooks.

**Loyalty & referrals** (Part 1 · package)
- Members (clients and affiliates, top referrers and earners).
- Ways to earn.
- Referral links and codes (clicks, sign-ups, paid clients, QR).
- Cash withdrawals with an account-name check (blocked when the name doesn't match), approve, and mark paid.
- **Affiliates:** sign-up on phone and desktop (email code, payout account that must match the name, waiting for approval), and affiliate-only portal views.

**Promotion library** (Part 1 · package)
- Products to promote, links and commission.
- Materials (for example, a WhatsApp message with `{{link}}`).
- Affiliates and clients who are promoting (clicks, sales, commission).
- Rules, and a "coming soon" state while materials are updated.

### Market

**Email & messaging** (Part 1, plus Part 2 additions)
- Campaigns, automations (welcome series, steps, stop rules) and SMS broadcasts.
- Branding kit, building blocks, and the **Email Builder** (formatting toolbar, live preview, audience and exclusions).
- Templates. Examples: the payment receipt, and "New invoice for you".
- **Notifications:** for clients (portal access given, enrolled in a course) and for the team.
- Sent & logs: reps send as themselves.
- Link tracking: short links, clicks, bots filtered out.
- Preview & test on desktop, tablet and mobile.
- Holidays, including a moon-sighting date to confirm.

**Notifications** (Part 1 · package)
- **Announcement bars** by audience: Black Friday, points about to expire, push a product to course members, overdue invoice warning.
- Push setup (iPhone home screen) and a sent log.

**Reviews** (Part 1 · package)
- Automatic review requests after delivery.
- Google Business Profile replies and a website widget (with embed code).
- Course and training suggestions from clients: votes, plan, reply.

**Pages & SEO** (Part 1)
- Pages with Google and share previews, and issues to fix.
- Bulk header and footer, and redirects.
- Defaults (title format, share image, business details) and the funnel pages list.

**Resources** (Part 1)
- Library (single items and collections), categories and sub-categories, requests, and who downloaded.
- Public pages: resources home, browse, collection page (request or enter a code), private collection viewer.

**Quizzes & Surveys** (Part 1)
- Question editor with points per choice.
- Results & scoring: score bands set a tag, a pipeline stage and a recommended product.
- **Report pages** designer (web, email, phone).
- Lead reports: what the person did after seeing their report.
- Variables for reports, thank-you pages, emails and WhatsApp.

**Forms & submissions** (Part 2 · Form builder)
- New form: name, who fills it in, module, starting point.
- **Builder:** sections → rows (1 or 2 columns) → 28 elements. Business details save to the CRM business record, and there is a product and payment step.
- Settings: unfinished forms, spam, privacy, notifications.
- **Submissions** from every form in one place, with answers editable.
- **Unfinished forms:** who stopped, reminders, where people stop by step.
- Split tests.
- Forms are used by the portal onboarding, Careers, Funnels, Courses and Intake.

**Funnels & page builder** (Part 2)
- **Funnels:**
  - Start from one of 6 flows or blank.
  - Steps are stacked, each with its configuration: page, form or product, next step, bumps, tracking.
  - Automation rules per step: tags, pipeline, messages, course enrolment.
  - A/B tests, deadlines (fixed or evergreen), leads and sales.
- **Drag-and-drop builder:**
  - Structure is section → row (1–4 columns) → element. Ready-made blocks.
  - Elements: buttons with actions, calendar (reads Bookings), form (reads Forms), product (reads Payments), pricing table, countdown, FAQ, image slider, logo row, video formats, bulleted list.
  - Popups, including two-step checkout and an exit offer.
  - Order confirmation page.
  - Layers, visibility per device, page style, variables with fallbacks, history, and the media library.
- **Simple editor** for locked templates: edit the words, prices and buttons only.

### Deliver

**Projects & tasks** (Part 1)
- Project templates with milestones mapped to pipeline stages, and a client updates log.
- Tasks: an overview band, by status, and by milestone.
- Task detail: comments and internal notes.
- Task templates.

**Tickets** (Part 1)
- Full-screen ticket: chat, details, files and voice notes.
- New ticket (for example, logged from a phone call).
- Saved replies, queues and response times.

**Client portal** (Part 1)
- **Back office:** all clients, invite, collaborators (Can view / comment / approve), roles & permissions, menu & visibility, branding & address, activity log.
- **Client side** (phone and desktop): home, projects, orders and requests, tasks, tickets, **invoices (pay in ₦ or $)**, rewards and points, courses, reviews, files and links.
- First sign-in uses a form from Forms.

**Bookings** (Part 1)
- Calendly-style public booking (paid).
- All bookings and month calendar.
- Availability and days off, booking forms, reminder sequences (email and SMS), and Google Meet.

**Website + AI Briefs** and **Prototype demos** (Part 1)
- Briefs for client builds.
- Prototype demos: catalogue, invites with a password shown once, client comments on screens.

### Content

**Courses** (Part 1 and Part 2 · package plus update set)
- **Courses:** product and price from Payments, course image, certificate design.
- Video and audio lessons with workbooks.
- Assignments and results (approve them with cash points).
- Lesson comments.
- **Certificates:** 3 designs (Classic, Modern, Professional), set a default, issued certificates with a check page.
- **Course store** (Part 2): store page, bundles, coupons, drafts, choose which lessons are free, free-lesson leads, orders.
- **Coming soon** courses: waitlist, waitlist price, launch day.
- **Public pages:** course store, course page, free lesson (lead capture), enrol on desktop and phone.
- **Course checkout & upsells** (Part 2 · package):
  - 3 checkout designs, each as a full page or a popup / drawer.
  - Signed-in fast checkout, and sign in with a WhatsApp code.
  - Order bumps, a one-time offer after payment, and automatic suggestions.
- **Update set:** new sales columns, an "After they pay" section, failed-payment handling, a free-lesson leads tab, and "Ask for an email".

**Community** (Part 1)
- Spaces with join rules, posts (flagged spam: remove and mute), members (roles, badges), questions waiting for a coach, and live Q&A with RSVP and replay.

**Sales Playbook**
- The call ideas, objections and value content from the Sales team.

### Team (staff's own area)

**My HR**
- Overview, pay (confirm a payment was received), leave, salary advances and documents.
- Corps members also see their service year and clearance letters.

**Learn**
- My path to the next rank, monthly targets, staff courses, timed tests, internal certificates.
- Assignments that work like client projects.

**Staff app** (Part 2, phone)
- Today: clock in, score, tasks, report due.
- Documents to sign (with a code by phone).
- Ask for a correction, salary advance, leave, overtime, payslips, queries.

### Admin

**Team & access**
- Team members with role, status, 2-step sign-in and last sign-in.

**HR**
- Records, directory, attendance, leave, queries, reviews, policies, assets, exits, staff forms.
- **Letters** (Part 2):
  - Shared letterhead and templates: acceptance, monthly clearance, training bond, promotion.
  - Signatures and stamps; letters auto-sign when every rule passes.
  - Released letters are locked and carry reference numbers.
  - Corrections, such as a bank change with proof.

**Performance**
- Daily reports (missing, late), tasks and tickets (deadlines, first reply, client rating).
- Scoring rules, penalty points, and bonuses or deductions passed to payroll.

**Team learning**
- People and ranks, and promotion readiness.

**Corps & interns**
- NYSC posting letter, acceptance and a secure onboarding form.
- Service, monthly clearance and the training bond (two signatures).
- Intern offer.

**Recruitment**
- Job posts (shown on the **Careers** page), applicants with stages and scores, interviews (the applicant picks a time), offers.
- Onboarding checklist and secure new-hire link.

**Payroll**
- Monthly run with the owner's approval, overtime approval, payslip queries.
- **PAYE, pension, NHF and NSITF** remittances; 2026 tax bands and rules.

**Bank & books**
- Bank lines matched to the books automatically.
- Accounts (bank against books).
- Expenses and payouts, including withholding tax on contractor invoices.
- Bill types and categories, and bank-charge rules.
- Owner transfers are kept out of income and expenses.

**Audit log**
- Every change in the app, locked and chained so nobody can edit or delete it.
- Money entries, blocked sign-ins.
- Signed exports for banks and auditors.

**Scripts & tracking**
- Scripts and pixels by cookie category.
- Meta Conversions API, a delivery log with retries, cookie consent banner.

---

## 4. How the modules connect

```
Forms / Quizzes / Funnels / Resources / Bookings ──► Contacts (record, score, tags, segments)
                                                        │
                    Pipelines ◄── Sales team ◄──────────┤
                                                        ▼
Payments (products, checkouts, orders, invoices) ──► Projects & tasks ──► Client portal
        │            │                                         ▲
        │            └──► Courses (access, store, upsells) ────┘
        ▼
Loyalty (points, referrals) ◄─► Promotion library / Affiliates
        │
Email & messaging · Notifications · Reviews  (every module sends through these)
        │
Reports · Dashboard · Targets & alerts      (every module reports into these)
HR · Payroll · Bank & books · Audit log     (staff, money out, the books, every change)
```

### Key rules across the app
- **One contact, one timeline.** Every event from every module lands in the contact's Activity feed and feeds the lead score.
- **Payments owns money.** Invoices from a sale, plan or renewal are locked everywhere else.
- **Clients' people are contacts, not team.** They can't sign in to the back office.
- **Forms are built once in Forms** and reused by the portal, Careers, Funnels, Courses and Intake.
- **Messages go through Email & messaging**, so templates, branding and logs stay in one place.
- **Every change is in the Audit log.** Money changes are chained and locked.

---

## 5. Packages delivered so far

| Package | What it holds |
|---|---|
| Contacts | 23 screens, `CONTACTS-MODULE.md`, 41 PNGs (14 invoices) |
| Courses (with Checkout & upsells) | site, PNGs and instructions |
| Course checkout flows | 3 designs × page / popup / drawer, upsells, instructions |
| Update sets: Courses and Payments | changed tabs only, the other tabs greyed out, vibe-code instructions |
| Loyalty & referrals | site, md, 5 PNGs per tab |
| Promotion library | site, md, 5 PNGs per tab |
| Notifications | site, md, 5 PNGs per tab |
| Reviews | site, md, 5 PNGs per tab |

**Opening any package:** run `python3 -m http.server 8080` in its folder and open http://localhost:8080. Or upload the folder as it is to Netlify, Vercel, Cloudflare Pages or cPanel.
