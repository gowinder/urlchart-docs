# UrlChart — Frequently Asked Questions

Short version on the website: https://urlchart.com/pricing · Parameter reference: https://urlchart.com/docs/parameters

## Migrating from Google Image Charts

**Google Image Charts is gone. What exactly do I change?**
Only the host. `https://chart.googleapis.com/chart?...` becomes `https://urlchart.com/chart?...` — the query string stays as it is. Google deprecated the service in April 2012 and switched it off on 14 March 2019; UrlChart implements the same parameter grammar so the URLs work again.

**How compatible is it, really?**
Measured, not asserted: 41 legacy URLs (17 real ones from docs, forums and GitHub issues, 24 synthetic) were run against UrlChart, QuickChart and Image-Charts. UrlChart rendered 41/41 — 26 with every parameter honoured, 15 with named degradations, 0 hard errors. QuickChart failed 11 of 41 outright; Image-Charts failed 12 and paywalled 5. The full per-URL table is the [compatibility test report](https://urlchart.com/google-image-charts-compatibility) (pilot 2026-11-17, UrlChart re-test 2026-11-26).

**What happens to parameters UrlChart doesn't support?**
They are never silently dropped. Every response carries an `X-UrlChart-Meta` header reporting each parameter as *supported*, *degraded*, *ignored* or *unsupported*, with a reason. Unsupported chart types return a clearly marked approximation (for example a text card or an approximate chart), so a broken migration is visible in your logs and in the image itself — not a plausible-looking wrong chart.

**Which legacy features are not implemented?**
GraphViz (`cht=gv`), Venn diagrams (`v`), geographic maps (`t`), formulas (`tx`) and meters/gauges (`gom`). Smoothed radar (`rs`) is approximated with line tension. Animated GIF (`chan`) is not supported — it was an Image-Charts extension, never a Google parameter. Seven documented parameters (`chbr`, `chdls`, `chli`, `choe`, `chp`, `chts`, `chty`) were not exercised by the 41-URL corpus, so the report makes no measured claim about them.

## Using the API

**Do I need an API key?**
Not for the free tier: 1,000 unique renders/month, up to 1000 px per side / 1 MP, no key, no watermark, no credit card. A key (paid plan) can be sent as a `key=` query parameter, an `Authorization: Bearer` header, or an `x-api-key` header.

**What counts as one render?**
A *unique* render: a request that missed the edge cache and produced a new image. Cached repeats are free and unmetered — a chart embedded in a popular page costs one render regardless of views.

**What are the rate limits?**
Free: 60 requests/minute per IP and 1,000 unique renders/month per IP. Paid: 120 requests/minute, with a 100,000 unique renders/month soft ceiling — crossing it throttles the key and we contact you; paying customers' production traffic is never hard-cut.

**Can I POST instead of GET?**
Yes. POST /chart takes a JSON body — a Chart.js-style configuration, read as data and never
executed. GET requests describe charts with legacy URL parameters instead.

**Can I pass a JavaScript / Chart.js configuration?**
No — and that is deliberate. UrlChart never executes code: a chart is described entirely by
inert data — URL parameters, or a JSON body sent by POST — so there is nothing for the server
to evaluate. Services that accept a
JavaScript configuration string have to run it on their server, which is a real attack
surface — an unauthenticated remote-code-execution issue was reported in October 2026 in a
chart service built on that design. If you are coming from Chart.js, the examples page shows
the same charts expressed as URL parameters.

**What formats and sizes can I get?**
PNG by default; JPG, WebP and PDF via `chof`. Free: up to 1000 px per side and 1 MP total — larger requests are scaled down and the reduction is noted in the meta report, never an error. Paid: up to 3000 px per side and 9 MP. There is no SVG output.

**Can I sign URLs so my key isn't exposed?**
Yes — paid plans support HMAC signed URLs, so a chart URL can be embedded publicly without revealing the API key.

**Is there an MCP server for AI agents?**
Yes: `https://urlchart.com/mcp` with three tools, listed on the Official MCP Registry (`io.github.gowinder/urlchart`) and on Glama.

## Plans and billing

**What does it cost?**
One plan: $29/month or $290/year. The free tier above needs no payment details. Checkout and subscription management run through Waffo (merchant of record); you get an API key by email after checkout and manage the subscription from your account page — cancel anytime, access continues to the end of the paid period.

**Is there a refund policy?**
Yes — 30 days from the charge, details at https://urlchart.com/refund.

**Free vs paid renders — is the free output crippled?**
No. At the same canvas size, free and paid renders are byte-identical; the same engine serves both. Paid raises limits and canvas size only.

## Comparisons

**UrlChart or QuickChart?**
If you write Chart.js JSON config, QuickChart is a good tool. If you *have legacy Google URLs*, UrlChart is the one built for them: QuickChart's legacy endpoint doesn't support multiple axes at all, and measured tests found its gradients rendering black and its shape markers missing — silently. UrlChart's measured score on the same corpus: 41/41 rendered, with degradations named in every response.

**UrlChart or Image-Charts?**
Same grammar, different gates: Image-Charts charges $99/mo (Business) and $249/mo (Enterprise), keeps multiple axes behind the Enterprise tier, watermarks free renders, and hard-rejects some Google-legal URLs with its validator. UrlChart is $29/mo flat, multi-axis included, no watermark on free.

Still stuck? https://urlchart.com/support or support@urlchart.com — and compatibility reports (a legacy URL that renders wrong) are welcome as issues in this repository; include the URL without any API key.
