# UrlChart — Changelog

Public release history of https://urlchart.com. This file is updated by hand as part of
each release; it mirrors the product changelog, without internal details.

## 2026-11-28 — v1.1.4
- Subscription lifecycle fix: when a subscription has ended, the account page now offers
  re-subscribing instead of a Resume button that can no longer work.
- Tester: starting a new check clears the previous result, and the accepted URL format is
  explained up front.
- Paid usage is now metered per account per calendar month (previously per API key), so
  rotating a key no longer resets the monthly count.
- Cached charts no longer carry one requester's authentication diagnostics into another
  requester's response.
- Unknown URLs now return a real 404 page instead of the homepage.
- Account page: the paid canvas limit now reads 9 MP, matching the pricing page.

## 2026-11-26
- [Compatibility test report](https://urlchart.com/google-image-charts-compatibility) published:
  41 legacy Google Image Charts URLs measured against UrlChart, QuickChart and Image-Charts
  (pilot 2026-11-17, UrlChart re-test 2026-11-26) — 41/41 rendered, 26 fully clean,
  15 with named degradations, 0 hard errors.
- `llms.txt` added at the site root.

## 2026-11-25
- `apis.json` published at the site root (APIs.io format).

## 2026-11-21 — v1.1.3
- New use-case pages: charts in PDF reports, charts in Slack (indexable set 16 → 18).
- Refund policy page: added the fallback for refunds an original payment method can't receive.

## 2026-11-20 — v1.1.2
- Homepage aligned to the "chart image API" keyword cluster; post-checkout welcome page rewritten.

## 2026-11-20 — v1.1.1
- Live payments: Waffo checkout went live (test mode had run since launch); production money
  chain verified end to end — checkout, activation, paid render, cancel.

## 2026-11-20 — v1.1.0
- Security hardening release (mail credential purge, salted IP hashing for rate limiting,
  per-endpoint rate limits, pinned supply chain with image scanning).
- Homepage live demo and a 13-group examples gallery.
- MCP server listed at production: Official MCP Registry `io.github.gowinder/urlchart` v1.0.1;
  Glama listing verified healthy.

## 2026-11-20 — v1.0.1
- Pie colour indexing fix (a leading gap slice no longer renders white); `chxt` now defines
  the visible axis set exactly.

## 2026-11-19 — v1.0.0 (launch)
- UrlChart launches at urlchart.com: legacy Google Image Charts grammar in, PNG charts out.
- Free tier (1,000 unique renders/month, no key, no watermark) and the $29/month paid plan.
- Per-parameter compatibility report in every response (`X-UrlChart-Meta`).
- MCP endpoint at `/mcp`; Waffo checkout in test mode.
