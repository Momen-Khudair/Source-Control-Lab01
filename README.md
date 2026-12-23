# Git Commands Tutorial

A simple static website that explains Git commands.

Built with **HTML** and **CSS** only. No JavaScript.

## Files

- `index.html` — page content
- `style.css` — page design
- `.gitignore` — files that are **not uploaded**

---

## `index.html`

### 1. Hero
Big title at the top:
`<h1>🌿 Source Control with Git</h1>`

### 2. Cards Grid
A grid of **10 cards**, one per Git command:

`git init`, `git status`, `git add`, `git commit`, `git log`, `git branch`, `git checkout / switch`, `git remote`, `git push`, `git pull`

Each card has:
- **Header** — emoji + command name
- **Command block** — dark terminal-style code, e.g. `$ git init`
- **Description** — what the command does
- **Extra note** — a tip or reminder

### 3. Workflow Section
Shows the typical Git flow in 5 steps:

`git init → git add → git commit → git branch → git push`

### 4. Footer
Short summary:
> Source control keeps history, enables collaboration, and lets you experiment fearlessly.

---

## `style.css`

### Base
- `box-sizing: border-box` on everything
- Background: light slate `#f8fafc`
- Text color: dark navy `#0b1e33`
- Font: Segoe UI / Roboto / system fonts

### Hero
- Gradient text effect (`background-clip: text`)
- Blue underline `#2a7faa`
- Subtitle in a rounded pill

### Cards Grid
```css
grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
