# ZEVRN storefront

Express + Vite/React + SQLite. Deploys to Render via `render.yaml`.

## Local
    npm install
    npm run dev

## Deploy on Render
1. Push this folder to a GitHub repo.
2. Render > New > Blueprint > pick the repo (reads `render.yaml`).
3. Fill the prompted env vars (ADMIN_PASSCODE, APP_URL, Razorpay, etc.).
4. After deploy, check `/api/health`, then add the zevrn.in custom domain.
