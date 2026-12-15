# PhonePe — FTU Performance Dashboard

A responsive React + Vite dashboard built from the supplied PhonePe FTU dashboard specification.

## Run locally

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
```

Vite outputs the production site to `dist/`, ready for Vercel deployment.

## Included

- PhonePe brand purple and PhonePe mark / wordmark lockup.
- Larger, high-contrast typography and KPI values.
- Global filters with reset and independent Share of Voice filters.
- All dashboard modules from the supplied specification.
- Searchable data tables and CSV export controls.
- Responsive desktop, tablet and mobile layouts.
- Explicit pending / illustrative states. No campaign performance values are fabricated; unavailable metrics remain as em dashes. The specified 200 minimum DRR, 5,000 proposed scaling target and 50:50 planned inventory split are retained.

## Deploy to Vercel

Import the project folder or connect its GitHub repository. Use `npm run build` as the build command and `dist` as the output directory.
