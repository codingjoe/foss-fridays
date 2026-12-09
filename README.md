# FOSS Fridays

Landing page for [FOSS Fridays](https://foss-fridays.com), a weekly live code review show on the [Django Discord](https://discord.gg/xcRH6mN4fa).

Every Friday, 14:30 to 16:00 Europe/Berlin. Bring a pull request from any open source project, post the link in the Discord event chat, and join live.

- Discord event: <https://discord.com/events/856567261900832808/1563210014955675728>
- Sponsored by [relay](https://relays.to)

The site is a single static HTML file. No build step.

## Local preview

```shell
python3 -m http.server 8000 --directory site
```

Open <http://localhost:8000>.

## Editing

All copy, styles, and links live in `site/index.html`.
The footer loads the Django Webring banner from `https://djangowebring.com/static/webring.js`.
The portrait is `site/johannes-maron.jpg`.
The event card banner is `site/foss-fridays-banner.jpg`.
The 1200x630 social sharing card is `site/foss-fridays-og.jpg`.
The review counter in the hero refreshes from the public GitHub Search API. No token is needed.
The hero badge switches to "On air now" on Fridays from 14:30 to 16:00 Europe/Berlin.

## Deployment

Pushes to `main` deploy to GitHub Pages with `.github/workflows/pages.yml`.

The default URL is <https://codingjoe.dev/foss-fridays/>. Pages is enabled with GitHub Actions as the source.

To use the custom domain:

1. Point DNS at GitHub Pages.
2. Open **Settings > Pages**.
3. Set the custom domain to `foss-fridays.com` and enable **Enforce HTTPS**.

### DNS

Use these records at your DNS provider:

```text
A     @      185.199.108.153
A     @      185.199.109.153
A     @      185.199.110.153
A     @      185.199.111.153
AAAA  @      2606:50c0:8000::153
AAAA  @      2606:50c0:8001::153
AAAA  @      2606:50c0:8002::153
AAAA  @      2606:50c0:8003::153
CNAME www    codingjoe.github.io
```

`site/CNAME` contains the custom domain. The workflow uploads `site/` as the Pages artifact.
