# ABEILLE — Group Order Manager

## Deploy to Vercel
1. Upload the **contents of this folder** to the root of a GitHub repository (do not upload an extra enclosing folder).
2. Import that repository at https://vercel.com/new.
3. Framework Preset: Next.js.
4. Root Directory: `./` (repository root).
5. Build Command: `npm run build` (the included `vercel.json` also sets this).
6. Install Command: `npm install`.
7. Output Directory: leave blank / use the Next.js default. Do not enter `default`, `out`, or `.next`.
8. Environment Variables: leave blank unless you intentionally add a supported integration later.
9. Deploy.

If redeploying an existing Vercel project, check Settings → Build and Deployment and remove any custom Output Directory value. Also remove a manually-added `NODE_ENV` variable if its value is not `development`, `production`, or `test`.

## Run locally
Requires Node.js 18+.
```bash
npm install
npm run dev
```
Then open http://localhost:3000.

## Prototype limitation
This starter stores demo orders in browser `localStorage`. It is not a shared database; a buyer on another device/browser will not see admin-saved records. Do not use it for real customer data or public operations until a shared database and secure admin authentication are implemented.
