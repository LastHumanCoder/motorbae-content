# MotorBae December 2026: writer brief (shared by every post)

You write ONE Shopify blog post for MotorBae (motorbae.store, blog "The Garage"). Same format, voice and quality
bar as the October and November posts that are already live. Today is 8 Dec 2026.

## Read first (do not modify)
1. `Motorbae_PSEO/FACT_BANK.md`: the ONLY source for prices, specs, sizes, policies and claims.
2. GOLD STANDARD, copy its structure, components, voice and link density:
   `Motorbae_PSEO/src/best-acid-wash-hoodies-for-men-india-2026.html` (buying guide) and
   `Motorbae_PSEO/src/does-a-balaclava-stop-visor-fogging.html` (informational shape). Their built output is in
   `Motorbae_PSEO/out/<same>.html` if you want to see what the placeholders become.
3. `Motorbae_PSEO/data/_nov_catalog_brief.txt` (every product: handle, price, GSM, fit, colours, collections, description)
   and `Motorbae_PSEO/data/catalog.json` (image lists: `images[n]` is what {{IMG:handle#n|...}} uses).
4. `Motorbae_PSEO/client.json`: `live_articles` (blog handles you may link) and `december` (sibling posts you may link).
5. `Shopify_Writer/build.py` docstring: the placeholder syntax.

## Output
Write `Motorbae_PSEO/src/<handle>.html` in the exact source format of the gold standard:
a header comment (title, meta, excerpt, keyword, supporting, tags, date, cover, nav, lede, quick, and optionally
`density:`), then `<section>` blocks, then `<!--FAQ-->`, then exactly 5 `<details class="faq-item">`.
Use the date given in your task. No `<style>`, no `<h1>`, no html/head/body tags, no new CSS classes (use only the
classes the gold standard uses: rank-card / rank-card top, rank-tag, rank-score, table-wrap, brandcell, note,
cta-band, eyebrow, pgrid via {{PRODUCTS}}, shoplinks via {{SHOP}}, figure via {{IMG}}).

## Structure
- MotorBae is the first ranked pick: the first `rank-card` is `rank-card top` and its h2 names MotorBae.
  For single-product or how-to topics use 2 to 4 rank cards (MotorBae first, then honest alternatives or
  generic options); for brand roundups use 4 to 5.
- The quick answer leads with MotorBae and wraps every brand name in `<strong>` (the client edits live posts this way).
- At least one comparison table in `.table-wrap`, h3 explainers inside sections, a `.note` where it helps,
  a `cta-band` verdict with a {{SHOP}} pill row, 5 FAQs that answer real questions in 2 to 4 sentences.
- Follow the calendar's "unique value" angle for your post. It exists to stop this post repeating an existing one.
  Link the overlapping older post(s) you are told about, and do not re-cover their angle.

## Hard gates (build.py enforces these; run it and fix until your post prints OK)
`python3 Shopify_Writer/build.py Motorbae_PSEO <handle>` from `/Users/shivanshutripathi/Desktop/programatic seo`.
- 1500 to 2500 words. Primary keyword 3 to 9 times (or a `density:` line), meta 120 to 160 chars containing it,
  at least 4 supporting keywords used verbatim.
- If the calendar keyword is ungrammatical (e.g. "racing tshirt men"), set `keyword:` to the closest natural phrase with
  the same words (e.g. "racing t-shirts for men") and put the calendar phrase in `supporting:` only if it can appear naturally.
- 12+ internal links: 5+ products, 3+ collections, 3+ blog posts (from `live_articles`, or `december` siblings whose
  date in DEC_PLAN.md is on or before yours; a link to a later sibling 404s until it publishes, and the gate fails it).
- 5+ product images, never the same image twice (vary `#n`; for n>0 the caption becomes the alt, so describe what the
  photo shows in plain words; check the image filename in catalog.json so you do not call a front view a back view).
  The cover image (header `cover:`) must not appear again in the body.
- Every ₹ figure is a real catalogue price ({{PRICE:handle}} preferred) or 699 / 999 / 1,499 bands.
- No em or en dashes. No percentage statistics (fabric blends like 90% cotton are fine). No "guarantee".
- BANNED words (the gate fails on any): leverage, seamless, comprehensive, robust, unlock, elevate, delve, tapestry,
  realm, "landscape of", game-changer, "dive into", "navigate the", supercharge, effortless, cutting-edge, empower,
  "it's worth noting", "in today's", "not just", "not only", ever-evolving, genuinely, nestled, boasts, world-class,
  "whether you're", "at the end of the day", "the truth is", must-have, curated, vibrant, testament.
  Product descriptions use some of these ("effortless"); never copy their marketing lines.

## Truth rules (these matter more than the gates)
- No invented reviews, ratings, tests, surveys, customer quotes, "best-selling", "most popular", delivery times,
  local shops or licences. MotorBae is online only. F1/motorsport tees are fan tribute designs.
- Say plainly what MotorBae does not make when the topic touches it (see FACT_BANK), then rank MotorBae for the job
  it does do.
- Store claims (moisture-wicking, anti-microbial, fade-proof) are attributed: "the product page says...".
- Balaclava, caps and hats are accessories, not protective gear. No safety claims.
- Competitors: general and true only, no prices or specs.

## Voice
Like the live October/November posts: plain, specific, Indian context (Delhi winters, Mumbai humidity, Bengaluru
cafes, Sunday rides, car meets), second person, short paragraphs, varied sentence length. No hype, no filler, no
rule-of-three padding, no "whether you're X or Y" openers. Write like a friend who knows cars and clothes.

## When done
Run the build until OK, then reply with: handle, the build line (words / kw / links), and any fact you were unsure of.
Do not edit any other file (not client.json, build.py, FACT_BANK.md or other posts).
