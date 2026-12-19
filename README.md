# projektdawnywroclaw.pl

Static B2B landing page of PDW Sp. z o.o. for the "Zwiedzaj Dolny Śląsk" app, served at
https://projektdawnywroclaw.pl (Vercel). Polish at `/`, English at `/en`, privacy policy at
`/polityka-prywatnosci` and `/en/privacy-policy` (a static no-JS copy lives in
`public/polityka-prywatnosci.html`).

The site has no backend: the former booking flow, PayU payments, order e-mails and the
`/api/*` serverless functions were removed in December 2026. No environment variables are needed.

## Development

```sh
npm install
npm run dev      # Vite dev server
npm run build    # production build into dist/
npm run preview  # serve the production build locally
npm run lint
```

## Stack

React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router.

## Deployment

Vercel builds `npm run build` and serves `dist/`. `vercel.json` rewrites every non-API path to
`index.html` for client-side routing.

## Contact

pdw@pdw.wroc.pl
