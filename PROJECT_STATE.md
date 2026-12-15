# PROJECT_STATE — mukit-portfolio

## Objective
Original, responsive personal portfolio website. Target: match the overall visual quality, layout and animations of https://www.ranjanvernekar.bond/ without copying its source code or assets.

## Approved stack (do not change without explicit approval)
- React + Vite, JavaScript (no TypeScript)
- CSS3 (plain CSS, no UI/CSS frameworks)
- GSAP for animation (install only when a milestone needs it)
- Git + GitHub
- Vercel for continuous deployment (later)

## Completed milestones
- **Milestone 1 — Project foundation** (done): Vite + React JS scaffold, starter/demo code removed, minimal folder structure, `.gitignore`, this file, lint/build/dev verified, Git initialised (first commit pending: git identity was not configured in the build environment).

## Folder structure
```
mukit-portfolio/
├── index.html            # Vite entry HTML, mounts #root
├── package.json          # scripts and dependencies
├── package-lock.json     # locked dependency versions
├── vite.config.js        # Vite config (React plugin only)
├── .oxlintrc.json        # lint rules
├── .gitignore
├── PROJECT_STATE.md
├── public/               # static files served as-is (empty)
└── src/
    ├── main.jsx          # React entry; imports global.css, renders <App />
    ├── App.jsx           # root component (empty <main />)
    ├── components/       # reusable components (empty)
    ├── styles/
    │   └── global.css    # minimal reset only
    └── assets/           # images/fonts imported by code (empty)
```

## Dependencies
| Package | Type | Purpose |
|---|---|---|
| react, react-dom | runtime | UI library |
| vite | dev | dev server and bundler |
| @vitejs/plugin-react | dev | JSX transform / React fast refresh |
| oxlint | dev | linter (`npm run lint`), shipped with the Vite template |

## Commands
- Install: `npm install`
- Dev server: `npm run dev` (http://localhost:5173)
- Production build: `npm run build` (output in `dist/`)
- Preview build: `npm run preview` (http://localhost:4173)
- Lint: `npm run lint`

## Pending tasks
- Make the first commit after setting `git config user.name` / `user.email` (files are already staged).
- Create GitHub repository (manual, by the owner) and add the remote.
- Connect Vercel to the repository (after the GitHub repo exists).
- Design and build the portfolio (no design decisions made yet).

## Next milestone
**Milestone 2 — Design foundation**: define global CSS design tokens (colors, typography, spacing), font loading and base layout rules in `src/styles/`. No sections or content yet. Requires an analysis of the reference site's visual language before any token values are chosen.

## Rules for updating this file
After every milestone, before committing:
1. Move the finished milestone into "Completed milestones" with a one-line summary.
2. Update "Folder structure" to match the actual tree.
3. Update "Dependencies" for any package added or removed, with its purpose. Do not add a package without a present requirement.
4. Update "Commands" if scripts changed.
5. Rewrite "Pending tasks" and "Next milestone" with the exact next step.
6. Record only verified facts (commands actually run, results actually observed).
7. Commit this file together with the milestone's code.
