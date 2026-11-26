# UrlChart

**UrlChart is a chart image API for developers and teams who still have Google Image Charts URLs in production**: send a URL with the legacy chart parameters, get back a PNG chart — for email, PDF reports, Slack and anywhere else JavaScript charts can't run.

Website: https://urlchart.com · Live tester: https://urlchart.com/tester · Parameter reference: https://urlchart.com/docs/parameters

```text
https://chart.googleapis.com/chart?cht=bvg&chs=400x200&chd=t:10,40,80&chxt=y
                ↓ change only the host
https://urlchart.com/chart?cht=bvg&chs=400x200&chd=t:10,40,80&chxt=y
```

![A bar chart rendered by UrlChart from a legacy Google Image Charts URL](screenshots/sample-bar-chart.png)

*Sample output renders are in [screenshots/](screenshots/) — bar, line, pie, and a radar chart with an area fill, all produced from legacy URLs.*

## What it does

- **Zero-rewrite migration.** UrlChart speaks the legacy Google Image Charts grammar. Existing URLs render again after a host swap — no Chart.js config to write, no code to change beyond the domain.
- **Multiple axes on every plan** — `chxt=x,x,r,y` and friends, the feature QuickChart doesn't support and Image-Charts paywalls at its $249/mo Enterprise tier.
- **Measured compatibility.** We ran 41 real and synthetic legacy URLs (from Google docs, forums and GitHub issues) against all three services: UrlChart rendered **41/41** (26 with every parameter honoured, 15 with named degradations, 0 hard errors); QuickChart failed 11 outright; Image-Charts failed 12 and paywalled 5. Full per-URL table: [compatibility test report](https://urlchart.com/google-image-charts-compatibility) (pilot measured 2026-11-17, UrlChart re-test 2026-11-26).
- **No silent failures.** Every response carries a per-parameter compatibility report (`X-UrlChart-Meta` header): each parameter is reported *supported*, *degraded*, *ignored* or *unsupported*. If something can't be honoured, the response says so — you never ship a quietly wrong chart.
- **The details the others miss**: thousand separators on axis and data labels (45,000,000, not 45000000), gradient fills that actually render as gradients, shape markers, scatter charts (`cht=s`, which Image-Charts rejects outright), QR codes, CJK labels.
- **Free tier**: 1,000 unique renders/month, **no API key, no watermark**, up to 1000 px per side / 1 MP (larger requests are scaled down and the reduction is reported, never an error).
- **Paid plan — $29/month flat** ($290/year): up to 3000 px per side / 9 MP, 100,000 unique renders/month soft ceiling (we throttle and contact you; we never hard-cut a paying customer's production traffic), HMAC signed URLs, API key via `key=` parameter, `Authorization: Bearer` or `x-api-key` header.
- **MCP server** at `https://urlchart.com/mcp` (3 tools), listed on the Official MCP Registry and Glama — let an AI agent render charts directly.
- **Output formats**: PNG, JPG, WebP, PDF.

Honest limits, up front: GraphViz (`cht=gv`), Venn (`v`), geographic maps (`t`), formulas (`tx`) and meters (`gom`) are **not implemented** — those requests return a clearly marked approximation instead of the real chart. Smoothed radar (`rs`) is approximated. Animated GIF (`chan`, an Image-Charts extension, not a Google parameter) is not supported. There is no SVG output.

## UrlChart vs Image-Charts vs QuickChart

Measured, not marketing: the compatibility row comes from the 41-URL corpus above; prices are the vendors' published list prices (checked 2026-11-26).

| | **UrlChart** | **Image-Charts** | **QuickChart** |
|---|---|---|---|
| Price | $29/mo flat, or $290/yr | $99/mo Business · $249/mo Enterprise | Free hosted tier · Pro $40/mo |
| Legacy Google URLs | Host swap only | Same grammar, but a strict validator rejects some Google-legal URLs | Legacy endpoint exists; several families unsupported |
| 41 legacy URLs, measured | **41/41 rendered**, 26 fully clean, 0 hard errors (2026-11-26) | 24/41 OK, 12 hard errors, 5 paywalled (2026-11-17) | 30/41 OK, 11 hard errors (2026-11-17) |
| Multiple axes | Included on every plan | Enterprise only ($249/mo) | Not supported |
| Free tier | 1,000 unique renders/mo, no key, **no watermark** | Anonymous renders are watermarked and size-capped | Free hosted tier |
| Failure behaviour | Per-parameter report in every response; degradations are named | Hard-rejects loose legacy syntax (400 error images) | Some parameters are silently dropped or mangled (measured: gradients, markers, axes) |
| Output | PNG, JPG, WebP, PDF | PNG (animated GIF via its `chan` extension) | PNG, SVG, PDF |

## Quick start

No key needed for the free tier — put the URL in an `<img>` tag, an email template, or a PDF generator:

```html
<img src="https://urlchart.com/chart?cht=bvg&chs=400x200&chd=t:10,40,80&chxt=y" alt="Quarterly signups">
```

With an API key (paid limits), any of these work:

```text
https://urlchart.com/chart?cht=lc&chs=800x300&chd=t:10,40,80&key=YOUR_KEY
Authorization: Bearer YOUR_KEY
x-api-key: YOUR_KEY
```

Full parameter reference, with a per-parameter support report for your own URLs: https://urlchart.com/docs/parameters

## FAQ

**Can I really just change the host on my old Google Image Charts URLs?**
For most URLs, yes. Google shut the service down on 14 March 2019; UrlChart implements the same parameter grammar, so `chart.googleapis.com` → `urlchart.com` revives them. The [compatibility report](https://urlchart.com/google-image-charts-compatibility) shows exactly which of 41 representative URLs render cleanly and which carry degradations.

**What happens if one of my parameters isn't supported?**
The chart still renders, and the response tells you: the `X-UrlChart-Meta` header lists every parameter as supported, degraded, ignored or unsupported. The only hard error is a `chd` data string that can't be decoded at all (HTTP 400 with a JSON explanation).

**Which chart types are not supported?**
GraphViz, Venn, geographic maps, formulas and meters are not implemented — they return a marked approximation. Everything else in the legacy grammar — bar, line, pie, scatter, radar, QR, financial, sparklines — is implemented; the report linked above has the per-case results.

**Is the free tier watermarked? Do I need an API key or a credit card?**
No watermark, no key, no card. Free renders are byte-identical to paid renders at the same size; paid raises the limits (3000 px / 9 MP, higher volume), it doesn't change the renderer.

**How is UrlChart different from QuickChart?**
QuickChart is a Chart.js-config API: you POST JSON. Its legacy Google-syntax endpoint is a side door — multiple axes are explicitly unsupported, and our measurements found gradients and shape markers silently mangled. UrlChart is built grammar-first: the URL parameters *are* the API.

**How is UrlChart different from Image-Charts?**
Image-Charts is the closest relative — same grammar — but it paywalls multiple axes at $249/mo, watermarks free renders, and its validator hard-rejects some URLs Google accepted. UrlChart is $29/mo flat with multi-axis included and a free tier without a watermark.

**Is there an MCP server?**
Yes: `https://urlchart.com/mcp`, listed on the Official MCP Registry (`io.github.gowinder/urlchart`) and Glama.

**What counts against my monthly quota?**
Unique renders only — a request that missed the cache and produced a new image. A chart embedded in a popular page costs one render no matter how many people view it.

More questions and answers: [FAQ.md](FAQ.md)

## Links

- Website & docs: https://urlchart.com
- Migration guide: https://urlchart.com/google-image-charts-replacement
- Compatibility test report: https://urlchart.com/google-image-charts-compatibility
- Pricing: https://urlchart.com/pricing
- Support: https://urlchart.com/support · support@urlchart.com
- Changelog: [CHANGELOG.md](CHANGELOG.md)

Issues in this repository are open for documentation feedback and compatibility reports — if a legacy URL renders wrong, file it here with the URL (minus any API key) and we'll measure it.
