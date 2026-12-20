# Turns

A single static page built with Vite. Use Node.js 22.12 or newer on the Node 22 release line.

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
