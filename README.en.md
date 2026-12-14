# front-react Admin Panel

**English** | [한국어](README.md)

> **Development stopped, archived (2026-12-14).**
> The product planning in this repository has been summarized in a [handoff document](docs/product/handoff.md) (Korean) and handed over to another project (a private repository) on 2026-12-14. No new features will be added here. Detailed documentation under `docs/` is written in Korean.

An admin panel prototype built with React 19, TypeScript, Vite and MUI. It is a generic shell (login, protected routes, responsive drawer layout) with music management menus added on top: a music list, a music registration form and a demo player. There is no backend in this repository. All API calls go to `/api`, which the dev server or Nginx proxies to a backend.

- GitHub repository: `jang4292/front-react` (formerly `front-admin-react`; `package.json` still uses `front-admin-react`)
- Branching: git flow. Work targets `develop`; `main` holds releases only.

## Screens

| Path            | Screen       | State                                                   |
| --------------- | ------------ | ------------------------------------------------------- |
| `/login`        | Login        | API login and mock login work                           |
| `/register`     | Sign-up      | Form and validation only; not wired to an API           |
| `/`             | Dashboard    | Hard-coded sample numbers                               |
| `/music-list`   | Music list   | Placeholder                                             |
| `/music-upload` | Music upload | Form and validation only; not wired to an API           |
| `/musics`       | Demo player  | Plays synthesized tones with Web Audio; no login needed |
| `/settings`     | Settings     | Placeholder                                             |

## Quick start

Requires Node.js `^20.19.0` or `>=22.12.0` (Vite 7) and npm.

```sh
git clone https://github.com/jang4292/front-react.git
cd front-react
npm ci
npm run dev          # http://localhost:5173/
```

Use **Demo Login (Mock)** on the login page to see the screens without a backend.

| Command           | Description                                |
| ----------------- | ------------------------------------------ |
| `npm run dev`     | Dev server; proxies `/api` to the backend  |
| `npm run build`   | `tsc -b` type check, then production build |
| `npm run lint`    | ESLint                                     |
| `npm run preview` | Preview the production build               |

There are no tests and no formatter.

## Environment variables

- `VITE_API_BASE_URL`: dev proxy target, default `http://localhost:8080`. `vite.config.ts` reads it from `process.env`, so a value in `.env` is **not** applied; set it in the shell (`VITE_API_BASE_URL=http://localhost:8080 npm run dev`).
- `VITE_APP_NAME`: listed in `.env.example` but unused.

## Deployment

Build with `npm run build`, upload `dist/` to a static server and proxy `/api/` to the backend. See [`nginx.conf.example`](nginx.conf.example). With that file, upload to the directory its `root` points to (`/var/www/admin-panel/dist`). A real deployment has not been verified.

## License

MIT ([LICENSE](LICENSE)).
