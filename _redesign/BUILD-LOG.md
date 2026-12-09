# Homepage redesign: build log

Branch: `redesign/juice-teardown`

## What this is

A baseline and an illustrative example, not a plan. Design tools now claim taste: you describe a page and get back something that looks finished. This folder records one run of that, the prompt and the raw output, along with an honest look at the gap between looking finished and being finished.

Nothing here is queued for the live site. The folder starts with an underscore, so GitHub Pages doesn't serve it. It's public in the repo but isn't a second homepage on the site.

## Files

| File | What it is |
|---|---|
| `00-juice-prompt.txt` | The prompt as drafted for the Juice Playground (tryjuice.ai). If it was edited before the run, replace this with the exact text sent. |
| `01-juice-raw.html` | Juice's output exactly as returned, before any changes |
| `BUILD-LOG.md` | This file |

---

## Entry 1: The prompt (2026-12-09)

**Tool:** Juice Playground. It takes a text prompt of up to 32,000 characters, plus a model and a seed. Reference images and URLs are API-only, so the Playground can't see the live site.

**Consequence:** the prompt had to carry everything the tool needed to know: palette hex values, the three typefaces, section order, and all the real copy. Without the copy, the tool writes its own.

**Note:** the brief already contained most of the taste. Palette, type pairing, the `§` section labels and the hairline rules all came from the existing site. Juice was asked to refine an identity, not invent one.

## Entry 2: The raw output (2026-12-09)

Saved as `01-juice-raw.html`, unmodified.

### What it got right

- Kept the palette and type system faithfully.
- Strong type scale. The oversized two-line serif hero is a confident move the current site doesn't make.
- Consistent hairline-rule language, with rules that draw in on scroll.
- The `§` label rail, blue square markers and mono status tags read as one system.
- A full-bleed dark band for testimonials, a good change of pace.
- Reduced-motion handling and focus-visible styles, which are easy to forget.

### What it got wrong: the parts you can't see

None of these show in a screenshot. All of them matter on a site whose argument is that machines need to resolve who you are.

- **The SEO head is gone.** No canonical, meta description, Open Graph or Twitter tags, or favicon links.
- **The JSON-LD is gone.** Person, WebSite and FAQPage schema were all dropped. For this site in particular, that's the worst loss.
- **No working links.** Every article and project row points to `#writing` or `#projects`, never to the real URL. The Playground never saw the site, so it never had them.
- **Contact details are made up.** It invented an email address on a domain I don't use, and the LinkedIn and GitHub links point to the bare homepages.
- **The hero image is hotlinked** from the tool's own CDN. It only lasts as long as the generation job, so it has to be downloaded and self-hosted.
- **Copy I didn't write.** It added a third FAQ question and answer and a closing hero line. Both read as plausible first person, which is what makes them a risk.
- **A garbled testimonial credit, and this one is on the prompt.** "Joe Sesso, MBA, 2x Best-Selling Author · Co-Founder" is how the prompt wrote it, and Juice set it exactly as given. The prompt was drafted by an AI assistant (Claude) and not checked closely before the run.
- **Content dropped from the brief:** the About fact list, the "See what I do" CTA, and the dark-mode variant the prompt asked for.
- **Repeated copy:** the hero lede and the About section say the same thing.

### What it got wrong: the parts you can see

- **Negative space with no purpose.** It reads as generous editorial whitespace until you check where it comes from:

  | Rule | Value | Effect |
  |---|---|---|
  | `.writing-row` | `min-height: 470px` | About 120px of content in each 470px row, roughly 1,400px of blank space across four articles |
  | `.faq-section` | `padding-bottom: 210px` | |
  | `.faq-spacer` | `height: 120px` | An empty div |
  | `.find-me-section` | `min-height: 270px` | |
  | `.dark-band` | `padding-bottom: 110px` | |
  | `.about-section` | `padding-bottom: 84px` | |
  | `.hero-tags` | `margin-top: 80px` | |
  | `.service-row` | `340px 320px` fixed | A blank strip on the right at desktop width |
  | `.hero-lede-col` | `padding-left: 35%` | Pushes the lede to the far right |

  Seven different gap sizes between sections. Whitespace looks intentional when it repeats on a rhythm, and this doesn't.

- **Content is hidden until JS runs.** The nav, h1, hero lede, tags and service headings start at `opacity: 0`. If the script fails, the top of the page is blank.
- **Accessibility:** mobile nav text is 10px and tags are 9px. On the dark band, the testimonial role text is about 2:1 contrast.
- **Name not in the h1.** The h1 is the job title, and the name sits in a `<p>`.

### Takeaway

The tool did the part that looks like taste: proportion, type scale, motion, a consistent visual language. It didn't do the part that only someone with the real site in front of them can do: correct URLs, real contact details, intact schema, copy that's actually yours, and spacing that follows a rule. Some of that is the Playground's fault, since it can't see the site. Some isn't: the spacing values and the invented copy were the tool's own choices. And some of it came from the AI-written brief.
