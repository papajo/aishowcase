@AGENTS.md

## Stack
Next.js 16 (app router), React 19, TypeScript, Tailwind, shadcn/base-ui, Prisma 7 + Postgres, Vercel.

## Commands
- `npm run dev` (port 3003) · `npm run build` · `npm run lint` · `npm test` (vitest)
- `npm run db:migrate` · `npm run db:seed` · `npm run db:studio`

## Conventions
- Content as markdown in `content/` (posts, projects, drafts).
- Static HTML demos live in `public/demos/*.html`, shown as a tab in `components/demos/DemosClient.tsx` via iframe.
