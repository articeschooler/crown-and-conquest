# Crown & Conquest

A mobile-first medieval life and kingdom simulator. Start as a commoner, rise to Emperor, and keep your dynasty alive.

The whole game is a single static page in `public/`, with an app manifest, icons and an offline service worker so it can be installed to a phone's home screen.

## Deploying

Cloudflare builds this repo automatically on every push to `main`:

- **Cloudflare Workers (Git import):** deploy command `npx wrangler deploy`. Settings come from `wrangler.jsonc`.
- **Cloudflare Pages (Git):** no build command, output directory `public`.

## Saves

Saves live in the browser for the site they were made on. Use the 💾 menu to copy a save code and load it elsewhere.
