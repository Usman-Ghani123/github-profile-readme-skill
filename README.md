# 🚀 GitHub Profile README Skill for Claude.ai

A Claude.ai Skill that generates a fully customized GitHub Profile `README.md` — just provide your details and get a production-ready file instantly.

---

## ✨ What it Does

Once installed, you can simply tell Claude:

> *"Create my GitHub profile README"*

Claude will ask for your:
- Name, title, and bio
- Social links
- Tech stack
- Motto and/or quote preferences
- GitHub username for stats cards

And output a complete, ready-to-use `README.md` file.

---

## 📦 Installation

### Option A — Claude.ai (No coding required)

1. Download **[github-profile-readme.skill](./github-profile-readme.skill)**
2. Go to [claude.ai](https://claude.ai) → **Settings → Skills**
3. Click **Upload Skill** and select the downloaded `.skill` file
4. Done! ✅

#### ✅ Verify Installation
To confirm the skill was added successfully:
- **Claude.ai (Web)** → Go to **Settings → Skills** — you should see `github-profile-readme` listed there
- **Claude Desktop** → Go to **Settings → Skills** — same as above

If you see it listed, you're good to go!

Now just start a new chat and say *"Create my GitHub profile README"*

### Option B — Claude Code
 
1. Clone the repo:
```bash
git clone https://github.com/YOUR_USERNAME/github-profile-readme-skill
```
2. Open your terminal and navigate to the repo folder:
```bash
cd github-profile-readme-skill
```
3. Run Claude Code from inside the repo — it will automatically detect and load the skill:
```bash
claude
```

---

## 📁 Repo Structure

```
github-profile-readme-skill/
├── github-profile-readme.skill   ← Upload this to Claude.ai
├── github-profile-readme/        ← Source files (mirrors .skill contents)
│   ├── SKILL.md                  ← Main skill instructions
│   └── references/
│       └── badges.md             ← 50+ badge references for tech stack & socials
└── README.md                     ← This file
```

> ⚠️ **Important:** The `.skill` file is a zip of the `github-profile-readme/` folder.
> The folder structure inside must be:
> ```
> SKILL.md
> references/
>     badges.md
> ```
> If you modify the source files and want to repackage, see **Repackaging** below.

---

## 🎨 Supported Sections

| Section | Options |
|---------|---------|
| Header & Intro | Name, title, bio |
| Motto | Custom text + attribution, animated typing SVG |
| Quote of the Month | Custom animated SVG / Random auto-updating card / Both / None |
| Socials | LinkedIn, NPM, VS Code Marketplace, Glama.ai, Medium, Instagram, Twitter/X, GitHub, YouTube, Dev.to, and more |
| Tech Stack | Any tool — 50+ pre-configured, unknown tools flagged for user input |
| GitHub Stats Card | Auto-updating, tokyonight theme and more |
| GitHub Streak Card | Auto-updating |
| Most Used Languages | Layouts: compact, normal, donut, donut-vertical, pie |
| Profile Views Counter | Auto-incrementing |

---

## 🔧 Repackaging After Edits

If you modify `SKILL.md` or `references/badges.md` and want to rebuild the `.skill` file:

```bash
cd github-profile-readme-skill
zip -r github-profile-readme.skill github-profile-readme/
```

Then re-upload the new `.skill` file to Claude.ai.

> ✅ The `.skill` format is just a zip archive. Claude.ai unpacks it and reads both `SKILL.md` and `references/badges.md` automatically.

---

## 🤝 Contributing

Found a missing badge? Want to add a new section type? PRs are welcome!

1. Fork the repo
2. Edit `github-profile-readme/references/badges.md` for new badges
3. Edit `github-profile-readme/SKILL.md` for new features
4. Repackage using the zip command above
5. Open a PR

---

## 📄 License

MIT — free to use, share, and modify.

---

*Built by [Usman Ghani](https://github.com/Usman-Ghani123) 🔥*