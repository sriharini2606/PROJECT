# G Sri Harini — Portfolio

A premium, dark-themed personal portfolio built with React + Vite. Design concept:
**"the editor and the sketchbook"** — an IDE-like dark canvas (mint accent, monospace
labels) with a hand-drawn ink/gold thread running through it for the art side.

## Run it locally

You need [Node.js](https://nodejs.org) 18+ installed.

```bash
npm install
npm run dev
```

Then open the local address it prints (usually `http://localhost:5173`).

To build for deployment:

```bash
npm run build
```

This outputs a static site into `dist/`, which you can deploy to Vercel, Netlify,
GitHub Pages, or any static host.

## Project structure

```
src/
├── components/     one file per section, each with its own .css
├── data/           projects.js, skills.js, achievements.js — edit these,
│                   not the components, to add content
├── assets/         profile/ projects/ certificates/ artwork/ — drop images here
├── hooks/          useReveal.js — the scroll-reveal animation hook
├── App.jsx
├── main.jsx
└── index.css       design tokens (colors, type, spacing) live at the top
```

## Where to add things

- **New project** → add an object to `src/data/projects.js`. It automatically
  appears as a card in Projects and a repo entry in the Code section.
- **New skill** → add to the right group in `src/data/skills.js`.
- **Achievements / coding profiles / certifications** → fill in the empty arrays
  in `src/data/achievements.js`.
- **Hackathon details** (Hack Stack) → currently placeholders by design, per your
  instructions — edit the `FIELDS` array in `src/components/Hackathon.jsx` once
  you have the real problem statement, solution, tech, team, and demo link.
- **Photos** → put files in the matching `src/assets/` subfolder, `import` them
  at the top of the relevant file, and reference them (e.g. `image: myPhoto` in
  `projects.js`, or swap the placeholder `<div>` in `Hero.jsx` / `ArtGallery.jsx`
  / `Achievements.jsx` for an `<img>`).
- **Colors / fonts** → all defined as CSS variables at the top of `src/index.css`
  under `:root`. Change them once, and the whole site updates.

## Notes

- The contact form validates name/email/message client-side. Since there's no
  backend connected, "Send Message" opens a pre-filled email to your personal
  address rather than pretending to store anything — wire up a real backend or
  a form service (e.g. Formspree) later if you want in-page submission.
- The GitHub section links to real repos but does not fabricate stars, forks,
  or contribution counts — connect the GitHub API when you're ready for live
  stats.
