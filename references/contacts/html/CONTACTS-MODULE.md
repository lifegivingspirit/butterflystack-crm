# Butterflystack Contacts module: package and build guide

Contacts is where every person and business Butterflystack deals with lives: leads, clients, students, affiliates and the people at a client's business. Every other module reads from it and writes back to it:

- **Payments:** invoices, orders, balance due.
- **Courses:** enrolments, progress.
- **Client portal:** access, files, projects.
- **Tickets, Bookings, Email & messaging:** the activity feed and the inbox.
- **Loyalty:** points, referrals.
- **Forms and Quizzes:** answers saved to custom fields.

This package holds **23 clickable screens**, a **PNG pack of 41 pictures** (14 of them invoices), and this guide.

---

## 1. What is in the package

| File or folder | What it is |
|---|---|
| `index.html` | **Start here.** Every screen grouped by area, with search. |
| `view.html` | One screen at a time; arrow keys or ‹ › move between screens. |
| `*.dc.html` | The screens. Buttons, tabs, filters, panels and the side menu work. |
| `support.js`, `assets/` | Runtime and logos. Keep them next to the screens. |
| `screens.json` | The list that `index.html` and `view.html` read. |
| `CONTACTS-MODULE.md` | This guide. |
| PNG zip | 41 pictures in 7 folders: Lists, Contact record, Invoices, What the client sees, Business record, Settings, Side menu. |

**Open it on your computer:** the screens need a web server; double-clicking a file will not work. In the package folder, run `python3 -m http.server 8080` and open http://localhost:8080 (or run `npx serve .`).

**Put it online:** upload the folder as it is to Netlify (app.netlify.com/drop), Vercel, Cloudflare Pages, GitHub Pages or cPanel `public_html`.

Links to other modules (Pipelines, Payments, Courses and so on) are switched off in the package. All data is sample data.

### The 23 screens

| Area | Screens |
|---|---|
| **Lists (4)** | People list · "Portal active" saved view · Businesses list · Lead scoring and profile rules |
| **Contact record (4)** | Contact record (Activity tab) · Inbox: Tickets · Inbox: WhatsApp · Portal & courses tab |
| **Invoices (4)** | Invoices tab on the contact record · Invoice workspace (Classic, Bold and Minimal templates, naira or dollars) · Renewal paid with card and points · Client-picks invoice in US dollars |
| **What the client sees (4)** | Files & links shared to her portal · Orders & requests · Projects (post an update) · Rewards & points |
| **Business record (2)** | Business record with its people · Portal access (the client's collaborators) |
| **Settings (5)** | Custom fields (field open) · Custom fields list · Tags · Segments · Field categories |

---

## 2. Layout and navigation (every screen)

### Collapsible side menu
- **Open: 216px wide.**
  - Logo and a collapse button.
  - **Jump to…** search: type to filter the menu, then press Enter to open the first match.
  - **Pinned** pages. Dashboard, Reports, Targets & alerts and Contacts start pinned; hover any page and click the pin to add or remove it.
  - Folding groups: **General, Sell, Market, Deliver, Content, Team, Admin**. Team and Admin start folded, and a folded group shows how many pages are inside.
  - Your name and role at the bottom.
- **Collapsed: a 56px icon rail.** The order is pinned pages first, then each group with a thin line between groups. Hover an icon for its name; the arrow opens the menu again.
- **Remembered** on the device (`bfs-sidepanel2` in local storage), so collapsing it on one page keeps it collapsed on the next.
- The current module (Contacts) is highlighted with a lemon bar.

### Contacts header
- **People | Businesses | ⚙ Settings** switch in the header.
- On People: **Lead scoring**, **Import CSV**, **Export**, **+ Add contact**.
- On Settings: the header shows "Settings" and the People buttons are hidden.
- Settings opens on the same page. From Businesses, the Settings link goes to `Contacts.dc.html#settings`.

---

## 3. People list

### Saved views (tabs)
| View | Count in the sample |
|---|---|
| All contacts | 136 |
| Hot leads | 25 |
| Downloaded resources | 34 |
| Took a quiz | 23 |
| No contact in 7+ days | 25 |
| Customers | 16 |
| Portal active | 40 |
| Students | 46 |
| Open tickets | 19 |
| Unpaid invoices | 20 |
| Pay in USD | 45 |
| Outside Nigeria | 90 |

**+ Save current filters as view** names and saves your own view.

### Filters
- Search: name, email, phone or business.
- Currency, Country, Segment, Tag, Stage, Source, Portal (Active / Invited / None).
- Engagement chips: Hot, Warm, Cold.
- **Clear filters** resets them all.

### Columns
#, Contact (with business), Score, Engagement, Activity mix, Stage · Pipeline, Portal, Tickets, Courses, Balance due, Tags, Segments, Currency, Lifetime value, Country, City, Phone, Email, Source, Last activity, Owner, **Created**, **Updated**, Open.

- Contact and # stay fixed on the left while you scroll sideways.
- Columns can be resized and sorted; widths are remembered.

### Selecting and bulk actions
- Tick rows, or tick the page and then **select all matching**.
- Bulk actions: **Add tag**, **Add to segment**, **Export selected**.
- **Export** downloads a CSV of what is on screen: every column, with tags and segments separated by semicolons.
- Rows per page: 20, 25, 50 or 100.

### Activity mix
A small bar per contact that shows where their engagement comes from. There are 7 sources: Website, Email & SMS, Client portal, Tickets, Courses, Payments, Loyalty.

---

## 4. Lead scoring and profile rules

**Score = engagement 60% + fit 40%.**

| Band | Score | People in the sample |
|---|---|---|
| Hot | 60+ | 25 |
| Warm | 40 to 59 | 71 |
| Cold | under 40 | 40 |

### Engagement sources
Each source has a cap so one busy channel can't fill the score. The caps add up to 100.

| Source | Cap | What counts |
|---|---|---|
| Website | 15 | pages, quizzes and forms (5 events) |
| Email & SMS | 15 | opens, clicks and replies (5 events) |
| Client portal | 20 | sign-ins and what they do there (6 events) |
| Tickets | 10 | asking for help counts as engagement (4 events) |
| Courses | 15 | enrolments, lessons and waitlists (6 events) |
| Payments | 15 | buying and paying on time (5 events) |
| Loyalty | 10 | referrals, reviews and points (4 events) |

### Events
- Each event has: Event, Comes from, Points, Limit, Seen (30 days), **Created**, **Updated**, and an On/Off switch.
- Example events in the Client portal source:

  | Event | Points | Limit |
  |---|---|---|
  | Signed in | 1 | 1 a day |
  | Viewed an invoice | 2 | a day |
  | Downloaded a shared file | 3 | a day |
  | Approved work or answered a task | 3 | a day |
  | Requested a service | — | each order |
  | No sign-in for 14 days (clients) | negative | — |

- **Negative points** take the score down straight away and stay until the problem is fixed (for example, the overdue invoice is paid).
- Events from modules that are not switched on stay listed but don't count.

### Time and decay
- Count activity from the last **30, 60 or 90 days**.
- Older activity counts half.
- Scores update every hour, and straight away after a payment, a ticket or a sign-in.

### Fit rules (up to 100)
| Rule | Points |
|---|---|
| Business owner or decision maker | +30 |
| Core industry | +20 |
| Has paid over ₦100,000 | +26 |
| Prefers WhatsApp or SMS | +10 |
| In Nigeria or pays in USD | +14 |

### Lifecycle labels (set automatically)
| Label | When |
|---|---|
| Lead | in Contacts, no pipeline yet |
| Prospect | in a sales pipeline |
| Client | paid at least once |
| Student | enrolled in a course |
| Waitlist | joined a coming-soon course |
| Referrer | referred someone who paid |

### What happens at each band
- **Hot:** alert the assigned rep and move the contact to the top of their list.
- **Warm:** stays in nurture emails and SMS, and shows in "Warm this week".
- **Cold:** left out of promotional SMS; a re-engagement note goes out after 60 days.
- **Client at risk:** no portal sign-in for 14 days, or an overdue invoice. This is flagged.

### Preview on a contact
Pick a contact to see their score broken down by source, for example Adaeze: 83, Hot, engagement 74 and fit 96. **Save and rescore** applies the changes to every contact; **Reset to defaults** undoes them.

---

## 5. Contact record

### Header
- Breadcrumb: Contacts / view / name.
- **‹ 1 of 23 ›** steps through the view you came from.
- **Client portal view** button.
- Tags: remove with ×, or **+ Tag** from the list.
- Figures: **Lead score** (with the change), **Engagement**, **Lifetime value**, **Balance due**, **Portal** (status and last seen).

### Left column
- **Details:** email, WhatsApp, business (with how many people it has), industry, location, source, first seen, client since, portal, contact preference.
- **Segments:** each segment with why they're in it (Auto · 2+ downloads, Industry field, In pipeline, Auto · Payments…).
- **Pipelines:** each deal with value, stage and **Open deal ›**, plus **+ Add to pipeline**.

### Tabs
**Activity · Inbox · Notes · Resources · Portal & courses · Invoices · Bookings**

**Activity**
- One timeline with filter chips: All, WhatsApp, Email, SMS, Resources, Quizzes, Pages, Forms, Payments, Pipeline, Bookings, Portal, Tickets, Courses, Invoices, Points, System.
- Two saved views: Content engagement, Client portal.
- Time range: all time, 7 days, 24 hours.
- Each entry has an icon, what happened, details, a link (Open thread, Open ticket, Invoice, Enrolment…) and the time.

**Inbox**
- Switch between **WhatsApp, Email, SMS, Tickets**.
- Reply bar at the bottom: "Reply to Adaeze: WhatsApp · Email · SMS".

**Portal & courses**
- Portal status (invited, first and last sign-in), **Open her portal view**, **Send sign-in link**.
- Cards: Projects, Orders & requests, Tickets, Invoices, Courses, Rewards & points, Files & links, Reviews.
- Tables: Courses (access, progress, last lesson, payment) · Tickets · **Portal visits** (when, device, what she did, time).

**Invoices** (see section 6).

### Right column
- **Key metrics:** portal sign-ins, website visits, email opens, messages, open tickets, course progress, points, last seen.
- **Assigned rep**, with Message.
- **Upcoming:** calls, invoices due.
- **Lead profile:** score, engagement by source with bars, and a **Scoring rules ›** link.

---

## 6. Invoices (dedicated)

Invoices are **made and owned by Payments**. Contacts shows them for the person and lets the team act on them without leaving the record.

### Invoices tab on the contact record
- Summary line: paid · due on N invoices · points used.
- Table columns: Invoice, For, Amount, Status, **Made by**, Due / paid on, View.
- **Made by** is one of: 🔒 Payment plan, 🔒 Renewal, 🔒 Order ORD-…, or By hand · person.
- **Locked rule:** invoices made by a sale, a payment plan or a renewal are locked. They can only be edited or voided in Payments › Invoices. The client sees the same invoices in her portal and can pay in naira or dollars where the invoice allows it.

### Invoice workspace

**Left list**
- Search, and filters: All, Due, Paid, 🔒 From a sale, By hand.
- Each row shows what it's for, the amount (both currencies when the client can pick), number, date and status.
- **+ New invoice for Adaeze** opens the Payments invoice editor with her details filled in.

**Middle: the invoice at real size**
- Templates: **Classic** (dark green header band), **Bold** (big "Invoice" title and a balance-due card), **Minimal** (light, line-ruled).
- Switching template here is a preview only. The client gets the default template set in Payments › Invoices › Templates, numbering & currency.
- Sections of the invoice:
  - Bill to
  - Invoice number, issued, due, reference (order, plan or subscription), status
  - **Pay in:** ₦ Naira · Paystack or $ US dollar · Stripe, when the client can pick. "She picks the currency in her portal. Prices change to that currency."
  - Items, with units and amount
  - Subtotal, **paid with points** (shown as an amount and a points count), paid, **Balance due**
  - Notes, and How to pay (portal link and bank account)
  - Pay button: "Pay ₦390,000 with Paystack" or "Pay $260 with Stripe"
  - Footer with the business details

**Actions**
- Download PDF · Copy payment link · Resend invoice (or **Resend receipt** when paid) · Mark as paid · Refund (when paid).

**Right column**
- **Payment:** status, made by, currency, gateway, method, transaction, points available.
- **Invoice history:** written, sent by email, SMS and portal, viewed in her portal, switched currency, reminders, paid.
- **In her portal:** how it shows to her. **Open her portal view**.
- **Linked:** contact, opportunity, order or subscription.

### Invoice types in the sample (each has its own picture)
| Invoice | Type | Rules shown |
|---|---|---|
| INV-0441 · Website + AI Agent balance ₦390,000 / $260 | By hand | Client picks ₦ or $; the deposit on INV-0431 is taken off; editable |
| INV-0447 · Automation School instalment 2 of 3 · ₦50,000 | 🔒 Payment plan | Billed in naira only; "your lessons stay open while your plan is up to date" |
| INV-0438 · Hosting and AI agent, November · ₦29,000 | 🔒 Renewal | Part paid with 1,200 points (₦12,000), balance ₦0 |
| INV-0434 · Logo and brand identity · ₦45,000 | 🔒 Order | Paid, "Thank you for your order" |
| INV-0436 / INV-0431 | 🔒 Plan / Order | Paid |

**Rules to build**
- Numbers come from one sequence in Payments.
- Naira goes through Paystack and dollars through Stripe.
- Points can pay part of an invoice, up to the client's balance (100 points = ₦1,000).
- Every view of an invoice in the portal is logged in the history and in Activity.
- Due invoices feed **Balance due**, the "Unpaid invoices" view and the "Has an unpaid invoice" segment.

---

## 7. What the client sees (contact record › client view)

These screens open from the contact record. They show the client's portal from the team's side, with the same numbers she sees.

- **Tabs:** Portal access, Projects, Orders & requests, Tasks, Tickets, Invoices, Rewards & points, Courses, Reviews, Files & links.
- **Figures:** open projects (tasks waiting on her), unpaid, reward points (and what they're worth), lifetime value.
- **Files & links:**
  - Table: name, type, folder, **Client sees it** (yes / team only), added by, size, **Updated**, **Created**.
  - **Upload file** and **Add link** open a half panel: file, the name the client sees, folder, client can see it, notify her by push and email, note.
- **Orders & requests:** what she ordered or asked for, including a skipped brief.
- **Projects:** her projects and stages, and posting an update she will see.
- **Rewards & points:** her balance and history, and **Adjust points** (add or remove, with a reason she sees).

---

## 8. Businesses

### Businesses list
- Saved views: All businesses, Customers, With open deals, Pay in USD, Outside Nigeria, No domain yet.
- Filters: currency, country, industry, owner.
- Columns: business, currency, country, city, email domain, people, main contact.

### Business record
- Header figures: people, open deals, lifetime value, engagement.
- **Business details:** legal name, CAC number, website, phone, address, country, currency, time zone, team size, founded, Instagram, source.
- **How people get linked:**
  - Email domains, which you can add or remove.
  - **Auto-link new contacts** whose work email uses the domain.
  - **Suggest name matches** when someone types a similar business name on a form.
  - **Tell the account owner** when a new person is linked.
  - Free email domains (gmail.com, yahoo.com, outlook.com) never link automatically.
- **Tabs:** People, Suggested, Deals, Activity, Purchases, Portal access, Notes.
- **People:** person, role, linked by (form, email domain, by hand), email, score, last activity, portal access, ★ main contact, Open, Unlink; plus **Link an existing contact** with a role.
- **Right column:**
  - Key metrics, main contact, account owner (new people linked here are assigned to them too).
  - **Buying group:** decision maker, runs operations, approves payments, first point of contact.
  - **Suggested next step.**

### Portal access (the client's collaborators)
- Collaborators are the client's own people, kept in Contacts. They are **not team members** and can never sign in to the back office.
- **Invite:** person or email, and access level: Can view / Can comment / Can approve.
- Status chips: Everyone, Active, Invited, Removed. Project filter.
- Table: person, access, projects, invited by, status, last seen, **Created**, **Updated**, Change access / Remove / Resend.

---

## 9. Settings (new)

Settings has four sub-tabs: **Custom fields · Tags · Segments · Field categories**.

### Common to all four
- **Figures across the top:** Custom fields, Tags, Segments, Field categories, **Archived**. Click one to jump to it; Archived filters to archived items.
- Search, filters and a **+ New** button.
- Every table has **Created**, **Updated**, **Created by** and **Status**.
- Clicking a name or **Edit** opens a half panel with numbered sections. Changes save as you type, and the panel footer shows "✓ All changes saved".
- **Archive instead of delete:** rows have **Edit** and **Archive** (amber, never red). Archived items keep every value on records and can be restored. Delete is only possible when nothing uses the item.

### Custom fields
- **Filters:** Module (Contact, Business, Opportunity), Category, Field type, Status. **+ Category** and **+ Custom field** buttons.
- **Columns:** Name, Category, Module, Field type, Required, Used in, Options, Created, Updated, Created by, Status.
- **Field types:** Text, Long text, Number, Money, Date, Dropdown, Multi-select, Checkbox, Phone, Email, Link, File.
- **Panel:**
  1. **Basics:**
     - name, module, category, field type
     - the **field key** used in forms, merge fields and the API (`{{contact.advertising_plan_focus}}`)
     - a warning when records already have values and you change the type
  2. **Options** (dropdown and multi-select): add, rename, move up, remove. A removed option stays on records as "old option".
  3. **Rules:** required on forms, must be unique, show on the contact card, help text, default value.
  4. **Where it is used:** forms, quizzes, calculators, onboarding.
  5. **History:** created, by whom, updated.
- **Actions:** Duplicate, Archive / Restore.

### Tags
- **Filters:** Module, Category, Status.
- **Columns:** Name (with colour dot), Description, Category, Modules, Records tagged, Automations, Created, Updated, Created by, Status.
- **Panel:**
  1. **Basics:** name; colour (brand palette, no red); description (why people get it); category; can be added to Contact / Business / Opportunity.
  2. **Automations** that start when the tag is added. Renaming a tag updates every record and automation.
  3. **Records tagged** (first five).
  4. **History.**
- **Actions:** **See tagged contacts** (opens People filtered to the tag), Archive.
- Tags added by another module are marked. `free-lesson`, for example, is added by Courses.

### Segments
- **Filters:** Module, Status.
- **Columns:** Name, Description, Module, Rules, Records, Used in, Created, Updated, Created by, Status.
- **Panel:**
  1. **Basics:** name, description, module.
  2. **Rules:**
     - **Match all or any**, then field / condition / value rows, which you can add or remove.
     - Fields include tag, stage, source, city, country, engagement, lead score, industry, number of staff, budget, portal and course.
     - Conditions: is, is not, contains, is more than, is less than, is between, is empty.
  3. **Preview** of matching records.
  4. **Used in:** emails, automations, pipelines. A segment in use can't be deleted.
  5. **History.**
- Segments update by themselves: a record joins or leaves the moment it starts or stops matching.
- **Action:** **See matching contacts**.

### Field categories
- **Columns:** Name, Description, Module, Custom fields, Tags, Created, Updated, Created by, Status.
- **Panel:** Basics, Custom fields in it, Tags in it, History.
- **Actions:** **See its fields** (opens Custom fields filtered to it), Archive.
- Archiving a category leaves its fields as Uncategorized.

**Sample data:** 12 categories, from Access and registration to Website + AI brief. 10 tags, including `free-lesson` from Courses. 6 segments: Downloaded a resource, Completed a quiz, Lagos SMEs, Health and beauty, Real estate, Business Launch prospects. 43 sample custom fields; your live app has 289.

---

## 10. Data model (for the build)

| Table | Key columns |
|---|---|
| `contacts` | id, name, email, phone, business_id, owner_id, source, country, city, currency, stage, lifecycle, score, engagement_points, fit_points, portal_status, created_at, updated_at |
| `businesses` | id, legal_name, cac_number, website, phone, address, country, currency, timezone, team_size, founded, instagram, owner_id, created_at, updated_at |
| `business_domains` | business_id, domain, auto_link (bool) |
| `business_people` | business_id, contact_id, role, linked_by, is_main, buying_role |
| `custom_fields` | id, name, key (unique), module, category_id, type, options (json), required, unique, show_on_card, help, default, status, created_by, created_at, updated_at |
| `custom_field_values` | record_type, record_id, field_id, value |
| `field_categories` | id, name, description, module, status, created_by, created_at, updated_at |
| `tags` | id, name, colour, description, category_id, modules (array), status, created_by, created_at, updated_at |
| `record_tags` | record_type, record_id, tag_id, added_by, added_at |
| `segments` | id, name, description, module, match (all/any), rules (json), status, created_by, created_at, updated_at |
| `segment_members` | segment_id, record_id, joined_at (kept up to date by itself) |
| `score_events` | contact_id, source, event, points, at |
| `score_rules` | source, event, points, limit, enabled, created_at, updated_at |
| `collaborators` | business_id, contact_id, access (view/comment/approve), projects, status, invited_by, created_at, updated_at |

**Invoices, orders, plans and subscriptions** live in Payments: Contacts reads them by `contact_id`. **Activity** is one stream of events from every module, keyed by contact.

---

## 11. House rules

- Brand colours: green #274B3C, ink #1C2A26, lemon #58B936 / #74CC52, cream #FBFCF8, light green #E6F5DE, border #DDE4DB.
- Manrope for headings, DM Sans for text.
- **No red anywhere.** Warnings use amber: #FFF4DB background, #6B4100 text, #E0A100 lines.
- Compact UI. Every table has Created and Updated. Half panels use numbered sections.
