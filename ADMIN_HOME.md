# Admin Home: Where to Find Things

**Where**: [`/admin/home`](https://themultiverse.school/admin/home). The old [`/admin/dashboard`](https://themultiverse.school/admin/dashboard) still works.

**Switching views:** every Admin Home tab has **Switch to old view**, and the old dashboard has **Switch to new view** at the top. [`/admin`](https://themultiverse.school/admin) opens whichever one you switched to last, in that browser.

**Desks is optional.** Nothing changes unless you choose it: Admin Home still opens on Program. See [Desks tab](#desks-tab-optional) below.

Admin Home splits the admin side by job. Each tab opens with what needs a decision, and every row has a button that takes you to the screen where you act on it.

| Tab | Who it's for | What it answers |
|---|---|---|
| [Teaching](https://themultiverse.school/admin/home/teaching) | Whoever teaches the next session, plus admins | Am I ready for class, and where are all the links? |
| [Publishing](https://themultiverse.school/admin/home/publishing) | Admins | What's waiting for someone to approve, and where do I publish things? |
| [Program](https://themultiverse.school/admin/home/program) | Admins | How is the school doing, and what needs doing this week? |
| [Ops](https://themultiverse.school/admin/home/ops) | Admins | Answering the mail, and did that email go out? For now it holds the **Email inbox**, **Sent emails** and a link to the old dashboard. More ops cards move here later. |
| [Desks](https://themultiverse.school/admin/home/desks) (optional) | Admins who want to try it | What's my turn today, and which one tool do I open for this job? |

Numbers on these tabs come from the same place as the screen each button opens, so a count of 11 on Admin Home means 11 on the screen behind it. If one section can't load, that card says "Couldn't load …" and the rest of the page still works. Reload, and if it persists, tell the dev team.

---

## Teaching tab

![Teaching tab](screenshots/admin-home-teaching.png)

**Who can open it:** admins, and any teacher whose account matches a teacher on a class (by account or by email). A teacher sees only their own classes. Being faculty on its own doesn't open it. Someone with no classes sees a short "no classes to teach" page.

**Admins:** use **Teaching as** at the top to see the page exactly as a given teacher would. Use it before class to check a guest teacher's setup.

### What's on it

- **Next up**: the next session. The buttons are:
  - **Open campus**: the class's building in the virtual campus. Starting a class happens inside campus.
  - **Google Meet**: the class's join link, `/classroom/<id>`. It sends people to Meet or campus, whichever the class uses.
  - **Companion**: the class's day companion, if one is bound.
  - **Matrix room**: the cohort's chat room.
  - **Copy all links**: copies a ready-to-paste block for the chat. It always includes the `/classroom/<id>` join link.
- **Ready for class? (N of 8)**: each check is green (fine), yellow (worth a look) or red (fix before class).

| Check | Red or yellow means | Where to fix it today |
|---|---|---|
| Google Meet link set | The class has no Meet link | Class edit page, Meeting link |
| Companion | No companion page bound to this course, or the bound one points at a different class | Manage tools, or ask the dev team |
| Matrix room | No cohort room, or the room is shared with a different course | Class edit page, or ask the dev team |
| Matrix accounts | Some enrolled students have no Matrix account yet | Class page. They need to make an account before they can be invited |
| Invites | Some invites failed or are still queued. "Invited" doesn't mean they've joined | Class page |
| Campus building | The class isn't linked to a building in campus | Campus admin, or ask the dev team |
| Tools | Some attached tools didn't load at the last nightly check | Manage tools |
| AI TA | No AI agent is assigned to this class on campus | Campus admin |

- **Open to check**: course materials and the recordings index. Nothing checks these automatically yet, so open them yourself before class.
- **Your classes in the next 7 days**: each one with a "N to fix" count. Click one to switch to it.
- **Last session**: who came (Meet joins plus campus calls, counted once each, teachers excluded), whether the recording is filed, and submissions since. A first session shows the previous run of the same course, labelled "Last cohort".
- **Roster**: paid vs auditing, and who's new. "New" means since the last class, or in the last 7 days when the last class was another cohort's.
- **Tools for this class**: the benches, decks and docs attached to the course, with **Attach a tool**.

The Fix buttons that make changes for you come in a later update. For now each red or yellow row tells you where to go.

---

## Publishing tab

![Publishing tab](screenshots/admin-home-publishing.png)

### Needs a decision

Each row is a queue with a count and a **Review** button. Empty queues disappear.

| Row | What it is | Button opens |
|---|---|---|
| Library submissions | Links students and agents want in the campus library | Campus Library tab |
| Atlas news | Stories approved and waiting to publish. The note counts the ones still being processed | [`/admin/atlas-review`](https://themultiverse.school/admin/atlas-review) |
| Zine for <date> (draft) | Next Sunday's issue. **Preview** shows it as readers will see it, without publishing | [`/admin/newsletter`](https://themultiverse.school/admin/newsletter) |
| Research Accelerator | New applications | [`/admin/research/accelerator`](https://themultiverse.school/admin/research/accelerator) |
| Hidden Bazaar projects | Projects hidden from the Bazaar: bring back or leave hidden | Bazaar admin. Its list shows the first 100 projects only |
| AI risk reader submissions | Reader-submitted AI risk items | [`/admin/ai-risk-submissions`](https://themultiverse.school/admin/ai-risk-submissions) |
| Community submissions stuck (yellow) | Submissions waiting more than 48 hours for their automatic review. **The review job is stuck: tell the dev team** | [`/admin/community-submissions`](https://themultiverse.school/admin/community-submissions) |
| What's New drafts | Changelog entries nobody published | [`/admin/pages?page_type=changelog`](https://themultiverse.school/admin/pages?page_type=changelog). Filter to drafts there |

### Everything you can publish

One tile per area, each with its count and buttons:
- Zine
- Pages & companions
- Atlases
- **Public tools & research**: what's on [/research](https://themultiverse.school/research). Publish, pin or retire entries in the **Catalogue**. Choose the "Latest filing" there too.
- Bazaar
- Taglines
- Merch
- Testimonials
- What's New
- Library
- Site copy
- Decks
- Instagram replies

---

## Program tab

**The numbers along the top:**
- MRR, compared with last month's membership revenue
- Revenue this month (it matches Financials)
- New people this week
- How many of them bought something
- Paying members (no scholarships or admins)
- Scholarship applications in the last 30 days

**Charts.** Hover a bar, or tap it on a phone, for its numbers. On a phone the members chart shows 13 weeks, and the full 26 are in the **Weekly numbers** table under it.
- **Members coming and going**: joined (first membership bought) vs lapsed (membership ran out and wasn't renewed), per week for 26 weeks.
- **Expiring, next 5 weeks**: memberships that run out each week, so you can reach out before they do.
- **Revenue by month**.

**What needs doing**, top to bottom:

| Row | What to do |
|---|---|
| Classes in the next 7 / 30 days | Flagged when fewer than 3 classes run this week. Plan schedule |
| Core classes with no date | A core class has nothing on the calendar. Schedule its next run |
| No security class in <month> | Every month needs at least one security class. Schedule one |
| Billing and access disagree | People Stripe still charges whose access has run out. Fix access on [`/admin/churn`](https://themultiverse.school/admin/churn) |
| Payment failing / Cancelling or ending / At risk | Reach out from [`/admin/churn`](https://themultiverse.school/admin/churn). When Stripe can't be read these show "?" instead of a number. That's on purpose, so don't trust a zero then |
| Access dates in the next 14 days | Includes people on auto-renew, so not everyone here is leaving |
| Recently churned / No path, gone quiet | Win-back and path suggestions on the churn page |
| Payroll and platform costs last updated … | Shown once costs are over 30 days old. Update costs on [`/admin/financials`](https://themultiverse.school/admin/financials) |

**Core and security classes.** These are fixed lists, not something the page guesses:
- **Core**: Intro to Open Source Software, Solarpunk Automation, Intro to Interactive Fiction, Business Automation, Agentic SDLC, Data Activism, Practical Propaganda.
- **Security**: Digital Identity Defense, Home Network Defense, Consumer Device Rescue, Scam and Fraud Defense, AI Security Governance.

To change either list, ask the dev team. They live in the `program_class_lists` table, and an admin screen for them hasn't been built yet.

**Find a student**: type 2 or more letters of a name, email or Matrix id. Results open that student's CRM page.

**Upcoming classes**: every class that's still running, soonest first. It's the same list the old dashboard had. Each class has these buttons:
- **Edit**: the class settings.
- **Hub**: the class hub.
- **Live**: the live view during a session.
- **Roster**: the student list for that class.
- **Curriculum**: edit the class's curriculum.
- **Exercises**: the class's exercises.
- **Prep**: opens the Teaching tab as that class's teacher.

**Create a class** is at the bottom.

**Every screen**: a button for every admin page, in these groups:
- **Money**: Financials, Costs, Churn, Prospects, **Introductions**, Path sales, **Campus honors**
- Programs & schedule
- Classes & curriculum
- **Students**: includes **Behaviour flows** next to Learner journeys
- **Email**: **Outbox**, Email inbox, Sent emails, Inbox review queue, Email CRM, Newsletter
- **Founding Federation**: FF admin home, FF progress, FF & quest journeys, **FF join links and email**, FF funnels, **Agent problems** and **Agent problems analytics**, **Say Your Number (practice)**, the member home and the public page
- Mutual aid
- Community
- Reports & experiments
- Ops
- Help & reference (this handbook, the old dashboard, docs)

If a page you used to reach from the old dashboard isn't here, tell the dev team. A check fails whenever an admin page has no button here, so it's a bug.

### New screens in Every screen

| Screen | Where | What it's for |
|---|---|---|
| **Outbox** | Email | Email any group of students. See [Outbox](#outbox) below. |
| **Introductions** | Money | Two-person member intros, staff notes on new members, and the Mentor badge. See [Member introductions](OPERATIONS_GUIDE.md#member-introductions). |
| **Campus honors** | Money | The statues, plaques and Built-By monument on campus. Staff only: it shows lifetime dollars and real names, which appear nowhere public. Turn thank-you notes on or off, resend a note, change a public name, hide an honor, create a legend, and enter historical payments from before the Stripe records. |
| **Behaviour flows** | Students | What people do next, and what led there, over 30, 90 or 365 days, plus a funnel builder. Read only. |
| **FF join links and email** | Founding Federation | The FF join links, emailing an FF cohort, and who's connected. From Winter 2027 each quarter's joiners are one seasonal group with its own Matrix room, and you can email a group from here. |
| **Agent problems** | Founding Federation | Agents as Clients: client problems a nightly job drafts from class exercises, waiting for a person. Approve, edit, reject, retire, or ask for a redraft with a note. Bulk approve and reject work on drafts only. Admins see every class; teachers see their own curricula. |
| **Agent problems analytics** | Founding Federation | How those problems are doing: contracts taken, turned in, abandoned, and agent call-ins. |
| **Say Your Number (practice)** | Founding Federation | Counts and statuses for the Say Your Number practice. It never shows what a student said or any number they entered. |

---

## Outbox

**Where**: [`/admin/outbox`](https://themultiverse.school/admin/outbox), from **Every screen → Email**. Admins only. It's its own page, separate from the Email inbox, so nothing here changes how the inbox works.

**Sent**: every email in the emails log, one row per mailing, with how many went out and to how many people. Click one to read the copy that went out and see who got it; click a person to read their copy. Staff alerts and tests are hidden unless you tick **Show staff alerts and tests**. Sign-in, reset and verification emails never show their body.

**Write an email** has three steps:
1. **Who gets it.** Tick as many groups as you like. Someone in two groups gets one email. The groups: every student ever, paying now (membership or path pass), used to pay but not now, a membership tier (Standup, Membership, Video), a path, or a class.
2. **This email counts as.** Pick its unsubscribe category. Class and path picks default to Class Announcements, anything wider to Promotional. People who turned that category off don't get it, and the unsubscribe link at the bottom turns it off. The page shows how many people will get it, a sample, and a CSV of the whole list.
3. **The email.** Subject and a plain-text message (blank line for a new paragraph, `# Heading`, `- list item`, `**bold**`, `[link text](https://…)`). Use **Preview** and **Send me a test** before **Send**.

Never mailed, whatever groups you pick: no address; deleted, banned or expelled; opted out of the category; on SendGrid's suppression list; or already sent an Outbox email with this **exact subject**. That last rule means a send that stopped part way (a deploy, say) can be started again and only reaches the rest. It also means **a second email needs a different subject**, or nobody who got the first will get it.

**Every student ever is a lot of people.** Check the count before you press Send.

---

## Ops tab

The full Ops tab comes later. For now it has three buttons:
- **Email inbox**: answer the mail to liz@ and aethrix@, and see a student's whole email history. Its own guide: [The Email Inbox](EMAIL_INBOX.md).
- **Sent emails**: see below.
- **Open the old dashboard**: the other ops screens, until they move here.

### Sent emails

![Sent emails](screenshots/admin-sent-emails.png)

**Where**: [`/admin/sent-emails`](https://themultiverse.school/admin/sent-emails), from the Ops tab or **Every screen → Email**.

Every email the site and its jobs send is recorded, back to March 19, 2026. This page shows that record. It only reads. Nothing on it sends an email or changes anything.

- **The list**: one row per mailing. Emails with the same type and subject are counted together, so a one-off send like "Return of the Lost Recordings" is a single row (376 sent, 333 people). Choose 7, 30, 90 or 365 days, and narrow it by type. Times are Pacific.
- **Click a subject** to see who got it, newest first. A name links to that student's Email CRM page. "Not a student account" means the address has no account, like a newsletter-only reader.
- **Everything we sent one address**: type an address to see every email the site has sent it, ever.
- **View** opens one email exactly as it was sent. Sign-in, password-reset and verification emails show only when they went and to whom, never what they said, because they contain a working sign-in link.

**When a student says "I never got the email"**, look up their address here first:
- **There's a row**: we sent it, and SendGrid accepted it. Ask them to check spam, and check the address for a typo.
- **No row**: we never sent it. That's a system problem. Fix it for the student, then tell the dev team.

What's *not* here: emails sent before March 19, 2026, and anything someone sent by hand from Gmail or SendGrid.

---

## Desks tab (optional)

**Where**: [`/admin/home/desks`](https://themultiverse.school/admin/home/desks), or **Try Desks** at the top of the Program tab.

Desks is another way into the same admin screens. You don't have to use it, and it changes nothing for anyone who doesn't. Program, Ops, Every screen and the old dashboard all stay as they are.

Instead of a list of screens, Desks has one desk per job, each holding the screens that job needs:
- **People & mail** (find one person and see what they paid for, their enrollment, classes, scholarship and emails)
- **Mutual aid**, **Federation**, **Growth**, **Schedule & tracks**, **Numbers**, **Experiments**, **Systems**
- **Classroom**, **Safety & moderation**, **Community & publishing**

The top of the tab is **the Board**: the school drawn as a building, with **Your turn**, at most three cards a day of the next thing worth doing. Each card has Do it, Later and Show me. **Needs you** lists what's waiting, and **Show for** filters it by person. The full guide is `docs/BOARD_GUIDE.md` in the school repo.

**Make Desks your home page:** on the Desks tab, click **Make Desks my home**. From then on [`/admin`](https://themultiverse.school/admin) and [`/admin/home`](https://themultiverse.school/admin/home) open Desks, in that browser.

**Go back:** on the Desks tab, click **Make Program my home again**. Admin Home opens on Program as before. **Switch to old view** still works from every tab, Desks included.

---

## How do I…

| I want to… | Go to |
|---|---|
| Get ready to teach / grab all the class links | Teaching tab → Copy all links |
| See a guest teacher's setup | Teaching tab → Teaching as |
| Find out who came last session | Teaching tab → Last session |
| Approve library or atlas items | Publishing tab → Needs a decision |
| Preview the next zine | Publishing tab → Zine → Preview |
| Publish, pin or retire a tool on /research | Publishing tab → Public tools & research → Catalogue |
| See MRR and revenue | Program tab, top row. Details on [`/admin/financials`](https://themultiverse.school/admin/financials) |
| See who's cancelling or at risk | Program tab → What needs doing → [`/admin/churn`](https://themultiverse.school/admin/churn) |
| Check whether a core class is scheduled | Program tab → Core classes with no date |
| Look up a student | Program tab → Find a student |
| Edit a class, open its roster, hub or curriculum | Program tab → Upcoming classes |
| Create a class | Program tab → Upcoming classes → Create a class |
| Answer the mail | Ops tab → Email inbox. [How](EMAIL_INBOX.md) |
| Check whether an email went out, and who got it | Ops tab → Sent emails |
| Email a class, a path, a tier, or everyone | Every screen → Email → [Outbox](#outbox) |
| Introduce two members, or give someone the Mentor badge | Every screen → Money → Introductions |
| Approve Agents as Clients problems | Every screen → Founding Federation → Agent problems |
| Fix a name on a campus statue or plaque | Every screen → Money → Campus honors |
| See everything we sent one student | Ops tab → Sent emails → type their address |
| Get to FF admin | Program tab → Every screen → Founding Federation |
| Get to any other admin page | Program tab → Every screen |
| Go back to the old dashboard | Switch to old view, on any tab |
| Try Desks | Program tab → Try Desks |
| Make Desks open first, or stop it | Desks tab → Make Desks my home / Make Program my home again |
