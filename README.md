# Ciscryp — NFT marketplace (Next.js)

**Ciscryp** is a front-end for an NFT marketplace and creator platform, built with **Next.js 14** (App Router), **React 18**, **TypeScript**, and **Tailwind CSS**. It includes multiple home variants, collection and NFT detail flows, author profiles, blog pages, account and wallet-connect UI, and subscription-oriented sections—useful as a template or starting point for a Web3-style marketplace.

## Features

- **App Router** layout with shared header, footer, and global styles (dark mode-friendly neutrals)
- **Home layouts**: default landing plus `home-2` and `home-3`
- **Marketplace pages**: NFT detail, collections, search, upload item
- **Creator / social**: author hub (created, liked, followers, following)
- **Content**: blog listing and single post layouts
- **Flows**: login, signup, connect wallet
- **Other**: about, contact, account, subscription
- **UI**: Framer Motion, Headless UI, Heroicons, RC Slider, Glide, React Player, Sass with Tailwind

## Tech stack

| Area | Choice |
| --- | --- |
| Framework | Next.js 14.0.3 |
| Language | TypeScript 5.2 |
| Styling | Tailwind CSS 3, Sass |
| Quality | ESLint (Next), Prettier via `@epic-web/config` |

## Prerequisites

- Node.js 18+ (recommended for Next.js 14)
- npm (this repo uses `package-lock.json`)

## Getting started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

| Command | Description |
| --- | --- |
| `npm run build` | Production build |
| `npm run start` | Production server |
| `npm run lint` | ESLint |

## Project layout

- `src/app/` — routes and page-level components
- `src/components/` — reusable sections and widgets
- `src/shared/` — shared layout (e.g. footer)
- `src/styles/` — global Sass

## License

`package.json` marks the package as **private**. Adjust licensing here if you publish under a specific license.

## Branching

Default branch is **`master`**. Branch feature work from `master` and open pull requests when ready.
