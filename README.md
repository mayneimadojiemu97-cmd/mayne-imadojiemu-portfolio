# Mayne Imadojiemu: Product Management portfolio

Static HTML site: no framework, no build step, no environment variables.

| Route | File |
|---|---|
| `/` | `index.html` |
| `/cardtag` | `cardtag/index.html` |
| `/hpi` | `hpi/index.html` |
| `/zenda` | `zenda/index.html` |

## Deploy on Vercel
- Framework preset: **Other**
- Build command: *(leave empty)*
- Output directory: *(leave empty, the repository root)*
- `vercel.json` turns on clean URLs (`/cardtag` instead of `/cardtag/index.html`).

## Before going live
Replace every `https://YOUR-DOMAIN.com` with your real domain. It appears in the
`<head>` of all four `index.html` files (canonical URL, `og:url`, `og:image`,
`twitter:image`) and in the structured data on the home page. Search the
project for `YOUR-DOMAIN` to find them all.

Fonts load from Google Fonts. The resume buttons export the shared Google Doc as a PDF.
