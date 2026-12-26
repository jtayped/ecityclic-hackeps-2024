# Ecityclic frontend

Next.js app for searching procedures and seeing the recommended next one. See the [root README](../README.md) to run the whole project.

`next.config.mjs` forwards `/api/*` to the backend at `API_URL`, which defaults to `http://localhost:5000`. A production build fixes the value at build time, so set it before `npm run build`.
