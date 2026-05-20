---
name: github-profile-readme
description: >
  Generates a fully customized GitHub profile README.md file based on user inputs.
  Use this skill whenever a user wants to create, build, or generate a GitHub profile README,
  profile page, or GitHub bio. Trigger on phrases like "create my GitHub README", "build my
  GitHub profile", "make a README for my GitHub", "GitHub profile page", or when the user
  provides their socials, tech stack, and bio for a profile. The skill collects all required
  inputs and outputs a ready-to-use README.md file. Always use this skill when the user wants
  a personalized GitHub profile — even if they don't say "skill" or "README" explicitly.
---

# GitHub Profile README Generator

Generates a polished, fully customized `README.md` for a GitHub profile page.

## Overview

A GitHub profile README is a special `README.md` in a repository named after the user's GitHub username. This skill collects user preferences across all sections and outputs a complete, copy-paste-ready file.

## Input Collection

Before generating, collect the following from the user. Some are required, others are features the user must always be asked about — do NOT skip asking or assume defaults.

### Required
- **GitHub username** — for stats card URLs
- **Full name** — for the header (`Hi, I'm [Name]`)
- **Title/Role** — e.g. `Senior Software Engineer | SDET | AI Enthusiast`
- **Bio paragraph** — 1-2 sentences about what they do and what they're currently exploring

### Always Ask Before Generating

⚠️ ALWAYS ask the user about ALL of the following sections before generating, even if they did not mention them. These are features the user may want — never assume yes or no. If the user's initial prompt is missing any of these, ask before proceeding.

⛔ GENERATION BLOCKER — Do NOT generate the README until ALL of the following are resolved:
- If motto is yes → motto text AND attribution must be collected
- If quote is yes → style (A/B/C/D) must be explicitly selected by user. If A or C → quote text AND attribution must be collected
- If languages card is yes → layout must be explicitly selected by user
- If any stats card is yes → theme must be explicitly selected by user
- Never proceed with missing information — always ask again if something is skipped

**Motto**
- Include motto? (yes/no)
- ⚠️ REQUIRED FOLLOW-UP — If yes, you MUST collect before generating:
  - Motto text (exact wording)
  - Attribution (character name, show/book/source)
  - DO NOT default or invent either — wait for user input

**Quote of the Month**
- Include quote section? (yes/no)
- ⚠️ REQUIRED FOLLOW-UP — If yes, you MUST ask the user to pick a style before generating:
  - `A` — Custom animated SVG (user provides quote text + attribution)
  - `B` — Random auto-updating GitHub quote card (no text needed)
  - `C` — Both A and B
  - `D` — Skip entirely
  - If style A or C: also collect the quote text and attribution
  - DO NOT default to any option — wait for explicit user selection

**Socials**
- Which platforms? (LinkedIn, NPM, VS Code Marketplace, Glama.ai, Medium, Instagram, Twitter/X, GitHub, YouTube, Dev.to, etc.)
- URL for each selected platform

**Tech Stack**
- List of tools/technologies (just names — Claude picks correct badge colors/logos)

**GitHub Stats**
- Include stats card? (yes/no)
- Include streak card? (yes/no)
- Include most used languages card? (yes/no)
  - ⚠️ REQUIRED FOLLOW-UP — If yes, ask preferred layout: `compact`, `normal`, `donut`, `donut-vertical`, `pie`
  - DO NOT default to compact without asking
- ⚠️ REQUIRED: Preferred theme — `tokyonight`, `radical`, `merko`, `gruvbox`, `dark`, `highcontrast` (no default — ask every time)

**Profile Views Counter**
- Include profile views counter? (yes/no)

---

## Generation Rules

### Section Order (top to bottom)
1. Motto (if enabled) — catches attention first
2. Quote of the Month (if enabled)
3. `---` divider
4. Header (`Hi, I'm [Name]`)
5. Title/Role (italic, centered)
6. Bio paragraph (centered)
7. `---` divider
8. Socials
9. `---` divider
10. Tech Stack
11. `---` divider
12. GitHub Stats
13. `---` divider
14. Profile Views Counter (if enabled)

### Motto Block
```markdown
## 🔥 Motto

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=24&color=FF6B35&center=true&vCenter=true&width=700&duration=3000&pause=99999&lines=MOTTO_URL_ENCODED" alt="Motto" />
  <br/>
  <sub>— ATTRIBUTION</sub>
</p>
```
- URL-encode the motto text: spaces → `+`, special chars → percent-encoded
- Use `pause=99999` to make animation effectively static (types once, stays)

### Quote Blocks

**Option A — Custom animated SVG:**
```markdown
## 💬 Quote of the Month

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=20&color=7EB8F7&center=true&vCenter=true&width=750&duration=4000&pause=99999&lines=QUOTE_URL_ENCODED" alt="Quote of the Month" />
  <br/>
  <sub>— ATTRIBUTION</sub>
</p>
```

**Option B — Random auto-updating card:**
```markdown
## 💬 Quote of the Month

<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=THEME" alt="Quote" />
</p>
```
Use `dark` theme by default unless user specifies otherwise.

### Header Block
```markdown
<h1 align="center">Hi, I'm NAME 👋</h1>

<p align="center">
  <em>TITLE</em>
</p>

<p align="center">
  BIO_LINE_1
  <br/>
  BIO_LINE_2
</p>
```

### Social Badges

Wrap each in an `<a href>` tag. All in one `<p align="center">` block.

Badge URL pattern:
```
https://img.shields.io/badge/LABEL-COLOR.svg?style=for-the-badge&logo=LOGO&logoColor=white
```

Common badge references — see `references/badges.md` for full list.

Key ones:
| Platform | Color | Logo |
|----------|-------|------|
| LinkedIn | `%230077B5` | `linkedin` |
| NPM | `%23CB3837` | `npm` |
| VS Code Marketplace | `%23007ACC` | `visualstudiocode` |
| Medium | `%23000000` | `medium` |
| Instagram | `%23E4405F` | `instagram` |
| Twitter/X | `%23000000` | `x` |
| YouTube | `%23FF0000` | `youtube` |
| GitHub | `%23181717` | `github` |
| Glama.ai | `%23000000` | `ai` |
| Dev.to | `%230A0A0A` | `devdotto` |

### Tech Stack Badges

Group into rows of **max 5 badges** per `<p align="center">` block to avoid overflow on GitHub. Suggested grouping:
- Row 1: Languages (JS, TS, Python, etc.)
- Row 2: Core tools (Node.js, NPM, GitHub, GIT, MongoDB, etc.)
- Row 3: Testing & QA tools (Playwright, Cypress, etc.)
- Row 4: AI & DevOps tools (Copilot, Claude Code, Docker, etc.)

Badge pattern (no link wrapper):
```
https://img.shields.io/badge/LABEL-COLOR.svg?style=for-the-badge&logo=LOGO&logoColor=white
```

See `references/badges.md` for tech stack badge references.

### Handling Unknown Tools

If a tool is not in `references/badges.md` and Claude is not confident about its official logo name or color:

1. **Do NOT guess** — a wrong logo name renders a broken icon
2. **Flag the user** with this message:

> ⚠️ I don't have reliable badge info for **[TOOL NAME]**. To get it right, could you provide:
> - **Official hex color** (check the tool's branding page)
> - **Logo name** from [simpleicons.org](https://simpleicons.org) — search for the tool there and copy the exact name shown
>
> If it's not on Simple Icons, I'll generate a clean text-only badge with your chosen color instead.

3. If the user **cannot find it on Simple Icons**, generate a text-only badge (no logo):
```
https://img.shields.io/badge/TOOL_NAME-COLOR.svg?style=for-the-badge&logoColor=white
```

4. If the user **provides the logo name and color**, generate the full badge:
```
https://img.shields.io/badge/TOOL_NAME-COLOR.svg?style=for-the-badge&logo=LOGO_NAME&logoColor=white
```

### GitHub Stats Cards

⚠️ Use the working fork URL — the default `github-readme-stats.vercel.app` is often paused:
```
https://github-readme-stats-sigma-five.vercel.app
```

**Stats card:**
```markdown
<p align="center">
  <img src="https://github-readme-stats-sigma-five.vercel.app/api?username=USERNAME&show_icons=true&theme=THEME&hide_border=true" alt="GitHub Stats" />
</p>
```

**Streak card:**
```markdown
<p align="center">
  <img src="https://streak-stats.demolab.com?user=USERNAME&theme=THEME&hide_border=true" alt="GitHub Streak" />
</p>
```

**Languages card:**
```markdown
<p align="center">
  <img src="https://github-readme-stats-sigma-five.vercel.app/api/top-langs/?username=USERNAME&layout=LAYOUT&theme=THEME&hide_border=true" alt="Most Used Languages" />
</p>
```

All stats cards are **fully dynamic** — they auto-update with every commit, push, and contribution. No manual updates needed.

### Profile Views Counter
```markdown
<p align="center">
  <img src="https://komarev.com/ghpvc/?username=USERNAME&color=blueviolet&style=for-the-badge" alt="Profile Views" />
</p>
```
Also fully dynamic — auto-increments on every profile visit.

---

## URL Encoding Reference

When embedding text in SVG URLs, encode special characters:

| Character | Encoded |
|-----------|---------|
| Space | `+` |
| `#` | `%23` |
| `"` | `%22` |
| `'` | `%27` |
| `—` (em dash) | `%E2%80%94` |
| `.` | `.` (no encoding needed) |
| `,` | `%2C` |
| `!` | `%21` |
| `?` | `%3F` |

---

## Output

Generate the complete `README.md` as a downloadable file using `create_file` saved to `/mnt/user-data/outputs/README.md`, then present it with `present_files`.

Always confirm with the user after generating — they may want to tweak colors, reorder sections, or swap badge styles.

---

## Reference Files

- `references/badges.md` — Complete badge URL reference for 50+ technologies and platforms. Read this when building tech stack or social sections.