# Mona Mayhem — Copilot Instructions

## 📋 Project Overview

**Mona Mayhem** is a retro arcade-themed GitHub Contribution Battle Arena built with Astro.

The app compares GitHub contribution graphs of two users, displaying them side-by-side in a gamified interface. It's a full-stack Astro application with:
- **Frontend**: Astro pages and components rendering the battle arena UI
- **Backend**: API routes fetching GitHub user contribution data
- **Styling**: Retro arcade theme with light/dark mode support

## ⚡ Essential Commands

```bash
npm run dev      # Start dev server (Astro hot-reload)
npm run build    # Build for production (Node.js standalone)
npm run preview  # Preview production build locally
npm run astro    # Run Astro CLI directly
```

Dev server runs at `http://localhost:3000` by default.

## 📁 Project Structure

```
src/
  pages/
    index.astro          # Main battle arena page
    api/
      contributions/
        [username].ts    # API endpoint: GET /api/contributions/:username
  
public/               # Static assets (images, etc.)
docs/                 # Standalone HTML docs (ignore for main app)
```

## 🎯 Astro Best Practices

- **File-based routing**: New pages/routes go in `src/pages/` structure
- **API routes**: Place TypeScript endpoints in `src/pages/api/` with `export const GET/POST/etc`
- **Components**: Use `.astro` files in `src/components/` (optional, organize by feature)
- **Islands pattern**: Use `client:*` directives sparingly; keep most markup static
- **Environment variables**: Load from `.env` using `import.meta.env.*` (add to `astro.config.mjs` if needed)
- **CSS imports**: Astro scopes component CSS automatically—no CSS module syntax required

## 🔧 Key Technical Details

- **Adapter**: Node.js (`@astrojs/node`) in standalone mode
- **Output**: Server-side rendering (SSR)
- **Package manager**: npm
- **Node version**: Check `package.json` for  engine requirements

## 📝 Notes

- The `workshop/` directory contains guided steps and is separate from the app
- API data fetching happens server-side; avoid exposing sensitive tokens in browser code
- The `docs/` folder contains static HTML docs and is independent from the Astro build

---

**Questions?** Check [Astro docs](https://docs.astro.build) or refer to the `README.md` for workshop context.
