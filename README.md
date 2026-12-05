# Situva

The source for [situva.com](https://situva.com), operated by Michael Kaplan, Czech Republic. The site has two static routes, `/` and `/privacy/`.

## Development

Use Node.js 24 and npm. The Astro configuration, Tailwind Vite plugin, npm lockfile, and two-job GitHub Pages workflow follow the source for kpml.net. [KPML reference](https://github.com/kaplan-michael/kpml-website/tree/6781ce3c4030d565397971436e9fcf354c98ad0f)

```sh
npm ci
npm run dev
```

To check the production site locally, run both commands.

```sh
npm run build
npm run preview
```

Astro writes the site to `dist/`. Check both routes and the Labs, contact, and GitHub links. The theme follows the device by default. A manual override is stored under `situva-theme` in the browser.

## Publish to GitHub Pages

1. In `situva/website`, select **Settings → Pages → Build and deployment → Source → GitHub Actions**.
2. In the **situva organization’s Settings → Pages**, verify `situva.com` using the TXT record GitHub provides. Keep the TXT record after verification. [Domain verification](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
3. In the repository’s **Settings → Pages → Custom domain**, save `situva.com`, then confirm the DNS records below. The Actions workflow takes its origin and base path from Pages settings.
4. Push the source to `main`. The workflow runs `npm ci`, builds the site, uploads `dist/`, and deploys to the `github-pages` environment. To deploy after a settings change or an initial push made before Pages was enabled, choose **Actions → Deploy to GitHub Pages → Run workflow → main**.
5. Enable **Enforce HTTPS** when GitHub has issued the certificate. Confirm that both `https://situva.com/` and `https://situva.com/privacy/` load directly.

### DNS

At the DNS provider for `situva.com`, confirm the apex has these four `A` records. For the optional `www` redirect, point its `CNAME` directly to the organization's Pages host. Preserve mail and verification records. [GitHub Pages DNS instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

| Name | Type | Value |
| --- | --- | --- |
| @ | A | 185.199.108.153 |
| @ | A | 185.199.109.153 |
| @ | A | 185.199.110.153 |
| @ | A | 185.199.111.153 |
| www | CNAME | situva.github.io. |

Use `dig +short situva.com A` and `dig +short www.situva.com CNAME` to check the public records. GitHub lists the optional IPv6 records in its DNS instructions above.

## Operator review

- Confirm whether Michael operates this site in the course of business as an entrepreneur. Czech Civil Code § 435 can require a name and registered office in publicly accessible online information. Check which registration and identification particulars apply before publication. The current public copy identifies Michael and his country and omits a street address. [Czech Civil Code § 435](https://e-sbirka.gov.cz/sb/2012/89?odkazId=212670625)
- Confirm the email provider, retention practice, and legal basis for handling enquiries. If GDPR applies, complete the privacy notice with applicable recipient, retention, transfer, rights, and complaint information. The hosting disclosure is based on GitHub’s documented IP logging. [GDPR Article 13](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng#art_13) · [GitHub Pages data collection](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection)

## Shared identity

Situva Labs can reuse the [Situva mark](src/assets/mark.svg), the self-hosted Geist typeface, and the light and dark color tokens in [global.css](src/styles/global.css). The site serves all assets from its own origin. The [typeface license](public/geist-license.txt) ships with the build.

The [landing artwork](src/assets/fold.webp) was created with the built-in image generator using this prompt.

> A single floating sculptural S fold formed from a thick ribbon of closely stacked lavender sheets, like a precisely machined topographic model. Three-quarter studio view, open ends, broad sweeping curves, finely striated edges, lilac highlights, deep violet shadows. Center the complete sculpture in a square frame with modest breathing room. Uniform near-black aubergine background (#16121f), no horizon, text, letters, graphics, or props.
