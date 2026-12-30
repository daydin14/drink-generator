# Dave's Drink Generator

[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![daisyUI](https://img.shields.io/badge/daisyUI-1ad1a5?style=for-the-badge&logo=daisyui&logoColor=white)](https://daisyui.com/)
[![Font Awesome](https://img.shields.io/badge/Font_Awesome-339AF0?style=for-the-badge&logo=fontawesome&logoColor=white)](https://fontawesome.com/)
[![TheCocktailDB API](https://img.shields.io/badge/TheCocktailDB-512BD4?style=for-the-badge&logo=api&logoColor=white)](https://www.thecocktaildb.com/api.php)

Search cocktails by name, browse categories, filter by a single ingredient, or get a random pick. Open a drink for its photo, category, alcoholic status, glass, ingredients with measures, and instructions. Drink data comes from [TheCocktailDB](https://www.thecocktaildb.com/api.php).

## Features

- Search by drink name, browse categories, or filter by one ingredient
- Discover a random drink and open any result for its full recipe
- Responsive layout with loading, empty, and error states
- Installable as a progressive web app (PWA)
- Built with React, TypeScript, Vite, Tailwind CSS 4, and daisyUI 5

## API notes

The app uses TheCocktailDB's public test key (`1`) by default. With this key, ingredient filters return one preview drink and some lists are capped; name and category searches return longer lists.

## Setup

Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

Open [http://localhost:5173/drink-generator/](http://localhost:5173/drink-generator/). The dev server redirects `/` to that path. The `/drink-generator/` base matches this repo’s GitHub Pages project URL.

To use your own key locally, copy the example env file and fill it in. Do not commit `.env`.

PowerShell:

```powershell
Copy-Item .env.example .env
```

macOS/Linux:

```bash
cp .env.example .env
```

`VITE_` variables are compiled into the static site. A premium key in a public GitHub Pages build would be visible to visitors, so leave the test key in place for the public deploy.

## GitHub Pages

The site is a static Vite build. [`.github/workflows/pages.yml`](.github/workflows/pages.yml) publishes `dist/` to GitHub Pages on every push to `master`.

One-time setup in the repository settings:

1. Open **Settings → Pages**.
2. Set **Build and deployment → Source** to **GitHub Actions**.

The published URL is `https://daydin14.github.io/drink-generator/`. Direct links such as `/drink-generator/drink/11007` work because the build copies `index.html` to `404.html`, which GitHub Pages serves for unknown paths.

Source: [github.com/daydin14/drink-generator](https://github.com/daydin14/drink-generator).

Pull requests run lint, tests, and the production build in [`.github/workflows/ci.yml`](.github/workflows/ci.yml).
