# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the
> code does not show.

Web portal for the MCA department at NIT Warangal: a React client and an Express
and MongoDB API. Public org repo (`MCA-NITW/mca_nitw`), live at
<https://mca-nitw.github.io/mca_nitw/> in demo mode.

## Run and check

```
npm install
npm run set-env      # client/ and server/ deps
npm run seed         # sample alumni into the database of server/.env:
                     # a throwaway one only
npm run dev          # client :3000, API :5000
npm --prefix client run dev -- --mode demo     # client only, bundled data
npm run format       # must leave no diff
npm --prefix client run build
npm --prefix client run build -- --mode demo   # the build Pages ships
```

There is no test suite (root `npm test` exits 1). CI runs the format check, a
security scan, both client builds and `node --check` on the server files. To
prove a server change, run it against a throwaway MongoDB and set
`SEED_DEMO_PASSWORD` (8+ characters) in `server/.env` before `npm run seed` so
`demo@example.com` exists (or sign up through `/api/auth/signup`), then call
`/api/auth/login` and `/api/users` with a cookie jar.

## Not visible in the code

- A push to `main` deploys the client to GitHub Pages. It builds in demo mode
  unless the repo variable `VITE_API_URL` is set, and it was not set on
  2026-12-29.
- `render.yaml` describes the API, but nothing is deployed there
  (`mca-nitw-api.onrender.com` answered 404 on 2026-12-29).
- Changes reach `main` through a pull request. Read every check yourself before
  a merge.

## Gotchas

- The server exits without `CONNECTION_URL` and `JWT_SECRET` in `server/.env`.
  Keep `dotenv/config` as the first import of `server.js`: `app.js` and
  `auth.js` read env when imported.
- A Pages client with an API on another domain needs `COOKIE_SAMESITE=none`, and
  Safari still drops the cookie.
- Do not pass `useNewUrlParser` or `useUnifiedTopology` to `mongoose.connect`:
  Mongoose 9 throws and the server never listens.
- In Git Bash a local `BASE_PATH=/mca_nitw/` build gets the path rewritten to a
  Windows one: prefix it with `MSYS_NO_PATHCONV=1`.
- MUI is installed but unused; pages use CSS Modules and Bootstrap.

## Rules here

- npm, not pnpm (the exception to the global choice): an org repo with npm
  lockfiles.
- Keep the `overrides` blocks in the root and `server/` `package.json` when
  bumping deps; they pin transitive packages for security alerts.
- The profiles in `client/src/data/alumni.json` are made up, except the
  maintainer's. Add no real person's details.
