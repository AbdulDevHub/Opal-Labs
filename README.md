# 💎 Opal Labs: A Notion-Style Note-Taking App

[<img src=".github/readme-header.webp" alt="Opal Labs Notion-style note-taking app dashboard" width="100%">](https://opal-labs.vercel.app/)

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/live-demo.svg?variant=secondary&amp;split=true&amp;mode=dark&amp;logo=ri:LuGlobe"><img src="https://shieldcn.dev/badge/live-demo.svg?variant=secondary&amp;split=true&amp;mode=light&amp;logo=ri:LuGlobe" alt="Live Demo"></picture>](https://opal-labs.vercel.app/)
[<picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/AbdulDevHub/Opal-Labs/ci.svg?workflow=ci.yml&amp;label=website&amp;variant=secondary&amp;split=true&amp;mode=dark&amp;logo=githubactions"><img src="https://shieldcn.dev/github/AbdulDevHub/Opal-Labs/ci.svg?workflow=ci.yml&amp;label=website&amp;variant=secondary&amp;split=true&amp;mode=light&amp;logo=githubactions" alt="Website"></picture>](https://github.com/AbdulDevHub/Opal-Labs/actions/workflows/ci.yml)
[<picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/AbdulDevHub/Opal-Labs/ci.svg?workflow=backend.yml&amp;label=backend&amp;variant=secondary&amp;split=true&amp;mode=dark&amp;logo=githubactions"><img src="https://shieldcn.dev/github/AbdulDevHub/Opal-Labs/ci.svg?workflow=backend.yml&amp;label=backend&amp;variant=secondary&amp;split=true&amp;mode=light&amp;logo=githubactions" alt="Backend"></picture>](https://github.com/AbdulDevHub/Opal-Labs/actions/workflows/backend.yml)
[<picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/AbdulDevHub/Opal-Labs/ci.svg?workflow=playwright.yml&amp;label=e2e&amp;variant=secondary&amp;split=true&amp;mode=dark&amp;logo=githubactions"><img src="https://shieldcn.dev/github/AbdulDevHub/Opal-Labs/ci.svg?workflow=playwright.yml&amp;label=e2e&amp;variant=secondary&amp;split=true&amp;mode=light&amp;logo=githubactions" alt="Playwright"></picture>](https://github.com/AbdulDevHub/Opal-Labs/actions/workflows/playwright.yml)
[<picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/license-MIT.svg?variant=secondary&amp;split=true&amp;mode=dark&amp;logo=ri:LuScale"><img src="https://shieldcn.dev/badge/license-MIT.svg?variant=secondary&amp;split=true&amp;mode=light&amp;logo=ri:LuScale" alt="License: MIT"></picture>](LICENSE)

---

## 🧭 Project Overview

Opal Labs is a Notion-style notes app. You create pages and fill them with blocks: headings, lists, to-dos, quotes,
callouts, code, images, embedded videos or websites, sub-pages and a views chart. Typing `/` opens a menu of blocks,
Markdown shortcuts like `#` or `-` work as you type, blocks can be dragged around, and everything saves automatically.
Pages get emoji icons and covers, there are starter templates, a `Ctrl+K` search, light and dark themes, and any page can
be published as a read-only link.

The website talks to the Go server in `backend/`, which stores pages in Postgres; users sign in with Google and
the server hands back a signed token that proves who they are on every request. Visitors can also press **Demo** to use
the whole app without an account: pages are then saved in the browser instead of the server. The homepage itself is a
live piece: an animated opal drawn with a WebGL shader and a playable copy of the real editor.

To try it, open the [live demo](https://opal-labs.vercel.app/) and click **Demo**.

This is a **public copy of a private repository** where I am collaborating with a **team of 7 developers** to build a Notion-like productivity application.

---

## ✨ Features

- **Block editor:** type `/` for a command menu (headings, lists, to-dos, quotes, callouts, dividers, code, images, web embeds, sub-pages, a views chart), or use Markdown shortcuts (`#`, `-`, `1.`, `[]`, `>`, `---`, ` ``` `)
- **Keyboard first:** Enter splits a block, Backspace merges, arrows move between blocks, `Ctrl/⌘+K` opens a search and command palette, `Ctrl/⌘+/` lists every shortcut
- **Drag and drop** blocks by their handle; the handle's menu turns blocks into other types, colours them, duplicates, moves or deletes them
- **Autosave** with a live "Saving… / Saved" status (no Save button)
- **Nested pages** in a collapsible sidebar tree with favourites, rename, duplicate and delete, plus breadcrumbs
- **Page icons and covers** (emoji picker, gradient presets or an image link), full-width and lock options
- **Templates** for empty pages (to-do list, meeting notes, journal, project brief, reading list) and **Markdown export**
- **Publish to web** with a copyable link, a clean reading view with a table of contents, and a page-views chart
- **Light, dark or system theme**, responsive down to phone size
- **Guest mode:** try everything without signing in; pages are saved in the browser
- **A 404 page with personality:** the living opal stands in for the zero

---

## 🚀 Development

The steps below are for the website. The Go API has its own setup guide in [`backend/`](backend/README.md).

### Setup

1. Go to the `frontend/` folder and run `yarn install`.
2. Install the workspace's recommended VS Code extensions.
3. Copy `.env.example` to `.env.local` and fill in the values. Team members can find them in the team drive.
4. Start the development server with `yarn dev` and open [http://localhost:3000](http://localhost:3000).

For Google sign-in, follow the [Google OAuth 2.0 Setup Guide](https://drive.google.com/drive/folders/1PWzpsJGXIDA_RnRRoEcJe_U5yvGC6s_U?usp=sharing).

### Commands

| Command | What It Does |
|---|---|
| `yarn dev` | Start the development server |
| `yarn lint` | Run the linter |
| `yarn check-types` | Check the TypeScript types |
| `yarn storybook` | Open Storybook on port 6006 |

Linting and type checks also run before every push (via `husky`) and in GitHub Actions.

### Playwright Tests

Playwright runs **end-to-end tests** in guest mode, so no backend or Google keys are needed. They cover the homepage
(sections, theme switch, playground, 404), the editor (slash menu, Markdown shortcuts, split/merge, block menu), the sidebar
(rename, favourite, duplicate, delete), sub-pages and breadcrumbs, page options, templates, the command palette, themes and
the phone layout. CI runs them on every push.

```bash
npx next build && npx next start -p 3000   # in one terminal
npx playwright install chromium            # first time only
npx playwright test                        # add --ui to watch, or --workers=1 on a slow machine
npx playwright show-report
```

To test the live site instead: `PLAYWRIGHT_BASE_URL=https://opal-labs.vercel.app npx playwright test`.

### Tech Stack

- **Framework:** Next.js (Pages Router), React, Material UI, dnd-kit
- **Language:** TypeScript
- **Auth:** Google OAuth 2.0 via NextAuth, plus a browser-only guest mode
- **Database:** PostgreSQL (Neon)
- **Caching:** Redis (optional)
- **Testing:** Playwright end-to-end tests, Storybook
- **Backend Language:** Go
- **Hosting:** Vercel (frontend), Render (backend)
- **Methodology:** Agile
- **AI Tooling:** Claude Code

---

## 📁 Project Structure

| Folder | What's Inside |
|---|---|
| [`frontend/`](frontend) | The Next.js website, deployed on Vercel |
| [`backend/`](backend/README.md) | The Go REST API, deployed on Render |
| [`.github/workflows/`](.github/workflows) | Checks for the website and the API |

---

## 🤝 Contributing

Contributions are welcome!

- Open an issue for bugs or feature requests
- Submit a PR for improvements

---

## 📄 License

Opal Labs is released under the [MIT License](LICENSE).
