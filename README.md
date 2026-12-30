# Kozhin Recovery Clinic

Static website for Kozhin Recovery Clinic, published with GitHub Pages at
[kozhinrecovery.com](https://kozhinrecovery.com).

The site is built from `index.html` and has no build step or external runtime
dependencies. GitHub Pages serves the `main` branch from the repository root.

The custom domain is configured by `CNAME`. Point the domain's DNS records to
GitHub Pages to make it resolve:

- Apex (`kozhinrecovery.com`): use GitHub Pages' current A/AAAA records.
- `www`: optionally add a CNAME to `kozhinrecovery-cloud.github.io`.