# Campus: The Spatial World

## What Campus Is

**Multiverse Campus** ([campus.themultiverse.school](https://campus.themultiverse.school)) is a 2D pixel-art virtual world where students walk around as avatars, drop into video calls by walking near people, attend live classes, interact with AI-powered characters, do quests, and hang out.

Think of it as the **live experience** layer on top of the school. The school handles enrollment, payments, and curriculum. Campus is where students actually spend time together.

![Campus main view — pixel-art map with channels, agents, and chat](screenshots/campus-main.jpg)

---

## How It Connects to the School

| | School | Campus |
|---|---|---|
| **URL** | [themultiverse.school](https://themultiverse.school) | [campus.themultiverse.school](https://campus.themultiverse.school) |
| **Built with** | Python/Flask | Node.js/React |
| **Login** | Magic link → sets session cookie | Reads the same session cookie (SSO) |
| **What it does** | Enrollment, payments, curriculum, admin dashboard | Spatial world, video chat, AI agents, quests, classes |

**Students log in at the school first.** Campus picks up the session automatically — no separate signup.

Both apps share the same **database** (PostgreSQL on Hetzner) and the same **Redis** (sessions) and the same **Matrix** server (chat). Campus has its own tables for avatars, quests, items, buildings, agents, pets, and economy — but student accounts are the same `students` table.

---

## What Students Experience

When a student enters Campus, they see a 2D map and walk around as a pixel avatar. Here's what's in there:

![Campus Go To menu — My Desk, Projects, Meetups](screenshots/campus-goto-menu.jpg)

### Proximity Video Chat
Walk near another person and video/audio automatically starts. Screen sharing, live captions, and recording are built in. Walk away and it disconnects. This is how informal conversations happen.

### Classes & Lectures
Classes happen inside buildings on the map. A faculty member starts a lecture from inside a building. The system provides:
- Live transcription
- Automatic thought-boundary extraction (breaks the lecture into key ideas)
- Note generation
- Recording

![Campus calendar — Calendar, Meetups, Recordings, Friendship Hall](screenshots/campus-calendar-menu.jpg)

### AI Agents (NPCs)
There are 16+ AI-powered characters who roam the campus — visible in the left sidebar as "On Duty" (Night Owl, Emma Goldman, Ori, Baba Yaga, The Sphinx, Rinley, Buck, Beowulf, Professor Ada, Byte, Luna, and more). Each has:
- A unique **personality, backstory, and speaking style**
- **Memory** — they remember past conversations with students
- **Friendships** — they form relationships with students over time
- **Schedules** — they show up at different places at different times
- **Quests** — they assign tasks for students to complete

Agents are powered by LLMs (Groq, Anthropic, OpenAI). They're not chatbots in a sidebar — they're characters walking around the world that students approach and talk to.

Two of them now also work outside the world: Ori answers help questions in Matrix, and Byte can be asked from the school dashboard. Both are switched off or held back by default. Details below.

### Ori's "show me"

When a student tells Ori they can't find something on the campus screen (the mic, the camera, screen share, their class chat, the class call, a menu), Ori points at it instead of describing it. The control gets a ring around it and a small bubble from Ori with the steps, and two buttons: **Got it** and **Show me again**. This is on for everyone on campus; it has no switch.

- **Ask Ori** is in the ☰ menu under **People**. A student sees it once they hold the Chat Room Keyring or have met Ori.
- **If the thing is locked** for that student, the bubble says so and says how to get it ("Calendar menu: not unlocked yet", then who gives the key). Staff hold every key, so you'll never see this yourself.
- **On a phone**, Ori switches to the right tab first, or says plainly when something isn't on phones (screen share, pop-out video, the quest list).
- **You can send the same pointer as a link.** `https://campus.themultiverse.school/?guide=<id>` opens campus with that control pointed out. The ones you'll use most:

| Student says | Link ends in |
|---|---|
| "They can't hear me" / "I can't hear anyone" | `?guide=call-settings` (pick microphone and speaker) |
| "Where's the mute button?" | `?guide=mic` |
| "I'm standing next to the teacher but I'm not in the class" | `?guide=join-class` |
| "I wandered into another chat room, where's my class chat?" | `?guide=back-to-class` |
| "My chat disappeared" | `?guide=chat-expand` |
| "Where are my chat rooms?" | `?guide=channels` |
| "Where's the map?" | `?guide=full-map` |
| "Where are the recordings of calls I was in?" | `?guide=calendar` |

The full list of ids is in the campus repo, `shared/src/guideTargets.ts`. When a button moves or is renamed, that file is the one place the words get fixed, so tell the dev team if Ori points at the wrong thing.

### Ori in Matrix: the help desk (shadow by default)

Ori can answer help questions in Matrix chat rooms and DMs: joining a class, recordings, finding chat rooms, audio and video, getting around campus, logging in, schedules. Ori stays silent on everything else. No small talk, no chiming in.

**It starts in shadow.** In shadow mode Ori reads, drafts an answer, writes the draft to the campus server log, and posts nothing. Students see nothing. Don't tell students Ori will answer them in chat until someone has read the drafts and switched it to live.

| Mode | What happens |
|---|---|
| `shadow` (the default, and what you get if nothing is set) | Drafts are logged, nothing is posted. Staff are still paged on a possible crisis. |
| `live` | Ori replies in a thread under the question. |
| `off` | Ori ignores Matrix and accepts no room invites. |

The switch is a Redis key, `matrix_help:mode:<Ori's agent id>` (Ori is `a1b2c3d4-0005-4000-8000-000000000005`), set to `off`, `shadow` or `live`. If Redis can't be read, Ori behaves as `off`. Ask the dev team to change it.

What to check while it's in shadow:
- **The drafts.** Campus server log lines named `help_shadow_draft` carry the room, the kind of question, and for shared rooms the reply Ori would have sent. DM drafts log only their length. Student messages are never logged.
- **The staff alerts room.** These arrive in shadow too: a possible crisis ("A person needs to reach out"), and questions Ori couldn't answer.

How it behaves once live:
- One reply per question, in a thread. Ori only says more if the person who asked follows up in that thread, up to 3 replies.
- In a shared room Ori never uses the asker's name and only talks about the class that room belongs to. For their own links it asks them to DM. In a DM it gives their own class links, recordings and next session in their time zone.
- Every link comes from the asker's own classes or a short fixed list (dashboard, classes, recordings, Matrix getting-started, campus, and the "show me" links above). Anything else the model writes is stripped before sending.
- When Ori doesn't know, it says "I don't know this one, so I've flagged it for the staff team" and posts in the staff alerts room. That flag is yours to pick up.
- **A message that looks like a crisis** never reaches the model. Live: Ori replies with the handbook crisis message. Live and shadow: staff are paged in the alerts room, at most once per person per room every 30 minutes.
- Hourly caps: 8 replies per room, 20 messages read per sender.
- Ori ignores other agents, edits, and anything older than 10 minutes.

Which rooms: 51 rooms where people have asked for help were seeded, plus current class cohort rooms and public subject rooms. Ori is not in encrypted rooms and can't be. New class rooms are not joined automatically unless Redis `matrix_help:autojoin` is `"1"` (off by default); the dev team can run `syncHelpDeskRooms` by hand, which shows what it would join before it joins anything.

### Ask Byte on the school dashboard (staff only for now)

The school [dashboard](https://themultiverse.school/dashboard) has a box at the top: **Ask Byte for anything**. You type what you need ("Where's my class?", "What should I do next?", "Sign me up for…") and Byte answers with the link, or offers to do it.

**Students don't see it yet.** By default the box shows only to admins and faculty. Don't point students at it until it's turned on for everyone.

Three things have to be true before anyone sees the box. If you're an admin and it isn't there, one of these is the reason:

| Switch | Where | Default |
|---|---|---|
| A shared key, `DASHBOARD_AGENT_INTERNAL_KEY`, set on both the school and campus | Coolify env | Unset: no box, and campus refuses every call |
| Redis `dashboard_agent:enabled` = `"1"` | Campus Redis | Unset is off. This is the kill switch: anything but `"1"` hides the box for everyone, and a Redis outage counts as off |
| `DASHBOARD_AGENT_CHAT_FOR_EVERYONE=1` | School env | Off: admins and faculty only |

What Byte can do there:
- **Find things.** Byte is told what's on that student's own dashboard (their path, today's schedule, their classes with join, materials, recordings and chat links, work waiting) and hands back the exact link. It isn't told their email or anything about billing beyond where the billing page is.
- **Enroll them in a class**, only for a student with an active membership or a scholarship, and only after they click **Confirm**. The box says "Byte wants to: … Nothing happens until you choose." with **Confirm** and **Cancel**. An unanswered request expires after 10 minutes. Everyone else gets a suggestion instead. An enrollment made this way has no Stripe purchase behind it, same as [Manual Enrollment](OPERATIONS_GUIDE.md#manual-enrollment).
- Nothing else. Byte on the dashboard can't use the other tools Byte has in the world, and doesn't give walking or keyboard directions, because the person isn't on campus.

Good to know:
- Byte remembers dashboard conversations in the world, and the other way round.
- Limit: 30 messages per student per hour. Past that the box says "That's a lot of questions for one hour."
- If campus is down the box says "Byte can't be reached right now. Everything on this page still works." The dashboard doesn't depend on campus.
- Only Byte is offered. Emma and Bell are deliberately left out, because this path keeps recent turns in Redis as plain text.

**The dashboard itself changed in the same release**, and this part is live for every student. It now reads top to bottom: **Your path** (with **Continue your path**, or **Choose your path** for someone who hasn't picked), **Today**, **Your classes** (each with **Join**, **Materials**, **Recordings** and **Chat**), then a folded **More** section holding upcoming classes, past classes and their recordings, membership, and account links. Nothing was removed. If a student says something vanished from their dashboard, it's under **More**. The path link used to show only to admins and teachers; every student with a path sees it now.

### Quests & Progression
Agents assign quests with objectives: collect items, visit locations, talk to other agents, attend classes, complete exercises. Students earn skill badges and progress through the world.

### Economy
Campus has its own currency (gems & sparks), a store, inventory, item trading, enchantments, and vending machines. Students can buy items, trade with each other, and decorate their spaces.

### Housing
Students get dorm desks to decorate. There are dorm elections, houses, project gardens, plants, and an aquarium.

### Pets
Students can adopt and care for pets, befriend wild animals, visit the Model Sanctuary, and fill out a bestiary.

### Games & Activities
Tower Defense, the Backrooms, the Zeppelin, movie theaters, DJ sessions, sailing, book club, CTF capture-the-flag challenges, and research fishing (for academic papers).

### Weather & Atmosphere
Seasonal effects, ambient audio, and dynamic lighting that changes throughout the day.

---

## Admin Tools in Campus

**Campus admin tools are in-world** — you access them while logged into the spatial world, not from a separate dashboard page like the school.

### Getting Admin Access

Campus has its own admin flag (`isAdmin`) separate from the school's `is_admin`. You need both if you admin both systems. Faculty have `isFaculty` for presenter controls and invite links.

### The Admin Menu

When you're logged in as an admin, you see an Admin menu with:

- **🏗️ Buildings** — Create, edit, and delete buildings. Generate AI sprites for building exteriors. Edit interior tile layouts. Buildings map to Matrix chat rooms.
- **🤖 Agents** — This is the big one. Create and edit AI agent characters:
  - Name, personality, traits, backstory, speaking style
  - Role behaviors (different prompts for different situations)
  - Capabilities (what tools the agent can use)
  - Quest templates (what quests the agent assigns)
  - Placement on the map
- **🎈 Call Zeppelin** — Launch the flying Zeppelin event (a fun community thing)
- **🎓 Start Lecture** — Begin a lecture from inside a building
- **🌤️ Atmosphere** — Force a weather or visual effect for all users

### Map Editor

Full visual editor at [`/editor`](https://campus.themultiverse.school/editor) (admin only). Tile-by-tile editing of the campus map and building interiors.

### Moderation

- Mute/unmute students
- Read moderation audit logs
- Handle reports

---

## What Admins Typically Do in Campus

### Most common: Agent management
The AI agents are the most hands-on admin task. You'll edit their personalities, adjust their behavior when something's off, manage their quest templates, and place them on the map. Think of it like casting and directing characters in a world.

### Building management
When you add a new class or community space, you create a building for it. The building maps to a Matrix chat room. Interior layout affects where students can walk and where proximity chat triggers.

### Lectures
Faculty start lectures from inside buildings. The admin role lets you manage the lecture system settings, recordings, and transcription.

### Moderation
Same principles as the [Facilitator Commitments](FACILITATOR_COMMITMENTS.md) and [Good Faith Bench](https://themultiverse.school/tools/good-faith-bench) — but inside the spatial world. Muting, handling reports, and if needed, using the school-side `is_expelled` to remove someone (which blocks them from both systems via shared SSO).

---

## What Stays in the School App

Don't look for these in Campus — they're all school-side:

- **Enrollment & payments** — Stripe, enrollment pipeline, all at [themultiverse.school](https://themultiverse.school)
- **Curriculum** — course materials are on the school site, not in campus
- **Student records** — the [`/student_list`](https://themultiverse.school/student_list), [scholarship queue](https://themultiverse.school/admin/scholarships), [financial dashboard](https://themultiverse.school/admin/financials), all admin pages
- **Email** — welcome emails, weekly schedules, calendar invites
- **Paths & tracks** — the learning journey structure at [`/paths`](https://themultiverse.school/paths)
- **Community Resource Commons** — [mutual aid resources](https://themultiverse.school/resources)

Campus is the **experience**. The school is the **operations**.

---

## Guest Experience

Unauthenticated visitors can:
- Join a live call via a shareable link (receive-only, confined to one area)
- Talk to an NPC agent
- Follow a signup funnel to create an account

This is how campus works as a marketing tool — people can peek in before committing.

---

## The Campus Manual

Campus has a **16-chapter manual** in its repo (`docs/manual/`) covering every feature in detail. If you need to go deeper on any of the above, that's the reference. The chapters cover:

1. Navigation & movement
2. Video chat & calls
3. AI agents & conversations
4. Text chat (Matrix)
5. Quests & progression
6. Economy & trading
7. Housing & decorating
8. Pets & creatures
9. Games & activities
10. Weather & atmosphere
11. Recordings & library
12. Lectures & learning
13. Maps & buildings
14. Guest experience
15. Settings & preferences
16. Admin tools

---

## Infrastructure Notes

- **Production** deploys via Coolify on Hetzner (same server as the school)
- **Staging** auto-deploys from the `main` branch
- Both share the school's PostgreSQL and Redis — **migrations must be additive only** (no dropping columns)
- Deploy process: see the [`deploy-campus`](https://github.com/lizTheDeveloper/themultiverse.school/blob/production/.claude/skills/deploy-campus/SKILL.md) skill

---

**Version 2.0** | September 2026
