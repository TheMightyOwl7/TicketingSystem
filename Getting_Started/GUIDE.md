# 📖 The Guide — How This All Works

This is the "why" behind everything you'll do in `TASKS.md`. Read it once now, even if
not everything sticks. Come back to it whenever a task mentions something you don't
recognise. No prior knowledge assumed.

> **The mindset for this whole project:** You are the *architect and director*, not the
> bricklayer. The AI lays the bricks (writes the code). Your job is to know what building
> you want, ask for the right pieces, check they're built correctly, and understand how
> they connect. That understanding is the skill that matters — and the one this guide
> teaches.

---

## 1. What even is an app?

Every web app is really just **three parts talking to each other**:

```
   ┌─────────────┐        ┌─────────────┐        ┌─────────────┐
   │  FRONTEND   │  ⇄     │   BACKEND   │   ⇄    │  DATABASE   │
   │ (the page   │        │ (the brain/ │        │ (the long-  │
   │  you see)   │        │  the rules) │        │  term memory)│
   └─────────────┘        └─────────────┘        └─────────────┘
```

- **Frontend** — what shows up in the browser. Buttons, text, colours, the ticket list.
  Made of **HTML** (structure), **CSS** (styling), and **JavaScript** (behaviour).
- **Backend** — the server. It receives requests ("give me all the tickets", "create
  a new ticket"), applies the rules, and talks to the database. We build this later.
- **Database** — where information is stored so it survives. Close the app, reopen it,
  your tickets are still there. That's the database doing its job.

A real example, end to end:

> You click **"Create ticket"** (frontend) → the browser sends that request to the
> server (backend) → the server saves it (database) → the server replies "done" →
> the frontend shows the new ticket in the list.

**This diagram is the most important thing in this guide.** Almost every problem you'll
hit is really the question: *"which of these three parts is responsible for this, and how
do they talk to each other?"* When you ask the AI to build something, you'll be pointing
at one of these boxes. Knowing which box is half the skill.

For the first few stages we'll only build the **frontend**, because you can see results
instantly. We add the backend and database later.

---

## 2. How to work with AI (this is the core skill)

You won't be typing code from scratch — you'll be *directing* an AI to write it. Doing
that well is a real skill, and it's what this whole project is secretly teaching you.

### Good direction beats good typing

The quality of what you get out depends on the quality of what you put in. Compare:

❌ *"make a tickets page"* — vague, you'll get something random.
✅ *"Create a single HTML file showing a list of 3 support tickets. Each ticket should
show a title, a status (Open / In Progress / Done), and a short description. Keep it
simple — no frameworks, just one `.html` file I can open in my browser."*

The second one names **what**, **how much**, and **the constraints**. That specificity is
you doing the architect's job. The AI fills in the bricklaying.

### The loop you'll actually use

```
1. ASK      → describe what you want, with detail and constraints
2. READ     → look at what it produced. Don't paste it in totally blind.
3. GET THE GIST → "What does this do, in plain English?" Enough to picture it.
4. RUN      → actually try it. Does it work? Does it look right?
5. ITERATE  → "The button doesn't do anything when clicked, fix that." Repeat.
```

Step 3 is the important one — but let's be real about what it means. You **don't** need to
understand every line; nobody reads code that way, and you'll slow to a crawl if you try.
What you want is the **gist**: what is this chunk for, roughly how does it work, and where
does it fit in the app? If a piece is a total black box to you, that's the signal to ask
the AI to explain it more simply — not to memorise it. Understanding the *shape* of the
system is the goal; the fine detail can stay fuzzy.

### When something breaks (it will)

This is where most learning happens. The move is always the same:

1. Copy the **exact error message** — every character of it.
2. Paste it to the AI: *"I got this error: [paste]. What does it mean and how do I fix it?"*
3. Read the explanation. Try the fix. If it doesn't work, tell the AI what happened.

Errors aren't failure — they're the normal back-and-forth of building. Get comfortable
with them.

### Questions to ask the AI constantly

- *"Explain what this code does, like I'm new to this."*
- *"Why did you do it this way? Is there a simpler way?"*
- *"Which part of the app is this — frontend, backend, or database?"*
- *"What would break if I changed this line?"*
- *"I want it to do X instead. What needs to change?"*

Asking these is how you turn "the AI made a thing" into "I understand the thing." That
conversion is your actual job here.

---

## 3. Git & GitHub — saving and sharing your work

This is one thing you *do* learn to drive yourself, because you'll use it every single day
and it's how you manage the code (even AI-written code) over time.

### What's the difference?

- **Git** is a tool on *your computer*. It takes snapshots of your code over time, so you
  can see what changed, undo mistakes, and never lose work. A snapshot is called a **commit**.
- **GitHub** is a *website* that stores a copy of your project in the cloud. It's a backup,
  and it's how you share code with other people (like me). Think: Git = the camera,
  GitHub = the photo album online.

### The mental model

You have two copies of your project:

```
   YOUR LAPTOP                          GITHUB (the cloud)
   ┌──────────────┐                     ┌──────────────┐
   │  local repo  │  ── git push ──▶    │  remote repo │
   │              │  ◀── git pull ──    │              │
   └──────────────┘                     └──────────────┘
```

Your job is to keep them in sync.

### The four commands you'll use constantly

| Command | Plain English | When |
|---|---|---|
| `git add .` | "Stage everything I changed, ready to snapshot." | Before every commit |
| `git commit -m "message"` | "Take a snapshot, label it with a message." | After finishing a change |
| `git push` | "Upload my snapshots to GitHub." | When you want to back up / share |
| `git pull` | "Download the latest from GitHub onto my laptop." | Before you start working |

Two more you'll hear about:

- `git fetch` — "Check what's new on GitHub, but **don't** apply it yet." It's a peek.
  (`git pull` is really `git fetch` + auto-apply.)
- `git status` — "What have I changed that isn't snapshotted yet?" Run this *all the time*.
  It's the safest, most useful command. When in doubt, `git status`.

> 💡 You can ask the AI to *run these for you* or explain any Git message you don't
> understand — but you should still know what each command means. Git is the one tool
> where knowing the basics by heart really pays off.

### The everyday rhythm

```
1. git pull                    ← start of session: get the latest
2. ...do your work (direct the AI, save files)...
3. git status                  ← see what changed
4. git add .                   ← stage the changes
5. git commit -m "Add ticket card layout"   ← snapshot with a clear message
6. git push                    ← back it up to GitHub
```

That loop is 90% of using Git day to day. Commit small and often — it's much easier than
one giant commit at the end.

### A note on commit messages

Write them like you're telling a teammate what you did:
✅ `"Add status badges to ticket cards"`  ❌ `"stuff"`, `"asdf"`, `"fixed it"`

---

## 4. HTML, CSS, JavaScript — what they are (so you can recognise them)

You don't need to *write* these from memory. You need to **recognise them and know what
each one is for**, so when the AI hands you code you can tell what you're looking at and
ask the right questions.

- **HTML** = the **structure**. It describes *what's on the page* using "tags":
  ```html
  <h1>My Tickets</h1>             <!-- a big heading -->
  <p>This is a paragraph.</p>     <!-- normal text -->
  <button>Create ticket</button>  <!-- a clickable button -->
  ```
  See a tag in angle brackets? That's HTML — it's *structure*.

- **CSS** = the **styling**. Colours, spacing, fonts, making things look like cards.
  If it's describing how something *looks*, it's CSS.

- **JavaScript** = the **behaviour**. What happens when you click, type, or load.
  "When this button is clicked, add a ticket" — that's JavaScript.

That's genuinely all you need to hold in your head: **structure / style / behaviour**.
When the AI writes a file, your first question is just "which of the three is this, and
what's it responsible for?"

We start with a plain HTML file because you get an instant visible result with zero setup
— no installs, no servers, just a file and a browser. Perfect for seeing the moving parts.

---

## 5. Why move to Next.js later?

A plain HTML file is great for learning, but real apps need more: reusable pieces, data
loading, connecting to a backend, multiple pages. Doing all that in one HTML file gets
messy fast.

**Next.js** is a popular **framework** (a structured toolkit) built on React. It handles
the hard plumbing so the app can focus on features. It's what professional teams use, and
it's the stack we use here at the company — so it's directly useful to recognise.

We don't start with it because it has more moving parts (Node.js, a terminal, npm
commands). You'll understand *why* it exists much more once you've felt the limits of a
single HTML page first. That's the whole reason for the ordering.

---

## 6. The database (the final stage)

Early on, your tickets only live in the browser — refresh the page and they're gone.
A **database** fixes that. It's a structured place to permanently store data, like a
super-powered spreadsheet your backend can read and write.

We'll use **PostgreSQL** (a popular database) when we get there. Each ticket becomes a
**row** in a "tickets" table, with **columns** like `title`, `status`, and `created_at`.
The backend talks to the database to fetch and save those rows.

Don't worry about this yet — it's Stage 5. Just know that's where the "memory" comes from,
and that it lives in the right-hand box of the diagram in Section 1.

---

## 7. Tools you'll need along the way

Don't install everything now. Each task tells you what you need, when you need it.

- **A code editor** — [VS Code](https://code.visualstudio.com/). Where the files live and
  where you'll read what the AI writes.
- **An AI assistant** — the one you're already using. Your bricklayer and your tutor.
- **Git** — [git-scm.com](https://git-scm.com/). The version-control tool from Section 3.
- **A GitHub account** — [github.com](https://github.com/). The cloud home for your code.
- **A web browser** — you already have one. It's also your testing tool.
- **Node.js** — [nodejs.org](https://nodejs.org/) (the LTS version). Needed for Next.js,
  Stage 4. Ignore it until then.

---

## You're ready

That's the whole map. You learn by *doing* — directing the AI, reading what it makes,
understanding it, and wiring the pieces together. Head to [`TASKS.md`](./TASKS.md) and
start ticking boxes. 🎯
