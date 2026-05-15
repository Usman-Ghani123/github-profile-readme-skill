# 🚀 How to Run the GitHub Profile README Skill

## Step 1 — Install the Skill

1. Download **github-profile-readme.skill**
2. Go to [claude.ai](https://claude.ai) → **Settings → Skills**
3. Click **Upload Skill** and select the downloaded `.skill` file

---

## Step 2 — Start a New Chat

Open a new chat on [claude.ai](https://claude.ai) and use this prompt to invoke the skill:

```
Create my GitHub profile README
```

---

## Step 3 — Answer the Questions

Claude will ask you the following questions one by one:

```
👋 Let's build your GitHub profile README!

1. What's your full name?
2. What's your GitHub username?
3. What's your title/role?
4. Tell me your bio in 1-2 sentences...
5. Which socials do you want? (LinkedIn, NPM, Medium, Instagram, VS Code Marketplace, Glama.ai, Twitter/X, YouTube, Dev.to, etc.)
6. List your tech stack...
7. Do you want a Motto? (yes/no) — if yes, provide the text and attribution
8. Quote of the Month?
   - A → Custom quote with animated typing SVG (you provide text + attribution)
   - B → Random auto-updating GitHub quote card
   - C → Both A and B
   - D → Skip
9. Which GitHub stats cards do you want?
   - Stats card (yes/no)
   - Streak card (yes/no)
   - Most used languages card (yes/no) — if yes, pick layout: compact, normal, donut, donut-vertical, pie
10. Profile views counter? (yes/no)
```

---

## Step 4 — Get Your README.md

Once you've answered all questions, Claude will generate a complete `README.md` file ready to download and push to your GitHub profile repo.

---

## Step 5 — Push to GitHub

1. Create a new repo on GitHub named **exactly** your GitHub username
   - Example: if your username is `Usman-Ghani123`, repo name must be `Usman-Ghani123`
2. Make it **Public**
3. Add the generated `README.md` to the repo
4. Push and visit your GitHub profile — your README is live! 🎉

---

## 💡 Tips

- The more specific your bio, the better the output
- For tech stack, just list the tool names — Claude handles badge colors and logos automatically
- If a tool doesn't have an official badge, Claude will ask you for the hex color and Simple Icons name
- All GitHub stats cards are **fully dynamic** — they auto-update with every commit and push
- You can always ask Claude to tweak any section after the README is generated
