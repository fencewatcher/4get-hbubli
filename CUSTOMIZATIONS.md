# Local modifications — 4get.hbubli.cc

This is a self-hosted **fork** of 4get (upstream: <https://git.lolcat.ca/lolcat/4get>,
branch `master`, AGPLv3-only). It is **not** the official instance. This file records
what differs from upstream, so instance changes are never confused with original code.

- **Upstream baseline:** commit `2b06b1c`, synced 2026-12-02.
- **Instance `VERSION`:** 10 — kept equal to upstream's `const VERSION`; never bumped above it.

Everything **not** listed below is unmodified upstream source.

> **This instance is a git repository.** Branch `hbubli`, with upstream as remote `upstream`
> (`git diff upstream/master` reproduces this list automatically). Secrets
> (`data/config.php`, `data/api_keys/`, `data/proxies/onion.txt`) are untracked and never committed.

Legend: `⚙` instance config · `✎` local source edit · `➕` not in upstream · `▣` custom asset.

---

## 1. Instance configuration ⚙
*Deployment settings, not source changes — all in `data/config.php`:*

- `SERVER_NAME`, `SERVER_SHORT_DESCRIPTION`, `SERVER_LONG_DESCRIPTION`
- `RATELIMIT_*`, `BOT_PROTECTION`, `MAX_SEARCHES`, captcha `CAPTCHA_DATASET`
- `PROXY_*` map — scrapers use the `onion` socks5 pool, except `PROXY_GOOGLE` (raw IP) and `PROXY_GOOGLE_ALT` / `PROXY_DAILYMOTION` (false)
- `ALT_ADDRESSES` (mirrored as `ADDRESSES`, which upstream `ami4get` reads), `INSTANCES` list, `USER_AGENT`, `USER_AGENT_FRIENDLY`
- 4play session provider: `FPLAY_ENABLE_API`, `FPLAY_EXTERNAL_ENDPOINT`, `FPLAY_PASSWORD`
- `HMAC_SECRET` (random 32-byte hex) and `HMAC_TTL = 720` — signs `/resolver` targets (upstream 2026-11-27+)
- `DEFAULT_THEME = "Auto"` (see §2b)

## 2. Local edits to upstream source ✎

### 2a. Profanity scrub — cosmetic, comments and strings only
Upstream ships heavy profanity; it is reworded here on every update. These files differ
from upstream **only** in this respect:

`README.md`, `api.txt`, `captcha.php`, `favicon.php`, `images.php`, `lib/backend.php`,
`lib/curlproxy.php`, `lib/frontend.php`, `music.php`, `news.php`, `resolver.php`,
`scraper/baidu.php`, `scraper/coccoc.php`, `scraper/ddg.php`, `scraper/fivehpx.php`,
`scraper/google.php`, `scraper/naver.php`, `scraper/pexels.php`, `scraper/spotify.php`,
`scraper/startpage.php`, `scraper/vimeo.php`, `scraper/yep.php`, `scraper/yt.php`,
`videos.php`, `web.php`, `docs/caddy.md`, `docs/configure.md`, `docs/develop.md`,
`extra/4play/page-render.js` (user-visible error string only).

### 2b. Behaviour / appearance changes
- `lib/frontend.php` — **Auto banner hook** (added on top of the scrub): when the active
  theme is `Auto`, injects a `<picture>` light/dark `<source>` pair pointing at
  `themedbanners/4get_degoog_{light,dark}.png`. No effect on any other theme.
- `static/style.css` — base-theme presentation only, so every theme benefits and none are
  overridden: search-bar focus ring (`:focus-within`, accent `--8ec07c`) + border/shadow
  transition; `.home .logo img{max-width:100%}` and `.home .logo picture{display:contents}`
  so the banner fits on every theme.
- `template/home.html` — single nav row (`Settings · Instances · About · Donate · Source ·
  Contact`), dim status subtext; footer rewritten.
- `template/about.html`, `template/donate.html` — rewritten copy (neutral tone, instance URL,
  clearer wording).
- `scraper/google.php` + `resolve/google.php` — **encrypted goto link handling** (revised 2026-12-02).
  Upstream (`0e5258a`/`eca698c`, 2026-11-27) now ships its own goto handling: result links are
  rewritten to `/resolver?scraper=google&target=<slug>&sig=<hmac>`, cucked destination URLs are
  parsed and displayed, and `resolve/google.php` verifies an HMAC signature. Most of the earlier
  local patch series was therefore dropped. The remaining local delta is one bug fix: upstream's
  regex `/^\/goto\?url=([^&]+)/` truncates the slug at the first `&`, dropping Google's
  `gsessionid`; here it is `/^\/goto\?(url=.+)$/`, the full query is URL-encoded into `target`
  and signed, and `resolve/google.php` `parse_str`s a `url=...&gsessionid=...` target before
  calling `/goto`. The Auto banner hook is the only other functional change in `lib/frontend.php`.

### 2c. Scraper notes (after the 2026-12-02 sync)
Upstream rewrote `baidu`, `startpage` and `yep` in this release. Live status of each backend
as verified from the instance:

- Working: `google`, `mwmbl`, `degoog`.
- Upstream added Brave API support (`BRAVE_USE_API`, off here), WikiWix archives, and rewrote
  the DuckDuckGo scraper — ddg now works through its JSON endpoint with a browser-ish cookie set.
- **`yep` now needs an API key** — upstream switched to `platform.yep.com/api/search`, which
  rejects anonymous use (`Failed to fetch JSON`). Upstream ships `data/api_keys/yep.txt` as a
  placeholder (`# Paste Yep API keys here`); no code reads it yet, so yep stays broken until
  upstream wires keys up or we register keys.
- `mojeek` also requires `data/api_keys/mojeek.txt` (pre-existing).
- `ddg`, `brave`, `startpage` fail intermittently — host IP is blocked and the socks5 proxy
  pool is ~50% healthy. Not a code regression; see the update runbook's pitfall list.

## 3. Files not present in upstream ➕
- `static/themes/Auto.css` — OS light/dark theme (imports the Degoog pair via `prefers-color-scheme`).
- `static/themes/Gore's theme.css` — community theme.
- `.htaccess` (and `old4get/.htaccess`) — deny rules for archive/source files.
- `scraper/cara.php`, `scraper/qwant.php`, `oracles/` — present on the instance but absent from
  the current upstream checkout (auxiliary/older upstream files). Verify before an update removes them.
- `CUSTOMIZATIONS.md` — this file.

## 4. Custom assets ▣
- `banner/4get.png` and `themedbanners/*.png` — banner and per-theme banners.
- `favicon.ico`, `audio/`.
- `static/themes/Degoog dark.css`, `static/themes/Degoog light.css` — hand-tweaked.
- Runtime only (never copy or delete): `icons/`, `data/proxies/`, `data/api_keys/`,
  `data/captcha/`, `data/fonts/`.

## 5. Server-level (outside the docroot)
- `/var/www/vhosts/system/4get.hbubli.cc/conf/vhost_nginx.conf` — per-theme banner override
  and `/static/` cache headers. Plesk-managed; do not regenerate the vhost.

---

### Regenerating this list
```sh
git clone --depth 1 https://git.lolcat.ca/lolcat/4get /tmp/4get-upstream
diff -rq --exclude=.git --exclude=.DS_Store \
  --exclude=icons --exclude=audio --exclude=banner --exclude=themedbanners \
  --exclude=old4get --exclude=old4get.zip \
  /tmp/4get-upstream /var/www/vhosts/hbubli.cc/4get.hbubli.cc
```
Files whose diff removes profane words are the §2a scrub (cosmetic only).

_Last verified 2026-12-02 against upstream `2b06b1c`._
