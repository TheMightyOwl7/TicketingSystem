# ✅ Task List — Your Roadmap

Work through these **top to bottom**. Tick a box by changing `[ ]` to `[x]`.
Commit and push after most tasks — it's good practice *and* it means I can see your
progress and help if you're stuck.

> 📌 **How to read these tasks.** You're not writing the code — you're *directing the AI*
> to write it, then making sure you understand and can run what it produced. So most tasks
> have three parts:
> - **Ask** — what to get the AI to build (with enough detail to be useful).
> - **Understand** — the questions to ask the AI until you can explain it yourself.
> - **Check** — how you know it actually worked.
>
> A task isn't done when the AI produces code. **It's done when you get the gist of what
> that code does and you've seen it work.** You don't need to follow every line — just
> enough to picture what's happening and where it fits. If a chunk is a total mystery, ask
> the AI to explain it more simply. (See [`GUIDE.md`](./GUIDE.md) Section 2.)

---

## 🟢 Stage 1 — Git & GitHub (the foundation)

The goal here isn't the ticketing system yet — it's getting comfortable saving and
syncing code. This is the one tool you drive by hand, so learn it properly.

- [ ] Install [Git](https://git-scm.com/) and [VS Code](https://code.visualstudio.com/).
- [ ] Create a free account at [github.com](https://github.com/).
- [ ] Tell Git who you are (run once in a terminal — ask the AI if any of this is unclear):
  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "you@example.com"
  ```
- [ ] Get this project onto your laptop with `git clone <repo-url>` (I'll send the URL).
- [ ] Open the folder in VS Code and read [`GUIDE.md`](./GUIDE.md) Sections 1–3.
- [ ] Make a tiny change: open this file and tick the box below.
  - [ ] ← I ticked this box as my first edit.
- [ ] Do the everyday loop for real:
  ```bash
  git status                       # see your change
  git add .                        # stage it
  git commit -m "My first commit"  # snapshot it
  git push                         # upload to GitHub
  ```
- [ ] Go to the repo page on GitHub.com and confirm your change is there.
- [ ] Practice `git pull` — make a small edit *on the GitHub website*, save it, then run
      `git pull` on your laptop and watch the change arrive.

**Understand:** be able to explain, in your own words, what `add`, `commit`, `push`, and
`pull` each do, and the difference between your laptop's copy and GitHub's copy.

**Done when:** you can clone, edit, commit, push, and pull without looking it up. This is
the most important stage — don't rush it.

---

## 🔵 Stage 2 — An HTML dashboard

Your first real page. No frameworks, no installs — just a file and a browser. This is
where you practice the **Ask → Understand → Check** loop for the first time.

- [ ] **Ask** the AI for a single HTML file that shows a list of 3 fake tickets. Be
      specific: each ticket shows a **title**, a **status** (Open / In Progress / Done),
      and a short **description**. Tell it: *"keep it simple, just one `.html` file I can
      open in my browser, no frameworks."* Save it as `dashboard/index.html`.
- [ ] **Check:** double-click the file to open it in your browser. Do you see a heading and
      3 tickets? If not, tell the AI what you see and ask it to fix it.
- [ ] **Understand:** ask the AI *"explain this HTML to me, like I'm new — what is each
      part doing?"* Make sure you can point at the page and the code and match them up.
- [ ] **Ask** the AI to add a "Create ticket" button (it won't do anything yet — Stage 3).
- [ ] Commit and push your work.

> 💡 If the AI gives you something huge and confusing, ask it to *"start simpler — just one
> ticket first."* You're the director; you set the pace.

**Done when:** opening `dashboard/index.html` shows a heading and 3 tickets, **and** you
can explain roughly what the HTML is doing.

---

## 🎨 Stage 2.5 — Make it look decent (CSS)

- [ ] **Ask** the AI to style the tickets as "cards" (boxes with padding and a border), and
      to give each status a colour (e.g. Open = blue, In Progress = orange, Done = green).
- [ ] **Understand:** ask *"which part of this is the CSS, and how is it choosing the
      colours?"* You should be able to tell the styling apart from the structure.
- [ ] **Check:** reload the page — does it look like a tidy set of coloured cards?
- [ ] Commit and push.

**Done when:** your dashboard looks like a tidy list of cards, and you can point out which
code is "the look" (CSS) versus "the structure" (HTML).

---

## ⚡ Stage 3 — Make it interactive (JavaScript)

Now the page starts to *do* things. This is where "behaviour" (JavaScript) clicks.

- [ ] **Ask** the AI: when the "Create ticket" button is clicked, ask the user for a title
      and add that new ticket to the list on the page.
- [ ] **Ask** for a button on each ticket that changes its status (Open → In Progress → Done).
- [ ] **(Stretch)** Ask for a "Delete" button on each ticket.
- [ ] **Understand:** ask the AI *"which part of this code is the JavaScript, and what makes
      it run when I click?"* You're learning to spot *behaviour* vs *structure* vs *style*.
- [ ] **Check:** can you add and update tickets on the page without editing the file by hand?
- [ ] Commit and push.

> ⚠️ Notice this: your tickets vanish when you refresh the page. That's expected — there's
> no database yet. **That limitation is the reason Stage 5 exists.** Sit with it for a sec —
> understanding *why* it happens is the lesson here.

**Done when:** you can add and update tickets in the browser, and you can explain why they
disappear on refresh.

---

## 🚀 Stage 4 — Rebuild in Next.js

Time to use a real, professional framework. This is a bigger step with more moving parts —
**message me before you start** and we'll likely set it up together.

- [ ] Install [Node.js (LTS)](https://nodejs.org/).
- [ ] **Ask** the AI to help you create a Next.js app and get it running locally
      (`npm run dev`, then open `localhost:3000`). Have it explain each command before you
      run it — *"what does this command do?"*
- [ ] **Ask** the AI to recreate your ticket dashboard as a Next.js page.
- [ ] **Ask** it to break the page into reusable **components** (e.g. a `TicketCard`), and
      to explain *what a component is and why it's useful*.
- [ ] **Understand:** what's different now compared to the single HTML file? Why is this
      worth the extra setup? Ask the AI to compare them for you.
- [ ] Commit and push.

**Done when:** your ticket dashboard runs as a Next.js app on `localhost:3000`, and you can
explain in one sentence what a "component" is.

---

## 🗄️ Stage 5 — Add a database (tickets that persist)

The final piece: tickets that survive a refresh. The frontend now talks to a backend, which
talks to a database — the full diagram from [`GUIDE.md`](./GUIDE.md) Section 1. We'll do
this together.

- [ ] Re-read [`GUIDE.md`](./GUIDE.md) Sections 1 and 6 so the three-part picture is fresh.
- [ ] **Ask** the AI to help you set up a PostgreSQL database (I'll walk you through it too).
- [ ] **Ask** it to save new tickets to the database instead of just the page.
- [ ] **Ask** it to load tickets from the database when the page opens.
- [ ] **Ask** it to handle updating and deleting tickets in the database.
- [ ] **Understand:** for the "create a ticket" action, trace the journey out loud —
      frontend → backend → database → back again. Ask the AI to walk you through it if it's
      fuzzy. *This trace is the single most important thing to understand in the whole
      project.*
- [ ] Commit and push. 🎉

**Done when:** you can create a ticket, refresh the page, and it's *still there* — and you
can explain the round trip from button-click to database and back.

---

## 🏁 After all that

Ideas to keep going: user logins, assigning tickets to people, search and filters,
deploying it to the internet so anyone can use it. We'll pick the next challenge together.

**Two habits to carry with you:**
- The Git rhythm every session: `pull → work → status → add → commit → push`.
- The AI rhythm every task: `Ask → Read → Understand → Run → Iterate` — always get the
  gist of what you're using, even if the fine detail stays fuzzy.

You've got this. 💪
