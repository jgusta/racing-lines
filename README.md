# Turns

An animated diagram showing the "ideal" racing lines throough various turns.

```sh
npm install
npm run dev
```

## Coolify

Create an application from this repository and select the **Nixpacks** build pack. Enable **Is it a static site?** and set:

| Setting | Value |
| --- | --- |
| Base directory | `/` |
| Build command | `npm run build` |
| Publish directory | `/dist` |

Coolify serves the `dist` output as static files. No Vite process needs to run in production.

For link previews, set the build-time environment variable `VITE_SITE_URL` to your public HTTPS site URL without a trailing slash. Vite uses it for the canonical Open Graph URL and the absolute URL of the preview image.
