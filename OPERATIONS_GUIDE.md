# Operations Guide: How to Actually Use the System

This is the hands-on companion to the rest of the handbook. It covers what each admin tool does, when you'd use it, and the things that aren't obvious.

**You don't need to read this top to bottom.** Jump to the section you need.

**Not sure where something is?** Start at [Admin Home](ADMIN_HOME.md) ([`/admin/home`](https://themultiverse.school/admin/home)). Its Program tab has a button for every admin screen.

---

## Student List

**Where**: [`/student_list`](https://themultiverse.school/student_list) (from the Admin tab → "Student List")

### Finding students

Type a name or email in the search box — it searches both fields, case-insensitive. Use the report-type filters for quick views:

| Filter | What it shows |
|---|---|
| All | Every student ever, newest first |
| Active | Enrolled in upcoming classes, active membership, scholarship, or researcher |
| Scholarship | Only scholarship recipients |
| Expelled | The ban list (students with `is_expelled`) |
| Membership | Members with active subscriptions |
| By Class | Students in a specific class (select from dropdown) |

Results are paginated at 50 per page.

### Opening a student

Click a student's name, or the **CRM** link next to their ID. Their student page
(the CRM) opens in a panel on the right, and the list stays where it was: same
filter, same search, same scroll. Click the next student to switch; **×** closes
the panel. The address bar changes to `/student_list?student=<id>`, so you can
copy it to send someone straight to that student, and Back goes to the student
you had open before.

Old links to `/admin/student/<id>/crm` (emails, Matrix alerts, other admin pages)
still work. They open the student list with that student's panel open.

### Editing a student

Click into a student and you can edit these fields inline — changes save immediately:

- **Name, email, pronouns, phone, timezone**
- **Membership level** — the subscription tier. Don't change this manually unless you know what you're doing; the enrollment pipeline manages it.
- **Scholarship** — toggle scholarship status on/off
- **Support tier** — supporter/sustainer/patron
- **Tuition rate** — custom rate (for sliding scale)

### Per-student actions

From a student's profile, you can:

- **Enroll in a class** — dropdown of upcoming classes, instant enrollment
- **View enrollments** — see what they're enrolled in and whether welcome emails were sent
- **Re-trigger welcome email** — if they never got their welcome email
- **Unenroll** — remove from a class (creates a withdrawal record for audit)
- **Expel** — sets `is_expelled` with a reason and timestamp. Can be undone. The student is blocked from new enrollments and excluded from weekly emails.
- **GDPR delete** — anonymises the record (irreversible)

### Associated emails

Students can log in with multiple email addresses. They add new ones from their profile; a confirmation link is sent. You can also add associated emails directly from the admin student edit page. This matters because enrollment matches on email — if someone buys with `jane@gmail.com` but their account is `jane@work.com`, the enrollment won't find them until the emails are associated.

---

## DB Assistant

**Where**: [`/admin/db-assistant`](https://themultiverse.school/admin/db-assistant) (from the Admin tab → "DB Assistant")

### What it is

A chat interface where you ask questions about the database in plain English. An AI writes and runs SQL for you.

**Examples of things you can ask:**
- "How many students enrolled this month?"
- "Show me all scholarship students who haven't attended in 30 days"
- "What classes does student jane@example.com have?"
- "What's our MRR broken down by support tier?"

### Safety rails

- **Reads are instant** — SELECT queries run immediately and show results
- **Writes get a dry-run first** — UPDATEs show you what rows would change and ask for confirmation before executing
- **Deletes use mark-and-sweep** — nothing is deleted immediately. Records are snapshotted and scheduled for removal after a grace period (7 days by default). You can undo a pending deletion.
- **Dangerous operations are blocked** — DROP, ALTER, TRUNCATE, CREATE, GRANT, etc. are forbidden
- **Everything is audit-logged** — every query goes to the audit log

### When to use it

Use the DB Assistant when you need information that isn't on a dashboard, or when you need a one-off data fix. Don't use it for routine work that has its own admin page (enrollment, scholarships, etc.) — those pages have their own safety checks.

---

## Financial Dashboard

**Where**: [`/admin/financials`](https://themultiverse.school/admin/financials) (from the Admin tab → "Financial Transparency")

Faculty and admins both have access. Admins also get the costs editor.

### Key sections to pay attention to

**Summary** (top): Total revenue in four time windows — last 24 hours, week-to-date, month-to-date, and all-time. Quick pulse check.

**MRR**: Monthly recurring revenue from active subscriptions. This is the number that matters most for sustainability.

**Class financials**: Revenue per class run, broken down by time window. Tells you which classes are earning and which aren't.

**Class run comparison**: Same class across different cohorts — is revenue trending up or down?

**Membership breakdown**: How many students are at each membership level. Watch for concentration risk (too many at one level).

**Scholarships**: How many scholarship students and the implied value of their scholarships.

**Revenue month-over-month / week-over-week**: Trend lines. Are things growing?

**Visit funnel**: Visit → signup → purchase conversion. Where are people dropping off?

**LTV and cohorts**: Long-term value and retention. How well do we keep people?

### Reading the numbers

- All revenue is in dollars (the database stores cents; the dashboard converts)
- Time windows use Pacific time
- If a section errors, the others still render — one broken section doesn't take down the page

### Costs editor (admin only)

At [`/admin/financials/costs`](https://themultiverse.school/admin/financials/costs), admins can manage:
- **Compensation** — payroll and contractor payments
- **Platform costs** — SaaS subscriptions (hosting, email, etc.)
- **Other income** — revenue from sources other than Stripe
- **Financial goals** — targets and progress tracking

---

## Scholarship Queue

**Where**: [`/admin/scholarships`](https://themultiverse.school/admin/scholarships) (from the Admin tab → "Scholarship Queue")

### Reviewing applications

Applications come in from the scholarship form. The queue has tabs:
- **Pending** — new applications waiting for review
- **Approved** — granted
- **Declined** — rejected

Search by name or email, filter by month.

### What happens when you grant a scholarship

When you approve and grant a scholarship:
1. The student's account gets `scholarship = TRUE`
2. They're enrolled in the classes you select
3. They get a track pass if their pathway can be determined from the application
4. A welcome email goes out

### Other actions

- **Send payment link** — for reduced-rate scholarships (student pays something)
- **Send coupon** — one-time discount code
- **Send payment plan** — weekly or monthly payments via Stripe
- **Enroll without scholarship** — direct enrollment, no scholarship flag

### Putting someone on a path for less (payment links and plans)

Paths are listed first in the **For** dropdown, under **Paths**, on both **Send Payment Link** and **Send Payment Plan**. Each path appears twice: **Recordings** and **Live Classes**. Whatever amount you enter, paying it gives them the same path access as paying full price.

**One payment, for one or more months**: **Send Payment Link** → pick the path → **Months of path access this covers** (1–12) → **Amount ($)** → **Send**. Example: $90 for 3 months of Recordings. The months box only shows up when a path is picked.

**Weekly or monthly payments**: **Send Payment Plan** → pick the path → **Amount per payment ($)** → **Frequency** (Weekly or Monthly) → **Number of payments**.
- A number (for example, 8) makes the plan **stop by itself** after that many payments. The summary line under the form shows the total before you send.
- **0** means ongoing: it keeps charging until the student cancels it themselves.
- Their path access lasts until one month after their most recent payment. If a weekly plan finishes, they keep access for a month past the last payment.

Things to know:
- **Each link works once.** If the student needs a new one, send another.
- The email address on the checkout page is filled in with the applicant's email. If they change it, the payment is filed under the new email, and their access goes to that account.
- Access starts within about 15 minutes of payment, not instantly.
- **Send Payment Link** on the **All Students** tab has no months box, so it always covers one month. For more than one month, use the button on their application.
- Every link and plan you send is added to the application's admin notes.

### Attendance gates

Scholarship students have participation requirements:
- They need to attend **Go to Market** standup (or **Make and Do Hour**) regularly
- Falling below the attendance threshold → `scholarship_suspended = TRUE` → access pauses
- They get back in by re-engaging

> **Code note**: The env vars still say `JOB_SEARCH` and `LEARN_TO_CODE` — those are internal code names. The student-facing programs are "Go to Market" and "Make and Do Hour". The system checks attendance against whichever class IDs are configured in `SCHOLARSHIP_JOB_SEARCH_CLASS_IDS` and `SCHOLARSHIP_LEARN_TO_CODE_CLASS_IDS`, regardless of what the classes are named.

The dashboard shows attendance data. Suspension logic runs automatically in background jobs — you don't need to manually suspend anyone.

### Capacity view

The capacity panel shows paid vs. scholarship counts per class and how many funded slots are available. This helps you make grant decisions without overcommitting.

---

## Enrollment Status

**Where**: [`/admin/enrollment-status`](https://themultiverse.school/admin/enrollment-status) (from the Admin tab → "Enrollment Status")

### Global health view (default)

Shows the enrollment pipeline's vital signs:
- **Purchase counts** — how many purchases in the last 24h, 7d, 30d
- **Success rate** — fully enrolled vs. failed vs. partial
- **Failing phases** — WHERE in the pipeline things are breaking (email send, calendar invite, Matrix room, etc.)
- **Recent failures** — specific errors with messages

### Student journey view

Add `?student_id=N` to see a specific student's enrollment history — every purchase, which phases completed, which failed, error messages, and attempt counts. You can get here by clicking from the student list.

### Retry button

Failed enrollments can be retried from this page. The retry re-processes the failed event through the enrollment pipeline.

### When to check it

- After a batch of new signups, to confirm they all enrolled cleanly
- When a student reports they never got their welcome email or class links
- When the enrollment batch job reports failures
- As a daily health check

---

## Paths, Tracks & Programs

### What's what

These three terms refer to different layers of the same structure:

| Term | What it is | Where students see it |
|---|---|---|
| **Track** | The admin/data model. A group of related classes with a monthly subscription price. Lives in the `tracks` table. | Students don't see the word "track" much. |
| **Path** | The student-facing presentation of a track. Shows progress, upcoming classes, and what's next. | [`/paths`](https://themultiverse.school/paths) — the main student navigation for their learning journey. |
| **Program** | A marketing/landing page for a track. Curriculum summaries, schedules, Bazaar stats. | [`/programs/<slug>`](https://themultiverse.school/programs) — discovery and sales pages. |

**Path and track are the same thing viewed from different angles.** Tracks are how you manage it; paths are how students experience it.

### Current active tracks

- **Independence** — build the skills to work for yourself
- **Defender** — counter-harassment, digital safety, security
- **Build AI Systems** — AI/ML engineering
- **Creative Automation** — using AI for creative work
- And more — browse all at [`/paths`](https://themultiverse.school/paths)

### How track access works

Students get curriculum access through tracks in two ways:

1. **Track subscription** ($250/mo) — grants the track's recordings, curriculum and tools for the subscription period. **Not** a seat in live classes (see below)
2. **Track pass** — a time-limited grant (from scholarship, admin, or Stripe) stored in `student_track_passes`

There's also a **completed-material entitlement** — if a student attends every session of a class, they get permanent access to that class's curriculum forever, even if they cancel their subscription.

### The full access check (7 paths, first match wins)

When a student tries to access curriculum, the system checks in this order:
1. Admin → instant access
2. Researcher → instant access
3. Scholarship (not suspended) → access
4. Active support tier (supporter/sustainer/patron at $60/$250/$500) → access
5. Legacy membership level → access
6. Completed-material entitlement → permanent per-class access
7. Track pass → access if the pass covers the track this curriculum belongs to
8. Enrollment fallback → access if enrolled in any class with matching curriculum

### Live-class seats through a membership

Curriculum access (above) and a seat in a live class are two different things. A member can enroll in a live class through their membership only if **both** of these hold:

1. **They pay at the $500/mo tier, by what they actually pay.** The tier labels don't count: pay-what-you-can puts "sustainer" on accounts paying $10/month. The check reads their membership payments, turned into a monthly rate. Lifetime supporters, staff, and anyone who bought that particular class are exempt.
2. **Every session falls inside a period they've already paid for.** A membership paid through November 30 doesn't cover a class that runs into December, even if it will auto-renew.

The class page, the dashboard and `/classroom/<id>` all use the same check, so a student who hits it sees why:
- *"Live classes are part of the $500 membership tier. Your membership includes recordings, curriculum and tools, but not a seat in live classes. To join this one, buy the class from its page."*
- *"Your membership is paid through [date]. This class runs until [date]. Renew your membership to cover those dates, or buy this class, to enroll."*

These are the rule working, not a bug. If staff want to give that person a seat anyway, that's a comp: [Manual Enrollment](#manual-enrollment).

### What admins need to know

- **Track passes are the mechanism behind $250/mo subscriptions.** When someone subscribes, they get a track pass.
- **Don't confuse paths with Founding Federation.** FF is a specific program with daily drop-ins; paths are the broader learning journey structure.
- **The `pathway_id` on track passes must NEVER have a foreign key constraint.** This is deliberate — republishing the vault would cascade-delete access.

### Founding Federation (FF)

The Founding Federation is the school's intensive drop-in program. After a shared Week 0, students are on one of two parallel tracks:

- **Go to Market (GTM)** — daily standup focused on launching, business, and getting to revenue
- **Make and Do Hour** — daily session focused on building, creating, and learning the craft

Both run Mon–Thu as daily drop-ins.

- **Week 0 is one class for everyone**: Spencer first, a short break, then Neek. Nobody picks a track that week; the FF home shows no Pick or Switch buttons.
- **Teachers place each student on a track** before Week 1 and tell them which. From the first day of Week 1, students can pick or switch on their [FF home](https://themultiverse.school/founding-federation/home). Which Room and the archetypes (8 of them map to one track or the other) help them choose.
- **Who gets the FF invite**: paid support tiers, path passes, researchers and paused members. A scholarship alone, or a single class purchase, can use the FF page but isn't sent the invite.
- **Seasonal groups**: from Winter 2027, everyone who joins FF in a quarter is one group (Founding Federation: Winter 2027, Spring 2027, …). The invite job records each joiner in their quarter's group, makes that quarter's Matrix room in the Founding Federation space, and invites them. Email a group from [FF join links and email](https://themultiverse.school/admin/ff-home/messages).

**Scholarship attendance gates** check participation in these sessions. The system uses env vars `SCHOLARSHIP_JOB_SEARCH_CLASS_IDS` (for Go to Market) and `SCHOLARSHIP_LEARN_TO_CODE_CLASS_IDS` (for Make and Do Hour) to know which class IDs to track.

The FF admin page at [`/admin/drop-in-programs`](https://themultiverse.school/admin/drop-in-programs) manages the daily schedule, anchor Monday structure, and per-day curriculum.

---

## Member Introductions

**Where**: [`/admin/prospects/introductions`](https://themultiverse.school/admin/prospects/introductions), from **Every screen → Money → Introductions** or the Prospects page.

Three tabs:
- **Intros to send**: two-person intros, with the Matrix text and the email already written. **Send intro** makes a private Matrix room with both people, posts the Matrix text, then sends one email to both from aethrix@, so replies land in the inbox. Sent intros show how the follow-up went: **they talked**, **one replied**, **quiet so far** or **email only**.
- **Who's new**: staff notes on new members with a lot to give. These are never sent to anyone.
- **What people said**: what members posted in the Founding Federation and Job Search rooms about their own work, and what their own résumé or portfolio says. Each line names its source and links to it.

Chorus, the introducer agent, proposes intros from that material on weekdays (at most 10 waiting at once, 5 new a day), and checks in on every sent intro on day 4 and day 10. **Nothing it proposes goes out until someone presses Send.** Read each one before you do.

The rules it follows (Liz, 2026-11-16), which you follow too when you write or edit one:
- What someone posts in the FF room about their own project counts as told on purpose. Sharing a link is not claiming it as theirs.
- Never use anything touching health, disability, legal matters, housing, money trouble, layoffs or scholarships. Never say someone is looking for work unless they posted it themselves.
- Never propose staff, or anyone who closed their door on campus or asked not to be introduced.
- If someone says "don't intro me", press **Don't introduce** on their card. They won't be proposed again.

**Mentor badge.** Each person card has **Give Mentor badge**. It gives them campus's Mentor's Lantern: they show a **Mentor** badge in chat and on campus the next time they enter a campus room. The button then reads **Take back Mentor badge**. Who gets it is your judgment; scholarship and payment status play no part. Erased, expelled or banned members are refused.

---

## Class Creation

**Where**: [`/admin/create_class`](https://themultiverse.school/admin/create_class) (from the Teachers tab → "Create Class")

Both faculty and admins can create classes. Faculty only see their own previous classes for reposting; admins see all.

### More than one teacher

A class can credit co-teachers: the class page byline, the Instructors section and the `/classes` listing name everyone. The main teacher is still the one payouts follow. There's no field for co-teachers on the class form yet, so ask the dev team to add them.

### Repost from existing

The fastest way to create a new cohort: select a previous class and clone its settings. Everything copies — name, description, curriculum slug, meeting link, Stripe product, email template. You just update the dates.

### Minimum viable class

A class needs at minimum:
- **Name**
- **At least one scheduled session** (date + time)
- **Curriculum slug** (links to the course materials)

For a class to be fully functional, it should also have:
- **Teacher** assigned
- **Registration email template** configured
- **Meeting link** (Google Meet or Zoom)
- **Stripe product** for payment

Use the [Class Health](#class-health) page to verify everything's set up.

---

## Community Resource Submissions

**Where**: [`/admin/community/submissions`](https://themultiverse.school/admin/community/submissions) (from the Community tab)

### What you see

Community members submit resources to the library. Each submission shows:
- Resource name, URL, category, and region
- **AI verification results** — confidence score, category match, government-resource flag, notes
- Contributor email and trust level

### Moderation actions

Three choices per submission:
- **Accept** — adds the resource to the public library (with automatic duplicate checking). Updates the contributor's trust score.
- **Reject** — marks as rejected
- **Needs info** — sends back for more detail

The page also shows **open flags** — issues community members reported with existing resources.

---

## Manual Enrollment

**Where**: [`/admin/enroll_student`](https://themultiverse.school/admin/enroll_student) (from the Admin tab → "Manual Enrollment")

Enter an email address and optionally select a class:
- **Email only** — creates the student account (if it doesn't exist)
- **Email + class** — creates the account AND enrolls in the class

### When to use it

- Comp enrollments (free access without Stripe)
- Scholarship recipients who need manual setup
- Fixing enrollment failures where the webhook didn't fire
- Creating accounts for people who need dashboard access but aren't buying a class

### Important gotcha

Manual enrollment bypasses Stripe. The student won't have a purchase record, which means the batch job can't process membership updates, calendar invites, or receipts through the normal pipeline. For those, you'll need to handle them separately or use the student profile to trigger them.

---

## Merge Duplicates

**Where**: [`/admin/students/merge`](https://themultiverse.school/admin/students/merge) (from the Admin tab → "Merge Duplicates")

### When to use it

When one person has two accounts — usually because they bought classes with different email addresses, or the enrollment pipeline created a duplicate.

### How it works

1. Enter two student IDs
2. The system shows a **preview** of exactly what will happen — which record survives, what data moves, which enrollments transfer
3. Confirm the merge
4. **What you saw in the preview is what runs** — no surprises

The lower ID always wins. Its field values are kept; blanks get filled from the other account. Enrollments, purchases, and other references are moved to the surviving record. The merge is logged in the `student_merges` table for audit.

---

## Class Health

**Where**: [`/admin/program-health`](https://themultiverse.school/admin/program-health) (from the Admin tab → "Class Health")

### What it checks

For every upcoming class, the system runs readiness checks:
- **Registration email** — is the welcome email template configured?
- **Lifecycle emails** — is the email automation set up?
- **Curriculum slug** — is the class linked to course materials?
- **Teacher** — is an instructor assigned?
- **Meeting link** — is there a Google Meet or Zoom link?
- **Stripe product** — can students pay for this?

Status is either `ready` (all good) or `warnings` (something's missing).

### Other panels

- **Portfolio** — per-cohort enrollment counts, revenue, and dates
- **Rerun candidates** — classes that ran before but have no upcoming cohort (consider rescheduling?)
- **Capacity plan** — the next ~6 weeks of scheduling recommendations
- **Draft cohorts** — rescheduled classes not yet published

---

## Orientation Videos

**Where**: [`/admin/orientation`](https://themultiverse.school/admin/orientation)

Each learning path can have its own orientation video. Students see their path's video (or a general fallback) on their dashboard and at URLs like `/orientation/build-ai-systems`.

Just paste a Loom video ID — changes take effect immediately, no deploy needed.

---

## Job Monitor

**Where**: [`/admin/jobs`](https://themultiverse.school/admin/jobs) (from the Admin tab)

### What it shows

The job monitor tracks every background job in the system — the enrollment pipeline, email sends, calendar syncs, membership updates, and more.

- **Run history** — when each job last ran, how long it took, whether it succeeded
- **Active jobs** — what's running right now
- **Schedules** — when each job is set to run next

### When to check it

- If enrollment emails aren't going out
- If calendar invites aren't being sent
- If the enrollment batch job (FEP) seems stuck
- As part of a daily operations check

---

## Quick Reference: "How Do I..."

| Task | Where to go |
|---|---|
| Find a student | [`/student_list`](https://themultiverse.school/student_list) → search by name or email |
| Check if someone is enrolled | [Student list](https://themultiverse.school/student_list) → click student → view enrollments |
| Email a class, a path or everyone | [Outbox](ADMIN_HOME.md#outbox) |
| Send an intro between two members | [Member Introductions](#member-introductions) |
| Enroll someone for free | [`/admin/enroll_student`](https://themultiverse.school/admin/enroll_student) → enter email + class |
| Grant a scholarship | [`/admin/scholarships`](https://themultiverse.school/admin/scholarships) → find application → grant |
| Check why enrollment failed | [`/admin/enrollment-status`](https://themultiverse.school/admin/enrollment-status) → look at failing phases |
| See revenue this month | [`/admin/financials`](https://themultiverse.school/admin/financials) → top summary (MTD) |
| Check if a class is ready to run | [`/admin/program-health`](https://themultiverse.school/admin/program-health) → check readiness status |
| Merge duplicate accounts | [`/admin/students/merge`](https://themultiverse.school/admin/students/merge) → enter two IDs → preview → confirm |
| Moderate a community resource | [`/admin/community/submissions`](https://themultiverse.school/admin/community/submissions) → accept/reject |
| Ask a data question | [`/admin/db-assistant`](https://themultiverse.school/admin/db-assistant) → type your question |
| Remove a harmful student | [Student list](https://themultiverse.school/student_list) → find student → expel (with reason) |
| Check scholarship attendance | [`/admin/scholarships`](https://themultiverse.school/admin/scholarships) → view student's attendance data |
| Create a new class cohort | [`/admin/create_class`](https://themultiverse.school/admin/create_class) → repost from existing |
| Set an orientation video | [`/admin/orientation`](https://themultiverse.school/admin/orientation) → paste Loom ID |
| Check background jobs | [`/admin/jobs`](https://themultiverse.school/admin/jobs) → view run history and active jobs |

---

**Version 2.0** | September 2026
