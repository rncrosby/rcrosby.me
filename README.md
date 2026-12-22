# rcrosby.me

Barebones site for Desk and Mobile Surf League. Plain HTML, meant for GitHub Pages.

## Local preview

```sh
python3 -m http.server 8080
```

Then open http://localhost:8080.

## GitHub Pages

1. Create a public repo and push this folder to `main`.
2. In the repo: Settings → Pages → Deploy from branch `main` / root.
3. Custom domain: `rcrosby.me`. Enable Enforce HTTPS after the certificate is issued.

## Squarespace DNS

Point the domain at GitHub Pages. Leave the domain registered at Squarespace; only change DNS.

Apex (`rcrosby.me`):

| Type | Host | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

`www`:

| Type | Host | Value |
| --- | --- | --- |
| CNAME | `www` | `rncrosby.github.io` |

Remove Squarespace’s default A/CNAME records that still point at Squarespace hosting, or the domain will keep serving the old site.

App Store URLs for Mobile Surf League can be added on `/surf/` after the listing is live. Privacy and support pages are at `/surf/privacy.html` and `/surf/support.html`.
