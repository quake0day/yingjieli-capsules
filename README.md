# yingjieli-capsules

Six self-contained capsules that **reconstruct** [yingjieliartist.com](https://yingjieliartist.com) from scratch — given just the capsules + a `site-data.json` (and, optionally, a prompt to customize).

This is a real demo of the capsule thesis: a software system can be packaged as a small set of **AI-readable, self-verifying, composable subsystems**, and an agent (or a deterministic tool) can rebuild a working version of the system from them.

## The reconstruction equation

```
capsules + site-data.json + (optional prompt)  →  working Cloudflare Pages site
```

- **capsules** — the six directories below; each carries `capsule.yaml` (the contract) + `install.json` (file mapping) + `src/` (the actual implementation)
- **site-data.json** — the editable content (artwork records, bio, hero, exhibitions, contact). Lives outside the capsules so the same capsule set can power any artist's portfolio.
- **prompt** *(optional)* — a natural-language tweak (e.g. *"make the hero section bigger"*) routed through Claude

## How to reconstruct

With the `capsule` CLI installed (see [github.com/quake0day/capsule](https://github.com/quake0day/capsule)):

```bash
# 1. Pull this repo
git clone https://github.com/quake0day/yingjieli-capsules
cd yingjieli-capsules

# 2. Mechanical reconstruction — capsules + data → working site
capsule reconstruct --from . --data site-data.json --out ./out

# 3. The output is a Cloudflare Pages app, ready to dev or deploy
cd out
npx wrangler pages dev .   # → http://localhost:8788
```

For AI-customized reconstruction (requires `ANTHROPIC_API_KEY`):

```bash
capsule reconstruct --from . --data site-data.json --out ./out \
  --prompt "add a dark-mode toggle to the navigation"
```

## The six capsules

| Capsule | Owns | Code lives in |
|---|---|---|
| `admin-auth` | HMAC session tokens, login, rate-limit | `admin-auth/src/api/auth.js`, `admin-auth/src/_lib/auth.js` |
| `content-store` | KV-backed site content (works, bio, hero, etc.) | `content-store/src/api/data.js`, `content-store/src/_lib/data.js` |
| `image-store` | R2-backed image upload + serve + delete | `image-store/src/api/upload.js`, `image-store/src/api/img/[name].js` |
| `public-site` | Static frontend, read-only consumer | `public-site/src/index.html`, `public-site/src/assets/*` |
| `admin-ui` | Password-protected SPA editor | `admin-ui/src/admin/*` |
| `cloudflare-deploy` | wrangler.toml template, _headers, _redirects | `cloudflare-deploy/src/*` |

Every `capsule.yaml` follows the [capsule.dev/v0.1 spec](https://github.com/quake0day/capsule/blob/main/SPEC.md). Every `install.json` lists the (src → site) file copies the reconstructor performs.

## License

Apache-2.0.
