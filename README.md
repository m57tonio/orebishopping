# Orebi Shopping

![Orebi Shopping homepage at http://localhost:3000](docs/home.jpg)

Storefront for apparel, electronics, and home goods. React 19, Vite, Tailwind CSS 4, and Zustand.

## Setup

Node.js 22 or newer. The repo pins pnpm 12 in `packageManager`, and the install script rejects npm and yarn.

```bash
corepack enable
corepack pnpm install
corepack pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Dev server on port 3000 |
| `pnpm build` | Typecheck and production build into `build/` |
| `pnpm preview` | Serve the production build |
| `pnpm test` | Unit tests |
| `pnpm lint` | ESLint |
| `pnpm typecheck` | `tsc --noEmit` |
