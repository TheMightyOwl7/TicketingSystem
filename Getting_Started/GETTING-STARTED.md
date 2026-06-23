# 🚀 Getting Started with GitHub — Setup Guide

Hey! 👋 This is your first-day setup guide. Follow it top to bottom and by the end you'll
have the project on your laptop, ready to go. Take your time — there's no rush, and it's
totally normal to Google things or ask the AI (or me) when you're stuck.

Should take about 20–30 minutes.

---

## What is GitHub, in one line?

It's the cloud home for code — like Google Drive, but built for projects. Your code lives
on your laptop *and* on GitHub, and you keep the two in sync. That's the whole idea.

(There's a fuller explanation in `GUIDE.md` once you've cloned the project — but you don't
need it for setup.)

---

## Step 1 — Install Git

Git is the tool that syncs your code with GitHub.

1. Go to **https://git-scm.com/downloads**
2. Download the version for your computer (Windows or Mac).
3. Run the installer. Just click **Next** through all the options — the defaults are fine.

✅ **Check it worked:** open a terminal and type `git --version`.
   - On **Windows**: search the Start menu for **"Git Bash"** and open it.
   - On **Mac**: open the **Terminal** app.
   - If it prints something like `git version 2.x.x`, you're good. 🎉

---

## Step 2 — Install VS Code (your editor)

This is where you'll look at and edit the project files.

1. Go to **https://code.visualstudio.com/**
2. Download and install it. Defaults are fine again.

---

## Step 3 — Create a GitHub account

1. Go to **https://github.com/** and click **Sign up**.
2. Pick a username, enter your email, create a password.
3. Verify your email when GitHub sends you the confirmation.

That's it — you now have a GitHub account.

---

## Step 4 — Tell Git who you are

This stamps your name on your work. Open your terminal (Git Bash on Windows / Terminal on
Mac) and run these two lines, one at a time. **Use the same email as your GitHub account.**

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Nothing visible happens — that's normal. It just saved your details.

---

## Step 5 — Get the project onto your laptop ("cloning")

"Cloning" means downloading your own copy of the project from GitHub.

1. First, decide where you want it. A good spot is a `Projects` folder. In your terminal:
   ```
   cd Desktop
   ```
   (This moves you into your Desktop folder. You can use anywhere you like.)

2. Now clone the project — copy this exactly:
   ```
   git clone https://github.com/TheMightyOwl7/TicketingSystem.git
   ```

3. Press Enter. Git will download everything into a new folder called `TicketingSystem`.

✅ **Check it worked:** type `cd TicketingSystem` then `ls` (Mac/Git Bash) — you should see
   a folder called `Getting_Started`. The guides (`README.md`, `GUIDE.md`, `TASKS.md`)
   live inside it.

---

## Step 6 — Open it in VS Code

1. Open VS Code.
2. **File → Open Folder**, then pick the `TicketingSystem` folder you just cloned.
3. You'll see the files on the left. Open the `Getting_Started` folder and click
   `README.md` to start.

🎉 **You're set up!** From here, open `README.md` and it'll point you to the guide and your
task list. The very first tasks walk you through using Git properly.

---

## The 4 Git commands you'll use every day

You don't need these yet, but here's the cheat sheet for when you start. Run them in the
terminal *inside the project folder*:

```
git pull     →  get the latest version from GitHub (do this when you start)
git add .    →  bundle up the changes you made
git commit -m "what I changed"   →  save a snapshot, with a note
git push     →  upload your changes to GitHub
```

The rhythm: **pull → do your work → add → commit → push.** That's 90% of it.

---

## If you get stuck

1. Read the error slowly — it usually says what's wrong.
2. Copy the exact error and paste it to the AI: *"I got this error, what does it mean?"*
3. Still stuck? Screenshot it and message me. Getting stuck is part of it — no worries. 👍

Welcome aboard! 🚀
