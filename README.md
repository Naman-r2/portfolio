# Portfolio

Personal portfolio site for Naman Sharma: a single-page React app built with Vite and styled with Tailwind CSS.

## What is on the page

- **Hero** with name, skill line and buttons that jump to Projects and Contact
- **About** with a short bio
- **Projects** fetched live from the GitHub API (`/users/Naman-r2/repos`): the first six non-fork repositories, each card linking to the repo
- **Resume** with a button that downloads the CV from `public/cv/`
- **Contact** with LinkedIn and GitHub links
- Fixed navbar that changes style after scrolling, with smooth scrolling between sections
- Light/dark theme toggle; the choice is saved in `localStorage`

## Tech stack

- React 18
- Vite 7
- Tailwind CSS 3 (class-based dark mode), PostCSS, Autoprefixer
- lucide-react for icons

## Getting started

Requires Node.js 20.19+ or 22.12+ (needed by Vite 7).

```bash
git clone https://github.com/Naman-r2/portfolio.git
cd portfolio
npm install
npm run dev
```

Vite prints the local URL, usually `http://localhost:5173`.

### Scripts

| Command           | What it does |
| ----------------- | ------------ |
| `npm run dev`     | start the dev server with hot reload |
| `npm run build`   | build the production bundle into `dist/` |
| `npm run preview` | serve the built `dist/` locally |

No environment variables are needed.

## Project structure

```
index.html              page shell, mounts src/main.jsx
src/main.jsx            React entry point
src/App.jsx             composes the sections in order
src/index.css           Tailwind directives and smooth scrolling
src/components/
  Navbar.jsx
  ThemeToggle.jsx
  Hero.jsx
  About.jsx
  Projects.jsx          GitHub API fetch
  CVSection.jsx
  Contact.jsx
public/cv/              CV PDF served for download
public/favicon.svg
tailwind.config.js
postcss.config.js
vite.config.js          React plugin, "@" alias for src/
```

## Making it your own

- Name, skill line and bio: `src/components/Hero.jsx` and `src/components/About.jsx`
- GitHub username for the project cards: the fetch URL in `src/components/Projects.jsx`
- CV: replace the PDF in `public/cv/` and update the link in `src/components/CVSection.jsx`
- Social links: `src/components/Contact.jsx`

## Notes

- The Projects section calls the GitHub API without authentication, so it is subject to GitHub's rate limit for anonymous requests. If the request fails, the section shows no cards.
- `public/favicon.svg` is an empty placeholder.
