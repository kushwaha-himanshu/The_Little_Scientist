# The Little Scientist

A responsive interactive science book built with Next.js, React, Tailwind CSS and Lucide icons. It contains six chapters and twelve original sample experiments, interactive quizzes, printable worksheets, saved predictions, observations and progress.

## Run locally

Install Node.js 20.9+ (or a currently supported LTS version) and npm. Open a terminal inside this project folder:

```bash
npm ci
npm run dev
```

Open http://localhost:3000 in your browser. or for seeing deployed version open https://the-little-scientist.kushwahahimanshu838.workers.dev/#home

## Production build

```bash
npm run build
```

The project uses Next.js static export; production files are generated in the `out/` folder.

## Deploy to Cloudflare Pages

1. Create a new GitHub repository and push the project files (not node_modules or out).
2. In Cloudflare Workers & Pages, create a Pages project and connect the repository.
3. Choose Next.js (Static HTML Export) or a custom build configuration.
4. Set the build command to `npm run build`, output directory to `out`, and a supported Node.js version (20.9 or newer).
5. Deploy. You can later attach a custom domain in Cloudflare.
   
## Project files

- app/page.js — interactive interface, routes, quizzes, local storage and printing
- app/data.js — chapter and experiment content; edit or add experiments here
- app/globals.css — Tailwind import and responsive/print styles
- app/layout.js — page metadata and root layout
- public/hero.webp — original generated hero illustration
- next.config.mjs — static export configuration
- package.json / package-lock.json — dependencies and scripts
- scripts/dev.mjs — development script wrapper

## Scope

This is the complete first version of the website, not a paid-membership system. Progress, notes, predictions and quiz selections are stored in the visitor's browser. It has no backend, payment integration, account system or cross-device sync. Adult supervision is recommended for activities. Physically test the experiments and review the materials before commercial publication.

The original hosting account identity, Git metadata, generated build output and dependencies are intentionally excluded so you can deploy it under your own account.
