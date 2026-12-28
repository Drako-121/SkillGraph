# 🌌 SkillGraph

**Level up your IT career like an RPG character.**
SkillGraph is an interactive skill tree for learning software development. Instead of a boring list of videos, you pan and zoom across a glowing graph, unlock nodes by their dependencies, pass quizzes, and race the clock in Pro mode, guided by a robot-cat mascot named **Byte**.

> Live demo: `https://YOUR_USERNAME.github.io/skillgraph/` (replace after deploying)

---

## ✨ Features

- **Interactive skill tree.** SVG canvas with smooth pan and zoom (mouse wheel, drag, pinch). 16 skill nodes plus a big **Final Exam** node, connected by animated dependency lines.
- **Dependency logic.** A node unlocks only after all its prerequisites are learned (for example, React Hooks needs JavaScript ES6 and CSS3).
- **Lessons.** Each node has an article, and some have a YouTube video. The "Next" button unlocks only after you scroll to the end of the article or finish the video timer.
- **Quizzes.** 3 questions per node; the final exam has 20 questions across all skills (16 correct answers to pass).
- **Pro mode.** A 30-minute challenge: progress is reset, learn every skill and pass the exam before time runs out to earn the **PRO** rank. If time runs out, everything resets and the clock restarts. You can exit any time and your normal progress comes back.
- **Accounts.** Sign up and log in; progress is saved per user.
- **Mascot Byte.** Guides new users with an interactive tour, reacts to correct and wrong answers, gets nervous in Pro mode, falls asleep when idle, and celebrates achievements.
- **Polish.** Cyberpunk / dark academia design, glassmorphism, fireworks, achievements, sound effects (with a mute button), optimistic UI.

## 🧱 Tech stack

There is **no backend, no database, no build step and no framework.**

| Part | Technology |
| --- | --- |
| Markup, styling, logic | Plain HTML, CSS and vanilla JavaScript in a single `index.html` |
| Skill tree | Inline SVG |
| Fireworks | Canvas 2D |
| Sounds | Web Audio API |
| Storage | `localStorage` (per browser) |
| Fonts | Google Fonts (Inter, JetBrains Mono) |

## 🚀 Run locally

Just open `index.html` in a browser. For the most realistic behaviour (HTTPS-like secure context for hashing), use a tiny local server:

```bash
# Python
python3 -m http.server 8000

# or Node
npx serve .
```

Then visit `http://localhost:8000`.

## 🌍 Deploy

SkillGraph is a static site, so any static host works.

### GitHub Pages (free)

1. Create a new public repository, for example `skillgraph`.
2. Upload `index.html` and `README.md` (or push with git, see below).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
5. After a minute the site is live at `https://YOUR_USERNAME.github.io/skillgraph/`.

```bash
git init
git add .
git commit -m "Initial commit: SkillGraph"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/skillgraph.git
git push -u origin main
```

### Netlify

Drag and drop the project folder at [app.netlify.com/drop](https://app.netlify.com/drop), or connect the repository. No build command, publish directory is the repository root.

### Vercel

Import the repository at [vercel.com/new](https://vercel.com/new). Framework preset: **Other**. No build command, no output directory.

## 📁 Project structure

```
skillgraph/
├── index.html   # the whole app: markup, styles, data and logic
└── README.md
```

Inside `index.html` the script is organised in sections: `DATA` (nodes and lessons), `STATE`, `GRAPH`, `PAN & ZOOM`, `EFFECTS`, `LESSON MODAL`, `OPTIMISTIC UI`, `FINAL EXAM`, `ACCOUNTS`, `PRO MODE`, `MASCOT`, `EXTRAS`.

## 🛠 Customize

- **Add or edit a skill node.** Edit the `N` array: `id`, `label`, `x`, `y`, `req` (prerequisite ids), `xp`, `d` (short description).
- **Add lessons and quiz questions.** Edit the `M` object. Each entry has an article `a`, an optional YouTube id `y`, and a list `q` of `[question, correctAnswer, wrong1, wrong2]` (answers are shuffled).
- **Change Pro mode length.** Edit the `PRO_MS` constant (milliseconds).
- **Exam rules.** Pass mark and question count are in `finalTest()`.
- **Mascot images.** Poses are embedded as base64 WebP in the `IMG` object.
- **Animation preview panel.** Enabled by default so visitors can explore every animation: press `Alt+Shift+D` or click the 🎬 button. It can unlock all skills, auto-play the final exam (pass or fail), simulate Pro mode outcomes, trigger fireworks and replay the mascot tour. Set `DEV_MODE = false` in `index.html` to hide it in production.

## ⚡ Performance

- Single file of about 300 KB including all mascot images (embedded as 256 px WebP), no build step and no dependencies besides Google Fonts.
- During pan and zoom, glow filters and line animations are paused so dragging stays smooth.
- HUD panels use a solid background instead of expensive backdrop blur; the cursor glow moves with a GPU transform.
- Resize handlers are debounced, DOM classes are only updated when they change, and timers sleep while the tab is hidden.
- Accessibility: skill nodes are keyboard-focusable (Tab, Enter or Space), buttons have labels, and `prefers-reduced-motion` is respected.

## ⚠️ Limitations

- **Accounts are local.** Usernames and progress live in the browser's `localStorage`, so they do not sync between devices and are cleared if site data is cleared. Passwords are hashed with SHA-256 for convenience only. **This is a demo, not secure authentication.**
- **Video progress is not tracked.** YouTube opens in a new tab and a 90-second timer unlocks the next step. Embedding a player and using the YouTube IFrame API would allow real tracking.

## 🗺 Roadmap

- Real backend with a database (Node.js + PostgreSQL or Firebase / Supabase) for synced accounts and a global leaderboard
- Real-time activity map with WebSockets
- More skill branches and content packs
- Embedded video with the YouTube IFrame API
- Admin panel for adding nodes and quizzes

## 📄 License

Choose a license for your project (for example MIT) and add a `LICENSE` file.
