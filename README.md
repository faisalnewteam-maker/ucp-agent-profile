# UCP agent profile — shipping research

Public UCP platform profile used to identify a read-only shipping-research agent.

The agent only requests checkout **quotes** (line items + a destination country/state/city/ZIP)
to read shipping rates. It sends no personal or payment data, never completes a checkout,
and paces requests and honours `Retry-After`.

Profile URL: `https://faisalnewteam-maker.github.io/ucp-agent-profile/profile.json` (GitHub Pages, served as application/json)
