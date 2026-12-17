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
  calling `/goto`. Other functional changes in `lib/frontend.php`: the Auto banner hook, a null-description guard in the sublink sort (upstream emits cards without a description since the 2026-12-17 sync), and `drawlink()` returning early for empty URLs.

### 2c. Scraper notes (after the 2026-12-17 sync)
Upstream rewrote the Google scraper, added a Google image scraper and a Google News resolver,
implemented Coccoc PoW solving and fixed Yandex. Status verified from the instance:

- Working: `google` (web + images + news), `ddg`, `degoog`, `mwmbl`, `coccoc` (slow, ~35 s of
  proof-of-work), `yandex` (web/videos, see proxy note), `google_news` resolver.
- `yep` and `mojeek` need API keys (`data/api_keys/yep.txt`, `mojeek.txt`); upstream ships
  placeholders only, so they stay broken until keys exist.
- `brave` fails intermittently: the host IP is blocked and Brave answers the proxies with 429.
- **Proxy pool (`data/proxies/onion.txt`).** Two local fixes applied 2026-12-17: the file had
  CRLF line endings, so every SOCKS password carried a trailing `\r` and all proxies failed
  authentication; and the lines were `socks5:` (local DNS), which most of these proxies refuse
  for `yandex.ru`, so they are now `socks5h:` (remote DNS). The pool is ~70% healthy after that.
- **4play renderer.** The docroot `extra/4play/` is upstream's copy and is *not* what serves
  this instance. The renderer runs separately as system user `fourplay`
  (`/home/fourplay/4play-server`, `fourplay-server.service`, ports 13000/13030, plus
  `fourplay-firefox.service`). It carries local patches: defensive tab cleanup, header
  sanitising, a baked-in websocket URL in the browser extension, and the upstream
  `return_cookies` / `js_eval*` request features (needed by the Yandex scraper).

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
- `/home/fourplay/4play-server` — the 4play renderer used by the google/yandex/coccoc scrapers
  (`fourplay-server.service`, `fourplay-firefox.service`). Not part of the docroot; patched
  locally as described in §2c.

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
