## antoniotorres-clients

Web apps published at [antoniotorres.eu](https://antoniotorres.eu), one repository each. They run in the browser;
Eco and Folio are demos with invented data.

| App | Address | Repository | What it does |
|---|---|---|---|
| Field | [antoniotorres.eu/field](https://antoniotorres.eu/field/) | [field](https://github.com/antoniotorres-clients/field) | Local copy, quality checks and analysis of KoboToolbox survey data |
| Bici | [antoniotorres.eu/bici](https://antoniotorres.eu/bici/) | [bici](https://github.com/antoniotorres-clients/bici) | Analysis of school bike bus surveys, and their KoboToolbox forms |
| Eco | [antoniotorres.eu/eco](https://antoniotorres.eu/eco/) | [eco](https://github.com/antoniotorres-clients/eco) | Near-real-time event counting and occupancy |
| Folio | [antoniotorres.eu/folio](https://antoniotorres.eu/folio/) | [folio](https://github.com/antoniotorres-clients/folio) | Portfolio viewer for Trade Republic exports |

### How an app is published

1. GitHub Pages publishes each repository at `antoniotorres-clients.github.io/<repository>/`.
2. A Cloudflare Worker on `antoniotorres.eu` serves those files at `antoniotorres.eu/<app>/`.
3. Field and Bici reach the KoboToolbox API through a small relay Worker.

Plain JavaScript, no framework and no build step; each repository has its own tests (`npm test`).

Maintained by [@atorresferreira](https://github.com/atorresferreira).
