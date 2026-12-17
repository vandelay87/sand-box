# sand-box

Interactive falling sand simulation built with TypeScript and the Canvas API. Click or drag to drop sand grains and watch them pile up with simple physics.

[Live demo](https://sandbox.akli.dev)

## How it works

A grid-based particle simulation where each cell is either empty or sand. On each frame:

1. Sand falls straight down if the cell below is empty
2. If blocked, it slides diagonally (randomised left/right)
3. It comes to rest on the floor or other sand

The engine only processes the region of the grid that holds sand, so it does almost no work when the board is empty.

## Stack

- TypeScript
- Canvas 2D (300x400px, 6px cell size, pixelated rendering)
- Vite 5
- pnpm

## Getting started

```bash
pnpm install
pnpm dev
```

## Scripts

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start dev server |
| `pnpm build` | TypeScript compile + Vite build |
| `pnpm preview` | Preview production build |

## Deployment

Deployed to its own dedicated CloudFront distribution at [sandbox.akli.dev](https://sandbox.akli.dev), backed by a dedicated S3 bucket. CI/CD runs via GitHub Actions on push to `main`.
