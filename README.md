# Coderaft

A Next.js site that presents Coderaft’s work, capabilities, systems, sectors, delivery method, and engagement options. The home page ends with company and contact sections.

## Run locally

From the repository root, with Node.js and npm installed:

```sh
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000/).

| Command | Purpose |
| --- | --- |
| `npm run lint` | Run ESLint. |
| `npm run build` | Produce the production build. |
| `npm start` | Serve the production build after building. |

## Where to make changes

- [`app/page.tsx`](app/page.tsx) sets the home-page section order.
- [`components/site/`](components/site/) contains the navigation, hero, work, capabilities, and contact sections.
- [`components/ui/`](components/ui/) contains the backdrop, scroll progress indicator, and other UI building blocks.
- [`content/`](content/) holds site content; [`public/`](public/) holds static assets.
- [`package.json`](package.json) defines the scripts and dependencies: Next.js, React, Tailwind CSS, Framer Motion, and Lucide.
