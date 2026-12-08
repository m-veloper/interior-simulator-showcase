# Interior Simulator

A web-based 3D interior simulator: lay out furniture at real-world scale on actual apartment floor plans, walk through the result in first person, and share it with a link.

> **Status: in active development.**
> The product is planned for a public launch. Until then the source code is kept in a private repository, so this repository is a showcase of the product, not the codebase.

## Features

- **Start from a real floor plan** — pick a standard apartment size template, choose a unit plan from an apartment complex (searchable on a map), or draw your own floor plan with real millimeter dimensions.
- **Furniture placement at real scale** — browse a furniture catalog, place items in rooms, move, rotate and duplicate them, and check whether a piece actually fits. Multiple layout variants per home, plus sample layouts.
- **Materials & finishes** — change floor and wall finishes per room or for custom-drawn zones, and recolor furniture.
- **Camera views** — switch between an oblique 3D view, a top-down plan view, and a first-person walk-through mode.
- **Window views** — rooms show an outside view through the windows, matched to the selected building and floor where available.
- **Cost estimate** — a rough estimate of the furniture and finishes you placed.
- **Save & share** — sign in to save homes to the cloud, export/import a home as a file, and share a read-only link that others can open and copy.
- **Light and dark themes**, responsive layout for desktop and mobile.

## How I build it with AI

I build this as a solo developer working with an AI coding agent. The agent writes the code; I own the product.

- **I decide, the agent implements.** I set the requirements, choose between design options the agent proposes, and make every product call (what to build, what to cut, how it should feel). Decisions are written down with dates so the agent keeps context across sessions.
- **Small, verified steps.** Each change is one focused commit. The agent writes unit tests (Vitest) and end-to-end tests (Playwright, desktop and mobile emulation) alongside the code, and I check the result in the browser and on a real phone before moving on.
- **Persistent project memory.** A short project guide plus a dated handoff log tell the agent the current state, the rules, and what to do next, so a new session picks up where the last one stopped.
- **Rules the agent must follow.** For example: all storage goes through a single store module, only free furniture models with a recorded source, license and author, and no test data left in the browser.
- **Beyond code.** The same workflow handled the 3D asset pipeline (finding, licensing, compressing and hosting furniture models), performance profiling, a security review, and draft legal documents for my own review.

## Plans with Grok

I code on this project nearly every day: 450+ commits in the last six weeks, as my GitHub contribution graph shows. Grok is what I need to keep building at this pace, and if selected, I will use Grok for all coding and changes on this project going forward.

## Tech Stack

- **Framework:** Next.js 16 (App Router), React, TypeScript
- **3D:** three.js (framework-agnostic viewer package)
- **UI:** Tailwind CSS v4, shadcn/ui (Radix UI), lucide-react
- **Backend:** Supabase (Postgres, Auth, Storage)
- **Login & maps:** Kakao Login, Kakao Maps
- **3D asset pipeline:** glTF-Transform, meshoptimizer, KTX2 texture compression, sharp
- **Asset hosting:** Cloudflare R2 (S3-compatible API)
- **Monorepo:** pnpm workspaces + Turborepo
- **Testing:** Vitest (unit), Playwright (end-to-end, desktop and mobile emulation)

## Screenshots

| | |
|---|---|
| ![Landing page](screenshots/hero.png) | ![Furnished living room](screenshots/furnished-room.png) |
| Landing page | Furniture placed at real scale |
| ![Top-down view](screenshots/top-view.png) | ![Walk-through mode](screenshots/walk-mode.png) |
| Top-down plan view | First-person walk-through |
| ![Finishes panel](screenshots/finishes.png) | ![Floor plan editor](screenshots/plan-editor.png) |
| Changing floor and wall finishes | Drawing a floor plan |
| ![Dark theme](screenshots/dark-mode.png) | |
| Dark theme | |

## Status

In active development, heading toward a public launch of the service.
