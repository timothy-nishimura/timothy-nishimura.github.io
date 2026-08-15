# timothynishimura.com

Personal site for Timothy Nishimura, built as a static site and served on GitHub Pages at a custom domain. Single-file HTML pages, no build step, no framework.

## This repo is public on purpose

The site argues that entity resolution, structured data, and verifiable claims matter more as search shifts from ranked links to AI-generated answers. Keeping the repo public and the history visible is a small piece of proving that in practice rather than just writing about it: what changed, when, and why is available to anyone, human or crawler, who wants to check.

The correction note on the crawl-engine post follows the same principle. When a page here turns out to be wrong or overstated, the fix is dated and left visible rather than quietly edited away.

## Stack

- Static HTML, CSS, and vanilla JS, one file per page
- Hosted on GitHub Pages, custom domain via CNAME
- Cloudflare Web Analytics
- Structured data as JSON-LD, hand-maintained per page (Person, WebSite, WebPage, FAQPage, BlogPosting, Review)

## Site structure

```
/                                     homepage
/i-wanted-free-screaming-frog/        blog post: the open-source Crawl Engine
/french-vocabulary-chatgpt/           blog post: Le Robot Francois
/my-ai-tool-has-the-most-boring-name-ever/   blog post: the topic cluster tool
/tide-clock/                          project page with live embed
/sitemap.xml
```

## Recent updates

**Positioning rewrite.** Homepage H1 and title tag moved from a bare name to an actual value proposition ("Modern Search & AI Strategist"), replacing "Customer Education & Builder." Meta description, Open Graph, and Twitter Card tags updated to match. "What I Do" reordered to lead with SEO and AI transformation strategy, with Customer Education kept but moved down since that side of the role hasn't gone away, just deprioritized.

**Entity resolution / structured data.** Person schema expanded with `homeLocation` (Charleston Metropolitan Area), `hasOccupation`, `alumniOf` (New York Code + Design Academy, with a LinkedIn fallback), and `hasCredential` entries for two HubSpot Academy certifications (SEO, AEO Fundamentals) — verifiable, third-party-issued claims rather than a self-asserted skills list alone. `knowsAbout` now names GEO and AEO explicitly, since the industry hasn't settled on one term for this discipline yet and the markup shouldn't bet on a single one.

**FAQPage added.** A visible FAQ section on the homepage, four questions answered in-voice, with matching `FAQPage` JSON-LD mirroring the on-page text. This is the most direct lever available for showing up in AI Overviews and answer-engine citations, since it's pre-formatted as a question a system can lift verbatim.

**Content restructuring.** "Recent Writing" split into "Writing" (the three blog posts) and "Projects & Tools" (Real Estate Schema, The Tide Clock), so six mixed rows under one heading don't read as a junk drawer. Testimonials moved from the top of the page into a clearly labeled, de-emphasized "Earlier Work" section.

**Cleanup.** Removed the "Out of many, one." footer motto and the F1 power-unit/chassis/livery metaphor from the crawl-engine post, keeping the § glyph as the one recurring device across headings. Fixed a duplicate-homepage false positive from a crawl audit (the bare domain and the trailing-slash form are the same URL, not two pages) and two overlong title tags. `sitemap.xml` `lastmod` values bumped to the actual push date rather than left stale.

**Prose pass.** Em-dash-heavy sentences across the homepage rewritten for shorter, more varied sentence rhythm. Repeated words trimmed (three uses of "pipelines" down to one). The Tool Building blurb rewritten to name the actual problem — most agent sites carry no structured data, so search and AI systems have nothing to resolve an agent's identity by — instead of asserting "the problem was real" without saying what it was.

## Verification tooling

Crawlability and schema audits for this site were run with [Crawl Engine](https://github.com/timothy-nishimura/crawl), the same open-source crawler documented in the Screaming Frog post, via its MCP server. That audit is what surfaced the duplicate-homepage false positive and the overlong titles above — and, in the process, two bugs in the crawler's own extractor pipeline and URL normalization, which is a fair trade for a v1 tool.
