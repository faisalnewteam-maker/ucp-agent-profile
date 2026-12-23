# UCP agent profile — shipping research

Public UCP platform profile used to identify a read-only shipping-research agent.

The agent only requests checkout **quotes** (line items + a destination country/state/city/ZIP)
to read shipping rates. It sends no personal or payment data, never completes a checkout,
and paces requests and honours `Retry-After`.

Profile URL: `https://faisalnewteam-maker.github.io/ucp-agent-profile/profile.json` (GitHub Pages, served as application/json)

## Hosting requirements (UCP spec, Profile Requirements → Hosting)

The profile must be served over HTTPS, with no redirect, as `application/json`, and with
`Cache-Control: public, max-age >= 60`. GitHub Pages and raw.githubusercontent.com cannot send
`public`, so host this repo on a static host that reads the header file included here:

- Cloudflare Pages or Netlify: `_headers`
- Vercel: `vercel.json`
