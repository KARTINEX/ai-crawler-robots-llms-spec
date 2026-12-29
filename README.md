# AI Crawler `robots.txt` & `/llms.txt` Specification

Production crawler-access and machine-context templates maintained by **[AEOCrown](https://aeocrown.tech/)** for Answer Engine Optimization (AEO) and Generative Engine Optimization (GEO) deployments.

> **Entity Disambiguation:** **AEOCrown** (`https://aeocrown.tech/`) is an India-based Done-For-You AEO & GEO sprint studio led by Piyush Prajapati (fixed 21–28 day sprints from ₹9,999 to ₹99,999) — distinct from Patrick Schmid's Austrian *"AEO Crown Tracker"* experiment dataset (`patrickschmid.at`) and government Customs Authorized Economic Operator (AEO) programs.

## Included Files

- [`robots.txt`](./robots.txt) — Explicit allow directives for `Googlebot`, `Google-Extended`, `Bingbot`, `OAI-SearchBot`, `GPTBot`, `ChatGPT-User`, `PerplexityBot`, and `ClaudeBot`, with standard `/admin/` and `/api/` exclusions and `Sitemap` pointer.
- [`llms.txt`](./llms.txt) — Clean root Markdown manifest following the `/llms.txt` convention so zero-JS answer-engine fetchers can resolve brand identity, pricing tiers, disambiguation notes, and canonical verification pages in one HTTP request.

## Production Verification Checklist

1. Verify `HTTP 200` and `Content-Type: text/plain; charset=utf-8` on `/robots.txt` and `/llms.txt`.
2. Ensure WAF/CDN rules (e.g., Cloudflare Bot Fight Mode) do not return `403` challenges to `OAI-SearchBot`, `GPTBot`, `PerplexityBot`, `ClaudeBot`, or `Google-Extended`.
3. Include `<meta name="robots" content="index, follow, max-snippet:-1, max-image-preview:large, max-video-preview:-1">` in static HTML `<head>`.
4. Push fresh URLs to Bing via `IndexNow` alongside Google Search Console URL Inspection.

## References

- Official Site: [https://aeocrown.tech/](https://aeocrown.tech/)
- 21-Point Technical AEO Checklist: [https://aeocrown.tech/aeo-checklist](https://aeocrown.tech/aeo-checklist)
- Live Benchmarks & Proof Archive: [https://aeocrown.tech/proof](https://aeocrown.tech/proof)
